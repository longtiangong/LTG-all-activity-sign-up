# 龍天宮活動報名與收支管理系統

本專案使用 Streamlit、Google Apps Script（GAS）與 Google Sheets 建立龍天宮的：

- 信徒資料查詢與新增
- 正月祭改、補運、補財庫快速報名
- 收入與支出收據
- 收執聯／存根聯 A5 PDF
- 收支科目、規格與金額彙總
- 收入／支出柱狀圖與明細表
- 收據 QR Code 與 Telegram 通知

## 系統架構

```text
Streamlit Python App
        |
        | HTTP POST / GET
        v
Google Apps Script Web App
        |
        +--> Google Sheets（名單、科目、收入、支出、信徒資料）
        +--> Google Drive（收據 PDF）
        +--> Telegram Bot（報名／收據通知）
```

## 程式與檔案說明

| 檔案 | 用途 |
|---|---|
| `receipt.py` | 綜合管理主系統：登入、信徒資料、收入收據、支出收據、收支圖表 |
| `receipt_pdf.py` | 建立收執聯與存根聯的 A5 PDF，以及收據 QR Code |
| `Jigai.py` | 民國 116（2027）年正月祭改快速查詢與報名 |
| `Buyun.py` | 三月、六月、九月補運快速查詢與報名 |
| `Bucaiku.py` | 三月、六月、九月補財庫快速查詢與報名 |
| `Jigai GAS Code.gs` | 正月祭改查詢、報名、收入表寫入與 PDF 連結 |
| `Buyun GAS Code.gs` | 補運查詢、報名、收入表寫入與 PDF 連結 |
| `Bucaiku GAS Code.gs` | 補財庫查詢、報名、收入表寫入與 PDF 連結 |
| `appsscript.json` | Google Apps Script 執行時與授權設定 |
| `requirements.txt` | Python 套件依賴 |

`Obsolete_Buyun copy.py`、`Original_Jigai` 為舊版或原始參考檔案，不是目前建議的主要入口。

## 主要功能

### 1. 綜合管理系統（`receipt.py`）

左側選單包含：

1. **信徒資料**
   - 查詢全家人資料：可依主要聯絡人手機或住址查詢
   - 新增信徒資料：手機、住址、信士／信女、姓名、生辰年月日、生時
2. **收入收據**
   - 法會進香報名：祭改、光明燈、太歲、年斗、五大主斗、補運、補財庫、普度、點油燈
   - 添油香奉獻：添油香、奉獻、其他
   - 科目與規格由 `收入科目金額` 工作表提供
   - 可新增多筆明細、計算人數與金額
3. **支出內容**
   - 法會支出
   - 友宮拜訪支出
   - 平時常態支出
   - 雜項支出
   - 科目與規格由 `支出科目` 工作表提供
4. **收入與支出比較圖表**
   - 左側收入、右側支出
   - 可依科目、規格篩選
   - 依開立月份 `YYYY-MM` 彙整
   - 顯示系統備註、明細金額與收支總計

綜合管理系統會要求：

- 系統開啟密碼：`SYSTEM_PASSWORD`
- 詳細信徒資料第二重密碼：`DATA_PASSWORD`

### 2. 快速報名系統

祭改、補運與補財庫頁面採相同流程：

1. 輸入姓名。
2. 查詢上一年度對應活動工作表是否曾參加。
3. 輸入手機號碼作為個別密碼。
4. GAS 比對「信徒資料總表」的手機與姓名。
5. 顯示同手機關聯的姓名、住址與去年參加資料。
6. 選擇收據地址與本次參加者。
7. 確認金額後寫入收入表。
8. 建立 A5 收據 PDF、QR Code 與 Telegram 通知。

## 安裝與執行

建議使用 Python 3.10 以上。

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

執行綜合管理系統：

```bash
streamlit run receipt.py
```

執行快速報名頁面：

```bash
streamlit run Jigai.py
streamlit run Buyun.py
streamlit run Bucaiku.py
```

部署至 Streamlit Community Cloud 時，將 Secrets 設定在應用程式的：

```text
Settings -> Secrets
```

