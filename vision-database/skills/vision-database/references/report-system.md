# 展望報表系統參考

> 來源：`SQLRPT\`（44 個 .INT）、`WHR\`（91 張 SCX 表單 + INT/PRG），
> 全文解析 + F__HD 標題驗證。原始碼為 **Big5** 編碼，日期一律民國年 7 碼 `YYYMMDD`。
> 模組名稱以各檔 `F__HD` 為準（非檔名推測）。

---

## 目錄

1. [五層架構總覽](#五層架構總覽)
2. [報表框架（F_GTFM）](#報表框架fgtfm)
3. [報表模組目錄（驗證版）](#報表模組目錄驗證版)
4. [VSX 營運報表深度拆解（經營管理核心）](#vsx-營運報表深度拆解經營管理核心)
5. [自訂函式參考](#自訂函式參考)
6. [SQL 查詢模式](#sql-查詢模式)
7. [VFP 語法速查](#vfp-語法速查)
8. [系統常數](#系統常數)

---

## 五層架構總覽

```
┌─ 引擎層 ────────────────────────────────────────────────┐
│  whrz.exe / wh_z.exe                                      │
│  內建框架函式：F_GETVAR()、F_OPT()、CREA_COM()、SHOW_DT… │
└──────────────────────────────────────────────────────────┘
            │ 提供執行框架
            ▼
┌─ 報表輸出主程式（派工台）──────────────────────────────┐
│  VSU_010.INT =「報表輸出系統(新)」                        │
│  讀 C_RUN 登錄清單(預設僅 'R1190,') → 讀 SCX Caption     │
│  → 使用者挑選 → DO FORM WHR\&C_RUN（不查業務資料）       │
└──────────────────────────────────────────────────────────┘
            │ 啟動（僅 C_RUN 登錄的表單，非全部 91 張）
            ▼
┌─ 表單層 (UI) ───────────────┐   ┌─ 模組層 (邏輯) ──────────┐
│  WHR\Rxxxx.SCX (91 個檔)    │   │  SQLRPT\*.INT (44)        │
│  條件輸入介面 / 報表表單     │   │  WHR\R16xx.INT、R11x0.PRG │
└─────────────────────────────┘   └──────────────────────────┘
            │ 一般報表模組：F_GETVAR → SELECT … INTO F_TMP1 → F_OPT()
            ▼
┌─ 資料層 (DBF 欄位) ─────────────────────────────────────┐
│  CO01M, CO02P, CO03L, CO09D, CO10A, CO14M …              │
│  （完整欄位定義見 references/schema-verified.md）        │
└──────────────────────────────────────────────────────────┘
```

**兩條不同流程，勿混淆**：

- **VSU_010（派工台）**：讀 `C_RUN` 清單 → 讀 SCX Caption → 使用者選 → `DO FORM WHR\&C_RUN`。
  檔內僅有的 `SELECT…FROM (SCX檔)` 是讀表單 Caption 元資料，**不查業務資料、不呼叫 F_OPT()**。
- **一般 SQLRPT 報表模組**：`F_GETVAR()`（依 `F_GTFM` 輸入條件）→ `SELECT … INTO F_TMP1` → `F_OPT()`（依 `F_IOPT` 輸出）。
  個別模組可能停用輸出（如 VST_130 的 `*F_OPT()` 被註解，改走自訂列印路徑）。

> ⚠ `C_RUN` 預設只登錄 `R1190,` 一張；91 張 SCX 是**檔案盤點數**，不等於 VSU_010 選單實際列出的內容。

---

## 報表框架（F_GTFM）

### 標準執行流程（每支 .INT 的骨架）

```foxpro
*-- 1. 宣告報表識別碼（供框架定位 FRX 版型）
C__PST = "SQLRPT\"        && 報表路徑前置
C__FID = "I12E10"         && 對應的 FRX 版型（SQLRPT\I12E10.FRX）

*-- 2. 初始化查詢條件預設值
F_IBEG = LEFT(SYS_DATE, 5) + "01"   && 當月第一天（民國年）
F_IEND = LEFT(SYS_DATE, 5) + "31"   && 當月最後一天
F_IOPT = "1"                         && 輸出方式預設=列印

*-- 3. 定義條件輸入介面（F_GTFM 格式字串）
F_GTFM = 'F_IBEG:80:H="開始日期":P=R;!!!.!!.!!,'
F_GTFM = F_GTFM + 'F_IEND:80:H="結束日期":P=R;!!!.!!.!!,'
F_GTFM = F_GTFM + 'F_IOPT$CMB_PC$"1%列印%2%存檔%8%預覽%9%Excel":30:H="輸出方式"'

*-- 4. 顯示條件視窗
IF ! F_GETVAR()
   RETURN "EOP"           && 使用者按取消，框架約定的正常結束信號
ENDIF

*-- 5. SQL 查詢（業務邏輯主體）
SELECT ... FROM ... WHERE ... INTO CURSOR F_TMP1

