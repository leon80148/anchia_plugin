# 資料表 Schema 精簡參考

> 本文件為各表常用欄位的精簡速查（自 SKILL.md 移出，內容未改寫）。
> 欄位名、型態與長度的完整定義以 `references/schema-verified.md`（四輪驗證版）為權威；
> 兩者不一致時以 schema-verified.md 為準。
>
> **覆蓋範圍**：本檔涵蓋 23 張表，其中 14 張經 byte-level 驗證（見 schema-verified.md：
> CO01M、CO02H、CO02M、CO02P、CO03L、CO07A、CO09D、CO10A、CO10H、CO11A、CO11H、CO14M、CO18H、CO18HD2），
> 其餘 9 張（CO01E、CO02F、CO03M、CO05O、CO05B、CO09S、CO10P、CO9Dxxxx、VISHFAM）為 dump 推定，欄位定義信任度較低
> （CO01E 依 dump 推定，只有 2 欄，未經 byte-level 驗證）。

## 目錄

- CO01M - 病患主檔（主鍵: KCSTMR）
- CO01E - 病患備註延伸段（無獨立主鍵，同病患多筆依 recno 序；實測 2 欄）
- CO02M - 處方/醫令記錄（複合鍵: KCSTMR+IDATE+ITIME+DNO，19 欄）
- CO02H - 醫師病歷紀錄 SOAP Notes（複合鍵: KCSTMR+SDATE+STIME+SATB）
- CO02F - 檢查報告（複合鍵: KCSTMR+FDATE+FTIME+FNO+FSQ）
- CO03L - 就診記錄（複合鍵: KCSTMR+DATE+TIME）
- CO03M - 看診費用（複合鍵: KCSTMR+IDATE+ITIME）
- CO05O - 門診掛號（複合鍵: KCSTMR+TBKDT+TBKTIME）
- CO05B - 預約掛號（複合鍵: KCSTMR+TBKDT+TID+TARTIME）
- CO07A - 人員/代碼主檔（主鍵: NO）
- CO18H - 檢驗報告與生理量測（複合鍵: KCSTMR+HDATE+HITEM）
- CO18HD2 - 健檢/病歷明細（複合鍵: CNORNO+HITEM+D2SS）
- CO09D - 藥品主檔（主鍵: KDRUG，共 105 欄位）
- CO09S - 庫存餘額檔（複合索引: DLCT+KDRUG+DDATE+...+DIO，僅 6 欄位）
- CO10A - 庫存異動交易檔（索引: ADATE）
- CO10H - 進貨單頭檔（主鍵: KDONO）
- CO11A - 庫存調整明細（複合鍵: ASMNM+KDRUG）
- CO11H - 庫存調整單頭（主鍵: ASMNM）
- CO10P - 異動類型定義檔（主鍵: PTYP1）
- CO02P - 交易明細檔（索引: PDATE）
- CO14M - 庫位/廠商主檔（複合鍵: MTYPE+MNO，39 欄）
- CO9Dxxxx - 月結成本結算檔
- VISHFAM - 家醫計畫（主鍵: PAT_PID）

### CO01M - 病患主檔（主鍵: KCSTMR）

| 欄位 | 說明 | 範例 |
|------|------|------|
| KCSTMR | 病歷號 (7位) | `0000001` |
| MNAME | 姓名 | `王小明` |
| MSEX | 性別 (0=女, 1=男) | `1` |
| MBIRTHDT | 生日 (民國年) | `0700101` |
| MPERSONID | 身分證字號 | `A123456789` |
| MTELH / MTELO | 電話 | |
| MADDR | 地址 | |
| MREMARK | 備註（**僅前 60 bytes 首段**，溢出見 CO01E） | |

### CO01E - 病患備註延伸段（無獨立主鍵，同病患多筆依 recno 序；實測 2 欄）

| 欄位 | 說明 | 範例 |
|------|------|------|
| KCSTMR | 病歷號（C(11)，實際存 7 碼） | `0000001` |
| MREMARK | 備註溢出段（C(250)，每段 250 bytes） | |

> 完整備註 = `CO01M.MREMARK`(60B raw) + 該病患所有 `CO01E.MREMARK`(250B raw) 依 recno 序串接後一次 Big5 解碼。
> **不可逐段解碼再串**——段界會把 Big5 中文字切半產生不可逆 `�`。

