# Volvo Sensus Projection RC5

[下載 RC5 安裝包（Windows／macOS 共用 ZIP）](https://github.com/nokiyliao/volvo-sensus-projection/releases/download/rc5/Volvo-Sensus-Projection-RC5.zip)

**只需下載這一個 ZIP。** 安裝包已包含 Android Auto+（MA13）、CarPlay+（CP5）和兩份有線初裝指南。選用 Android Auto 時，無須另外下載或更新 MA13。

RC5 為非官方預發行版，Windows 執行測試與實車測試均尚未完成。僅適用於 2019 年起出廠、搭載 Sensus IHU 3.2 的 Volvo，不適用於 Google 內建系統（AAOS）。

- **Android**　MA13 僅供原廠 Android Auto 可正常使用的 S90 測試。有線連接不需要 MA1。
- **iPhone**　請先確認原廠有線 CarPlay 可用。CP5 僅支援有線連接及單一車機韌體版本，版本不符請停止安裝。

## 安裝前

1. 請勿下載 GitHub 自動產生的 `Source code (zip)`。先到 [RC5 發行頁](https://github.com/nokiyliao/volvo-sensus-projection/releases/tag/rc5) 核對安裝包的 SHA-256。相符後完整解壓，依 `README.txt` 比對 `SHA256SUMS.txt` 中的每個檔案。任一不符就停止。
2. 準備空白 USB 隨身碟（MBR、FAT32）。請用安裝精靈製作隨身碟，勿將整包或救援檔複製到 USB，也勿將投影用的 `.vbf` 放在根目錄。
3. 依手機開啟 `Android Auto+ 有線初裝.pdf` 或 `iPhone CarPlay+ 有線初裝.pdf`。在車上操作時請停車、掛 P 檔並保持 12V 供電穩定。

## 從哪一步開始？

- **首次安裝 Homebrew**　從指南第 1 步開始，選「尚未安裝」→「製作第一階段 USB」。依第 2 步在車上安裝 Homebrew 並存檔，再做第二階段。
- **已有 Homebrew**　跳過第一階段，勿降版。從指南第 2 步的存檔操作開始，選 `Homebrew → i → Logs → Save to USB`，只做第二階段。

第二階段請用同一支隨身碟，按「匯入 store.log 確認硬體」。確認為 IHU 3.2 後選「已經安裝」，依指南只勾選對應手機的有線選項，再按「一鍵製作安裝隨身碟」。**第二階段若出現 Gracenote 更新，立即按「取消」並停止安裝。**

## 原始碼與授權

`Resources/Source.zip` 內含兩個投影程式的對應原始碼。Android Auto+ 採 GPL-3.0，CarPlay+ 採 GPL-3.0-or-later。安裝程式、`README.txt` 與離線指南採 MIT。僅 Homebrew 與救援工具採 PolyForm Noncommercial 1.0.0，限非商業使用。詳見 `Resources/Licenses/`。

`Required Notice: Copyright (c) 2026 aaayd (https://github.com/aaayd)`
