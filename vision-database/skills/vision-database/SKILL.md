---
name: vision-database
description: >-
  展望 HIS 的 DBF 資料庫知識：定位資料表、欄位與代碼，撰寫 VFP 查詢與 F_GTFM 框架報表。觸發詞：展望資料庫、DBF 檔案、CO01M、CO02M、CO03L、CO09D、CO18H 等 CO* 表、VISHFAM、病患查詢、處方記錄、SOAP 病歷、檢驗數值、預防保健查詢、進銷存、月結檔、VFP 報表、F_GTFM、INT 報表、WHI 庫存系統。不適用：其他 HIS、一般 SQL 教學。
---

# Skill: 展望醫療系統資料庫

本 Skill 提供展望診所 HIS 系統的 DBF 資料庫知識。啟用後，agent 能根據需求找到正確的資料表、欄位和代碼，並以 VFP 撰寫查詢或報表。

## 使用時機

當以下任一條件符合時，應自動啟用此 Skill：

- 使用者提到**展望資料庫**、**HIS 系統**、**診所資料**
- 需要查詢**展望 HIS DBF 資料**中的**病患**、**處方**、**檢驗**、**掛號**、**庫存**資料（其他廠牌 HIS 或一般資料庫問題不適用）
- 使用者提到 **DBF 檔案**或相關資料表名稱（CO01M, CO01E, CO02M, CO02F, CO02H, CO02P, CO03L, CO03M, CO05B, CO05O, CO07A, CO09D, CO09S, CO10A, CO10H, CO10P, CO11A, CO11H, CO14M, CO18H, CO18HD2, VISHFAM, CO9Dxxxx）
- 使用者詢問**藥品庫存**、**進銷存**、**存貨月報**、**庫存月報**、**庫位管理**
- 使用者詢問**預防保健**、**疾病管理**（糖尿病照護、CKD 等）
- 使用者提到**病歷號** (KCSTMR)、**ICD 診斷碼**、**檢驗項目代碼** (HITEM)
- 使用者詢問**病歷紀錄**、**SOAP Notes**、**醫師記錄**、**看診紀錄內容**
- 使用者詢問**醫師主檔**、**人員資料** (CO07A)
- 使用者詢問**健檢明細**、**檢查細項數值** (CO18HD2)
- 使用者詢問**進貨單頭** (CO10H)、**庫存調整** (CO11A/CO11H)
- 使用者詢問**報表系統**、**VFP 報表**、**INT/PRG 報表程式**、**F_GTFM 框架**

## 使用說明

收到此 Skill 後，依以下流程處理：

1. **判斷需求類型**：
   - **資料定位**（某資料在哪張表、哪個欄位、代碼代表什麼）— 用下方 Decision Tree、代碼對照表與 `references/schema-*.md`
   - **VFP 查詢 / 報表**（INT/PRG、F_GTFM 框架、VFP SELECT-SQL）— 見 `references/report-system.md`
2. **從 Decision Tree 定位資料表** — 根據使用者需求，找到該用哪些資料表、欄位
3. **產出 VFP 寫法** — 依 `references/report-system.md` 的 SQL 查詢模式與 VFP 語法速查
4. **提醒查詢陷阱** — 如遇到 HVAL 數值比較、CO02F 分段合併、DNO 多義性等已知陷阱，主動提醒

---

## 需求 → 資料表速查（Decision Tree）

根據你要做的事，找到該用哪些資料表：

### 病患相關

| 我需要... | 主資料表 | 關鍵欄位 | 備註 |
|-----------|---------|----------|------|
| 查病患基本資料（姓名、性別、生日、電話、地址） | **CO01M** | `KCSTMR`(病歷號), `MNAME`, `MSEX`, `MBIRTHDT`, `MPERSONID`(身分證), `MTELH`, `MTELO`, `MADDR` | 主鍵 `KCSTMR` 為 7 位數字字串 |
| 用身分證找病歷號 | **CO01M** | `MPERSONID` → `KCSTMR` | |
| 查病患完整備註（櫃檯警示） | **CO01M** + **CO01E** | `CO01M.MREMARK`(前60 bytes首段) + `CO01E.MREMARK`(溢出段，每段250 bytes) | 必須 raw bytes 串接後才 Big5 解碼（見 Gotcha 26）|
| 從家醫計畫找病患 | **VISHFAM** → **CO01M** | `VISHFAM.PAT_PID` = `CO01M.KCSTMR`（**病歷號**） | ⚠ PAT_PID 實測為 7 碼病歷號、`PAT_ID` 才是身分證（前版寫反）；先用病歷號、查不到再 fallback 身分證 |

