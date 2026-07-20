# Markdown → PDF 工具

純前端、單檔、可離線的 Markdown 轉 PDF 小工具。開啟 `index.html` 即可使用，不需安裝、不需伺服器。

## 功能

- **即時預覽**：左邊編輯 Markdown，右邊即時渲染。
- **字體選擇**：中文字體（黑體／宋體／楷體／圓體）、英文字體、等寬字體可分別挑選。
- **顏色主題**：GitHub 亮色、紙張米色、Solarized、護眼綠、GitHub 暗色、Nord。
- **軟換行**：可切換「單行換行即斷行」或標準 Markdown 行為。
- **語法highlight**：程式碼區塊依語言上色（JS/TS、Python、Bash、SQL、CSS、JSON、HTML/XML、C 家族…）。
- **LaTeX 數學式**：支援 `$...$`、`$$...$$`、`\(...\)`、`\[...\]`（由 MathJax 渲染）。
- **圖片內嵌**：按鈕插入、直接貼上、或拖曳圖片，會轉成 base64 內嵌。
- **頁首/頁尾**：可加頁碼與日期。
- **紙張大小**：A4／Letter／A5／A3。

## 使用方式

1. 用瀏覽器（建議 Chrome／Edge）開啟 `index.html`。
2. 在左側貼上或輸入 Markdown，或按「開啟 .md」載入檔案。
3. 調整字體、主題、選項。
4. 選一種方式輸出 PDF。

## 兩種輸出方式

| | 列印另存 PDF | 下載 PDF |
|---|---|---|
| 方式 | 瀏覽器列印對話框 → 另存為 PDF | 一鍵直接下載檔案 |
| 中文字體 | 用系統字，檔案小 | 內嵌字型 |
| 滿版底色＋頁碼 | 二擇一 | 兩者兼得、無白邊 |
| 程式碼等寬 | 是 | 是（JetBrains Mono） |
| Emoji | 瀏覽器渲染彩色 emoji | 自動換成字型內符號 |
| 需要網路 | 否（純離線） | 是（首次載入字型與程式庫） |

### 輸出注意事項

- **暗色／有色主題**用「列印另存 PDF」時，請在列印設定中開啟 **背景圖形 / Background graphics**，底色才會印出。
- **列印另存 PDF**：勾選「頁首/頁尾」會改為頁緣留白以放置頁碼（滿版與頁碼無法同時）。
- **下載 PDF**：需連網從 CDN 載入 pdfmake 與字型（首次約數 MB，之後由瀏覽器快取）；行內數學式會另起一行，展示公式則正常置中。

## 相依（僅「下載 PDF」與數學式需要，皆從 CDN 載入）

- [pdfmake](https://github.com/bpampuch/pdfmake) — 產生可選取文字的 PDF
- [Noto Sans CJK TC](https://github.com/googlefonts/noto-cjk) — 內嵌中文字型
- [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) — 內嵌等寬字型
- [MathJax](https://www.mathjax.org/) — LaTeX 數學式

> 若某個字型 CDN 網址失效，可在 `index.html` 頂部的 `FONT_REG` / `FONT_BOLD` / `FONT_MONO` 常數改成其他可存取的字型網址。

## 技術說明

- 單一 `index.html`，內含自製的 Markdown 解析器與語法highlighter，預覽與列印完全離線。
- 「下載 PDF」把已渲染的畫面（含主題色、highlight、表格、圖片、數學式 SVG）轉成 pdfmake 文件，產生文字可選取的 PDF。

## 授權

自由使用。
