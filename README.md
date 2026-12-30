# Volvo Sensus Projection

[下載 RC4 安裝包 ZIP](https://github.com/nokiyliao/volvo-sensus-projection/releases/download/rc4/Volvo-Sensus-Projection-RC4.zip) · [Android Auto 單頁指南](https://github.com/nokiyliao/volvo-sensus-projection/releases/download/rc4/Android-Auto-Guide.pdf) · [iPhone CarPlay 單頁指南](https://github.com/nokiyliao/volvo-sensus-projection/releases/download/rc4/iPhone-CarPlay-Guide.pdf) · [SHA-256 校驗檔](https://github.com/nokiyliao/volvo-sensus-projection/releases/download/rc4/Volvo-Sensus-Projection-RC4.zip.sha256)

**RC4 為非官方預發行版。Windows 與實車測試均尚未完成。**

僅適用於 2019 年起出廠、搭載 Sensus IHU 3.2 的 Volvo。Android Auto+ 預設使用有線連線。CarPlay+（cp5）僅支援單一車機韌體，且只支援有線連線。請先確認原廠有線 CarPlay 可正常使用。

## 安裝前

1. 請下載上方安裝包，勿用 GitHub 自動產生的 `Source code (zip)`。核對 ZIP 的 SHA-256 後完整解壓，再依 `SHA256SUMS.txt` 逐檔驗證。任一不符就停止。
2. 準備 MBR、FAT32 格式的 USB 隨身碟。勿將整包或救援檔複製到 USB，也勿將投影用 `.vbf` 放在根目錄。
3. 依手機選讀單頁指南。首次安裝 Homebrew 先做 01，再做 02。已有 Homebrew 只做 02，勿降版。

## 原始碼與授權

RC4 沿用 RC3 的兩個投影程式，因此 `Resources/Source.zip` 的說明仍標示 RC3。

Android Auto+ 採 GPL-3.0，CarPlay+ 採 GPL-3.0-or-later。安裝程式、`README.txt` 與離線指南採 MIT。僅 Homebrew 與救援工具採 PolyForm Noncommercial 1.0.0，限非商業使用。詳見 `Resources/Licenses/`。

`Required Notice: Copyright (c) 2026 aaayd (https://github.com/aaayd)`