### 就診與掛號

| 我需要... | 主資料表 | 關鍵欄位 | 備註 |
|-----------|---------|----------|------|
| 就診歷史（含診斷） | **CO03L** | `KCSTMR`, `DATE`, `TIME`, `LABNO`(ICD主診斷), `LABDT`(診斷中文), `LTIME`(完診時間) | `LTIME='000000'` 表示未完診 |
| 掛號記錄（完整） | **CO05O** | `KCSTMR`, `TBKDT`, `TSTS`(狀態), `TNAME`, `TARTIME`(看診順序) | 含費用欄位 |
| 預約記錄 | **CO05B** | `KCSTMR`, `TBKDT`(日期), `TID`(醫師), `TSTS`(狀態), `TARTIME`(順序), `LM`(午別) | `TBKDATE`/`TBKTIME` 已棄用；狀態碼與 CO05O **不同** |
| 今日門診狀態 | **CO05O** | `TBKDT`=今日 + `TSTS IN ('0','1')` | 候診中=0, 看診中=1, 完診=F |
| 看診費用與診斷碼 | **CO03M** | `KCSTMR`, `IDATE`, `LABNO`(主ICD), `LACD01`~`LACD05`(次ICD), `TOT`(總額), `A98`(部分負擔) | |
| 醫師/人員資料 | **CO07A** | `NO`(人員/代碼), `NAME`(名稱), `BVER`+`ICD9NO` | ⚠ 雙重用途表（人員+ICD 字典）；查看診醫師建議用 CO02H.SID / CO05B.TID |
| ICD 碼 → 中文病名 | **CO07A** | `NO`(ICD碼) → `NAME`(中文名) | ICD-10 過濾 `BVER+ICD9NO='A'`（R11B0/VST_090 模式） |

### 處方與用藥

| 我需要... | 主資料表 | 關鍵欄位 | 備註 |
|-----------|---------|----------|------|
| 處方記錄 | **CO02M** | `KCSTMR`, `IDATE`, `DNO`(醫令碼), `PFQ`(頻率), `PTDAY`(天數), `PTQTY`(數量) | |
| 藥品名稱與資訊 | **CO09D** | `KDRUG`(醫令碼), `DNO`(健保碼), `DDESC`(英文名), `DDESC2`(中文名), `DP2`(健保價) | |
| 處方→藥品 JOIN | **CO02M** + **CO09D** | `CO02M.DNO = CO09D.KDRUG OR CO02M.DNO = CO09D.DNO` | 兩欄都要比對 |

### 檢驗與生理量測

| 我需要... | 主資料表 | 關鍵欄位 | 備註 |
|-----------|---------|----------|------|
| 檢驗數值（抽血等） | **CO18H** | `KCSTMR`, `HDATE`, `HITEM`(項目代碼), `HVAL`(數值), `HDSCP`(說明), `HRESULT`(判定) | `HVAL` 為文字，數值比較需先 `VAL()` |
| 生理量測（血壓等） | **CO18H** | 同上，`HITEM` 無 `Z0S` 前綴 | BP 格式為 `收縮壓/舒張壓` |
| 某項檢驗的趨勢 | **CO18H** | `WHERE KCSTMR=? AND HITEM=? ORDER BY HDATE DESC` | |
| 最近一次各項結果 | **CO18H** | 取每個 HITEM 的最新 HDATE | |
| 健檢細項數值（含單位/參考值） | **CO18HD2** | `KCSTMR`(病歷號), `CNORNO`(報告單號), `D2DATE`, `KDRUG`(項目碼), `D2NM`(項目名), `D2VL`(數值), `D2UN`(單位), `D2RF`(參考值) | 透過 `CO18H.CNORNO = CO18HD2.CNORNO` 關聯 |
| 健檢報告文字（Memo） | **CO18HD2** | `D2TX`, `D2T0`~`D2T2`, `D2RM`(備註), `D213` | Memo 欄位可存長文字 |

### 病歷紀錄（SOAP Notes）

| 我需要... | 主資料表 | 關鍵欄位 | 備註 |
|-----------|---------|----------|------|
| 醫師看診病歷（SOAP） | **CO02H** | `KCSTMR`, `SDATE`, `STIME`, `STEXT`(內容), `SATB`(段落序號) | 超過 250 字分段，需按 SATB 排序合併 |
| 特定日期的完整病歷 | **CO02H** | 依 `SATB` 排序串接 `STEXT` | 同一次看診以 KCSTMR+SDATE+STIME 識別 |
| 主診斷 ICD 碼 | **CO02H** | `SLABNO` | 直接存於病歷記錄中 |