*-- 6. 輸出報表
F_OPT()
```

### F_GTFM 格式字串語法

逗號分隔的欄位定義，每欄格式：`變數名[:寬度][:H="標題"][:P=遮罩][$控件$"選項串"]`

| 元素 | 說明 | 範例 |
|------|------|------|
| `變數名` | F_GETVAR 執行後填入此 VFP 變數 | `F_IBEG` |
| `:80:` | 輸入框寬度（像素）| `:80:` |
| `H="標題"` | 介面顯示的欄位標題 | `H="開始日期"` |
| `P=R;!!!.!!.!!` | 民國年日期遮罩（輸入 `115.03.01` → `1150301`）| |
| `$CMB_PC$"v1%文字1%v2%文字2"` | 下拉選單（值%顯示文字交錯）| `"1%列印%9%Excel"` |
| `$CMB_PS$` | 下拉選單（帶前置字選項）| `"1 客戶號%2 電話"` |
| `$CHK_1$` | 核取方塊 | VST_030 按人員細項統計 |
| `$TXBCLM0$` | 健保日期 COM 控件（偵測到健保元件時改用）| |

### F_GETVAR() 填入的常用變數

| 變數 | 說明 |
|------|------|
| `F_IBEG` / `F_IEND` | 起 / 迄日期（民國年 7 碼）|
| `F_IOPT` | 輸出方式：1=列印, 2=存 .TXT, 8=預覽, 9=Excel |
| `F_IKD` | 統計種類 / 排序方式（依模組而異）|
| `F_ITP` / `F_ITPBEG` / `F_ITPEND` | 查詢類型與範圍（R1640 病患查詢）|
| `F_IDRU` / `F_IKDR` / `F_IPTP` | 藥品代號 / 藥品代碼 / 藥品屬性 |
| `N_FAMT` | 筆數限制（TOP N）|
| `SYS_DATE` | 系統今日（全域，民國年 7 碼）|

> 命名慣例：`F_I*` = 輸入條件、`N_*` = 數值、`C_*` = 字串暫存、`F_TMP1` = 查詢結果 CURSOR。
> `.MEM` 檔儲存上次執行的條件值，下次開啟自動載入為預設。

### TXBCLM0 健保日期控件

```foxpro
L_TXBCLM0 = .F.
O_OBJ = .F.
CREA_COM(@O_OBJ, "TXBCLM0")        && 嘗試建立健保申報 COM 元件，失敗不報錯
IF TYPE("O_OBJ") = "O"
   RELEASE O_OBJ
   L_TXBCLM0 = .T.                  && 存在 → F_GTFM 日期欄改用 $TXBCLM0$ 格式
