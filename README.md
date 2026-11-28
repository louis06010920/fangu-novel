# fangu-novel

閱讀器 1.3 起使用 [catalog.json](catalog.json) 顯示書庫，手機在「切換書籍」點「重新整理書庫」即可取得最新清單。

## 上架新書

1. 參照 [shoutian.json](shoutian.json) 建立小說 JSON，填入書名、版本、更新日期和完整章節。每章使用固定且唯一的數字 id。
2. 把小說檔放在本 repo，並在 catalog.json 的 books 陣列加入一筆，例如 `{"id":"shanlu","title":"山路","file":"shanlu.json"}`。建議將兩個檔案一起提交到 main。
3. 書籍 id 使用小寫英文字母、數字、底線或連字號，以英文字母或數字開頭。上架後保留同一個 id，手機用它記錄進度。title 要與小說檔一致。file 是相對於 repo 根目錄的路徑，可用子目錄。完結作品可加上 `"finished": true`。

## 更新章節

保留既有章節 id，更新小說檔的完整內容並提高 version。手機選書後會自動檢查，也可點「檢查更新」。單純加章或修稿只需提交小說檔。
