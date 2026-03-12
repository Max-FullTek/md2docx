# md2docx

一個 GitHub Copilot 技能，將 Markdown 檔案一鍵轉換為格式完整的 `.docx`，並可選擇性開啟 Google Drive 瀏覽器視窗供上傳。

## 功能特點

- **自動偵測**：未指定檔案時，自動搜尋專案根目錄下的 `*.md` 檔案
- **智慧選擇**：只有一個 .md 時直接轉換；多個時在終端機互動選擇（無需額外 AI 請求）
- **可選參數**：支援直接指定特定 `.md` 檔案路徑
- **樣式套用**：預設套用標楷體字型與完整表格框線
- **彈性設定**：可設定是否自動開啟 Google Drive

## 需求

- Windows 作業系統
- [GitHub Copilot](https://github.com/features/copilot)
- [Pandoc](https://pandoc.org/)（若未安裝，技能會自動以 winget 安裝）

## 安裝

### 方式一：專案內安裝（推薦）

將 `.github/skills/md2docx/` 資料夾複製到你的專案中。

### 方式二：全域安裝

將 `.github/skills/md2docx/` 資料夾複製到：

```
%USERPROFILE%\.copilot\skills\md2docx\
```

全域安裝後，可在任何專案中使用此技能。

## 使用方式

在 GitHub Copilot Chat 輸入：

```
@md2docx
```

或指定特定 .md 檔案：

```
@md2docx path/to/document.md
```

### 自動偵測行為

| 情境 | 行為 |
|---|---|
| 指定檔案且找到 | 直接轉換 |
| 指定檔案但找不到 | 停止並顯示錯誤 |
| 未指定，根目錄只有一個 .md | 自動選擇並轉換 |
| 未指定，根目錄有多個 .md | 終端機列出清單，輸入編號選擇 |
| 未指定，根目錄沒有 .md | 停止並顯示錯誤 |

## 設定

### 關閉自動開啟 Google Drive

編輯 `.github/skills/md2docx/SKILL.md`，將腳本中的：

```powershell
$openGoogleDrive = $true
```

改為：

```powershell
$openGoogleDrive = $false
```

改為 `$false` 後，轉換完成只會開啟檔案總管，不會開啟 Google Drive。

### 自訂 Word 樣式

用 Microsoft Word 開啟 `reference.docx`，修改所需樣式後儲存即可。

**預設樣式：**

- 全文字體：標楷體
- 所有表格：完整框線（外框 + 內部格線）

## 檔案說明

| 檔案 | 說明 |
|---|---|
| `.github/skills/md2docx/SKILL.md` | GitHub Copilot 技能定義與 PowerShell 腳本 |
| `.github/skills/md2docx/reference.docx` | Word 樣式範本（標楷體 + 表格完整框線） |