ENDIF
```

---

## 報表模組目錄（驗證版）

> 報表名稱取自各檔 `F__HD`（部分模組標題結尾帶半形句點，此處省略）。
> 「主要資料表」取自全文解析（FROM/JOIN/USE/SELECT/SEEK/欄位引用）。

### VISI 系列 — 管制藥品 / 進銷存

| 模組 | 報表名稱（F__HD） | 主要資料表 |
|------|------------------|-----------|
| VISI12D0 | 管制藥品收支結存簿冊 | CO01M, CO02P, CO03L, CO09D, CO10A, CO10H, CO14M |
| VISI12E0 | 管制藥品收支結存申報表 | CO02P, CO03L, CO09D, CO10A, CO10H, CO14M |
| VISI12F0 | 產品別耗用總表 | CO09D, CO09S |
| VISI1540 | 維護管制用藥月結檔案 | CO09D, CO09S, CO14M |

**VISI12D0 進銷存計算流程**：

```
1. 期初庫存  ← SELECT FROM 上月盤存表 RIGHT JOIN CO09D
2. 銷售明細  ← SELECT FROM CO02P JOIN CO09D JOIN CO03L（日期+藥品+種類）
3. 進貨明細  ← SELECT FROM CO10A JOIN CO10H JOIN CO09D JOIN CO14M
4. SCAN 迴圈計算累計庫存
5. 輸出至 F_TMP1 CURSOR
```

### VS4 系列 — 診斷碼統計

| 模組 | 報表名稱 | SQL 核心 |
|------|----------|---------|
| VS4_000 / VS4_010 | 前 50 診斷碼統計 | `SELECT TOP 50 LABNO, SUM(1) FROM CO03L GROUP BY 1 ORDER BY 2 DESC` |

### VST 系列 — 統計 / 清單報表

| 模組 | 報表名稱（F__HD） | 主要資料表 |
|------|------------------|-----------|
| VST_010 / 011 | 期間耗用量統計 | CO02P, CO09D |
| VST_020 / 021 | 簡表案件藥費統計 | CO02P, CO03L |
| VST_030 | 就診率與日均藥費統計 | CO03L |
| VST_040 | 指定登錄/醫令/病代清單 | CO02H, CO02P, CO03L |
| VST_050 | 慢病用藥到期名單 | CO03L |
| VST_060 | 非慢病超過 7 日用藥 | CO03L |
| VST_070 | 特殊案件表列 | CO03L |
| VST_080 | 期間初診患者表列 | CO01M, CO03L |
| VST_090 | 簡易疾病統計（含 ICD 名稱，ICD-9/10 自動切換）| CO03L, CO07A |
| VST_100 / 101 | 用藥項佔比分析（For 抗生素）| CO02P, CO09D |
| VST_110 | 特定品項佔比（健保）分析 | CO02P, CO03L, CO09D |
| VST_120 | 無處置低藥費列表 | CO03L |
| VST_130 | 病歷列印作業 | CO01M, CO01E, CO02H, CO02P, CO03L, CO09D |
| VST_140 | 預保未執行第二階段名單 | CO03L |
| VST_150 | 一天就診兩次列表 | CO03L |
| VST_160 | 掛號結帳列印作業 | CO05O, CO05T |
| VST_170 | 慢性病連續處方箋未回診拿藥 | CO01M, CO03L |
| VST_180 | 治療比率統計 | CO02P, CO03L, CO09D |
| VST_190 | 同病名檢查 | CO03L |
| VST_200 | 01,09 案類異常檢查表 | CO03L |
| VST_210 | 批價明細及病歷清單一致性維護 | CO02H, CO03L, CO03M, CO05O, CO07A |
| VST_230 | 精神科期間平均治療費統計 | CO02P, CO03L, CO09D |

> 臨床品質監測可直接借用的現成邏輯：VST_050（慢病到期）、VST_140（預保二階未執行）、
> VST_150（一日兩診）、VST_170（慢箋未回診）、VST_190/200（申報異常檢查）。

### VSU 系列 — 報表輸出主程式 / 使用者報表

| 模組 | 報表名稱 | 說明 |
|------|----------|------|
| **VSU_010** | 報表輸出系統(新) | 派工選單；讀 `C_RUN` 清單（預設僅 R1190）|
| VSU_011~050 | 使用者自訂報表 | 樣板雛形，主要讀 CO03L |

### VSX 系列 — 營運 / 採購（見下節深度拆解）

| 模組 | 報表名稱 | 主要資料表 |
|------|----------|-----------|
| VSX_000 | （標題待輸入）| CO03L |
| VSX_010 | 營運日報表 | CO10A, CO09D, CO14M |
| VSX_020 | 營運月報表 | CO10A |
| VSX_030 | 銷售統計表 | CO10A, CO09D |
| VSX_040 | 廠商銷貨統計表 | CO10A, CO09D |
| VSX_050 | 採購建議分析表 ⚠ 名實不符 | CO03L |
| VSX_060 | 採購建議分析表（真正的採購邏輯）| CO09D |

### WHR 目錄 — 查詢模組

| 模組 | 類型 | 說明 | 資料表 |
|------|------|------|--------|
| R1640.INT | INT | 病患資料查詢（客戶號/電話/生日/身分證/保險號/姓名）| CO01M |
| R1650.INT | INT | 藥品資料查詢 | CO09D |
| R1660.INT | INT | 藥品組合查詢 | CO11A, CO11H, CO09D |
| R11A0.PRG | PRG | 設定錯誤提示（messagebox 後 RETURN）| — |
| R11B0.PRG | PRG | 診斷碼轉換（CO07A 查 ICD 中文名，拆解逗號複合碼）| CO07A |

### WHR\*.SCX 表單（91 張，檔案盤點）

命名規則 `R[分類][子類][子項].SCX`，每張搭配 `.FRX/.FRT` 列印版型與 `.MEM` 預設值：

| 分類碼 | 範圍 | 用途 |
|--------|------|------|
| 11 | R1110~R11M0 | 門診 / 檢驗（就診紀錄、診療明細、檢驗查詢）|
| 12 | R1210~R12L0 | 藥品（藥品資料、調劑紀錄、藥品統計）|
| 13 | R1310~R13F0 | 財務 / 費用（費用明細、收費統計、健保申報）|
| 14 | R1410~R1420 | 庫存（庫存查詢、進貨紀錄）|
| 15 | R1510~R1570 | 統計（含月結/申報動態檔 R1510/R1540/R1560）|
| 16 | R1610~R1660 | 行政（病患資料、人員管理）|
| 17 | R1710~R1720 | 特殊功能報表 |
| 18 | R1810~R1830 | 健檢（健檢報告、健檢統計）|
| 1S | R1S20~R1S50 | 特殊統計報表 |

> 含日期版本備份（`R<編號>_<日期>.SCX`）。正式版以無日期後綴者為準。
> FRX 版型命名同步：`R11110.FRX` = R1110 的第一個版型。

### INV 系列 — WHI 庫存報表（另一子系統）

> 來源為 WHI 庫存系統分析（INP 檔），非 SQLRPT 目錄；計算邏輯詳見 `references/inventory-system.md`。

| 函式 | 檔案 | 說明 |
|------|------|------|
| P_INV_21 | INV21P0.INP | 存貨報表 / 月異動狀況表 |
| P_INV_22 | INV22P0.INP | 各類單據異動明細表 |
| P_INV_26 | INV26P0.INP | 產品別耗用統計表 / 排行表 |
| P_INV_27 | INV27P0.INP | 產品別耗用明細表 |
| P_INV_28 | INV28P0.INP | 醫師別耗用統計表 / 排行表 |
| P_INV_29 | INV29P0.INP | 安全存量明細表 |
| P_INV_2A | INV2AP0.INP | 醫療費用日報表 |
| P_INV_2B | INV2BP0.INP | 產品別未耗用統計表 |
| P_INV_2C | INV2CP0.INP | 產品別月異動統計表 |
| P_INV_43 | INV43P0.INP | 盤點明細表 |
| P_INV_44 | INV44P0.INP | 盤盈虧明細表 |
| P_INV_46RPT | INV461P0.INP / INV462P0.INP | 存貨月報表（標準 / 院所專用格式）|

---

## VSX 營運報表深度拆解（經營管理核心）

> 本系列**分三組**，勿一概而論：
> VSX_010~040（金額/毛利，建構在 CO10A+CO09D）、VSX_050（⚠ 名實不符的樣板）、VSX_060（採購建議，建構在 CO09D）。

### 共用關鍵欄位（CO10A）— 僅 VSX_010~040

| CO10A 欄位 | 報表別名 | 意義 |
|-----------|---------|------|
| `ATOTAL` | 銷售額 | 該筆異動的售價總額 |
| `TEMRECNO` | 成本 | ⚠ 欄名看似流水號，實際被當「成本總額」用 |
| `ATOTAL - TEMRECNO` | 毛利 | 售價 − 成本 |
| `AQTY` / `APRICE` | 數量 / 單價 | |
| `ADATE` | 日期 | 民國年 YYYMMDD（索引欄）|
| `MTYPE`+`MNO` | 編號 | 庫位/廠商複合鍵 → CO14M |

**毛利率公式**（含除零保護）：

```foxpro
STR( (ATOTAL - TEMRECNO) * 100 / IIF(ATOTAL > 0, ATOTAL, 1), 5, 1) + "%"
```

### 各模組要點

| 模組 | 粒度 | 核心邏輯 |
|------|------|---------|
| **VSX_010 營運日報** | 逐筆明細 | `WHERE ADATE = F_IBEG`（單日）；LEFT JOIN CO14M（複合鍵 `MTYPE+MNO`）取廠商名、CO09D 取品名/單位 |
| **VSX_020 營運月報** | 每日一列 | `F_IBEG = LEFT(SYS_DATE,5)`（**年月 5 碼**），`WHERE ADATE = F_IBEG` 利用 VFP 定長字串比對等同「該月任一天」；`GROUP BY ADATE` |
| **VSX_030 銷售統計** | 每藥品 | `GROUP BY KDRUG`；頻率 = `SUM(1)`；`ORDE BY &C_ODR DESC` 動態排序（F_IKD: 1毛利/2銷售額/3數量/4頻率）；`D.KDRUG > "!"` 排除空品代 |
| **VSX_040 廠商統計** | 每廠商 | 同 VSX_030 但 `GROUP BY CO09D.DLVENDOR`（藥品主檔的供應商欄，非 CO14M）|
| **VSX_050** ⚠ | — | 標稱採購建議，實際 SQL 是 CO03L 診斷碼 TOP 50（複製樣板未完成），**勿被檔名誤導** |
| **VSX_060 採購建議** | 每藥品 | 即時掃 CO09D 找低於安全量品項，無日期條件 |

### VSX_060 採購建議公式

```foxpro
SELE KDRUG 品代, DDESC 品名, STR_(DQTY2,7,1) 存量, D.DUM1 UN,
     STR_(DORDPOINT,7,2) 安全量,
     STR_(DORDPOINT - DQTY2 + DORDPOINT*2, 8,1) 採購量,    && ★ 3×安全量 − 存量
     STR_(DLPRI,7,2) 上次價,
     STR_(DLPRI*(DORDPOINT-DQTY2+DORDPOINT*2), 8,1) 金額   && 採購量 × 末進價
  FROM CO09D D
  WHERE DORDPOINT - DQTY2 >= -100             && 存量已逼近/低於安全量（容差 100）
    AND DNO >= "0" AND DNO <= "9"             && 健保碼數字開頭（過濾有效品項）
    AND SUBS(DNO,10,1) > "!"                  && 健保碼第 10 碼非空（完整碼）
  INTO CURSOR F_TMP1
