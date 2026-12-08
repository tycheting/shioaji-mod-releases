# Shioaji Mod 下載與更新

這裡是 Shioaji Mod 的公開下載入口。下載及新版更新檢查不需要 GitHub 帳號、Token 或 GitHub CLI。

**目前正式版本：v0.1.04**

## 下載

- **[Windows x64 安裝檔](https://github.com/tycheting/shioaji-mod-releases/releases/download/v0.1.04/Shioaji-Mod-0.1.04-windows-x64-setup.exe)**
- **[Mac M 晶片 DMG](https://github.com/tycheting/shioaji-mod-releases/releases/download/v0.1.04/Shioaji-Mod-0.1.04-macos-arm64.dmg)**


[查看正式版本與下載檔案](https://github.com/tycheting/shioaji-mod-releases/releases)

請依電腦選擇：

- **Windows x64**：下載檔名結尾為 `-windows-x64-setup.exe` 的安裝程式。
- **Mac Apple Silicon（M 晶片）**：首次安裝下載 `-macos-arm64.dmg`。
- `-macos-arm64-update.zip`：供 App 更新流程使用，不是首次安裝首選。
- 不提供 Intel Mac 或 Windows ARM 的相容性保證。

## 後續更新

採用此公開來源的新版 App 啟動時會檢查並通知；只有使用者點擊「版本更新」後才會下載、驗證並進行安裝與重開。
仍指向舊私人來源的既有版本，可能需手動安裝一次遷移版，才能使用這個更新來源。

## 原始碼與授權

每次正式發行會附上與安裝檔對應的原始碼壓縮檔、授權文件與 SHA256 校驗資訊；開發專案的私人歷史不包含在此專案。
AGPL 原始碼與第三方授權義務不因下載專案獨立而免除。
Shioaji 後端執行檔不隨安裝檔散布，由 App 在需要時從官方來源下載並核對固定版本的大小與 SHA256。

## 安裝注意

此修改版不是永豐金官方發行。套件未經程式碼簽章／Apple 公證；請依系統安全提示與發行說明操作，不要關閉系統安全防護。
