# Markdown → PDF 工具

純前端、單檔、可離線的 Markdown 轉 PDF 小工具。開啟 `index.html` 即可使用，不需安裝、不需伺服器。

## 功能

- **即時預覽**：左邊編輯 Markdown，右邊即時渲染。
- **字體選擇**：中文（黑體／宋體／楷體 2 款／圓體）、英文（5 種）、等寬（5 種）可分別挑選；**兩種輸出方式共用同一份字型清單**，選單上的每個選項在「列印另存 PDF」與「下載 PDF」都有效。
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
| 中文字體 | 預設用系統同類字（檔案小）；勾「中文網頁字型」即改用與下載 PDF 相同的字型檔 | 內嵌選定的字型 |
| 英文／等寬字體 | 網頁字型，與下載 PDF 相同 | 內嵌選定的字型 |
| 頁碼 | 可 | 可 |
| 底色滿版到紙張邊緣 | 否，頁緣為白 | 是 |
| Emoji | 瀏覽器渲染彩色 emoji | 自動換成字型內符號 |
| 需要網路 | 否（純離線） | 是（首次載入字型與程式庫） |

### 輸出注意事項

- **暗色／有色主題**用「列印另存 PDF」時，請在列印設定中開啟 **背景圖形 / Background graphics**，底色才會印出。
- **要底色鋪滿到紙張邊緣**（頁緣不留白），請用「下載 PDF」。瀏覽器列印無法把背景畫進 `@page` 的頁緣邊距區，若把邊距設為 0 又會讓第二頁起的文字貼近頁頂，因此列印路徑固定保留 18mm 邊距。
- **下載 PDF**：需連網從 CDN 載入 pdfmake 與字型（首次約數 MB，之後由瀏覽器快取）；行內數學式會另起一行，展示公式則正常置中。

## 相依（僅「下載 PDF」與數學式需要，皆從 CDN 載入）

- [pdfmake](https://github.com/bpampuch/pdfmake) — 產生可選取文字的 PDF
- [MathJax](https://www.mathjax.org/) — LaTeX 數學式

### 字型清單

`index.html` 裡的 `FONTS` 表是唯一的字型來源，同時餵給 CSS `@font-face`（預覽／列印）與 pdfmake（下載 PDF），所以三種輸出長得一樣。

| 類別 | 選項 | 檔案 |
|---|---|---|
| 中文 | 黑體 | [Noto Sans TC](https://github.com/googlefonts/noto-cjk)（含粗體，約 11 MB） |
| 中文 | 宋體 | [Noto Serif TC](https://github.com/googlefonts/noto-cjk)（含粗體，約 16 MB） |
| 中文 | 楷體 | [霞鶩文楷 LXGW WenKai TC](https://github.com/lxgw/LxgwWenkaiTC)（約 13 MB，不另載粗體） |
| 中文 | 楷體 | [芫荽 Iansui](https://github.com/ButTaiwan/iansui)（約 9 MB，單一字重，源自全字庫正楷體） |
| 中文 | 圓體 | [jf open 粉圓](https://github.com/justfont/open-huninn-font)（約 5 MB，單一字重） |
| 英文 | 跟隨中文字體／Lato／PT Serif／Crimson Text／IBM Plex Serif | Google Fonts 靜態 TTF（各 &lt;1 MB，含粗體與斜體） |
| 等寬 | JetBrains Mono／Fira Code／IBM Plex Mono／Cousine／Space Mono | 各 &lt;1 MB，含粗體與斜體（Fira Code 本身無斜體，斜體以正體呈現） |

> 只會下載目前選到的字型，並在同一次瀏覽階段快取。中文字型檔大，預覽預設先用本機同類字型（正黑、蘋方、標楷…），要完全所見即所得再勾「中文網頁字型」。
>
> pdfmake 只能吃 `.ttf` / `.otf`（不能用 woff2），因此表中一律使用靜態字重檔；若某個 CDN 網址失效，改 `FONTS` 表裡的網址即可。

## 技術說明

- 單一 `index.html`，內含自製的 Markdown 解析器與語法highlighter，預覽與列印完全離線。
- 「下載 PDF」把已渲染的畫面（含主題色、highlight、表格、圖片、數學式 SVG）轉成 pdfmake 文件，產生文字可選取的 PDF。

## 授權

自由使用。