### 檢查報告

| 我需要... | 主資料表 | 關鍵欄位 | 備註 |
|-----------|---------|----------|------|
| 超音波/心電圖/肺功能報告 | **CO02F** | `KCSTMR`, `FDATE`, `FNO`(報告類型), `FTEXT`(內容), `FSQ`(序號) | 超過 250 字分段，需合併 |
| 哪些就診有做檢查 | **CO02M** | `DNO` 為檢查代碼（如 `19009C` 腹超） | |

### 藥品庫存

| 我需要... | 主資料表 | 關鍵欄位 | 備註 |
|-----------|---------|----------|------|
| 藥品庫存量（簡易） | **CO09D** | `KDRUG`, `DQTY2`(庫存), `DORDPOINT`(安全量), `DLVENDOR`(廠商) | 低庫存: `DQTY2 <= DORDPOINT` |
| 目前庫存（精確計算） | **CO09S** + **CO09D** | 加總 `DQTY`，條件 `ALLTRIM(DLCT)` 為 `'O'` 或空白、`DIO<>'@'` | 排除作廢，限本庫（'O' 與空白都是本庫；權威：inventory-system.md 注意事項） |
| 庫存異動歷程 | **CO09S** | `KDRUG`, `DDATE`, `DIO`(類型), `DQTY`(數量), `DLCT`(庫位) | DIO: 5=出貨, B=期初, 2=進貨, @=作廢 |
| 進貨/出貨/調整記錄 | **CO10A** + **CO10P** | `KDRUG`, `ADATE`, `AQTY`, `APRICE`, `ATYPE`→`PTYP1` | CO10P.PQTY 決定 +/- 方向 |
| 月消耗量統計 | **CO09S** | `DIO='5'` + `DDATE LIKE 'YYYMM%'` + `SUM(DQTY)` | |
| 存貨月報 / 月結資料 | **CO9Dxxxx** + **CO09D** | `QTYBB`(期初), `QTYEE`(結存), `AMTBB`, `AMTEE` | 需先執行成本結算作業 |
| 進銷存即時計算 | **CO09S** + **CO10A** + **CO02P** | EQTY = BQTY + IQTY - OQTY | 見 `references/inventory-system.md` |
| 異動類型定義 | **CO10P** | `PTYP1`(代碼), `PTITL`(名稱), `PQTY`(+/-方向) | ⚠ 定義不全，INNER JOIN 會丟掉未定義類型 — 用 LEFT JOIN；完整代碼以 VISI0.VIS 為準（report-system.md） |
| 庫位 / 廠商資訊 | **CO14M** | `MTYPE`+`MNO`(複合鍵), `MNAME` | MTYPE: 1=主要, 3=倉庫 |
| 藥局調劑交易明細 | **CO02P** | `PDATE`, `KDRUG`, `PTQTY`(含正負號) | 不同於 CO02M 處方記錄 |
| 進貨單頭（訂單層級） | **CO10H** | `KDONO`(單號), `ADATE`(日期), `MNO`(供應商), `MTOTAL`(總額), `DRUGLIC`(藥商執照) | 與 CO10A 以 `KDONO` 關聯 |
| 庫存調整明細 | **CO11A** | `ASMNM`(調整單號), `KDRUG`, `ADTYP`(調整類型), `PTQTY`(實際數量), `PDAY` | 與 CO11H 以 `ASMNM` 關聯 |
| 庫存調整單頭 | **CO11H** | `ASMNM`(調整單號), `HTP`(調整類型旗標), `AACD1`~`AACD6` | 盤點/調整/報廢的單頭資訊 |

### 預防保健與疾病管理

| 我需要... | 主資料表 | 關鍵欄位 | 備註 |
|-----------|---------|----------|------|
| 成人健檢記錄 | **CO03L** | `LISRS IN ('3D','21','22','3E','23','24')` | 一階/二階 |
| 癌症篩檢記錄 | **CO03L** | `LISRS='85'`(大腸癌), `LISRS='95'`(口腔癌) | |
| 疫苗接種記錄 | **CO03L** | `LISRS='AU'`(流感), `LISRS='VU'`(新冠), `LISRS='DU'`(肺炎鏈球菌) | |
| 糖尿病照護追蹤 | **CO02M** | `DNO IN ('P1406C'~'P1410C','P7001C','P7002C')` | 見代碼表 |
| CKD 照護追蹤 | **CO02M** | `DNO IN ('P4301C','P4302C')` | |
| 代謝症候群追蹤 | **CO02M** | `DNO IN ('P7501C','P7502C','P7503C')` | |
| 家醫計畫成員 | **VISHFAM** | `CASE_TYPE`(A=健保收案, B=一般), 健康風險: `HBP`(高血壓), `ASCVD` 等 | |

