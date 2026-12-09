# Shioaji Mod 下載與更新

這裡是 Shioaji Mod 的公開下載入口。下載及新版更新檢查不需要 GitHub 帳號、Token 或 GitHub CLI。

**目前正式版本：v0.1.05（Mac 安裝啟動修正版）**

## 下載

- **[Windows x64 安裝檔](https://github.com/tycheting/shioaji-mod-releases/releases/download/v0.1.05/Shioaji-Mod-0.1.05-windows-x64-setup.exe)**
- **[Mac M 晶片 DMG](https://github.com/tycheting/shioaji-mod-releases/releases/download/v0.1.05/Shioaji-Mod-0.1.05-macos-arm64.dmg)**
- [查看發行說明、原始碼、授權與 SHA256](https://github.com/tycheting/shioaji-mod-releases/releases/tag/v0.1.05)

Mac 0.1.04 曾有首次開啟簽章缺陷，請改用 0.1.05，不要使用舊 DMG。
首次安裝 Mac 請選 DMG；`-macos-arm64-update.zip` 供 App 更新流程使用。
不提供 Intel Mac 或 Windows ARM 相容性保證。

## 後續更新

使用公開來源的 App 啟動時會檢查並通知；只有使用者點擊「版本更新」後才下載、驗證、安裝與重開。
仍指向舊私人來源的既有版本，可能需手動安裝一次遷移。安裝前請結束交易；正常重開可能依既有偏好恢復連線。

## 原始碼與授權

每次正式發行附上與安裝檔對應的原始碼、授權與 SHA256；私人開發歷史不包含於此專案。
AGPL 與第三方授權義務不因下載專案獨立而免除。
Shioaji 後端執行檔不隨安裝檔散布，由 App 在需要時向官方下載並核對固定版本大小及 SHA256。

## 安裝注意

此修改版不是永豐金官方發行。Windows 未簽章；Mac 使用 ad-hoc 完整性簽章，非 Developer ID、未經 Apple 公證，可能需在 macOS 個別核准。請核對 SHA256，不要關閉系統安全防護或移除隔離標記。
Mac 首次使用可能出現「Shioaji Mod Safe Storage」鑰匙圈授權視窗，密碼只在 macOS 系統視窗輸入。
驗證範圍與限制見每個 Release 的 VERIFICATION.json，不宣稱已完成真實券商交易測試。