`STREAMLIT` 實際執行目錄通常需要 `.streamlit/secrets.toml`：

```toml
# 共用設定
SYSTEM_PASSWORD = "系統開啟密碼"
DATA_PASSWORD = "信徒資料第二重密碼"
GAS_API_KEY = "GAS API Key"

# 綜合收支系統
GAS_URL = "https://script.google.com/macros/s/專案部署ID/exec"

# 活動報名 GAS
GAS_WEB_APP_URL = "https://script.google.com/macros/s/祭改部署ID/exec"
GAS_BUYUN_WEB_APP_URL = "https://script.google.com/macros/s/補運部署ID/exec"
GAS_BUCAIKU_WEB_APP_URL = "https://script.google.com/macros/s/補財庫部署ID/exec"

# Google Sheets ID
SHEET_INCOME_ID = "收入與收據試算表 ID"
SHEET_CATEGORY_ID = "收入科目金額試算表 ID"
SHEET_BELIEVER_ID = "信徒資料總表試算表 ID"
SHEET_2026_JIGAI_ID = "正月祭改名單試算表 ID"
SHEET_BUYUN_MARCH_ID = "三月補運名單試算表 ID"
SHEET_BUYUN_JUNE_ID = "六月補運名單試算表 ID"
SHEET_BUYUN_SEPTEMBER_ID = "九月補運名單試算表 ID"
SHEET_BUCAIKU_MARCH_ID = "三月補財庫名單試算表 ID"
SHEET_BUCAIKU_JUNE_ID = "六月補財庫名單試算表 ID"
SHEET_BUCAIKU_SEPTEMBER_ID = "九月補財庫名單試算表 ID"

# 收據 PDF
RECEIPT_PDF_FOLDER_ID = "Google Drive 資料夾 ID"

# Telegram 通知；若不使用可留空字串
TELEGRAM_BOT_TOKEN = ""
TELEGRAM_CHAT_ID = ""
```

> 不要將實際密碼、API Key 或試算表／資料夾 ID 提交到 Git。請使用 Streamlit Secrets。

## Google Sheets 欄位

### 信徒資料總表

建議分頁名稱：

```text
信徒資料總表
```

欄位：

| 欄位 | 說明 |
|---|---|
| 手機 | 主要聯絡人，可包含多位同住家人 |
| 住址／地址 | 收據或家人查詢地址 |
| 信士／信女 | 信徒類別 |
| 姓名 | 信徒姓名 |
| 生辰年月日 | 農曆或西曆均可 |
| 生時 | 吉時或時辰 |

### 收入科目金額

欄位順序建議為：

```text
科目 | 規格 | 金額
```

例如：

```text
科目    規格    金額
祭改    祭改    300
光明燈  300元    300
光明燈  600元    600
```

### 支出科目

欄位順序建議為：

```text
科目 | 規格 | 金額
```

支出科目內容可依專案需求設定，例如：

- 法會支出：正月祭改、三月聖誕、六月聖誕、九月聖誕、普度、南巡進香、北巡進香、點油燈
- 友宮拜訪支出：食物、廣告、雜項
- 平時常態支出
- 雜項支出

### 收入表欄位

收入表需保留下列欄位順序：

```text
A 收據編號
B 開立時間
C 姓名
D 地址
E 辦理項目
F 科目
G 規格
H 金額(元)
I 選項人數
J 系統備註
K 經手人備註
L PDF連結
M 收入日期
N 經手人
```

`辦理項目` 固定為 `收入`。

系統備註格式：

```text
科目 + 規格 + 人數 + 金額
例如：光明燈300元人數2人金額為600元
```

### 支出表欄位

支出表需保留下列欄位順序：

```text
A 收據編號
B 開立時間
C 姓名
D 辦理項目
E 科目
F 規格
G 金額(元)
H 詳細內容
I 系統備註
J 經手人備註
K PDF連結
L 支出日期
M 經手人
```

`辦理項目` 固定為 `支出`。

系統備註格式：

```text
科目 + 規格 + 詳細內容 + 金額
例如：法會支出三月聖誕買花金額為800元
```