### 報表系統（VFP INT/PRG）

| 我需要... | 參考資源 | 關鍵知識 | 備註 |
|-----------|---------|----------|------|
| 了解報表框架與執行流程 | `references/report-system.md` | F_GTFM 語法、F_GETVAR/F_OPT 函式 | 所有 .INT 報表共用此框架 |
| 查找特定報表模組 | `references/report-system.md` | VST/VISI/VSX/VSU/WHR 系列、SCX 表單 | SQLRPT 44 模組 + WHR 91 張表單 |
| 改欄位前的影響分析 | `references/report-impact-analysis.md` | 資料表→報表反向對照（兩層） | CO03L/CO09D 屬「動全身」級 |
| 營運毛利 / 採購建議邏輯 | `references/report-system.md` | VSX_010~060 SQL 拆解 | TEMRECNO=成本、3×安全量公式 |
| 撰寫 VFP SQL 查詢 | `references/report-system.md` | 日期範圍、JOIN、聚合、CURSOR | 含 ZZZZZZ 哨兵值、$ 運算子 |
| 使用 VFP 內建函式 | `references/report-system.md` | ALLTRIM, STRZERO, LEFTX, IIF, NVL | LEFTX 處理中文安全截斷 |
| 理解報表的條件輸入介面 | `references/report-system.md` | F_GTFM 格式字串、TXBCLM0 COM | 日期選擇器、選項框 |

---

## 資料表 Schema 精簡參考

23 張表的常用欄位速查已移至 **`references/schema-quick-reference.md`**，涵蓋：
病患/就診（CO01M, CO01E, CO03L, CO03M, CO05O, CO05B, CO07A）、病歷與報告（CO02H, CO02F）、
處方與檢驗（CO02M, CO18H, CO18HD2）、庫存進銷存（CO09D, CO09S, CO10A, CO10H, CO10P, CO11A, CO11H, CO02P, CO14M, CO9Dxxxx）、
家醫計畫（VISHFAM）。含各表主鍵、CO02H/CO02F 分段機制、CO05B.TSTS 實測狀態碼與字元型數值欄位警告。
其中 14 張核心表的完整欄位定義（型態/長度/值域驗證）以 `references/schema-verified.md` 為權威；其餘 9 張（含 CO01E）以 `references/schema-quick-reference.md`（dump 推定）為準。

---

## 跨表關聯圖

```
CO01M (病患主檔, 主鍵: KCSTMR)
  │
  ├── KCSTMR ──→ CO01E (備註延伸段), CO02M (處方), CO02F (報告), CO02H (病歷SOAP),
  │                CO02P (藥局調劑), CO03L (就診), CO03M (費用),
  │                CO05B (預約), CO05O (掛號), CO18H (檢驗)
  │
  └── KCSTMR ←→ VISHFAM.PAT_PID (病歷號關聯；⚠ PAT_ID 才是身分證)

CO02H ←→ CO02M   以 (KCSTMR + SDATE/IDATE + STIME/ITIME) 關聯病歷與處方
CO02M ←→ CO02F   以 (KCSTMR + IDATE/FDATE + ITIME/FTIME) 關聯處方與檢查報告
CO03L ←→ CO03M   以 (KCSTMR + DATE + TIME) 關聯就診與費用
CO05B ──→ CO01M   以 KCSTMR 關聯病患主檔
CO05B ∥ CO05O    兩套獨立掛號帳本：
                  CO05B=預約掛號、CO05O=門診掛號（⚠ TSTS 編碼不同，不可假設預約→看診 lifecycle）

CO02M.DNO ──→ CO09D.KDRUG 或 CO09D.DNO (處方→藥品)
CO09D.KDRUG ←── CO09S.KDRUG (庫存餘額)
CO09D.KDRUG ←── CO10A.KDRUG (庫存異動)
CO09D.KDRUG ←── CO02P.KDRUG (藥局調劑)
CO10A.ATYPE ──→ CO10P.PTYP1 (異動類型定義)
CO10A.MTYPE+MNO ──→ CO14M.MTYPE+MNO (庫位/廠商)
CO10A.KDONO ──→ CO10H.KDONO (進貨單頭)
CO11A.ASMNM ──→ CO11H.ASMNM (調整單頭)
CO11A.KDRUG ──→ CO09D.KDRUG (調整藥品)
CO18H.CNORNO ──→ CO18HD2.CNORNO (健檢明細)
CO18HD2.KDRUG ──→ CO09D.KDRUG (檢查項目對應藥品主檔)
CO03L.LPID ──→ CO07A.NO (⚠ vendor 報表用法；實測 LPID 值域為身分別，見 Gotcha 19)
CO9Dxxxx ←── CO09D.KDRUG (月結成本檔，需先結算)
```

