# KOReader 倉頡／速成繁體中文鍵盤（增強版）

專為 **KOReader**（已於 **Kindle Paperwhite 3** 實機測試）改良的倉頡／速成繁體中文輸入法鍵盤，貼合香港與台灣用家的日常打字習慣。

## 主要特色

* **相容倉頡三代與五代**：支援常見三五代異碼字（如 `作`、`昨`、`面`、`非`、`屬`）。

* **純繁體字庫＋粵語常用字**：以 Big5-HKSCS 過濾移除簡體專用字，保留香港常用字（`佢`、`嘅`、`喺`、`咗`、`啲`、`嚟` 等），共收錄 **16,251 個字碼**。

* **預設繁體＋單次繁轉簡切換**：左下角 `繁`／`簡` 鍵可即時切換繁體／簡體輸出；每次重啟 KOReader 都會自動回復預設 `繁`。

* **內建速成模式（永久記憶）**：於 KOReader 鍵盤設定子選單開啟「Quick mode (速成模式)」，改用頭尾兩碼配對並永久記憶設定。

* **`重`（`Z`）鍵雙重功能**：

  * **首碼輸入 `Z`**：支援 75 個標準 `Z` 標點符號碼（`ZXAA`–`ZXCY`）；速成模式亦可直接打 `重木`（`ZD`）等叫出標點。

  * **第 2 碼起輸入 `Z`**：自動視為 `*` 萬用字元（例如打 `人重尸` 搵出 `佢`），毋須切換符號層。

* **常用字優先＋輕量頻率記憶**：優先顯示常用字，並記住你常選的多候選字（上限 400 字／約 10–15 KB），對舊款 Kindle 幾乎無負擔。

* **候選字翻頁**：候選超過 9 個字時，按 `←`／`→` 即可翻頁，`1`–`9` 選取當前頁的字。

## 安裝方式

1. [點擊下載 ui.zip](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fkitty-lab-creator%2Fkoreader_cangjiekeyboard%2Fraw%2Fmain%2Fui.zip)。

2. 解壓 `ui.zip` 後，在 Kindle 內的 KOReader 資料夾找到 `/frontend/ui` 資料夾，並按照以下目錄結構，將這 5 個檔案放入對應位置，完成後重啟 KOReader：

```
/frontend/ui/
├── data/
│   └── keyboardlayouts/
│       ├── cj_data.lua          # 倉頡字庫與拆碼資料
│       ├── cj_keyboard.lua      # 鍵盤佈局定義
│       └── new_cangjie_ime.lua  # 輸入法核心邏輯
├── widget/
│   └── virtualkeyboard.lua      # 修改後的虛擬鍵盤檔案
└── language.lua                 # 語言設定檔



```

> **⚠️ 注意事項：**
> 由於 `virtualkeyboard.lua` 和 `language.lua` 是 KOReader 的原生系統檔案，強烈建議在覆蓋前，先將原機內的這兩個檔案備份到電腦中。若遇到不可預期的問題，隨時可以替換還原。（若 KOReader 日後更新，這兩個檔案可能需要重新放入。）

## 使用小貼士

* **建議開啟鍵盤粗體顯示**：於 KOReader 鍵盤設定開啟「粗體顯示」，可減少 E-ink 局部刷新時幼線殘影或缺劃。

* **常用 `Z` 標點碼速查**（倉頡／速成）：

  * 全形空格：`ZXAA`

  * 逗號 `，`：`ZXAB`

  * 頓號 `、`：`ZXAC`

  * 句號 `。`：`ZXAD`（速成：`ZD`）

  * 問號 `？`：`ZXAI`（速成：`ZI`）

  * 感嘆號 `！`：`ZXAJ`（速成：`ZJ`）

  * 引號 `「`／`」`：`ZXCD`／`ZXCE`（速成：`ZD`／`ZE`）

* **重設頻率記憶**：若想清空選字記憶，在 KOReader 設定檔中刪除 `keyboard_cangjie_settings` 內的 `freq_map` 即可。

## 致謝與開源授權

本專案採用 **AGPL-3.0** 授權，基於以下開源專案修改與整合：

* **KOReader 與原版倉頡鍵盤基礎**：[PP002/koreader](https://github.com/PP002/koreader/releases)（參考文章：[sspai.com/post/113712](https://sspai.com/post/113712)）— **AGPL-3.0**

* **倉頡三代補完碼表**：[kennethso168/rime-cangjie3-extension](https://github.com/kennethso168/rime-cangjie3-extension/blob/master/cangjie5.cj3ext.dict.yaml) — **LGPLv3**

* **繁轉簡對照表**：[OpenCC `TSCharacters.txt`](https://gitlab.wikimedia.org/toolforge-repos/zhconv-report/-/blob/main/data/opencc/TSCharacters.txt?ref_type=heads) — **Apache-2.0**