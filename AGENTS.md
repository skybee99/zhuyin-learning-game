# AGENTS.md

## 專案目標

本儲存庫建立「小學生注音、認字與語音學習遊戲」PWA，主要服務 Apple iPhone 與 Apple iPad 使用者。

## 開發規範

- 使用 HTML、CSS、JavaScript，不引入會增加維護負擔的框架。
- 介面與文字使用繁體中文，注音使用台灣常用注音符號。
- 優先支援 iOS / iPadOS Safari。
- 互動需適合兒童單指觸控：大型按鈕、明確回饋、不依賴 hover。
- 不加入廣告、不加入第三方追蹤、不收集兒童個人資料。
- 學習紀錄只可儲存在本機，例如 localStorage。
- 聲音播放需保留真人錄音檔替換機制；瀏覽器語音合成僅作第一版 fallback。

## PWA 規範

- 必須維護 `manifest.json`。
- 必須維護 Service Worker，支援離線載入核心檔案。
- 更新靜態資源時，請同步考慮 Service Worker cache 版本。

## 專案管理文件

每次功能性修改後，請視需要更新：

- `PLAN.md`
- `PROGRESS.md`
- `DECISIONS.md`
- `TASKS.md`

## 測試

提交前至少執行：

- 靜態檔案存在性與 PWA 設定檢查。
- 若修改 JavaScript，確認主要互動資料可載入且無明顯語法錯誤。

## 2026-11-09 候選版本資料與交付原則

V2.0.0 是待驗證的開發候選。保留舊資料原始位元組，匿名角色資料寫入獨立本機鍵；IndexedDB 用於答題與設施券交易。匯入須先預覽差異、建立並讀回 PRE 快照、經家長確認；本輪套用範圍限進度與本機字庫，券交易及課程僅快照匯出。正式教材缺內頁時維持 WAITING_FOR_SOURCE。真機驗收、CI、發布與歷史公開識別資料狀態均由最終報告分別列示，不可由版本號推定。

<!-- DAVID-DOT-DRIVE-20261127 BEGIN -->
## DOT acceptance evidence

For any DOT-assisted acceptance, archive the report, original evidence and related acceptance data in the project owner's authorized Google Drive. Organize by project and date or run, verify the uploaded files, and link the evidence index in the acceptance handoff. Follow the project's existing access and sensitive-data rules.
<!-- DAVID-DOT-DRIVE-20261127 END -->