```

> 補貨水位 =「3 倍安全庫存」：`採購量 = DORDPOINT − DQTY2 + DORDPOINT*2 = 3×安全量 − 存量`。

### 改欄位前要注意（VSX 系列）

1. `CO10A.TEMRECNO`（成本）/ `ATOTAL`（銷售額）— 動到即改變 VSX_010~040 全部毛利數字
2. `CO09D.DORDPOINT / DQTY2 / DLPRI` — VSX_060 採購建議完全依賴
3. `CO09D.DLVENDOR` — VSX_040 分組鍵
4. 巨集排序 `ORDE BY &C_ODR` 依賴 SELECT 中文別名（毛利/銷售額/數量/頻率），改別名會讓排序失效

---

## 自訂函式參考

### 框架內建函式（定義在 whrz.exe / wh_z.exe，原始碼中找不到）

| 函式 | 說明 | 範例 |
|------|------|------|
| `F_GETVAR()` | 依 F_GTFM 產生條件輸入視窗，填入 F_ 變數 | 確定回 `.T.`、取消回 `.F.` |
| `F_OPT()` | 執行報表輸出 | 依 F_IOPT：1列印 / 2存檔 / 8預覽 / 9Excel |
| `CREA_COM(@obj,"名稱")` | 建立 COM 物件（健保元件），失敗不報錯 | `TXBCLM0` |
| `SHOW_DT(C7)` | 民國年日期轉顯示格式 | `"1150301"` → `"115.03.01"` |
| `ADD_DT(C7, N)` | 民國年日期加減天數 | `ADD_DT("1150301", -30)` |
| `LEFTX(字串, N)` | **Big5 安全截字**（不截斷雙位元組）| 取代 `LEFT()` 用於中文 |
| `UNION_CHECK(LID+LIDS)` | 檢驗項目唯一性驗證 | 回傳 1=通過 |
| `INDEX_SEEK(值,.T.,表,索引,.T.,篩選)` | 帶索引快速查找 | 回傳 `.T.`=找到 |
| `MS("訊息")` | 訊息對話框 | 等同 MESSAGEBOX |
| `T_LM(代碼)` | 人員代碼轉顯示名稱（查 CO07A）| ⚠ 舊版文件誤標為「午別判斷」；午別是 CO05B.LM 欄位（A=上午/B=下午/C=晚上）|

### 報表自訂函式

**R11B0.PRG — 複合診斷碼分割**（`"E11,I10"` → 兩個獨立碼）：

```foxpro
FUNCTION 查詢費名1(費1)
    IF LEN(ALLTRIM(費1)) = 0
        RETURN "%%%%%%%"             && 空值哨兵（讓 JOIN 不匹配）
    ELSE
        aaa  = STRTRAN(ALLTRIM(費1), ",", SPACE(15))
        RETURN ALLTRIM(SUBSTR(aaa + SPACE(15), 1, 15))   && 第一個碼
    ENDIF
