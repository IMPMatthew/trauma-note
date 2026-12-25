# 外傷病歷助手

以繁體中文介面記錄模擬外傷案例，產生英文病史、理學檢查、ICD-10 代碼、中文診斷證明及檢傷內容草稿。「複製病歷」包含前四項，檢傷內容請單獨複製。**僅供測試**，請勿輸入可識別病人的資訊。所有輸出均須由醫療專業人員核對。

## 在新裝置開始

只要瀏覽器即可執行。若要開發，請安裝 Git 和文字編輯器，並使用有儲存庫寫入權限的 GitHub 帳號。先用 `git --version` 確認 Git 可用。macOS 若出現 invalid active developer path，可執行 `xcode-select --install` 安裝命令列工具。

```sh
git clone https://github.com/IMPMatthew/trauma-note.git
cd trauma-note
git status -sb
```

用編輯器或 Codex 開啟整個資料夾。直接在瀏覽器開啟 [index.html](index.html)，儲存變更後重新整理即可。無需安裝套件、建置或設定金鑰。若需測試 localhost 且已安裝 Python 3，在專案根目錄執行以下指令。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

開啟 [本機預覽](http://127.0.0.1:8000/)，完成後按 Ctrl+C 停止。

## 跨裝置接續

GitHub 同步程式碼和文件。表單資料只在目前頁面使用，重新整理會清空。請勿將案例資料、剪貼簿內容或含個資的截圖提交至 GitHub。

1. 每次開始先執行 `git status -sb`。若有未提交變更，先確認並保存，避免覆蓋。工作目錄乾淨時執行 `git pull --ff-only`，再讀 [開發規則](AGENTS.md) 和 [進度](PROGRESS.md)。
2. 新任務可從最新 main 執行 `git switch -c feature/map-layout`。請依任務更換範例分支名。
3. 換裝置前，完成下方測試並更新 PROGRESS.md，寫明尚未完成的項目。在開發分支執行以下範例，只加入本次相關檔案。

```sh
git add index.html PROGRESS.md
git diff --cached
git commit -m "調整傷勢標記版面並記錄測試結果"
git push -u origin HEAD
```

4. 在另一台裝置進入已複製的專案，確認工作目錄乾淨，再執行以下指令。若分支已合併，改切換至 main。

```sh
git fetch origin
git switch feature/map-layout
git pull --ff-only
git log -1 --oneline
```

確認最新提交與上一台一致後繼續。若無法快轉，先比較兩端提交，保留各自的修改。未推送的提交、暫存變更和本機對話不會隨分支同步。

## 網站架構

[index.html](index.html) 包含 HTML、CSS、SVG 圖形與原生 JavaScript，無後端或資料庫。頁面的內容安全政策禁止對外連線。以下函式可作為修改入口。

| 區域 | 程式入口 | 負責內容 |
| --- | --- | --- |
| 機轉與症狀 | drawFields、syncTime、syncRegion | 動態欄位、時間、部位與症狀連動 |
| 傷勢標記 | bodyMap、faceMap、digitMap、locate | 身體與局部圖、點位辨識 |
| 傷勢清單 | openEditor、renderInjuries、romParts | 編輯傷勢與關節活動度（ROM） |
| 草稿 | historyText、examText、diagnose、certificateText、certificateWithSymptoms、mechanismInChinese、triageText | 各段文字與代碼 |
| 輸出與清除 | sections、updateOutput、copyTextValue、resetCase | 更新預覽、複製及重設 |

## 手動回歸測試

目前沒有自動化測試套件。使用模擬案例，在桌面與手機寬度各走一次，記錄瀏覽器、結果及未測項目。

| 操作 | 預期結果 |
| --- | --- |
| 選擇機轉、時間及部位，再勾選症狀 | 欄位隨選項變化，病史反映輸入 |
| 只記錄左臉頰挫傷，再複製 ICD-10 與病歷 | 清單和兩種複製結果只有 S0093XA 一碼，中文傷勢仍為左臉頰挫傷。清空後單獨補入 S0083XA 則保留該碼 |
| 選擇機車駕駛、對方機車，輸入 14:30 並標記左臉頰擦傷，頭部不勾選 | 檢傷顯示「14:30發生車禍，機車駕駛，對方為機車，左臉頰擦挫傷。」僅 ICD-10 額外列出 S0093XA，其他草稿不自行加入頭部挫傷 |
| 輸入今天早上，再勾選剛剛。切換為自摔或自撞，刪除最後一處臉部傷勢 | 檢傷先顯示「今天早上發生車禍」，再顯示「剛剛發生車禍」。自摔及自撞不加「對方為」。沒有其他來源時，頭部挫傷候選碼消失 |
| 勾選頭部、ILOC、Dizziness，新增左膝挫傷及頭部挫傷 | 診斷書顯示「頭部、左膝挫傷；頭暈。」檢傷內容在傷勢後列「意識喪失、頭暈。」 |
| 再勾選 Vomit，分別複製診斷書和病歷，接著取消 Dizziness 及 Vomit | 兩種複製的診斷書均以「頭暈、嘔吐。」結尾。取消後只剩傷勢，檢傷仍列意識喪失 |
| 分別複製檢傷內容與病歷，再取消勾選頭部 | 檢傷文字只出現在單獨複製的內容。取消後頭部症狀清除，手動標記的頭部挫傷仍保留 |
| 分別切換過敏史及過去病史的否認選項 | 兩者互不影響 |
| 滑過正背面、左右側臉，再點擊或移出 | 整區變色，點擊部位與提示相符，移出後還原 |
| 在 ROM 模式點選正背面各關節圓圈靠近邊緣處 | 標記對應側別及關節 |
| 標記兩處不同側別的傷勢，修改一處再刪除另一處 | 圖上標記、清單數量、輸出部位及側別一致 |
| 比較未標記 ROM 與標記關節活動受限的草稿 | 核對預設正常提示，確認受限關節出現在病史及檢查 |
| 個別複製及移除代碼，再複製整份病歷至空白文字檔 | 代碼複製不帶說明，移除項目不再出現，非空段落以空行分隔，中文證明以句號結尾 |
| 限制剪貼簿權限再複製 | 若自動複製失敗，可手動複製 |
| 先取消清空，再確認清空 | 取消保留原資料，確認後表單、標記、代碼及草稿重設 |