### CO02M - 處方/醫令記錄（複合鍵: KCSTMR+IDATE+ITIME+DNO，19 欄）

| 欄位 | 說明 | 範例 |
|------|------|------|
| KCSTMR | 病歷號 | |
| IDATE | 就診日期 (民國年) | `1141127` |
| ITIME | 就診時間 | `140530` |
| DNO | 藥品/醫令代碼 C(12) | `P1407C` |
| WICTM | 處方內容說明 C(80) | |
| PFQ | 頻率 C(40) (QD/BID/TID/QID/PRN 或中文) | `TID` |
| PTDAY | 天數 **C(3) 字元型** | `7` |
| PTQTY | 總數量 **C(7) 字元型** | `2100` |

> ⚠ PTDAY/PTQTY/SPTQTY 是**字元欄位**，SUM/比較前必須 `VAL(...)`（VFP）。
> 本表沒有單價欄位 — 單價在 CO02P.PPR。

### CO02H - 醫師病歷紀錄 SOAP Notes（複合鍵: KCSTMR+SDATE+STIME+SATB）

| 欄位 | 說明 | 範例 |
|------|------|------|
| KCSTMR | 病歷號 | `0000001` |
| SDATE | 看診日期 (民國年) | `1120801` |
| STIME | 看診時間 | `103819` |
| SIDS | 診間代碼 (01=主診間) | `01` |
| SID | 醫師代碼 | `2` |
| SATB | 段落序號 (1,2,...9,A,B,C,D,E) | `1` |
| STYP | 段落類型 (O=首段, 空=接續段) | `O` |
| SLM | 身分別 (A=健保, 9=其他, 1=重大傷病, 3=福保, 4=榮民)（⚠ 語意推定，實機值域未驗證，見「其他代碼」表） | `A` |
| SDAY | 給藥天數 | `28` |
| SLABNO | 主診斷 ICD-10 碼 | `E1165` |
| STEXT | 病歷內容 (max 250 字/段) | SOAP 文字 |

**分段儲存機制**：STEXT 每段上限 250 字元，長病歷拆成多筆記錄。
- `SATB='1'` + `STYP='O'`：首段（每次看診必有）
- `SATB='2','3'...` + `STYP=''`：接續段
- 同一次看診以 `KCSTMR + SDATE + STIME` 識別
- 最多可達 14 段（3,500 字元）

### CO02F - 檢查報告（複合鍵: KCSTMR+FDATE+FTIME+FNO+FSQ）

| 欄位 | 說明 | 範例 |
|------|------|------|
| KCSTMR | 病歷號 | |
| FDATE / FTIME | 日期/時間 | |
| FNO | 報告類型 (P1=心電圖, P2=腹超, P3=甲超, P5/P6=肺功能) | `P2` |
| FTEXT | 報告內容 (max 250 字) | |
| FSQ | 分段序號 | `01` |

### CO03L - 就診記錄（複合鍵: KCSTMR+DATE+TIME）

| 欄位 | 說明 | 範例 |
|------|------|------|
| KCSTMR | 病歷號 | |
| DATE / TIME | 就診日期/時間 | |
| LABNO | 主診斷 ICD C(9) | `E11` |
| LABDT | 主診斷中文 C(40) | |
| LACD | 附加診斷碼 C(50)（逗號分隔複合碼） | `E11,I10` |
| LISRS | 預防保健卡序代碼 C(3) | `3D` |
| LPID | 身分別 (A=健保, 9=其他, 1=重大傷病, 3=福保, 4=榮民, 空=自費)（⚠ vendor 報表把此欄當人員代碼用，見 Gotcha 19） | `A` |
| LTIME | 完診時間 (000000=未完診) | `150230` |
| DAYQTY | 處方天數 | |

> ⚠ CO03L.STEXT 是 C(1) 旗標，**不是**病歷內容；SOAP 文字在 CO02H.STEXT。

### CO03M - 看診費用（複合鍵: KCSTMR+IDATE+ITIME）

| 欄位 | 說明 |
|------|------|
| LABNO | 主診斷 ICD |
| LACD01~LACD05 | 次要診斷 ICD (最多 5 組) |
| TOT | 總金額 |
| A98 | 部分負擔 |
| RTOT | 申報總額 |

### CO05O - 門診掛號（複合鍵: KCSTMR+TBKDT+TBKTIME）