---

## 核心資料慣例

### 日期格式

日期欄位**多數**為民國年 7 位字串 `YYYMMDD`，但要依欄位判斷——例外：`CO10A.AREMARK` 進貨效期是**西元** `YYYYMMDD`（gotcha 7）、`CO09S.DDATE` 期初列是 `YYYMM**`（gotcha 6）：
- `西元年 = 民國年 + 1911`
- `1150212` → 民國 115 年 2 月 12 日 → `2026-02-12`
- 因格式固定，**可直接字串比較大小**

### 時間格式

`HHMMSS` 6 位字串，如 `140530` = 14:05:30

### 計算今日民國年日期

```
西元年份 - 1911 → 補零到 3 位 → 接月(2位)日(2位)
2026-02-12 → 115 → '1150212'
```

---

## 檢驗項目代碼速查（CO18H.HITEM）

### 生理量測（無前綴）

| HITEM | 說明 | 格式/單位 |
|-------|------|-----------|
| BP | 血壓 | `收縮壓/舒張壓` 如 `177/97` (mmHg) |
| BT | 體溫 | °C |
| BW | 體重 | kg |
| BH | 身高 | cm |
| BMI | BMI | 數值 |
| HR | 心率 | bpm |
| WC | 腰圍 | cm |
| AC | 飯前血糖(即時) | mg/dL |
| PC | 飯後血糖(即時) | mg/dL |

### 檢驗項目（Z0S 前綴）

| 分類 | HITEM | 說明 |
|------|-------|------|
| **糖尿病** | Z0SHbA1c | 醣化血色素 |
| | Z0SAC | 空腹血糖 |
| | Z0SINS | Insulin |
| | Z0SHOMA | HOMA-IR |
| **腎功能** | Z0SCRE | Creatinine 肌酸酐 |
| | Z0SEGFR | eGFR |
| | Z0SBUN | BUN |
| | Z0SMIA | 微小白蛋白 |
| | Z0SUPCR | 尿蛋白/肌酸酐比值 |
| | Z0SK / Z0SNA | 鉀/鈉離子 |
| **血脂** | Z0SCHO | 總膽固醇 |
| | Z0STG | 三酸甘油脂 |
| | Z0SLDL | LDL-C |
| | Z0SHDL | HDL-C |
| **肝功能** | Z0SGOT | AST |
| | Z0SGPT | ALT |
| | Z0SGGT | r-GT |
| | Z0SALKP | 鹼性磷酸酶 |
| | Z0STBIL / Z0SDBIL | 總/直接膽紅素 |
| | Z0SALB | 白蛋白 |
| **甲狀腺** | Z0STSH | TSH |
| | Z0SFT4 / Z0SFT3 | Free T4 / Free T3 |
| **血液** | Z0SHB | 血色素 |
| | Z0SWBC | 白血球 |
| | Z0SRBC | 紅血球 |
| | Z0SPLT | 血小板 |
| | Z0SMCV / Z0SMCH | MCV / MCH |
| **發炎** | Z0SCRP | CRP |
| | Z0SHSCRP | hs-CRP |
| **尿酸** | Z0SUA | Uric Acid |
| **腫瘤標記** | Z0SPSA / Z0SFPSA | PSA / Free PSA |
| | Z0SCEA | CEA |
| | Z0SAFP | AFP |
| **尿液** | Z0SUPRO | 尿蛋白 |
| | Z0SUGLU | 尿糖 |
| **B/C肝** | Z0SHBEP0~07 | B肝系列 |
| | Z0SHCV / Z0SHCVR | C肝抗體/病毒量 |
| **維生素** | Z0SVITD | Vitamin D |
| | Z0SB12 | Vitamin B12 |
| | Z0SFOL | 葉酸 |
| | Z0SFe / Z0SFER | 鐵/鐵蛋白 |

---

## 代碼對照表

### 疾病管理醫令代碼（CO02M.DNO）