*-- 查詢費名2() 同理取 SUBSTR(..., 16) 第二個碼
```

**VST_090.INT — ICD 版本自動切換**：

```foxpro
*-- 依就診日期判斷 ICD-9 或 ICD-10（C__2014_ICD10 = 切換日）
IF TYPE("C__2014_ICD10") = "C" AND !EMPTY(C__2014_ICD10) AND F_TMP02.DATE < C__2014_ICD10
    C_FILT_BVER = "BVER + ICD9NO # 'A'"    && ICD-9 模式
ELSE
    C_FILT_BVER = "BVER + ICD9NO = 'A'"    && ICD-10 模式
ENDIF
IF INDEX_SEEK(C_D2, .T., "CO07A", "NO", .T., C_FILT_BVER)
    C_D3 = CO07A.NAME                       && ICD 中文名
ENDIF
```

---

## SQL 查詢模式

### 日期範圍查詢（標準模式）

```foxpro
WHERE DATE + TIME >= F_IBEG
  AND DATE + TIME <= F_IEND + "ZZZZZZ"
*-- 或等效：WHERE BETWEEN(DATE + TIME, F_IBEG, F_IEND + "ZZZZZZ")
```

- `DATE + TIME` 是**字串串接**後比較，不是數值相加
- 時間尾碼**依模組不同**：`"ZZZZZZ"`（多數模組）、`"999999"`（VST_090）、無尾碼（VST_020/040，先掃全表再過濾）

各表日期/時間欄位對照：

| 資料表 | 日期欄 | 時間欄 | 組合鍵 |
|--------|--------|--------|--------|
| CO02H | SDATE | STIME | SDATE+STIME |
| CO02P | PDATE | PTIME | PDATE+PTIME |
| CO03L | DATE | TIME | DATE+TIME |
| CO18H | HDATE | HTIME | HDATE+HTIME |
| CO10A | ADATE | — | ADATE |

### 核心 JOIN 模式

**就診 + 病患（LEFT JOIN 防孤兒）：**
```foxpro
SELECT L.KCSTMR, NVL(M.MNAME, " ") 姓名, NVL(M.MPERSONID, "") 身分號碼,
       L.DATE 就診日, L.LABNO ICD碼
  FROM CO03L L
  LEFT JOIN CO01M M ON L.KCSTMR = M.KCSTMR
 WHERE L.DATE + L.TIME >= F_IBEG
   AND L.DATE + L.TIME <= F_IEND + "ZZZZZZ"
   AND L.LPID > "!"
```

**三表 JOIN（調劑 + 藥品 + 就診，組合字串比對）：**
```foxpro
SELECT P.KCSTMR, P.KDRUG, P.PTQTY, D.DDESC, D.DLVENDOR, L.LCS, L.DAYQTY
  FROM CO02P P
  JOIN CO09D D ON P.KDRUG = D.KDRUG
  JOIN CO03L L ON P.KCSTMR + P.PDATE + P.PTIME
                = L.KCSTMR + L.DATE + L.TIME
 WHERE P.PDATE + P.PTIME BETWEEN F_IBEG AND F_IEND + "ZZZZZZ"
   AND D.DTP1 > "!"