| 欄位 | 說明 | 範例 |
|------|------|------|
| TBKDT | 掛號日期 | |
| TBKTIME | 掛號時間 | |
| TSTS | 狀態 (主流 F/H/E，詳見「其他代碼」表 — 實測共 12 個值，含未文件化的 `&`/`$`/`I` 等) | `F` |
| LM | 身分別 | `A` |
| TARTIME | 看診順序號 | `00015` |
| TNAME | 姓名 | |

### CO05B - 預約掛號（複合鍵: KCSTMR+TBKDT+TID+TARTIME）

| 欄位 | 說明 | 範例 |
|------|------|------|
| KCSTMR | 病歷號 (7位左補零) | `0000001` |
| TBKDT | **預約日期**（民國年 YYYMMDD） | `1150408` |
| ~~TBKDATE~~ | ~~預約日期（舊欄位）~~ | **已棄用，值為空字串，勿使用** |
| ~~TBKTIME~~ | ~~預約時段（舊欄位）~~ | **已棄用，值為空字串，勿使用** |
| TID | 醫師代碼 | `2` |
| TIDS | 時段代碼 | `01` |
| TSTS | **預約狀態**（見下方狀態碼） | `S` |
| TARTIME | **報到序號/看診順序** | `0005` |
| TNOTE | 預約備註 | `檢`=檢查, `複`=複診 |
| LM | 午別 (A=上午, B=下午, C=晚上) | `A` |
| BNAME | 病患姓名（預約時帶入） | `王小明` |
| TDUTY | 診間/值班資訊 | `B201王` (診間代碼+醫師姓) |
| TIDSRM | 診間代碼 | `2` |

**CO05B.TSTS 狀態碼**（⚠ 與 CO05O.TSTS 為不同編碼系統）：

實測（診所實機抽樣）實際只觀察到 3 個值：

| 狀態碼 | 推測語意 | 信心 |
|--------|----------|------|
| `S` | 已排約 (Scheduled) | 高（依 vendor 文件） |
| `U` | 已報到 (Checked-in) | 高（依 vendor 文件） |
| `T` | **未文件化**，可能為「完診/退掛/轉出」之一 | **低 — 待業務端確認** |

⚠ vendor 文件原宣稱有 `0/1/E/F/C/X/D/H` 共 8 個額外狀態，**在實測中完全不存在**。撰寫篩選條件時：
- **白名單篩選有效預約**：`WHERE TSTS IN ('S','U')`（保守、語意明確）
- 不要寫 `WHERE TSTS NOT IN ('C','X','D','H')` — 那些值不存在，等於沒過濾
- `T` 是否視為有效要看業務需求；尚未確認語意前建議單獨計數、不混入 S/U

排名排序用 `ORDER BY TARTIME ASC`。

### CO07A - 人員/代碼主檔（主鍵: NO）

> ⚠ **雙重用途**：筆數遠超診所人員數 — 本表同時是人員主檔與**代碼字典**
> （含 ICD 診斷碼中文名）。R11B0/VST_090 以 `NO`=ICD 碼查 `NAME` 取中文病名，
> 並用 `BVER + ICD9NO = 'A'` 判斷 ICD-10（`# 'A'` 為 ICD-9）。

| 欄位 | 說明 | 範例 |
|------|------|------|
| NO | 人員/代碼（主鍵，C(9)；可能是人員碼或 ICD 碼） | `2` / `E1165` |
| NAME | 名稱 C(80)（人員姓名或 ICD 中文名） | `王醫師` |
| BVER | ICD 版本旗標 | `A` |
| ICD9NO | 醫事人員/ICD 對應碼 C(9) | |

> 完整 21 欄位詳見 `references/schema-verified.md`。查「看診醫師」建議用 CO02H.SID 或 CO05B.TID。

### CO18H - 檢驗報告與生理量測（複合鍵: KCSTMR+HDATE+HITEM）

| 欄位 | 說明 | 範例 |
|------|------|------|
| KCSTMR | 病歷號 | |
| HDATE | 檢驗日期 | `1141127` |
| HITEM | 項目代碼 C(12) | `Z0SHbA1c` |
| HDSCP | 項目說明 C(50) | `HbA1C,醣化血色素` |
| HVAL | 數值（C(80) 文字型態） | `6.5` |
| HET | 異常旗標 (H=偏高, L=偏低, N=正常, 空=未判讀) | `H` |
| HRESULT | 結果判定 C(8) | `偏高` |
| CNORNO | 報告單號 C(25)（FK → CO18HD2） | |