| 分類 | 代碼 | 名稱 |
|------|------|------|
| 糖尿病 | P1406C | 初診 |
| | P1407C | 照護方案 |
| | P1408C | 定期追蹤 |
| | P1409C | 持續追蹤管理 |
| | P1410C | 出院追蹤 |
| | P7001C | DKD-複診 |
| | P7002C | DKD-年度 |
| 腎臟病 | P4301C | CKD 照護 |
| | P4302C | CKD 追蹤 |
| 代謝症候群 | P7501C | 照護 |
| | P7502C | 追蹤 |
| | P7503C | 定期追蹤 |

### 預防保健代碼（CO03L.LISRS）

| 代碼 | 項目 |
|------|------|
| 3D, 21, 22 | 成人健檢一階 |
| 3E, 23, 24 | 成人健檢二階 |
| 85 | 大腸癌篩檢 |
| 95 | 口腔癌篩檢 |
| AU | 流感疫苗 |
| VU | 新冠疫苗 |
| DU | 肺炎鏈球菌疫苗 |

### 其他代碼

| 代碼系統 | 欄位 | 值 |
|---------|------|-----|
| 性別 | CO01M.MSEX | 0=女, 1=男（C(1) 字串、實測無 '2' 值；比對需加引號 `MSEX = '1'`）|
| 身分別 | CO03L.LPID / CO05O.LM | A=健保, 9=其他, 1=重大傷病, 3=福保, 4=榮民, 空=自費（✓ 已實測驗證） |
| 身分別（未驗證副本） | CO02H.SLM | 同上編碼**推定**，欄位存在但尚未實測值域 — 用前先抽樣確認 |
| 看診狀態 | CO05O.TSTS | 主流: F=完診, H=取消, E=預約; 罕見: 1=看診中, 0=候診. **實測還有 `&`, `$`, `I`, `C`, `A`, `*` 等未文件化值** — 文件 enum 不能當窮舉、過濾用白名單 |
| **預約狀態** | CO05B.TSTS | **實測僅 3 個值**: S=已排約, U=已報到, `T`(**語意未證實**). 文件原列的 0/1/C/D/E/F/H/X 在實際資料中皆不存在（⚠ 與 CO05O 完全不同編碼） |
| 藥品類別 | CO09D.DTYPE | 2=內服, 3=外用, 4=注射, 12=材料（用 `VAL(DTYPE)` 比較） |
| 庫存異動 | CO09S.DIO / CO10P.PTYP1 | B=期初, 2/I=進貨, 5/O=出貨, 3=客退, 4=退廠, 6=撥入, 7=撥出, 8=調整, @=作廢 |
| 庫位 | CO09S.DLCT / CO14M.MTYPE | DLCT: O=本庫, D=其他；MTYPE: 1=主要, 3=倉庫 |
| 處方頻率 | CO02M.PFQ | QD=日1次, BID=日2次, TID=日3次, QID=日4次, PRN=需要時 |

---

## 邊界與失敗模式

| 情況 | 為什麼失敗 | 辨認方式 |
|------|-----------|---------|
| 使用 `CO02M.DNO` 做跨院比較 | DNO 是院所自訂碼，不同院所同一藥品的 DNO 不同 | 跨院查詢要用健保碼 `CO09D.DNO` |
| 直接把 HVAL 做數值大小比較 | HVAL 是文字型態，字串比較 "10" < "9" | 必須先 `VAL(HVAL)` |
| 多段病歷只查第一筆 | CO02H 按 SATB 分段，只取 `SATB='1'` 會截斷長病歷 | 依 `SATB` 排序串接全部分段 |
| 把「預防保健查詢」當成即時資格判定（病患現在符不符合做某項篩檢） | vision-database 查的是 CO03L 等**已記錄**的歷史紀錄，無即時資格判定邏輯 | 需要即時資格判定 → 改查國健署官方資格查詢管道，不在本 skill 範圍 |

**這個技能無法做的事：**
- 判斷哪些資料被標記為「作廢」或「錯誤輸入」（展望系統可能沒有刪除標記）
- 解讀醫師在 STEXT 中自由輸入的縮寫（每位醫師習慣不同）

## 查詢陷阱 (Gotchas)

