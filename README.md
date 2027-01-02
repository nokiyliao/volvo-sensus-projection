# Volvo Sensus Projection RC6

[下載 Volvo-Sensus-Projection-RC6.zip（Windows／macOS 共用）](https://github.com/nokiyliao/volvo-sensus-projection/releases/download/rc6/Volvo-Sensus-Projection-RC6.zip)

**實驗版，僅供停車測試。** MA25 修正 USB 重複接入通知可能中斷 Android Auto 投影的問題，並限制啟動失敗後的重試次數。已通過離線測試，有線與 MA1 的實車穩定性及自動全螢幕仍待驗證。CP16 在一台 S90 上曾出現有線無畫面，移除 CP16 後原廠 CarPlay 仍反覆重連，原因未明。若原廠連線不穩，請勿安裝。已安裝後若出現黑畫面或反覆重連，請停止測試。

2027-01-02 更新，沿用 RC6 檔名與網址。若先前已下載，請重新下載並解壓至新資料夾，核對 SHA-256 與 MA25 版本後再使用。


**只需下載這一個 ZIP。** 包內含安裝精靈、兩份有線初裝指南、Android Auto+ MA25 與 SensusCarPlay CP16，無須另外下載 App 或 `.vbf`。

| 車上的 Homebrew | 驗證檔案後從哪裡開始？ |
| --- | --- |
| 已有 Homebrew（含 1.6.0） | **保留現有版本，跳過 01**，從「存檔」開始。保持背景服務運作，1.6.0 請勿關閉 `SPAppstoreService.exe`。 |
| 確認尚未安裝 | 做 01 安裝 **Homebrew 1.6.4+local**（沿用 RC5），再存檔、做 02。 |

**只用一種手機也要配對安裝。** Android Auto+ MA25（100／HC）與 SensusCarPlay CP16（122／GX）共用投影控制協定 lease v2，請勿單獨更新或混用新舊版。

## 安裝前先確認

**非官方預發布版，僅供停車測試。** 限 2019 年起出廠、已確認為 Volvo Sensus IHU 3.2 的車輛。S90 僅供實驗，其他車款未經驗證。本次整包通過 macOS 離線驗收，尚未在 Windows 主機或實車驗收這組版本。

先用同一支手機與 USB 資料線試用原廠有線 Android Auto 或 CarPlay。只測試已確認可用的原廠有線功能，本包無法開通其他功能。**原廠僅支援一項功能的車輛，相容性未驗證。** 兩個 App 可能依偵測到的手機互相啟動。若開啟原廠不支援的 App，立即停止測試。

IHU 3.0、3.1、Google 內建系統（AAOS）、硬體或韌體不符、規格不明時，請勿安裝。修改軟體可能造成車機故障，先確認復原方式。車上操作請停車掛 P 檔，保持 12 V 供電穩定。拔下 MA1，斷開其他手機。寫入時勿熄火或拔碟。

## 驗證檔案與準備 USB

1. 對照 [RC6 發行頁](https://github.com/nokiyliao/volvo-sensus-projection/releases/tag/rc6) 的 SHA-256 核對整包 ZIP。請勿下載 GitHub 自動產生的 `Source code (zip)` 來安裝。
2. 相符後完整解壓，依 `README.txt` 逐檔比對 `SHA256SUMS.txt`。缺檔、無法讀取或雜湊不符就停止。
3. 依手機開啟 `Android Auto+ 有線初裝.pdf` 或 `iPhone CarPlay+ 有線初裝.pdf`。準備空白隨身碟（MBR、FAT32）。
4. 在電腦開啟 `開始安裝 Windows.exe` 或 `開始安裝 macOS.app`，用精靈製作隨身碟。勿將整包、救援檔或其他版本手動複製到 USB。

## 01　僅限首次安裝 Homebrew

用精靈製作只含 Homebrew 1.6.4+local 的 01 隨身碟，安全退出後插入車機。**只有這次初裝可接受 Gracenote 更新。** 完成後先別拔碟，熄火鎖車 4～5 分鐘再啟動。

## 存檔　已有 Homebrew 從這裡開始

已有 Homebrew 請插入空白隨身碟，剛完成 01 請沿用原碟。選 `Homebrew → i → Logs → Save to USB`，存好本車的 `store.log` 再拔碟。找不到 Homebrew 或無法存檔就停止，勿重做 01。

## 02　在電腦驗證車機並製作隨身碟

1. **匯入本車的 `store.log`，須明確驗證為 IHU 3.2 才能做 02。** 缺少紀錄、驗證失敗或只有車款與年式推估就停止。
2. 使用乾淨的隨身碟（MBR、FAT32）。製作前不可已有 `apps/` 或 `AAProdigy/` 資料夾，即使是空的也會停止。確認沒有 `AAProdigy/settings.txt`，以免 MA25 自動匯入。核對目標隨身碟後用精靈製作 02。無論使用 Android 或 iPhone，精靈都會寫入兩個 App。
3. **`apps/` 只能有兩個檔案**，MA25 和 CP16 各一個 `.vbf`。確認根目錄沒有 `.vbf`，全碟沒有 `projection-bundle.json` 或設定檔，再安全退出。不符就停止，勿插入車機。

## 02　在車上逐一安裝，保留原有設定

1. 插入隨身碟。**若出現 Gracenote 更新，立即取消並停止安裝。** 遇到 `Replace` 或 `Go back` 也要停止。
2. 選 **`Homebrew → Repositories → Install from USB → apps`**。從這裡逐一安裝，不會套用清單設定。**勿按 `Projection` 或 `Open Installer`。** 無法從 USB 安裝就停止，勿升級或重裝 Homebrew。
3. 先核對車上兩個 App 的安裝狀態與版本，再核對碟上的 MA25（100）和 CP16（122）。兩項都已是目標版本就跳過安裝。若已裝版本較新、無法核對或檢查失敗就停止，勿降版。
4. **先安裝 Android Auto+ MA25（100），成功後再安裝 SensusCarPlay CP16（122）。** 兩項都完成且驗證通過才拔碟，依提示重啟車機。任一項失敗就停止，勿啟動混版。

## 停車測試　先用有線，一次只接一支手機

- **Android**　手動開啟 AA+，解鎖手機，用資料線直連支援投影的 USB 孔並授權。無須 MA1。
- **iPhone**　先開啟 Siri。先別接線，開啟 SensusCarPlay 並開始有線連線。等車機提示後再解鎖、接線並允許連線。

試開地圖、播放音樂，再確認能切回原廠畫面。初測勿開啟無線、熱點或自動啟動。本版未啟用原廠藍牙免持（HFP）自動切換。

CP16 的無線 CarPlay 與儀表地圖功能仍在測試。請先確認原廠有線投影穩定，再依指南測試有線連線。

## 何時停止

任一項安裝或驗證失敗、出現黑畫面或音訊異常，立即停止。勿在車上回退版本、反覆安裝或自行套用救援檔。救援檔 FZ 僅涵蓋 Homebrew FY（`0x000000C1`），無法移除或還原投影 App。最壞情況可能需要 Volvo 經銷商以 VIDA 重灌車機軟體。

## 原始碼與授權

- `Resources/Source.zip` 含 Android Auto+（GPL-3.0）、SensusCarPlay（GPL-3.0-or-later）及共用程式碼的對應原始碼。建置與修改說明見 `SOURCE-NOTES.txt` 及各專案的 `MODIFIED.txt`。
- `Resources/Installer-Source.zip` 提供安裝精靈原始碼，`Resources/Guide-Source.zip` 提供離線指南原稿。安裝精靈、`README.txt` 與兩份 PDF 指南採 MIT 授權。
- 僅 Homebrew 與救援工具採 PolyForm Noncommercial 1.0.0，限非商業使用。授權全文及第三方聲明見 `Resources/Licenses/`。

`Required Notice: Copyright (c) 2026 aaayd (https://github.com/aaayd)`

GitHub 自動產生的原始碼壓縮檔僅含發行倉庫。投影原始碼中的 `private` 表示建置來源，不影響 GPL 授予的權利。CarPlay 的歷史說明保留供查考，請以包內 `SOURCE-NOTES.txt` 與 `MODIFIED.txt` 為準。
