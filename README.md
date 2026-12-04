# 搞什麼東東？2026台東博覽會民間參與行動紀實　線上翻頁書

把《搞什麼東東？TAITUNG WHAT'S UP》民參計畫行動紀實的電子版 PDF
轉成可以在網頁上翻閱的電子書。

網頁程式與《vuvu好食》《料理快報》相同（StPageFlip 左右翻），詳細步驟見
`C:\Users\93101\Desktop\人社中心\電子書\與山林對話\PDF轉翻頁電子書流程.md`。
這本跟其他本不一樣的地方是 **PDF 是「跨頁」匯出**，轉檔腳本會自動切半（見下方）。

---

## 目前狀態

| | |
|---|---|
| 已完成 | 封面＋內頁 138 頁＋封底，共 140 頁轉圖 |
| 網站檔案 | `docs/` 資料夾（整個複製走就能用） |
| 線上網址 | `https://whatsup.slife-taitung.com/`（GitHub Pages＋公司網域，HTTPS；舊網址 `slifetaitung.github.io/taitung-whats-up/` 會自動轉過來） |
| 網址設定 | Squarespace DNS 的 CNAME `whatsup` → `slifetaitung.github.io`；`docs/CNAME` 是 GitHub 自動建的，**不能刪**，本機推送前先 `git pull` |
| 尚未完成 | 真手機測試（若已測完請刪除此列） |

## PDF 檢查結果

| 項目 | 結果 | 處理 |
|---|---|---|
| 頁數 | PDF 71 頁：第 1 頁封面、第 71 頁封底是**單頁**；第 2–70 頁是 **69 個跨頁** | 跨頁沿中線切半 → 1＋138＋1 = **140 頁（偶數）**，不用補空白頁 |
| 頁面尺寸 | 單頁 190×260mm（與《Zoom in Taitung》相同） | 轉出 1462×2000px |
| 出血 | 電子版，無出血（TrimBox＝MediaBox） | 不用裁 |
| 色彩 | 影像全為 ICC（RGB） | 腳本仍開色彩管理 |
| 圖片品質 | 照片＋文字、無紙紋 | WebP 用 q82（每頁約 220KB；q90 約 330KB） |

## 跟其他本不同：手機直向也是雙頁（2026-11-24）

讀者希望手機上也能看到雙頁展開，所以這本**預設一律雙頁**（不看螢幕寬度），
工具列多一顆「單頁／雙頁」切換鈕，選擇會記在瀏覽器裡。

| 情境 | 預設 | 每頁寬 |
|---|---|---|
| 桌機 | 雙頁 | 視 iframe 寬度 |
| 手機橫向（Sites 內約 672px） | 雙頁 | 約 328px |
| 手機直向（約 390px） | **雙頁** | **約 187px**，字看不清楚，要雙擊放大 |

- 雙擊放大會放大「點到的那一頁」（左頁或右頁）
- 程式在 `docs/js/book.js` 的 `LAYOUT_KEY` 段落；想改回「手機直向單頁」，
  把 `fit()` 裡的 `const useSpread = spread;` 改回寬度門檻判斷即可（見 git 歷史）

## 轉檔（一個指令）

在本資料夾底下執行：

```
python tools/pdf2book.py "來源.pdf" docs/pages/minsan2026 "搞什麼東東？2026台東博覽會民間參與行動紀實"
```

`tools/pdf2book.py` 是《vuvu好食》那支再加上「跨頁自動切半」
（做法同 `人社中心\電子書\tools\split_render.py`）：頁面寬 > 高就沿正中線切成兩頁，
單頁原樣輸出，所以單頁版、跨頁版、混用的 PDF 都能直接轉。

## 本機預覽

```
cd docs
python -m http.server 8768
```

瀏覽器打開 <http://localhost:8768/>。

## 檔案結構

```
東博民參紀實/
├── README.md
├── tools/
│   └── pdf2book.py          ← PDF 轉圖（含跨頁切半）+ 產生頁序清單
└── docs/                    ← 網站本體
    ├── index.html
    ├── css/book.css
    ├── js/book.js
    ├── vendor/              ← 翻頁函式庫 StPageFlip（自行託管，不要改成 CDN）
    └── pages/minsan2026/    ← 140 頁 × 2 種圖 + manifest.json
```