1. **HVAL 是文字** — 數值比較必須先 `VAL(HVAL)`；血壓 (BP) 格式為 `收縮壓/舒張壓`，需用 `AT('/', HVAL)` 搭配 `LEFT`/`SUBSTR` 拆分
2. **CO02F 報告分段** — 超過 250 字元拆成多筆 (FSQ 序號)，查詢必須合併
3. **CO02H 病歷分段** — STEXT 每段上限 250 字元，按 SATB 序號排序合併。同一次看診以 `KCSTMR+SDATE+STIME` 識別。SLM/SDAY/SLABNO 等欄位僅在首段 (`SATB='1'`) 有意義
4. **CO02M.DNO 多義性** — 可能是藥品碼、檢查碼或疾病管理碼，依前綴判斷
5. **CO02M → CO09D 關聯** — `DNO` 可能對應 `KDRUG` 或 `DNO`，JOIN 需 `OR`
6. **CO09S.DDATE 特殊格式** — 期初庫存為 `YYYMM**`，過濾時注意
7. **CO10A.AREMARK** — 進貨時為有效期限（西元 `YYYYMMDD`），調整時通常為空
8. **CO10A.AQTY vs CO02P.PTQTY** — AQTY 為絕對值（正負由 CO10P.PQTY 決定），PTQTY 含正負號（直接扣庫量）
9. **CO14M JOIN 需複合鍵** — 必須用 `MTYPE+MNO` 關聯，不能只用 MNO
10. **CO9Dxxxx 需先結算** — 存貨月報表讀取月結檔 `CO9Dxxxx.DBF`，必須先執行成本結算作業才存在
11. **CO09S.DLCT 庫位** — 查庫存必須指定 `DLCT='O'`（本庫），空白也視為本庫
12. **DTYPE 數值比較** — 系統用 `VAL(DTYPE)` 轉數值，不是字串比較（`'2'` 不是 `'02'`）
13. **CO05B.TBKDATE/TBKTIME 已棄用** — 這兩個舊欄位在目前資料庫中值皆為空字串，預約日期必須用 `TBKDT`
14. **CO05B.TSTS ≠ CO05O.TSTS** — 兩張表的狀態碼是不同的編碼系統。篩選有效預約用**白名單** `CO05B.TSTS IN ('S','U')` — 實測 CO05B 只有 S/U/T 三個值，文件提到的 C/X/D/H 都不存在，黑名單寫法等於沒過濾
15. **CO05B 病患姓名優先順序** — `CO05O.TNAME` > `CO05B.BNAME` > `CO01M.MNAME`，取姓名時依序取第一個非空值
16. **CO18HD2.D2VL 是 200 字元文字欄位** — 比 CO18H.HVAL (80 字元) 更長，同樣需要 `VAL()` 才能做數值比較
17. **CO18HD2 vs CO18H 選擇** — CO18H 適合快速查單一數值結果 (HVAL)；CO18HD2 提供結構化明細（含單位 D2UN、參考值 D2RF、Memo 文字），但需透過 CNORNO 關聯
18. **CO03L 內嵌檢驗欄位** — CO03L 有 A0~A21 等直接儲存檢驗結果的欄位（92 欄位），但主要檢驗數值查詢仍建議走 CO18H/CO18HD2
19. **CO03L.LPID 雙重語意** — 實測值域（A/9/1/3/4/空，與 CO05O.LM 分布一致）是**身分別**；但 vendor 報表（VST_030）把它當人員代碼 JOIN CO07A.NO。統計身分別依實測語意；查「看診醫師」不要靠 LPID，改用 CO02H.SID 或 CO05B.TID
20. **VFP 報表日期+時間查詢** — 報表框架使用 `DATE + TIME >= F_IBEG` 而非分開比較；時間上界加 `"ZZZZZZ"` 哨兵值代表 23:59:59
21. **LEFTX vs LEFT** — VFP 中 `LEFT()` 可能在中文字元（Big5 雙位元組）中間截斷，應使用 `LEFTX()` 安全截斷
22. **CO02M 數量欄是字元型** — `PTDAY` C(3)、`PTQTY` C(7)、`SPTQTY` C(7) 都是字元欄位，SUM/AVG/比較前必須 `VAL()`；CO02P 的對應欄位才是數值型
23. **CO11H.HTP 是 Logical 布林** — VFP 篩選寫 `AND H.HTP` / `AND !H.HTP`（R1660 含稅/費效），不是字元比較
24. **CO10A.TEMRECNO = 成本** — 欄名看似流水號，VSX_010~040 營運報表把它當成本總額（毛利 = `ATOTAL - TEMRECNO`，毛利率分母用 `IIF(ATOTAL>0, ATOTAL, 1)` 防除零）
25. **CO03L.STEXT 是 C(1) 旗標** — 不是病歷內容；SOAP 文字在 CO02H.STEXT C(250)
26. **CO01M.MREMARK 只是備註首段** — 病患備註前 60 bytes 存 `CO01M.MREMARK C(60)`，超出部分每 250 bytes 一段存 `CO01E`（`KCSTMR C(11)` + `MREMARK C(250)`，同病患多段依 recno 序）。**段界會把 Big5 中文字切成兩半**，必須以 raw bytes 串接完成後才一次解碼；逐段先解碼會產生不可逆的 `�`

