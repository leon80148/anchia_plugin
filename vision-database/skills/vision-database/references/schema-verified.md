# 展望資料庫完整 Schema（四輪驗證版）

> **產生方式**：混合法（DBF binary header × dbfread 交叉驗證 × SQL 查詢來源比對 × 實機 distinct 值調查）
> **資料來源**：展望 HIS 的 VFP 0x30 格式 DBF 檔案（cp950 Big5 編碼）
> **結構驗證日期**：2026-03-25（Round 1-3）；**值域實測**：2026-05-11（Round 4）
>
> 本文件為 SKILL.md 中「Schema 精簡參考」的完整版，含 **14 張表全部欄位**的型態與長度定義。
>
> **信任層級**（讀本文件時務必區分）：
> - **欄位名 / 型態 / 長度 / 欄位數** — 位元組層級雙重解析驗證，**可直接信任**
> - **業務意義（說明欄）** — 來自報表 SQL 用法佐證 + 註解整理；標 ✓實測 者經 Round 4 值域驗證
> - 標 ⚠ 者為已知語意衝突或待確認項，使用前看「待確認與語意衝突」一節

---

## 目錄

| 表名 | 說明 | 欄位數 | 主鍵 |
|------|------|--------|------|
| [CO01M](#co01m) | 病患主檔 | 88 | KCSTMR |
| [CO02H](#co02h) | 病歷 SOAP（分段） | 26 | KCSTMR+SDATE+STIME+SATB |
| [CO02M](#co02m) | 處方/醫令記錄 | 19 | KCSTMR+IDATE+ITIME+DNO |
| [CO02P](#co02p) | 藥局調劑明細 | 32 | KCSTMR+PDATE+PTIME+KDRUG |
| [CO03L](#co03l) | 就診記錄 | 92 | KCSTMR+DATE+TIME |
| [CO07A](#co07a) | 人員/代碼主檔 | 21 | NO |
| [CO09D](#co09d) | 藥品/物品主檔 | 105 | KDRUG |
| [CO10A](#co10a) | 庫存異動交易檔 | 25 | （ADATE 索引） |
| [CO10H](#co10h) | 進貨單頭檔 | 22 | KDONO |
| [CO11A](#co11a) | 庫存調整/組合明細 | 23 | ASMNM+KDRUG |
| [CO11H](#co11h) | 庫存調整單頭 | 23 | ASMNM |
| [CO14M](#co14m) | 庫位/廠商主檔 | 39 | MTYPE+MNO |
| [CO18H](#co18h) | 檢驗/健檢主檔 | 26 | KCSTMR+HDATE+HITEM |
| [CO18HD2](#co18hd2) | 健檢明細 | 30 | CNORNO+HITEM+D2SS |

---

## CO01M

**病患主檔** — 88 欄位 | 主鍵 `KCSTMR`

### 常用欄位

| 欄位 | 型態 | 說明 |
|------|------|------|
| KCSTMR | C(7) | 病歷號（主鍵，7 碼左補零）|
| MNAME | C(10) | 姓名（Big5 約 5 個中文字）|
| MSEX | C(1) | 性別：**0=女, 1=男** ✓實測（vendor 文件標 1=男/2=女，但 `'2'` 不存在於資料）|
| MBIRTHDT | C(7) | 生日（民國年 YYYMMDD）|
| MPERSONID | C(10) | 身分證字號 |
| MTELH / MTELO | C(10) | 電話（戶籍 / 其他）|
| MADDR | C(100) | 地址 |
| MREMARK | C(60) | 備註說明（**僅前 60 bytes 首段**；溢出每 250 bytes 一段存 `CO01E.DBF`，raw bytes 串接後才可 Big5 解碼，見 SKILL.md Gotcha 26）|
| MBEGDT | C(7) | 建檔日期（民國年；VST_080 初診名單以此篩選）|
| MCNDATE | C(7) | 最近就診日期 |
| MEXINX | C(8) | 外部索引/保險號（R1640 查詢類型 5 用此欄）|
| MWEIGHT / MHEIGHT | N(5,1) | 體重 kg / 身高 cm |
| MFML | C(13) | 家族病史 |
| MMEDI | C(20) | 用藥紀錄 |
| MBP | C(7) | 血壓（字串）|
| ISLINEID | N(1) | LINE 用戶旗標：0=否, 1=是 |

### 完整欄位表

| 欄位 | 型態 | 說明 | 欄位 | 型態 | 說明 |
|------|------|------|------|------|------|
| KCSTMR | C(7) | 病歷號（主鍵）| MSQNO | C(6) | 序號 |
| MNAME | C(10) | 姓名 | MPNASC | C(4) | 保護人 ASCII 碼 |
| MSTS | C(2) | 病患狀態碼 | MEXINX | C(8) | 外部索引 |
| MSEX | C(1) | 性別 0=女 1=男 ✓ | MNOT | C(3) | 注意事項 |
| MBIRTHDT | C(7) | 出生日期 | MLDNO | C(10) | 上次就診號 |
| LABENO | C(9) | 病歷號（舊）| MTPCN~MTPCN5 | C(1)×7 | 電話國碼群 |
| MWORK | C(10) | 職業 | MENDDT | C(7) | 終止日期 |
| MTELH | C(10) | 電話（戶籍）| MTYPE | C(2) | （未註記）|
| MFML | C(13) | 家族病史 | MRM1/MRM2 | C(2) | 備用欄位 |
| MWEIGHT | N(5,1) | 體重 kg | MRM3~MRM5 | C(6) | 備用欄位 |
| MHEIGHT | N(5,1) | 身高 cm | MADDR | C(100) | 地址 |
| MHEAD | N(4,1) | 頭圍 cm | MREMARK | C(60) | 備註說明 |
| MCHEST | N(4,1) | 胸圍 cm | MPAMT | C(30) | 應付款項 |
| MPERSONID | C(10) | 身分證號 | MCRP | C(1) | C-反應蛋白旗標 |
| MLCASENO | N(5) | 最近病例序號 | MDSC | C(5) | 診斷說明 |
| MLCASEDATE | C(7) | 最近病例日期 | MGRP | C(4) | 分組 |
| MLCASEDISE | C(3) | 最近病例疾病 | MRM6/MRM7 | C(10) | 備用欄位 |
| MBEGDT | C(7) | 建檔日期 | MWRTIC | C(1) | 特殊標記 |
| MYAMT | N(7) | 當年累計金額 | MFILT | C(1) | 篩選旗標 |
| MTAMT | N(7) | 累計總金額 | MXADD | N(1) | 附加旗標 |
| MCNDATE | C(7) | 最近就診日期 | MTELO | C(10) | 電話（其他）|
| MNOTE | N(2) | 備註碼 | MDIS | C(4) | 疾病代碼 |
| MRCOST | N(4) | 費率 | MDISDT | C(7) | 疾病診斷日期 |
| MPAYABLE | N(6) | 應付金額 | MRELA | C(1) | 關係人資訊 |
| MLABDT | C(6) | 最近檢查日期 | MINFO | C(100) | 附加資訊 |
| MREC | C(12) | 備註/紀錄 | MTOT | N(8) | 累計總額 |
| MMEDI | C(20) | 用藥紀錄 | MPCBS | C(1) | 健保碼旗標 |
| MMSDT | C(7) | 用藥開始日期 | MCLINICKCS | C(10) | 診所代碼 |
| MBP | C(7) | 血壓 | MCLINICNO | C(10) | 診所號碼 |
| MTEM | C(25) | 體溫 | ME2LIDT | C(7) | 電子健保卡 ID |
| MTYP | C(2) | 病患類型 | MSOP | C(30) | 特殊作業代碼 |
| MRH | C(1) | RH 血型 | MSCS | C(1) | 特殊狀態 |
| MEXTE | C(1) | 外部 ID | MSCSDT | C(7) | 特殊狀態日期 |
| MID / MIDS | C(1)/C(2) | 病歷識別碼 1/2 | MH1 | C(1) | 健康指標 1 |
| MPID | C(1) | 關聯人 ID | MH2 | C(7) | 健康指標 2 |
| MISNO | C(11) | 保險號碼 | MHDATE | C(7) | 健康日期 |
| MCPNO | C(7) | 保健卡號 | ISLINEID | N(1) | LINE 用戶旗標 |
| MEDLEVEL | C(1) | 學歷 | MLMP | C(9) | 最後月經日 |
| MISRS | C(3) | 保險狀態 | | | |

> ⚠ 本表**沒有** MTEL3 / MEMAIL / MZIP / MBLOOD / MALLERGY / MKIND 等欄位
> （舊版文件曾誤列，已依 binary header 驗證移除）。Email / 手機需在其他系統維護。

---

## CO02H

**病歷 SOAP Notes（分段儲存）** — 26 欄位 | 主鍵 `KCSTMR+SDATE+STIME+SATB`

| 欄位 | 型態 | 說明 |
|------|------|------|
| KCSTMR | C(7) | 病歷號 |
| SDATE | C(7) | 看診日期（YYYMMDD）|
| STIME | C(6) | 看診時間（HHMMSS）|
| SIDS | C(2) | 診間代碼（01=主診間）|
| SID | C(1) | 醫師代碼 |
| SLM | C(1) | 身分別：A=健保, 9=其他, 1=重大傷病, 3=福保, 4=榮民（⚠ 語意推定 — 與 CO03L.LPID 同編碼之假設，實機無此表可驗證值域）|
| SATB | C(1) | 段落序號（1,2,...9,A,B,C,D,E）|
| STYP | C(1) | 段落類型：O=首段, 空=接續 |
| SDAY | N(2) | 給藥天數 |
| SUPD | C(1) | 更新旗標 |
| SAMT / SLAMT / SAMT98 / SAMT0 | N(7) | 金額欄位群 |
| SGRP | C(3) | 群組 |
| SHSPT | C(2) | 院所別 |
| SISRS | C(3) | 卡序 |
| SSUB | C(3) | 子分類 |
| SLABNO | C(9) | 主診斷 ICD 碼 |
| SRM1/SRM2/SRM3 | C(2) | 備用欄位 |
| SRM4/SRM5 | C(6) | 備用欄位 |
| SIDNO | C(10) | 識別號 |
| STEXT | C(250) | SOAP 病歷內容（每段上限 250 字元）|

> ⚠ `SLM`, `SDAY`, `SLABNO` 僅在首段 (`SATB='1'`) 有意義。
> ⚠ 本表**沒有** SCMNT 欄位（舊版文件誤列）。

---

## CO02M

**處方/醫令記錄** — 19 欄位 | 主鍵 `KCSTMR+IDATE+ITIME+DNO`

> ⚠ 自動產生的 schema 註解曾把本表標為「掛號/預約主檔」，但欄位結構（DNO 醫令碼、
> PFQ 頻率、PTDAY 給藥天數、IPK1~3 包裝說明）與報表實際用法都是
> **每次就診的處方/醫令明細**。掛號請查 CO05O、預約查 CO05B。

| 欄位 | 型態 | 說明 |
|------|------|------|
| KCSTMR | C(7) | 病歷號（FK → CO01M）|
| IDATE | C(7) | 就診日期（YYYMMDD）|
| ITIME | C(6) | 就診時間（HHMMSS）|
| IULDT | C(7) | 更新日期 |
| SEQ | C(6) | 序號 |
| WICTM | C(80) | 處方內容/備註說明 |
| PTP | C(1) | 就診/處方類別 |
| DNO | C(12) | 藥品/醫令代碼（JOIN CO09D 用 `KDRUG OR DNO` 雙欄比對）|
| PPS | C(6) | 給付方式 |
| PFQ | C(40) | 頻率（QD/BID/TID/QID/PRN 或中文說明）|
| PTDAY | **C(3)** | 給藥天數 ⚠ 字元型 |
| PTQTY | **C(7)** | 給藥總量 ⚠ 字元型 |
| LDRU | C(2) | 藥品分類 |
| SPTQTY | C(7) | 實際給藥量（字元型）|
| IPK1~IPK3 | C(20) | 包裝說明 1~3 |
| ISGN | C(40) | 簽章/備註 |
| IIDX | C(3) | 索引碼 |

> ⚠ **PTDAY / PTQTY / SPTQTY 是字元欄位**，做 SUM/AVG/比較前必須
> `VAL(PTQTY)`（VFP）。
> ⚠ 本表**沒有** PPR（單價）欄位 — 單價在 CO02P.PPR（舊版文件誤列）。

---

## CO02P

**藥局調劑明細** — 32 欄位 | 主鍵 `KCSTMR+PDATE+PTIME+KDRUG`

| 欄位 | 型態 | 說明 |
|------|------|------|
| KCSTMR | C(7) | 病歷號（FK → CO01M）|
| PDATE | C(7) | 調劑日期（YYYMMDD）|
| PTIME | C(6) | 調劑時間 |
| PLM | C(1) | 身分別 |
| PRMK | C(1) | 備註標記（`PRMK $ '=$'` = 自費，報表慣用）|
| PCLM | C(1) | （未註記）|
| KDRUG | C(6) | 藥品代碼（FK → CO09D.KDRUG）|
| PTP | N(2) | 處方類型（PTP=4 = 自付，報表慣用）|
| PQTY | N(7,3) | 數量 |
| POQTY | N(7,3) | 原始數量 |
| PTQTY | N(7,2) | **異動數量**（實際扣庫量，含正負號）|
| PPR | N(9,2) | 單價（負價不計金額：`IIF(PPR>0, PPR, 0) * PTQTY`）|
| PDP1 | N(8,2) | 價格欄 |
| PDP5 | N(5) | 價格欄 |
| PFQ | C(10) | 頻率 |
| PTFQ | N(2) | 頻率次數 |
| PPS | C(10) | 給付方式 |
| PDAY | N(2) | 天數 |
| PTDAY | N(2) | 總天數 |
| PMG | C(1) | （未註記）|
| PRM | C(4) | 備註 |
| PSDT / PEDT | C(7) | 起 / 迄日期 |
| PLMU | C(20) | 單位說明 |
| PMU | N(4,2) | 單位量 |
| PTYPE | C(1) | 類型 |
| PSA96 / PDA96 / SA96 | N(7) | 申報金額欄群 |
| PDSPAMT | N(2) | 調劑量旗標 |
| PASMNM | C(8) | 調整單號（關聯 CO11A/CO11H）|
| DBCODE | C(20) | 條碼 |

> **CO02P ≠ CO02M**：CO02P 是藥局端實際調劑/扣庫記錄，CO02M 是醫師端處方/醫令記錄。
> 與就診關聯：`CO02P.KCSTMR+PDATE+PTIME = CO03L.KCSTMR+DATE+TIME`。

---

## CO03L

**就診記錄** — **92 欄位** | 主鍵 `KCSTMR+DATE+TIME`

### 常用欄位

| 欄位 | 型態 | 說明 |
|------|------|------|
| KCSTMR | C(7) | 病歷號 |
| DATE | C(7) | 就診日期 |
| TIME | C(6) | 就診時間 |
| LABNO | C(9) | 主診斷 ICD 碼（ICD-9/ICD-10 依年代，VST_090 以 `C__2014_ICD10` 日期切換）|
| LABDT | C(40) | 主診斷中文名 |
| LACD | C(50) | 附加診斷碼（逗號分隔複合碼，R11B0 拆分）|
| LISRS | C(3) | 預防保健卡序代碼 |
| LPID | C(1) | ⚠ 雙重語意，見「待確認」：實測值域=身分別（A=健保, 9=其他, 1=重大傷病, 3=福保, 4=榮民, 空=自費 ✓實測）；vendor 報表（VST_030）當人員代碼 JOIN CO07A.NO |
| LTIME | C(6) | 完診時間（000000=未完診）|
| DAYQTY | N(2) | 處方天數 |
| LCS | C(2) | 案類/消費類別（01=金額消費）|
| LNAME | C(10) | 診療名稱/姓名 |
| CASE | C(2) | 案例碼 |
| TOT | N(7) | 總金額 |
| A96~A99 | N | 費用/統計欄（A98=部分負擔）|

### 內嵌檢驗/數值欄位

| 欄位 | 型態 | 說明 |
|------|------|------|
| A0~A21 | N(5)（A12 為 N(6)）| 內嵌檢驗值/費用明細（VST_030 用 A2+A3+A4 算費用合計）|
| A67 | N(5) | 特定數值 |

### 其餘欄位（完整列出）

| 欄位 | 型態 | 欄位 | 型態 | 欄位 | 型態 |
|------|------|------|------|------|------|
| BDATE | C(7) | LDISTP | C(1) | LLDNO | C(10) |
| CDATE | C(7) | LTYPE | C(2) | LLDTT | C(1) |
| LBEG / LEND | C(7) | LHSPT | C(2) | LLDCN | C(1) |
| LID | C(1) | LICD | C(30) | LLDDT | C(7) |
| LIDS | C(2) | LITEM | C(18) | LORGNO | C(10) |
| LCPNO | C(5) | LDRU | C(1) | LOPDTP | C(2) |
| LISNO | C(11) | LSNOT | C(1) | LTRCN | C(1) |
| LABENO | C(9) | LLD | C(1) | LENDDT | C(7) |
| LAMT | N(6) | LRCNO | C(10) | LRM1~LRM5 | C(2~6) |
| LNO | C(8) | LPAY | C(1) | LINDEX | C(10) |
| CREAT | C(2) | LDTID | C(10) | LDSC | C(5) |
| CREAT1 | C(1) | LDRID | C(10) | LDRUGEATDT | C(7) |
| STEXT | C(1) | LHIID | C(3) | LTRSTS | N(1) |
| LCSTMR | C(7) | EDATE | C(7) | LPNT | C(1) |
| LSEX | C(1) | LEDU | C(1) | LAGE | C(2) |
| LNOTE | C(1) | | | | |

> ⚠ CO03L.STEXT 是 **C(1)** 旗標，不是病歷內容 — SOAP 內容在 CO02H.STEXT C(250)。
> `LID+LIDS` 為檢驗/項目識別碼（R1190 表單以 `VIS00.VID+VIDS = CO03L.LID+LIDS` 關聯檢驗名稱）。

---

## CO07A

**人員/代碼主檔（雙重用途）** — 21 欄位 | 主鍵 `NO`

> 筆數遠超診所人員數 — 本表同時是**人員主檔**與**代碼字典**（含 ICD 診斷碼中文名稱）：
> - 人員用途：`NO` ↔ 報表的人員代碼（T_LM() 轉名稱）
> - 代碼字典：R11B0.PRG / VST_090 以 `INDEX_SEEK(ICD碼, .T., "CO07A", "NO", …)` 查 ICD 中文名，
>   並以 `BVER + ICD9NO = 'A'`（ICD-10）/ `# 'A'`（ICD-9）區分版本

| 欄位 | 型態 | 說明 |
|------|------|------|
| NO | C(9) | 人員/代碼（主鍵；ICD 碼或人員碼）|
| NAME | C(80) | 名稱（人員姓名或 ICD 中文名）|
| BSTS | C(1) | 狀態 |
| BREL | C(5) | 關聯碼 |
| BREL1 | C(10) | 關聯碼 1 |
| BREL2 | C(5) | 關聯碼 2 |
| BQTY1 / BQTY2 | N(4,1) | 數量欄 |
| BDATE | C(6) | 日期 |
| BUSER | C(10) | 使用者 |
| BRM1~BRM3 | C(2) | 備用欄位 |
| BRM4 / BRM5 | C(6) | 備用欄位 |
| BMEMO | C(250) | 備註 |
| B11A | C(8) | （未註記）|
| BNUPD | C(1) | 更新旗標 |
| BVER | C(1) | **ICD 版本旗標**（與 ICD9NO 組合判斷 ICD-9/10）|
| ICD9NO | C(9) | 醫事人員/ICD 對應碼 |
| AREGION | C(12) | 區域 |

> 目前**沒有**經驗證的「純人員」篩選條件：`!ISLEADBYTE(NO)` 只排除中文開頭的代碼，ASCII 的 ICD 碼（如 `E1165`）一樣會通過；BSTS 的人員值域也未驗證。需要人員清單時，先用實測樣本確認條件（例如 `BVER`／`ICD9NO` 為空且 NO 符合人員代碼長度），再把條件寫回本節。

---

## CO09D

**藥品/物品主檔** — **105 欄位** | 主鍵 `KDRUG`

### 核心欄位

| 欄位 | 型態 | 說明 |
|------|------|------|
| KDRUG | C(6) | 醫令碼（主鍵，院內碼）|
| DNO | C(12) | 健保碼/許可證號（VSX_060 以「數字開頭+第 10 碼非空」過濾有效健保碼；跨院比較用此欄）|
| KNO | C(16) | 另一代碼欄（健保相關）|
| DDESC | C(100) | 藥品名稱（英文/主名）|
| DDESC2 | C(100) | 商品名/中文名 |
| DDESCC | C(80) | 名稱補充 |
| DUM1 | C(4) | 單位（報表 UN 欄）|
| DUM2 | C(3) | 單位 2 |
| DTYPE | C(2) | 分類：2=內服, 3=外用, 4=注射, 12=材料（用 `VAL(DTYPE)` 比較）|
| DTP1 | C(2) | 藥品分類 1（`DTP1 > "!"` = 有效品項慣用過濾）|
| DSTS | C(1) | 狀態：`'*'`=停用 |

### 價格/庫存欄位（經營分析核心）

| 欄位 | 型態 | 說明 |
|------|------|------|
| DPRICE | N(15,3) | 售價（存貨月報用）|
| DLPRI | N(15,3) | **末進價**（最後一次進貨單價；VSX_060 採購金額 = 採購量 × DLPRI）|
| DP1~DP5 | N(15,3)（DP5 N(15)）| 價格組（DP2=健保給付價）|
| DPMIN | N(15,3) | 最低售價 |
| DQTY2 | N(15,3) | **目前庫存量**（VSX_060 的「存量」）|
| DORDPOINT | N(15) | **安全庫存量/再訂購點**（VSX_060 的「安全量」）|
| DESTQTY | N(15,3) | 安全庫存量（另一欄）|
| DORDQTY | N(15,3) | 訂貨量 |
| DLIMIT | N(4,1) | 庫存下限 |
| DLEADTIME | N(3) | 前置時間（天）|
| DLVENDOR | C(30) | 供應商名稱（VSX_040 廠商統計的分組鍵）|
| DLDPDT | C(7) | 最後進貨日 |
| DBCODE | C(20) | 條碼 |
| DPLACE | C(2) | 儲位代碼 |

### 分類/其他常用

| 欄位 | 型態 | 說明 |
|------|------|------|
| DGRP | C(12) | 群組碼（存貨月報篩選）|
| DGROUP | C(30) | 群組名稱 |
| DSITEM | C(2) | 自費分類（報表篩選）|
| DRESET | C(11) | 重設/啟用日期 |
| DATC | C(7) | ATC 碼 |
| DUSE | C(4) | 使用狀態 |
| DRATE | N(4) | 換算率 |
| ACCSUBJ | C(10) | 會計科目 |
| DCSTUSE | C(100) | 顧客用藥旗標 |
| DDOCTUSE | C(30) | 醫師用藥旗標 |

> 其餘約 60 欄為系統內部控制、備用、歷史欄位：DAUTOPTQY C(1)、DLMU/DPMU C(15)、
> DPMINP N(15,3)、DDEFAUL/DMAXW N(7,3)、DAUTO/DAUTOA C(9)、DFREQ C(10)、DDAYS C(2)、
> DDSC N(2)、DP19 C(1)、DAMT/DLOUT/DOUT N(15,3)、DLQTY N(15,1)、DLDATE C(6)、DLAMT N(15,3)、
> DPOINT C(10)、DRQTY N(15,3)、DDSCP C(200)、DPATH C(10)、DREL C(50)、DTP3 C(9)、DTP4 C(7)、
> DTP5 C(2)、DNOP C(15)、DPNASC C(5)、DBEGDT/DENDDT C(7)、DCCPE C(150)、DRMK/DILL C(30)、
> DREGION C(12)、DGPSER C(12)、DTEST M、DNOTE/DNOTE1/DCCPE1 C(46)、DKIND C(100)、DDATE C(20)、
> DAPPEAR C(60)、DOTHER C(100)、DPPS C(100)、KDRUGS C(6)、DIN N(1)、DORDERNUM N(5)、
> DBNSKIND C(1)、DBONUS N(9,2)、DDIST C(3)、DMAXD/DMAXDAY N(3)、DDBDA C(1)、CQTY C(20)、
> DORALLY C(10)、DSPCI C(1)、HDLDPDT/HDLOTDT C(250)、SIDU C(2)、DORGNO C(10)、
DMAXMON N(7)、DNMU C(20)、DUM3 C(4)、MUL3 N(15,3)、DTPA3 C(30)、DPRMK C(1)。

---

## CO10A

**庫存異動交易檔** — 25 欄位 | 索引 `ADATE`

| 欄位 | 型態 | 說明 |
|------|------|------|
| ATYPE | C(1) | 異動類型（見下方代碼說明）|
| KDONO | C(7) | 單據號碼（FK → CO10H.KDONO）|
| ADATE | C(7) | 異動日期（YYYMMDD，索引欄）|
| MTYPE | C(1) | 庫位/廠商類型 |
| RNO | C(7) | （空白時預設 `'O'`）|
| MNO | C(7) | 庫位/廠商代碼（FK → CO14M，需 `MTYPE+MNO` 複合鍵）|
| KDRUG | C(6) | 藥品代碼（FK → CO09D）|
| AQTY | N(15,3) | 異動數量（絕對值，方向由 CO10P.PQTY 決定）|
| APRICE | N(15,3) | 單價 |
| ATOTAL | N(15,3) | 異動金額（**VSX 營運報表把它當「銷售額」**）|
| AREMARK | C(40) | 備註（進貨時為有效期限，西元 YYYYMMDD）|
| AEXT | C(5) | 擴充 |
| AITEM | C(2) | 項次 |
| AUM | C(3) | 單位 |
| ASUPPLY | C(10) | 供應資訊 |
| ADSCP | C(10) | 說明 |
| ATAX | C(2) | 稅別 |
| ARATE | N(4) | 換算率 |
| ADSC | N(4) | 折扣 |
| TEMRECNO | N(7) | ⚠ 欄名像流水號，**VSX_010~040 實際當「成本總額」使用**（毛利 = ATOTAL − TEMRECNO）|
| ADISC | C(5) | 折扣碼 |
| ADISCR | N(3) | 折扣率 |
| APAYTYPE | C(1) | 付款方式 |
| AREMARK2 | C(10) | 備註 2 |
| VDATE | C(7) | （未註記日期欄）|

**ATYPE 代碼**（兩套來源並存，依用途選用）：

| 來源 | 代碼 |
|------|------|
| VISI0.VIS 系統參數（權威，進銷存報表用）| `2/I`=進貨, `5/O`=出貨, `3`=客退, `4`=退廠, `6`=撥入, `7`=撥出, `8`=調整 |
| 部分報表註解（僅供對照）| 3=調增, 4=調減, 5=銷售退貨 |

> 篩選方向**不要自己背代碼**，JOIN `CO10P.PTYP1` 取 `PQTY`（+/−）最穩。
> VFP 慣用 `ATYPE $ "23458"` 取進銷異動全集。

---

## CO10H

**進貨單頭檔** — 22 欄位 | 主鍵 `KDONO`

| 欄位 | 型態 | 說明 |
|------|------|------|
| ATYPE | C(1) | 異動類型 |
| KDONO | C(7) | 單據號碼（主鍵，對應 CO10A.KDONO）|
| ADATE | C(7) | 進貨日期 |
| MTYPE | C(1) | 供應商類型 |
| RNO | C(7) | （未註記）|
| MNO | C(7) | 供應商代碼（FK → CO14M）|
| MCHKNO | C(10) | 核對號 |
| MTAX | N(15,3) | 稅額 |
| MREMARK | C(60) | 備註 |
| DUM | C(3) | 單位 |
| MTOTAL | N(15,3) | 訂單總額 |
| HTIME | C(5) | 時間 |
| MSALE | C(7) | 業務 |
| MEDIT | C(6) | 編輯者 |
| HDISC | C(5) | 折扣 |
| HDISCR | N(3) | 折扣率 |
| APAYTYPE | C(1) | 付款方式 |
| MPAMT | N(8) | 已付金額 |
| HSEC | C(1) | 區段 |
| MCHKDT | C(7) | 核對日期 |
| MCHKMNO | C(10) | 核對人 |
| DRUGLIC | C(14) | 藥商執照號碼 |

---

## CO11A

**庫存調整/藥品組合明細** — 23 欄位 | 主鍵 `ASMNM+KDRUG`

> R1660「藥品組合查詢」的主表；同時承載庫存調整明細。

| 欄位 | 型態 | 說明 |
|------|------|------|
| ADSP | C(18) | 調劑/組合說明 |
| PID / PIDS | C(1)/C(2) | 識別碼 1/2 |
| ASMNM | C(8) | 調整/組合單號（FK → CO11H.ASMNM）|
| PNAME | C(5) | 名稱 |
| ADXN | C(5) | 執行碼 |
| PLABDT | C(16) | 發藥日期 |
| PRMK | C(1) | 備註標記 |
| KDRUG | C(6) | 藥品代碼（FK → CO09D）|
| ADTYP | C(2) | 調整類型 |
| PQTY | N(7,3) | 預計數量 |
| PFQ | C(10) | 頻率 |
| PPS | C(10) | 給付方式 |
| PDAY | N(2) | 給藥天數 |
| PTQTY | N(7,3) | 實際數量 |
| POQTY | N(7,3) | 原始數量 |
| PRM | C(4) | 備註 |
| PSUB | C(2) | 子項 |
| PRM1~PRM3 | C(2) | 備用欄位 |
| PRM4 / PRM5 | C(6) | 備用欄位 |

---

## CO11H

**庫存調整單頭** — 23 欄位 | 主鍵 `ASMNM`

| 欄位 | 型態 | 說明 |
|------|------|------|
| ASMNM | C(8) | 調整單號（主鍵）|
| AUSR | C(10) | 使用者 |
| AACD1~AACD3 | C(9) | 附加碼 1~3 |
| AACDD | C(20) | 附加碼日期 |
| ASUB | C(6) | 子項說明 |
| AICD | C(30) | ICD 碼 |
| AITM | C(6) | 項目 |
| ADSP | C(18) | 說明 |
| ACC | M | 科別代碼（Memo）|
| AACD4~AACD6 | C(9) | 附加碼 4~6 |
| AACDA1~AACDA6 | C(9) | 附加碼 A 組 |
| AICDA | C(30) | ICD 碼 A |
| AACDDA | C(20) | 附加碼日期 A |
| HTP | **L(1)** | 調整類型旗標 ⚠ **Logical 布林型** — VFP 篩選寫 `AND H.HTP` / `AND !H.HTP`（R1660：含稅/費效），**不是字元** |

---

## CO14M

**庫位/廠商主檔** — 39 欄位 | 主鍵 `MTYPE+MNO`

| 欄位 | 型態 | 說明 |
|------|------|------|
| MTYPE | C(1) | 庫位類型：`'1'`=主要, `'3'`=倉庫 |
| MNO | C(7) | 庫位/廠商代碼（與 MTYPE 合為複合主鍵）|
| MNAME | C(26) | 名稱 |
| MATT | C(10) | 聯絡人 |
| MBUSINO | C(10) | 統一編號 |
| MTEL1 / MTEL2 | C(15) | 電話 |
| MADDR1 / MADDR2 | C(40) | 地址 |
| MPAYFUN | C(40) | 付款方式 |
| MACAMT / MCHKAMT / MPAY | N(15,1) | 應付/核對/已付金額 |
| MREMARK | C(254) | 備註 |
| MTEL | C(20) | 電話（舊）|
| MADDR | C(20) | 地址（舊）|
| MPD | C(1) | （未註記）|
| MKIND | C(2) | 類別 |
| MYAMT0 / MYAMT1 | N(6) | 年度金額 |
| M01~M11 | N(6) | 月度金額統計 |
| M12 | N(8) | 12 月金額 |
| MBIRTHDT | C(7) | （未註記日期）|
| MDIS | N(2) | 折扣 |
| MTOT | N(8) | 總計 |
| MDISC | C(20) | 折扣說明 |
| MFAX | C(20) | 傳真 |
| MEMAIL | C(30) | 電郵 |
| MDRUGLIC | C(14) | 藥商執照號碼 |

> ⚠ JOIN 時必須用 `MTYPE+MNO` 複合鍵（CO10A/CO10H → CO14M）。

---

## CO18H

**檢驗/健檢主檔** — 26 欄位 | 主鍵 `KCSTMR+HDATE+HITEM`

| 欄位 | 型態 | 說明 |
|------|------|------|
| KCSTMR | C(7) | 病歷號（FK → CO01M）|
| HDATE | C(7) | 檢驗日期（YYYMMDD）|
| HPANNL | C(12) | 健檢套餐代碼 |
| HTIME | C(6) | 檢驗時間 |
| HFROM | C(4) | 資料來源代碼 |
| HITEM | C(12) | 項目代碼（如 `Z0SHbA1c`；生理量測無前綴）|
| HDSCP | C(50) | 項目說明 |
| HVAL | C(80) | 數值結果（⚠ 文字型態，需 `VAL()`）|
| HET | C(1) | 異常旗標：H=偏高, L=偏低, N=正常, 空=未判讀 |
| HINP | C(2) | 輸入方式 |
| HINPDT | C(7) | 輸入日期 |
| HSNDDT | C(7) | 送出日期 |
| HTEL | C(1) | 電話旗標 |
| HSNDTM | C(6) | 送出時間 |
| MDNAME | C(50) | 醫師/人員名稱 |
| HOSPNO | C(6) | 院所代碼 |
| REMARK | C(50) | 備註 |
| HRESULT | C(8) | 結果判定（如「偏高」）|
| HRULE | C(200) | 判讀規則 |
| HMEMO | C(50) | 備忘 |
| CNORNO | C(25) | 報告單號（FK → CO18HD2.CNORNO）|
| HRCVDT / HRCVTM | C(7)/C(6) | 接收日期/時間 |
| HINPTM | C(6) | 輸入時間 |
| HRM1 / HRM2 | C(10) | 備用欄位 |

---

## CO18HD2

**健檢明細** — 30 欄位 | 主鍵 `CNORNO+HITEM+D2SS`

| 欄位 | 型態 | 說明 |
|------|------|------|
| KCSTMR | C(7) | 病歷號（FK → CO01M）|
| D2DATE | C(7) | 檢查日期 |
| D2TIME | C(6) | 檢查時間 |
| KDRUG | C(6) | 項目代碼（FK → CO09D.KDRUG）|
| HPANNL | C(12) | 套餐代碼（FK → CO18H）|
| D2RX | C(12) | 處方碼 |
| HITEM | C(12) | 檢查項目碼 |
| D2SS | C(3) | 子項序號 |
| D2NM | C(100) | 項目名稱 |
| D2MT | C(100) | 方法/單位說明 |
| D2VL | C(200) | 數值結果（⚠ 文字型態，需 `VAL()`）|
| D2UN | C(50) | 單位 |
| D2RF | C(200) | 參考值範圍 |
| D2TX / D2T0 / D2T1 / D2T2 | M | Memo 文字欄位（長報告）|
| D2DX | C(10) | 診斷碼 |
| D2ST | C(11) | 狀態碼 |
| D2RM | M | 備註 Memo |
| D2RS | C(1) | 結果旗標 |
| D2RF1 / D2RF2 | C(200) | 參考範圍 1/2 |
| D213 | M | 擴充 Memo |
| D2NP | C(1) | 新生兒旗標 |
| PSDT / PSTI | C(7)/C(4) | 有效開始日/時 |
| PEDT / PETI | C(7)/C(4) | 有效結束日/時 |
| CNORNO | C(25) | 報告單號（FK → CO18H）|

### CO18HD2 vs CO18H 使用指引

| 需求 | 使用 CO18H | 使用 CO18HD2 |
|------|-----------|-------------|
| 快速查單一數值 | ✓ HVAL | |
| 需要單位和參考值 | | ✓ D2UN + D2RF |
| 需要長文字報告 | | ✓ D2TX/D2T0~T2 Memo |
| 查項目說明 | ✓ HDSCP（50 字）| ✓ D2NM（100 字）|
| 數值欄位長度 | HVAL 80 字元 | D2VL 200 字元 |
| 關聯方式 | KCSTMR+HDATE+HITEM | CNORNO（透過 CO18H）|

---

## 關聯架構（完整 ER 概覽）

```
                    ┌──────────────┐
                    │   CO01M      │
                    │  病患主檔    │
                    │  PK: KCSTMR  │
                    └──────┬───────┘
          ┌─────────┬──────┼──────┬──────────────┐
          │         │      │      │              │
    ┌─────▼──┐ ┌────▼──┐ ┌─▼─────┐ ┌──────┐ ┌───▼──────┐
    │ CO02M  │ │CO02H  │ │CO02P  │ │CO03L │ │ CO18H    │
    │ 處方   │ │ 病歷  │ │ 調劑  │ │ 就診 │ │ 檢驗主   │
    └────────┘ └───────┘ └──┬────┘ └──┬───┘ └────┬─────┘
                             │         │           │
                          ┌──▼──┐   ┌──▼──┐  ┌────▼──────┐
                          │CO09D│   │CO07A│  │ CO18HD2   │
                          │藥品 │   │人員 │  │ 健檢明細  │
                          └──┬──┘   └─────┘  └───────────┘
                ┌────────────┼──────────┐
          ┌─────▼──┐   ┌─────▼──┐  ┌───▼───┐
          │ CO10A  │   │ CO11A  │  │CO14M  │
          │ 進貨   │   │ 調整   │  │ 供應商│
          └────┬───┘   └────┬───┘  └───────┘
          ┌────▼───┐   ┌────▼───┐
          │ CO10H  │   │ CO11H  │
          │進貨單頭│   │調整單頭│
          └────────┘   └────────┘
```

核心 JOIN：

| 關聯 | 條件 |
|------|------|
| 病患 ← 各事件表 | `*.KCSTMR = CO01M.KCSTMR` |
| 調劑 ← 藥品 | `CO02P.KDRUG = CO09D.KDRUG` |
| 處方 ← 藥品 | `CO02M.DNO = CO09D.KDRUG OR CO02M.DNO = CO09D.DNO` |
| 調劑 ← 就診 | `CO02P.KCSTMR+PDATE+PTIME = CO03L.KCSTMR+DATE+TIME` |
| 檢驗 ← 明細 | `CO18H.CNORNO = CO18HD2.CNORNO`（實務加 `CNORNO <> ''` 與 `KCSTMR` 同值防護）|
| 進貨明細 ← 單頭 | `CO10A.KDONO = CO10H.KDONO` |
| 進貨 ← 庫位/廠商 | `CO10A.MTYPE+MNO = CO14M.MTYPE+MNO` |
| 調整明細 ← 單頭 | `CO11A.ASMNM = CO11H.ASMNM` |

---

## 驗證摘要

| 驗證輪次 | 方法 | 結果 |
|---------|------|------|
| Round 1 | Python `struct` 直接解析 DBF binary header | 14/14 表成功 |
| Round 2 | `dbfread 2.0.7` 解析，與 Round 1 逐欄比對 | 14/14 完全吻合 |
| Round 3 | 從 11 個 INT/PRG 檔案抽取 SQL，交叉驗證欄位存在性 | 115 個欄位確認 |
| Round 4 | 對診所實機 DBF 抽樣 distinct values + 跨欄位 cross-validation | 4 個 coded field 校正/補強，詳見下節 |

---

## Coded-field 實測值調查（Round 4，2026-05-11）

對診所實機 DBF 跑各 coded field 的 distinct 值統計，並與 vendor 文件對照。**重要原則：文件 enum 不可作窮舉依據，過濾務必用白名單**。

### CO01M.MSEX（性別）— 文件已校正

實測交叉驗證來源：身分證第 2 碼（台灣 ID 規則：1=男, 2=女）。

| MSEX | 身分證交叉一致 | 結論 |
|------|----------------|------|
| `'0'` | 女 (99.98%) | **0=女** |
| `'1'` | 男 (100%) | **1=男** |

文件原宣稱 `1=男, 2=女`，**值錯且 `'2'` 完全不存在於資料**。已修正。

### CO03L.LPID / CO05O.LM（身分別）— 文件正確 ✓

| 值 | CO03L.LPID | CO05O.LM | 文件對應 |
|----|------------|----------|----------|
| `'A'` | ✓ | ✓ | 健保 |
| `'9'` | ✓ | ✓ | 其他 |
| `''`（空）| ✓ | ✓ | 自費 |
| `'4'` | ✓ | ✓ | 榮民 |
| `'1'` | ✓ | ✓ | 重大傷病 |
| `'3'` | ✓ | ✓ | 福保 |
| `` '`' `` | — | ✓ | 鍵入雜訊（鍵盤反引號緊鄰 `1`）|

兩表分布一致，文件 6 個值全對。無修改需求。

### CO05O.TSTS（門診掛號狀態）— 文件不完整

實測發現 12 個 distinct 值，文件僅列 5 個。`TENDTIME`（完診時間）填充率作為「是否完診」的 proxy：

| 值 | TENDTIME 有填 | 文件對應 | 推測語意 + 信心 |
|----|-----------------|----------|------------------|
| `F` | 全部 | 完診 | ✓ 文件正確 |
| `H` | 少數 | 取消 | ✓ 文件正確 |
| `&` | **多數** | — | **完診的特殊變體**（如自費/補登/特殊註記）/ 中 |
| `E` | 無 | 預約 | ✓ 文件正確 |
| `$` | 無 | — | 與費用相關但未完診（符號暗示）/ 低 |
| `I` | **全部** | — | 另一完診變體（IC 卡/Issued）/ 中 |
| `C` | 無 | — | 取消類 / 低 |
| `1` | 少數 | 看診中 | ✓ 罕見、即時狀態 |
| `A` | 無 | — | 排隊類？/ 低 |
| `0` | 全部 | 候診 | 樣本太少 |
| `*` | 無 | — | 特殊註記 / 低 |
| `''`（空）| 無 | — | 雜訊 |

**操作建議**：完診統計 `'F'` 為已確認；`'&'`、`'I'` 是**推測**的完診變體（樣本內 100% 有處方，但未經系統文件確認），建議 `TSTS IN ('F','&','I')` 並把 `&`/`I` 分列為「推測完診」。取消已確認的只有 `'H'`（文件正確）；`'C'`（取消類／低信心）、`'A'`（排隊類？）與 `'*'` 都只是推測，分列為「未確認狀態」單獨計數，不要併入取消——除非拿到系統文件或實測證據，屆時同步更新上方值域表與所有使用處。

### CO05B.TSTS（預約狀態）— 文件嚴重失準

實測**只觀察到 3 個值**：

| 值 | 文件對應 | 推測語意 + 信心 |
|----|----------|------------------|
| `S` | 已排約 | ✓ 文件正確 |
| `U` | 已報到 | ✓ 文件正確 |
| `T` | — | **disposition tag**（電話取消/未到/轉診之一）/ **低** |

⚠ vendor 文件原宣稱有 `0/1/E/F/C/X/D/H` 共 8 個額外狀態，**全部不在實際資料中**。

**T 的取證紀錄**：

- 結構上與 U 不可區分：TARTIME 100% 填、TENDTIME 100% 空（CO05B 此欄全狀態都不填，無區分力）、TNOTE 樣態相同（皆以「檢/藥/報」為主）
- 時間分布相同：S/U/T 皆橫跨相同日期範圍、past/future 比例相近、無時序偏差
- 無轉移軌跡：對 (KCSTMR, TBKDT, TBKTIME, TID) 的 unique 鍵，**沒有任何一個有多狀態** → 每筆預約僅單一 final state，TSTS 不是 lifecycle 中段而是終局 disposition
- 跨表無關聯：CO05B 與 CO05O 時段不重疊，CO05B 在 CO05O 無任何 match — 兩張表是不同時期的獨立帳本，非預約→看診 lifecycle

**操作建議**：

- 篩選有效預約用白名單 `TSTS IN ('S', 'U')`，不要寫 `NOT IN ('C','X','D','H')`（那些值不存在，等於沒過濾）
- `T` 是否視為有效要看業務需求。語意未確認前建議單獨計數、不混入 S/U
- 要敲定 T 的真實意義，需向診所端確認 T 的 KCSTMR 是否符合「電話取消/未到/轉診」其中之一

---

## 待確認與語意衝突

| 項目 | 衝突內容 | 目前建議 |
|------|---------|---------|
| **CO03L.LPID** | 實測值域（A/9/1/3/4/空，與 CO05O.LM 分布一致）= **身分別**；但 vendor 報表（VST_030 人員別統計、T_LM 轉名稱）把它當**人員代碼** JOIN CO07A.NO | 統計身分別時依實測語意用白名單；查「看診醫師」**不要**靠 LPID，改用 CO02H.SID / CO05B.TID，或先驗證該診所 LPID 實際存的是什麼 |
| **CO10A.ATYPE 3/4/5** | 系統參數 VISI0.VIS：3=客退, 4=退廠, 5=出貨；部分報表註解：3=調增, 4=調減, 5=銷售退貨 | JOIN CO10P.PTYP1 取 PQTY 方向，不要硬背代碼 |
| **CO05B.TSTS = 'T'** | 語意未證實（見 Round 4）| 單獨計數，不混入 S/U |
| **CO09D.DNO vs KNO** | DNO C(12) 報表當健保碼/許可證號用；KNO C(16) 用途未在報表出現 | 跨院比對用 DNO；KNO 待業務端確認 |

### 後續調查待辦

- CO02H.SLM（身分別在 CO02H 表的副本）— 該表在診所實機不存在，無法驗證
- CO02M.PFQ（處方頻率）— 文件列 5 個值，未驗證
- CO09D.DTYPE（藥品類別）— 文件列 5 個值，未驗證
- CO09S.DIO / CO10P.PTYP1（庫存異動）— 文件列 9 個值，未驗證
- CO07A 人員 vs ICD 代碼的筆數占比 — 待實機 distinct 統計