```

**進貨四表 JOIN：**
```foxpro
SELECT A.KDRUG, A.ADATE, A.AQTY, A.ATYPE,
       D.DDESC 藥名, H.KDONO 單號, H.DRUGLIC 許可資訊, M.MNAME 廠商名
  FROM CO10A A
  JOIN CO09D D ON A.KDRUG = D.KDRUG
  JOIN CO10H H ON A.KDONO = H.KDONO
  JOIN CO14M M ON A.MTYPE + A.MNO = M.MTYPE + M.MNO   && 複合鍵
 WHERE A.ADATE BETWEEN F_IBEG AND F_IEND
   AND A.ATYPE $ "23458"
```

**庫存調整三表 JOIN（R1660，注意 HTP 是 Logical）：**
```foxpro
SELECT A.ASMNM 組號, A.KDRUG, A.PTQTY 數量, H.HTP 類型, H.AICD ICD碼, D.DDESC 藥名
  FROM CO11A A
  LEFT JOIN CO11H H ON A.ASMNM = H.ASMNM
  LEFT JOIN CO09D D ON A.KDRUG = D.KDRUG
 WHERE A.ASMNM BETWEEN F_IPBEG AND F_IPEND
   &C_HTP            && '1'=" AND H.HTP"（含稅）/ '2'=" AND !H.HTP"（費效）/ '*'=""
```

### 聚合模式

**TOP N 排行：**
```foxpro
SELECT TOP 50 P.KDRUG 藥品, D.DDESC 說明, SUM(P.PTQTY) 數量
  FROM CO02P P JOIN CO09D D ON P.KDRUG = D.KDRUG
 WHERE P.PDATE + P.PTIME >= F_IBEG AND P.PDATE + P.PTIME <= F_IEND + "ZZZZZZ"
 GROUP BY P.KDRUG ORDER BY 數量 DESC
*-- TOP (N_FAMT) 可吃使用者輸入的筆數限制
```

**按月統計 + 兩層聚合去重：**
```foxpro
*-- 第一層：每月每病患去重
SELECT LEFT(DATE, 5) 日期, KCSTMR, 1 CNT
  FROM CO03L
 WHERE DATE + TIME >= F_IBEG AND DATE + TIME <= F_IEND + "ZZZZZZ" AND LPID > "!"
 GROUP BY 1, 2 INTO TABLE F_TMP11
*-- 第二層：每月不重複病患數
SELECT 日期, SUM(1) 病患數 FROM F_TMP11 GROUP BY 1 INTO TABLE F_TMP12
```

### 動態條件建構

**DO CASE 各自獨立 SELECT（VST_040 實際模式）：**
```foxpro
DO CASE
   CASE F_ITYP = '1'    && 筆記（STEXT 全文搜尋）
        SELECT * FROM CO02H WHERE BETWEEN(SDATE+STIME, F_IBEG, F_IEND) INTO CURSOR F_TMP01
        SELECT ... FROM F_TMP01 F, CO01M M
         WHERE IIF(EMPTY(F_ICOD), .T., F_ICOD $ UPPER(F.STEXT)) AND M.KCSTMR = F.KCSTMR ...
   CASE F_ITYP = '2'    && 藥品（CO02P.KDRUG）
   CASE F_ITYP = '3'    && 診斷（CO03L.LABNO / LACD）
        ... WHERE IIF(EMPTY(F_ICOD), .T., LABNO = F_ICOD OR F_ICOD+',' $ LACD) ...
ENDCASE
```

**巨集替換動態排序/欄位（R1640 模式）：**
```foxpro
DO CASE
   CASE F_ITP = '1': C_KEY = "M.KCSTMR"     && 客戶號
   CASE F_ITP = '2': C_KEY = "M.MTELH"      && 電話
   CASE F_ITP = '3': C_KEY = "M.MBIRTHDT"   && 生日
   CASE F_ITP = '4': C_KEY = "M.MPERSONID"  && 身分證
   CASE F_ITP = '5': C_KEY = "M.MEXINX"     && 保險號
   CASE F_ITP = '6': C_KEY = "M.MNAME"      && 姓名
ENDCASE
SELECT &C__1MFLD FROM CO01M M
 WHERE &C_KEY BETWEEN F_ITPBEG AND F_ITPEND
 ORDER BY &C_KEY INTO CURSOR CUR_1M
```

**附加條件字串：**
```foxpro
C_CND = ""
IF F_IGRP <> "全選"
   C_CND = " AND DSITEM = '" + F_IGRP + "'"
ENDIF
SELECT ... FROM CO09D WHERE KDRUG BETWEEN F_IPBEG AND F_IPEND &C_CND
```

### 期末庫存計算模式（進銷存月報核心）

```foxpro
*-- 1. 期初 = 上月盤存表 RIGHT JOIN CO09D（保留全部品項）
SELECT D.KDRUG, SUM(IIF(ISNULL(C.QTYEE), 0, C.QTYEE)) QTYEE
  FROM &C_DBFILE C RIGHT JOIN CO09D D ON C.KDRUG = D.KDRUG
 WHERE D.DTP1 > "!" INTO CURSOR CUR_TMP1