---

## 適用情境 → 資料表路由

| 情境 | 核心資料表 |
|------|-----------|
| 糖尿病管理儀表板 | CO03L(診斷) + CO18H(HbA1c/eGFR) + CO02M(照護碼) + CO01M |
| 藥品庫存管理 | CO09D(主檔) + CO09S(餘額) + CO10A(異動) + CO10P(類型) + CO14M(廠商) |
| 存貨月報/進銷存 | CO9Dxxxx(月結檔) + CO09D + CO10A + CO02P(調劑明細) |
| 預防保健追蹤 | VISHFAM → CO01M(KCSTMR=PAT_PID，病歷號) → CO03L(LISRS) |
| 病歷查詢分析 | CO02H(SOAP, 需合併SATB) + CO02M+CO09D(處方) |
| 門診即時看板 | CO05O(TBKDT=今日) + CO01M + CO03L |
| 預約掛號管理 | CO05B(TBKDT=日期, `TSTS IN ('S','U')` 白名單) + CO01M(姓名) |
| 健檢結構化明細 | CO18HD2(含單位/參考值/Memo) ←CNORNO→ CO18H ←KCSTMR→ CO01M |
| 醫師/人員/ICD 名稱查詢 | CO07A（雙重用途：人員 + ICD 字典）；看診醫師用 CO02H.SID / CO05B.TID（⚠ LPID 見 Gotcha 19） |
| 進貨單管理 | CO10H(單頭) ←KDONO→ CO10A(明細) ←KDRUG→ CO09D |
| 庫存調整管理 | CO11H(單頭) ←ASMNM→ CO11A(明細) ←KDRUG→ CO09D |
| 營運毛利分析（日報/月報/品項/廠商） | CO10A(`ATOTAL`銷售額, `TEMRECNO`成本) + CO09D + CO14M（VSX_010~040 模式，見 `references/report-system.md`） |
| 採購建議 | CO09D(`DQTY2`存量, `DORDPOINT`安全量, `DLPRI`末進價)；採購量 = 3×安全量 − 存量（VSX_060 公式） |
| VFP 報表開發/分析 | `references/report-system.md`（F_GTFM 框架 + 模組目錄 + VFP SQL 模式） |
| 改資料表欄位前的影響分析 | `references/report-impact-analysis.md`（資料表 → 報表反向對照，模組層+表單層） |

## 成功的樣子

**每次查詢完成後確認：**

1. **筆數合理性**：先計數確認回傳筆數是否符合預期（不是 0，也不是異常地多）
2. **分段資料完整**：如果查 CO02H 或 CO02F，確認已依 SATB / FSQ 串接全部分段
3. **HVAL 數值比較先轉數值**：任何含數值過濾的 CO18H 查詢，都有 `VAL(HVAL)`
4. **日期格式正確**：依欄位確認——一般欄位是民國年 7 位；`CO10A.AREMARK` 效期是西元 8 位；`CO09S.DDATE` 期初列是 `YYYMM**`。不要一律把西元日期當錯誤

---

## 參考文件

| 文件 | 內容 |
|------|------|
| `references/schema-quick-reference.md` | **23 張表常用欄位精簡速查**（主鍵、關鍵欄位、分段機制、狀態碼實測；14 張核心表完整定義以 schema-verified.md 為權威，其餘 9 張（含 CO01E）以本檔 dump 推定為準） |
| `references/inventory-system.md` | 庫存系統完整參考（計算邏輯、系統參數、報表程式、表單關聯） |
| `references/schema-verified.md` | **14 張表完整欄位定義**（4 輪驗證版：binary header × dbfread × 交叉比對 × 實機值域；含全部欄位型態/長度、ER 圖、coded-field 實測、語意衝突清單） |
| `references/report-system.md` | **VFP 報表系統**（五層架構、F_GTFM 框架、44 模組驗證目錄、SQL 模式、VSX 營運/採購邏輯、函式速查） |
| `references/report-impact-analysis.md` | **資料表 → 報表反向對照**（改欄位前的影響分析：模組層 31 支 INT/PRG + 表單層 91 張 SCX、改表檢查清單） |

## 相關插件

- **nhi-ic-card** — 讀卡取得的身分證字號 / 卡號對回 `CO01M` 病患主檔時使用。
