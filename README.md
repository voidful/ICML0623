# ICML 2026 — Agent/機器人 與 AI 安全 論文調查

互動式網頁，彙整 **ICML 2026**（第 43 屆 · 韓國首爾 COEX · 2026/7/6–11）中「Agent／機器人」與「AI 安全」兩大主題的論文，並提供教授 Fit 分析（PhD 申請導向）。資料來源為 **OpenReview** 官方 metadata。

[調查首頁](index.html) · [教授資料頁](professors.html)

## 內容

| 檔案 | 說明 |
|------|------|
| `index.html` | 401 篇相關論文的可搜尋/篩選清單（機器人 86、Agents 120、AI 安全 237；34 篇 Spotlight）。每篇含「🍵 太奶導讀」——以繁體中文白話＋比喻說明論文重點；另有 18 篇深入解析。 |
| `professors.html` | 109 位**美國／歐洲／加拿大大學教授**的 Fit 分析（研究解析、適配、如何提問、英文套辭信、面試備註、來源）。可依領域與地區篩選。 |
| `data.json` | `index.html` 使用的論文資料。 |
| `professors.json` | `professors.html` 使用的教授資料。 |

## 線上瀏覽（GitHub Pages）

推送後於 repo **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`** 啟用。網址：

- 論文清單：`https://<username>.github.io/ICML0623/`
- 教授分析：`https://<username>.github.io/ICML0623/professors.html`

本地檢視：直接用瀏覽器開啟 `index.html` 即可（皆為單一自足 HTML，無需建置）。

## 方法與範圍

- 論文：透過 OpenReview API 以 23 組主題關鍵字系統化檢索、去重、依 `primary_area` 分類，並抽樣與 ICML 官方議程交叉驗證。為主題導向的完整彙整，力求高涵蓋，未必涵蓋每一篇邊緣相關論文。
- 太奶導讀：套用 [voidful/academic-skills](https://github.com/voidful/academic-skills) 的 Paper Reading 風格生成，依標題與 TL;DR，不含論文未提供的數據。
- 教授分析：母體為 401 篇的全部資深/通訊作者（364 位）＋第一作者高機率候選；逐一網路查證，只保留美/歐/加大學教職（排除亞洲機構、業界、博後/學生、其他地區與無法消歧義者）。研究之「未來/招生」方向屬推測；套辭信與提問為範本，投遞前請自行再確認教授招生狀態。

## 授權與致謝

論文標題、作者、Spotlight 標記為 OpenReview 官方原文。導讀與分析為本專案整理，僅供研究參考。

_產生日期：2026-07-01_
