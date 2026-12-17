# AGENTS.md — 1pr-dl-cv-marathon

跨 AI agent（Codex / Claude Code）協作入口。**規範正本為 `CLAUDE.md`，本檔為摘要；兩者衝突時以 `CLAUDE.md` 為準。**

## 1. 專案目的與技術棧

2020-09 ～ 2020-12 完成的「百日馬拉松」ML/DL 課程作業存檔，共 93 本 Jupyter Notebook。
**狀態：ARCHIVED（已完結，不維護）。**

技術棧（依 notebook 內容）：Python / Jupyter、NumPy、Pandas、Matplotlib、scikit-learn、Keras（TF 1.x/2.x 時代舊式 import）、OpenCV。

## 2. 開始前必讀

- `CLAUDE.md` — 封存專案的紅線
- `README.md` — 93 本 notebook 的內容地圖（依主題分五段、含缺號清單），**查「當年學過什麼」看這份即可，不需逐檔開 notebook**

## 3. 常用指令

無。本專案沒有建置、測試、lint、CI（無 `.github/workflows`、無 `requirements.txt`）。

⚠️ 不要嘗試在現代環境執行 notebook：程式碼使用 2020 年 API（如 `keras.utils.multi_gpu_model`，新版已移除），報錯屬預期，不是 bug。

## 4. 程式碼與測試慣例

- 檔名兩套慣例並存（`Day_001_HW.ipynb` 底線補零式、`Day66-Keras_Introduction_HW.ipynb` 連字號主題式），為當年課程原始檔名，**保留原樣**。
- 無測試。

## 5. Git 與變更安全規則

- 動手前先 `git status`；**保留所有既有未提交變更**，不得用 stash / checkout / reset 覆蓋。
- 修改前先開分支（使用者全域規則）。目前分支：`master`。
- 未經使用者明確要求，不 commit、不 push、不開 PR。

## 6. 重要限制與已知陷阱

- **不要**主動修改、重跑、重構或「現代化」任何 notebook — 它們是學習歷程原始紀錄，價值在保留原樣。
- 真要動檔案，僅限使用者明確要求的範圍。

## 7. 交接規範（工作結束時必附）

1. 實際修改的檔案清單（路徑 + 一句話說明）
2. 驗證方式與結果（貼真實指令與輸出；沒驗證就寫「未驗證」）
3. 未完成事項與已知風險
4. 因資訊不足而採用的假設