*-- 2. 當月銷量（出）← CO02P SUM(PTQTY)
*-- 3. 當月進貨（入）← CO10A：SUM(IIF(ATYPE='2', AQTY, 0)) 進量
*-- 4. 期末 = 期初 + 進量 − 出量 + 退量
```

### CURSOR 操作

```foxpro
CREATE CURSOR F_TMP1 (日期 C(9), 類別 C(10), 代碼 C(7), 名稱 C(30), 銷量 N(10,3), 庫存 N(10,3), 金額 N(10,2), 說明 M)   && 日期存 SHOW_DT() 的 "115.03.01"（9 字元），C(7) 會截成 "115.03."
*-- P_SALES 是呼叫端先建的衍生游標（每日 × 藥品一列）：PDATE, KDRUG, AQTY（當日進貨量，來源 CO10A）, PTQTY（當日調劑量，來源 CO02P；CO02P 本身沒有 AQTY）
*-- 單品範例：m.kdrug 是呼叫端傳入的藥品代碼。多品項要在 SCAN 內偵測 KDRUG 變化時重載該品期初並重設 N_QTY／C_NOTE，否則上一品的結存會變成下一品的期初
SELECT PDATE, KDRUG, SUM(PTQTY) AS PTQTY FROM CO02P WHERE KDRUG = m.kdrug AND PDATE BETWEEN m.dt1 AND m.dt2 GROUP BY PDATE, KDRUG INTO CURSOR P_DISP
*-- CO10A.AQTY 是絕對值，方向由 CO10P.PQTY 決定（schema-verified.md）：退廠／出貨／撥出要算負；對不到 CO10P 的異動不能當 0，另計 N_UNDEF 並在報表標示不完整
SELECT a.ADATE AS PDATE, a.KDRUG, ;
       SUM(IIF(p.PQTY = '+', a.AQTY, IIF(p.PQTY = '-', -a.AQTY, 0))) AS AQTY, ;
       SUM(IIF(ISNULL(p.PTYP1), 1, 0)) AS N_UNDEF ;
  FROM CO10A a LEFT JOIN CO10P p ON a.ATYPE = p.PTYP1 ;
 WHERE a.KDRUG = m.kdrug AND a.ADATE BETWEEN m.dt1 AND m.dt2 GROUP BY a.ADATE, a.KDRUG INTO CURSOR P_RECV
SELECT NVL(d.PDATE, r.PDATE) AS PDATE, NVL(d.KDRUG, r.KDRUG) AS KDRUG, NVL(r.AQTY, 0) AS AQTY, NVL(d.PTQTY, 0) AS PTQTY, NVL(r.N_UNDEF, 0) AS N_UNDEF ;
  FROM P_DISP d FULL JOIN P_RECV r ON d.PDATE = r.PDATE AND d.KDRUG = r.KDRUG ORDER BY 2, 1 INTO CURSOR P_SALES
*-- 驗算：期初 100、進貨 20、退廠 5、調劑 10 → 105（不是把退廠加回去的 115）

SELECT P_SALES                              && 逐藥品、逐日
N_QTY = N_BEGIN                             && 期初庫存（單品；來源查詢已用 m.kdrug 限制）
C_NOTE = ""                                 && 一旦出現未定義方向，後續同品項累計都保留這個標記
SCAN                                        && 逐筆掃描累計
    N_QTY = N_QTY + P_SALES.AQTY - P_SALES.PTQTY    && AQTY 已是淨異動（含負值）
    IF P_SALES.N_UNDEF > 0
        C_NOTE = "不完整：有未定義方向的異動"     && 寫進 F_TMP1.說明，不要默默當 0
    ENDIF
    INSERT INTO F_TMP1 (日期, 類別, 代碼, 銷量, 庫存, 說明) ;
        VALUES (SHOW_DT(P_SALES.PDATE), "銷售", P_SALES.KDRUG, P_SALES.PTQTY, N_QTY, C_NOTE)   && 警示實際寫進報表，不只設變數
