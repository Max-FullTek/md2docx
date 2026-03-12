---
name: md2docx
description: "將 Markdown 檔案轉成格式完整的 .docx，並可選擇性開啟 Google Drive 供上傳。適用時機：md 轉 Word、markdown 轉 docx、匯出 markdown 為 Word 文件、上傳至 Google Docs。"
argument-hint: "[選填: 指定 .md 檔案路徑]"
user-invocable: true
---

# md2docx

將 Markdown 檔案以 pandoc 轉成 .docx，並開啟本機檔案總管（可選擇性同時開啟 Google Drive）。

## 執行規則

> **以下 PowerShell 腳本必須以「單一 run_in_terminal 呼叫」完整送出，絕對不可拆段、分步、分次執行。**
> 違反此規則將導致 `Start-Process`（開啟瀏覽器）被重複觸發多次。

## 模型執行指示

1. 若用戶有提供 .md 檔案路徑引數，將腳本中的 `$specifiedMd = ""` 替換為 `$specifiedMd = "用戶指定的路徑"`
2. 若未提供引數，保持 `$specifiedMd = ""` 不變，腳本會自動偵測根目錄下的 `*.md` 檔案
3. 將完整腳本以**單一** `run_in_terminal` 呼叫送出，不得拆段

## Google Drive 設定（使用者可依需求調整）

腳本頂部的 `$openGoogleDrive` 控制是否自動開啟 Google Drive：
- `$true`（預設）→ 完成後同時開啟 Google Drive 與檔案總管
- `$false` → 只開啟檔案總管，不開啟 Google Drive

若要永久關閉，直接修改此 SKILL.md 中腳本的 `$openGoogleDrive = $true` 改為 `$openGoogleDrive = $false`。

## 執行腳本

```powershell
# ── 設定區（可依需求調整）────────────────────────────────
$openGoogleDrive = $true   # 改為 $false 可關閉自動開啟 Google Drive
$specifiedMd     = ""      # 模型在此填入用戶指定的 .md 路徑（未指定留空）
# ─────────────────────────────────────────────────────────

# 1. 確認/安裝 pandoc
if (-not (Get-Command pandoc -ErrorAction SilentlyContinue)) {
    winget install --source winget --exact --id JohnMacFarlane.Pandoc --accept-package-agreements --accept-source-agreements
    $env:PATH = [System.Environment]::GetEnvironmentVariable("PATH","Machine") + ";" +
                [System.Environment]::GetEnvironmentVariable("PATH","User")
    if (-not (Get-Command pandoc -ErrorAction SilentlyContinue)) { exit 1 }
}

# 2. 決定目標 .md 檔案
if ($specifiedMd -ne "") {
    if (-not (Test-Path $specifiedMd)) {
        Write-Error "找不到指定的 Markdown 檔案：$specifiedMd"
        exit 1
    }
    $targetMd = $specifiedMd
} else {
    $mdFiles = @(Get-ChildItem -Path . -Filter "*.md" -File)
    if ($mdFiles.Count -eq 0) {
        Write-Error "目前專案根目錄下沒有找到任何 .md 檔案，無法轉換。"
        exit 1
    } elseif ($mdFiles.Count -eq 1) {
        $targetMd = $mdFiles[0].FullName
        Write-Host "找到：$($mdFiles[0].Name)，開始轉換..."
    } else {
        Write-Host "找到多個 Markdown 檔案，請選擇要轉換的檔案："
        for ($i = 0; $i -lt $mdFiles.Count; $i++) {
            Write-Host "  [$($i+1)] $($mdFiles[$i].Name)"
        }
        $sel = Read-Host "請輸入編號（1-$($mdFiles.Count)）"
        $idx = [int]$sel - 1
        if ($idx -lt 0 -or $idx -ge $mdFiles.Count) {
            Write-Error "無效的選擇，請重新執行並輸入有效編號。"
            exit 1
        }
        $targetMd = $mdFiles[$idx].FullName
    }
}

# 3. 尋找 reference.docx（全域優先，其次本地）
$ref = @(
    "$env:USERPROFILE\.copilot\skills\md2docx\reference.docx",
    ".github/skills/md2docx/reference.docx"
) | Where-Object { Test-Path $_ } | Select-Object -First 1
if (-not $ref) { Write-Error "找不到 reference.docx，請確認技能資料夾結構正確。"; exit 1 }

# 4. 轉換成 .docx
$out = [System.IO.Path]::ChangeExtension($targetMd, ".docx")
pandoc $targetMd -o $out --from gfm --reference-doc=$ref --resource-path=.

# 5. 開啟結果（僅於整段腳本最末執行一次）
Start-Process explorer.exe (Split-Path (Resolve-Path $out).Path)
if ($openGoogleDrive) {
    Start-Process "https://drive.google.com/drive/my-drive"
}
```

## reference.docx 說明

| 檔案 | 說明 |
|------|------|
| [`reference.docx`](./reference.docx) | 預設標楷體 + 表格完整框線的 Word 樣式範本 |

若需自訂，用 Word 開啟 `reference.docx` 手動修改樣式後儲存回原路徑即可。