### CO18HD2 - 健檢/病歷明細（複合鍵: CNORNO+HITEM+D2SS）

| 欄位 | 說明 | 範例 |
|------|------|------|
| KCSTMR | 病歷號 | `0000001` |
| CNORNO | 報告單號 C(25)（FK → CO18H.CNORNO） | |
| D2DATE / D2TIME | 檢查日期/時間 | `1141127` |
| KDRUG | 項目代碼（FK → CO09D.KDRUG） | |
| D2NM | 項目名稱 (100 字元) | `HbA1C,醣化血色素` |
| D2VL | 數值結果 (200 字元，文字型態) | `6.5` |
| D2UN | 單位 C(50) | `%` |
| D2RF | 參考值範圍 C(200) | `4.0-6.0` |
| D2SS | 子項序號 C(3) | |
| D2TX, D2T0~D2T2 | Memo 文字欄位（可存長文字） | |
| D2RM | 備註 | |
| D213 | 擴充 Memo 欄位 | |

> CO18HD2 vs CO18H：CO18H 存放單一數值結果 (HVAL)，CO18HD2 存放結構化的檢查明細（含單位、參考值、Memo 文字）。兩者透過 `CNORNO` 關聯。
> 實務 JOIN 加防護：`h.CNORNO <> '' AND h.CNORNO = d.CNORNO AND h.KCSTMR = d.KCSTMR`，
> 避免空報告單號或跨病患重號放大結果。

### CO09D - 藥品主檔（主鍵: KDRUG，共 105 欄位）

| 欄位 | 說明 |
|------|------|
| KDRUG | **醫令碼**（主鍵，C(6)，院內碼） |
| DNO | **健保碼/許可證號**（C(12)；VSX_060 以「數字開頭+第 10 碼非空」過濾有效健保碼；跨院比較用此欄） |
| KNO | 另一代碼欄（C(16)，用途待確認） |
| DDESC / DDESC2 | **藥品名稱** / **商品名**（各 C(100)） |
| DUM1 | **單位**（C(4)，存貨月報/報表 UN 欄使用） |
| DTYPE | **藥品分類**（2=內服, 3=外用, 4=注射, 12=材料，用 `VAL(DTYPE)` 比較） |
| DSTS | **狀態**（`'*'`=停用） |
| DPRICE | 單價（存貨月報用） |
| DLPRI | **末進價**（最後一次進貨單價） |
| DP2 | 健保給付價 |
| DQTY2 | 目前庫存量（N(15,3)） |
| DORDPOINT | 安全庫存量/再訂購點（N(15)） |
| DLVENDOR | 供應商名稱（C(30)，VSX_040 廠商統計分組鍵） |
| DBCODE | **條碼** |
| DGRP | 群組碼（存貨月報篩選） |
| DRESET | 重設/啟用日期（篩選有效品項） |
| DSITEM | **自費分類**（報表篩選用） |
| DPLACE | 儲位代碼 |

> 完整 105 欄位詳見 `references/schema-verified.md`；庫存計算邏輯見 `references/inventory-system.md`

### CO09S - 庫存餘額檔（複合索引: DLCT+KDRUG+DDATE+...+DIO，僅 6 欄位）

| 欄位 | 說明 |
|------|------|
| DLCT | **庫位**：`'O'`=本庫, `'D'`=其他庫位（空白視為 `'O'`） |
| KDRUG | 藥品代碼 |
| DDATE | 異動日期（YYYMMDD） |
| DIO | **異動類型**（對應 CO10P.PTYP1）：`'B'`=期初, `'2'`=進貨, `'5'`=出貨, `'@'`=作廢 |
| DQTY | 庫存數量 |
| DAMT | 庫存金額 |

> 期初存量 SEEK 語法：`'O' + KDRUG + 月初日期 + '**B'`

### CO10A - 庫存異動交易檔（索引: ADATE）

| 欄位 | 說明 |
|------|------|
| ATYPE | **異動類型**（對應 CO10P.PTYP1）：2/I=進貨, 5/O=出貨, 3=客退, 4=退廠, 6=撥入, 7=撥出, 8=調整 |
| KDONO | **單據號碼** |
| KDRUG | 藥品代碼 |
| ADATE | 異動日期（YYYMMDD） |
| MTYPE + MNO | 庫位類型+代碼（對應 CO14M） |
| AQTY | **異動數量**（正負方向由 CO10P.PQTY 決定） |
| APRICE | 單價 |
| ATOTAL | 異動金額（VSX 營運報表的**銷售額**） |
| TEMRECNO | ⚠ 欄名像流水號，VSX_010~040 實際當**成本總額**用（毛利 = ATOTAL − TEMRECNO） |
| AREMARK | 備註（進貨時為有效期限，西元 YYYYMMDD） |
| AITEM | 項次 |
| AUM | 單位 |