ENDSCAN
```

> `INTO CURSOR`：唯讀、工作區關閉自動釋放；`INTO TABLE`：可 APPEND、寫磁碟需手動清理。

### 常見篩選條件慣例

| 慣例條件 | 意義 |
|---------|------|
| `KCSTMR > "!"` | 排除空白/無效病患代碼（`"!"` = ASCII 33，比所有英數小）|
| `LPID > "!"` | 排除空白（確認有身分別/人員值）|
| `DTP1 > "!"` | 排除空白藥品分類（有效藥品）|
| `LHSPT < "!"` | 排除特殊標記的就診紀錄 |
| `ATYPE $ "23458"` | 只取特定類型的庫存異動 |
| `!EMPTY(VNAME)` | 排除名稱為空 |
| `"%%%%%%%"` | 空值哨兵，讓 JOIN 永不匹配（R11B0 技巧）|

---

## VFP 語法速查

### 字串函式

| VFP 函式 | 說明 |
|----------|------|
| `ALLTRIM(x)` | 去頭尾空白 |
| `LEFT(x, n)` | 取左 n 字元 |
| `LEFTX(x, n)` | **安全取左**（不截斷 Big5）|
| `SUBSTR(x, p, n)` | 子字串 |
| `STRTRAN(x, a, b)` | 取代 |
| `UPPER(x)` / `SPACE(n)` / `REPL(x, n)` | 大寫 / 空格 / 重複 |
| `STRZERO(n, w)` | 零補位數字 |
| `STR(n, w[, d])` | 數值轉定長字串 |
| `ISLEADBYTE(c)` | 是否 Big5 雙位元組首字元 |

### 數值/邏輯函式

| VFP 函式 | 說明 |
|----------|------|
| `IIF(cond, a, b)` | 條件運算 |
| `NVL(x, default)` | 空值替代 |
| `VAL(x)` | 字串轉數值 |
| `ROUND(n, d)` | 四捨五入 |
| `BETWEEN(x, a, b)`（函式形式） | 範圍 |

### 記錄操作

| VFP 語法 | 說明 |
|----------|------|
| `_TALLY` | 上一次 SQL 影響的記錄數 |
| `RECN()` / `RECCOUNT()` | 目前記錄號 / 總記錄數 |
| `EOF()` / `BOF()` | 到達末尾/開頭 |
| `SEEK expr IN alias` / `INDEX_SEEK(...)` | 索引查找 |
| `SCAN ... ENDSCAN` | 逐筆掃描迴圈 |
| `USE 表 IN 0 [EXCLUSIVE]` / `USE` | 開表到空閒工作區 / 關閉 |
| `USED("別名")` | 檢查工作區是否已開 |

### 巨集替換

```foxpro
cField = "KCSTMR"
SELECT &cField FROM CO01M      && 執行時展開為 SELECT KCSTMR FROM CO01M
```

> ⚠ 巨集替換是 VFP 特有語法。
> 動態組表名（如月結檔 `CO9D&變數`、申報檔 `H<年月>19`）也走巨集，靜態搜尋會漏，改表前全文搜尋表名確認。

### `$` 包含運算子

```foxpro
WHERE ATYPE $ "23458"          && ATYPE 是 "2","3","4","5","8" 之一
WHERE PRMK $ "=$"              && 自費標記（PRMK 是 "=" 或 "$"）
WHERE ATYPE $ C__I_STO_ATYPE   && 配合系統參數（"2I"）= IN ('2','I')
```

---

## 系統常數

### 庫存異動類型（VISI0.VIS 系統參數，權威來源）

| 參數 | 值 | 說明 |
|------|-----|------|
| `C__I_STO_ATYPE` | `"2I"` | 進貨（2 或 I）|
| `C__I_CON_ATYPE` | `"5O"` | 出貨（5 或 O）|
| `C__I_ST1_ATYPE` | `"4"` | 退廠 |
| `C__I_CO1_ATYPE` | `"3"` | 客退 |
| `C__I_PIO_ATYPE` | `"678"` | 庫存（6=撥入, 7=撥出, 8=調整）|
| `C__I_ADJ_ATYPE` | `"8"` | 調整 |
| `C__I_BEGIN` | `"B"` | 期初量代號 |

> ⚠ 部分報表註解寫 3=調增/4=調減/5=銷售退貨，與系統參數不一致 —
> 判斷方向一律 JOIN `CO10P.PTYP1` 取 `PQTY`（+/−），不要硬背代碼。

### 報表計算參數

| 參數 | 值 | 說明 |
|------|-----|------|
| `N__I_OPEN` | `1` | 每月開帳基準日 |
| `C__I_PRICE` | `"0"` | 報表單價：0=平均成本, 1=末進價, 2=健保價, 3=歷次進價 |
| `C__I_AMT` | `"0"` | 金額計算方向：0=出貨=期初+進-期末, 1=期末=期初+進-出 |
| `N__I_QTY_DECIMAL` / `N__I_AMT_DECIMAL` | `1` / `0` | 數量 / 金額小數位 |

### 哨兵值與旗標

| 值 | 用途 | 說明 |
|----|------|------|
| `"ZZZZZZ"` | 時間上界 | 串接到日期後代表 23:59:59（部分模組用 `"999999"` 或無尾碼）|
| `"!"` | 空碼篩選 | ASCII 33，`LABNO > "!"` 排除空診斷碼 |
| `"%%%%%%%"` | 空值哨兵 | 讓 JOIN 永不匹配 |
| `"@"` | 作廢標記 | CO09S.DIO = `"@"` 排除作廢 |
| `"*"` | 停用標記 | CO09D.DSTS = `"*"` 停用品項 |
| H / L / N / 空 | CO18H.HET | 偏高 / 偏低 / 正常 / 未判讀 |
| `"01"` | CO03L.LCS | 金額消費 |
