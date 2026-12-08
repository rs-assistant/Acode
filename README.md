# Acode SSH 平板測試版

這是供平板實機驗收的獨立安裝包。套件名稱為 `com.foxdebug.acode.sshtablettest`，安裝後在啟動器顯示 **Acode SSH 測試版**，可以與既有 Acode 並存。測試包延續上一版的測試簽章與套件名稱，可直接安裝更新。測試版使用獨立的 Android 應用程式資料與 Keystore，請在測試版內重新建立測試設定。

1. 安裝 [acode-ssh-tablet-test-v2.apk](acode-ssh-tablet-test-v2.apk)（1.13.8-ssh-test.2），開啟 **Acode SSH 測試版**。
2. 在 Android 11 或更新的平板登錄強指紋或臉部辨識。在 Acode 選 **編輯器右上角 ⋮ → 設定 → SSH 金鑰 → 產生硬體保護 SSH 金鑰**。把公鑰加入測試帳號的 `authorized_keys`，在 SFTP 連線選擇這把金鑰。
3. 確認新 SSH 連線會提示生物辨識，取消時登入失敗。保持 SSH 終端開啟並鎖屏，喚醒後應先通過 Acode 的生物辨識，才能繼續使用同一個工作階段。

使用測試帳號與測試主機。Android 的實機驗收由測試者完成。

## 檔案校驗

SHA-256 校驗碼見 `SHA256SUMS`。

建置使用本機來源提交 `4f51ffa66fd7c5cc851fac8dd6237535a86f671b` 和暫時的獨立套件名稱、顯示名稱與外部開啟設定。APK 採 Release 建置、沿用 Acode 測試簽章。備份與裝置移轉排除、套件名稱和簽章均由打包後的 APK 核對。