### CO10H - 進貨單頭檔（主鍵: KDONO）

| 欄位 | 說明 |
|------|------|
| KDONO | **單據號碼**（對應 CO10A.KDONO） |
| ADATE | 進貨日期（YYYMMDD） |
| MNO | 供應商代碼（FK → CO14M） |
| MTOTAL | 訂單總額 |
| DRUGLIC | 藥商執照號碼 |

> 完整 22 欄位詳見 `references/schema-verified.md`

### CO11A - 庫存調整明細（複合鍵: ASMNM+KDRUG）

| 欄位 | 說明 |
|------|------|
| ASMNM | **調整單號**（FK → CO11H.ASMNM） |
| KDRUG | 藥品代碼（FK → CO09D） |
| ADTYP | 調整類型 |
| PQTY / PTQTY | 預計數量 / 實際數量 |
| PDAY | 天數 |

> 完整 23 欄位詳見 `references/schema-verified.md`

### CO11H - 庫存調整單頭（主鍵: ASMNM）

| 欄位 | 說明 |
|------|------|
| ASMNM | **調整單號**（C(8)） |
| HTP | 調整類型旗標（⚠ **Logical 布林型**，VFP 寫 `AND H.HTP` / `AND !H.HTP`，非字元） |
| AACD1~AACD6 | 分類代碼欄位 |
| AICD / AITM | 對應 ICD/項目 |

> 完整 23 欄位詳見 `references/schema-verified.md`

### CO10P - 異動類型定義檔（主鍵: PTYP1）

| 欄位 | 說明 |
|------|------|
| PTYP1 | **異動類型代碼**（與 CO10A.ATYPE、CO09S.DIO 關聯） |
| PTITL | **名稱**（報表取前 4 字元） |
| PQTY | **數量方向**：`"+"`=入庫, `"-"`=出庫 |

### CO02P - 交易明細檔（索引: PDATE）

| 欄位 | 說明 |
|------|------|
| KCSTMR | 客戶代碼 |
| PDATE | 交易日期（YYYMMDD） |
| PTIME | 交易時間 |
| KDRUG | 藥品代碼 |
| PTQTY | **異動數量**（實際扣庫量，含正負號） |

> **注意**：CO02P（藥局調劑明細）≠ CO02M（醫師處方記錄）。CO02P.PTQTY 含正負號，CO10A.AQTY 為絕對值。

### CO14M - 庫位/廠商主檔（複合鍵: MTYPE+MNO，39 欄）

| 欄位 | 說明 |
|------|------|
| MTYPE | **庫位類型**：`'1'`=主要, `'3'`=倉庫 |
| MNO | **庫位/廠商代碼** |
| MNAME | 名稱 |
| MTEL1 / MFAX / MEMAIL | 聯絡資訊 |
| MDRUGLIC | 藥商執照號碼 |

### CO9Dxxxx - 月結成本結算檔

> 由成本結算作業 (`VISI_CREATECO9D()`) 產生。檔名：`CO9D` + 年月代碼。

| 欄位 | 說明 |
|------|------|
| KDRUG / DLCT | 藥品代碼 / 庫位 |
| QTYBB / AMTBB | **期初**存貨數量 / 金額 |
| QTYEE / AMTEE | **本期結存**數量 / 金額 |
| DPRICE | 單價 |
| 各異動類型欄位 | 由 CO10P 動態產生 |

### VISHFAM - 家醫計畫（主鍵: PAT_PID）

| 欄位 | 說明 |
|------|------|
| PAT_PID | **病歷號**（7 碼，= `CO01M.KCSTMR`；⚠ 實測全數為 7 位數字，前版誤標身分證） |
| PAT_ID | 身分證字號（10 碼） |
| PAT_NAMEC | 姓名 |
| CASE_TYPE | A=健保收案, B=一般, C=特殊, D=結案 |
| MEMB_TYPE | 會員類型 |
| HBP, ASCVD, BEF, DIS | 健康風險標記 |