收入日期與支出日期只供試算表彙整，不需顯示在收執聯或存根聯。經手人需在兩種收據畫面輸入，並寫入試算表。

## Google Apps Script 部署

1. 開啟 Google Apps Script。
2. 建立對應專案，並貼入下列任一 GAS 檔案：
   - 綜合收支與收入／支出選項：需使用支援 `receipt.py` 相關 `action` 的 GAS
   - 正月祭改：`Jigai GAS Code.gs`
   - 補運：`Buyun GAS Code.gs`
   - 補財庫：`Bucaiku GAS Code.gs`
3. 在 GAS 專案的 `專案設定 -> 指令碼內容` 設定：

```text
GAS_API_KEY = 與 Streamlit Secrets 相同的金鑰
SHEET_INCOME_ID = 收入試算表 ID
```

4. 部署為「網頁應用程式」：
   - 執行身分：我
   - 孰可存取：任何人或依組織政策設定
5. 部署後取得以 `/exec` 結尾的網址，填入對應 Streamlit Secret。
6. 修改程式後須重新部署「新版本」。

## PDF 與 QR Code

- PDF 格式為直式 A5。
- 一張 PDF 內同時包含收執聯與存根聯。
- 每聯會顯示收據編號、姓名、地址、科目、規格、金額、系統備註、經手人等資料。
- PDF 上傳至 `RECEIPT_PDF_FOLDER_ID` 指定的 Google Drive 資料夾。
- PDF 欄位會以連結寫回收入表／支出表的 `PDF連結` 欄位。
- QR Code 連結 GAS `/exec` 頁面，可依收據編號開啟對應 PDF。

## 年度資料更新

快速報名的工作表名稱需配合年份更新。

### 補運與補財庫

在 `Buyun.py` 與 `Bucaiku.py` 的 `history_tab_name` 修改：

```python
"2026丙午年三月聖誕"
"2026丙午年六月聖誕"
"2026丙午年九月聖誕"
```

依下一年度民國年與干支更新，例如：

```python
"2027丁未年三月聖誕"
"2027丁未年六月聖誕"
"2027丁未年九月聖誕"
```

各場次的報名開放時間在 Python 檔案的：

```python
"start_at"
"end_at"
```

也要同步更新。

### 正月祭改

確認以下項目已同步更新：

- `Jigai.py` 的活動標題與年份
- `Jigai GAS Code.gs` 的名單分頁名稱
- `SHEET_2026_JIGAI_ID` 指向的新年度或歷史名單試算表
- 未來改年度時，應一併更新相應的 GAS action 名稱、工作表名稱與密鑰名稱

## 通知設定

報名 GAS 支援 Telegram 通知。設定：

```toml
TELEGRAM_BOT_TOKEN = "Bot Token"
TELEGRAM_CHAT_ID = "Chat / Channel ID"
```

通知可包含：

- 活動名稱與收據編號
- 姓名代表與報名人員
- 地址、人數與金額
- 收據 PDF 連結

未設定 Telegram 時，報名與收據流程仍可運作。

## 常見問題

### Streamlit 顯示找不到 Secret

確認 Secrets 中有對應的名稱，且名稱大小寫完全一致。部署後需重新啟動或重新整理應用程式。

### GAS 回傳 Unauthorized

確認：

- Streamlit 的 `GAS_API_KEY`
- GAS 指令碼內容中的 `GAS_API_KEY`
- GAS 已部署新版本

三者完全一致。

### 工作表找不到分頁

檔案中的分頁名稱需與 Google Sheets 分頁名稱完全一致。注意：

- 全形／半形
- 空格
- 年份與干支

### PDF 無法開啟或無法存取

確認：

- `RECEIPT_PDF_FOLDER_ID` 正確
- GAS 執行身分可存取該資料夾
- PDF 已設定「知道連結者可檢視」
- 紀錄的 `PDF連結` 欄位已有回填

### GAS 部署修改後沒有生效

Google Apps Script 修改後需要：

1. 部署新版本。
2. 確認 Streamlit 使用最新 `/exec` 網址。
3. 必要時重新整理瀏覽器或清除 Streamlit 快取。
