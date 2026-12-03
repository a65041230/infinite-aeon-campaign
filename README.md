# Infinite Aeon 防災包群募預熱頁

**線上展示：[infinite-aeon-campaign.vercel.app](https://infinite-aeon-campaign.vercel.app)**

這是一款「放 7 年不用換」防災包的群眾募資預熱頁原型。頁面先說明一般防災包的痛點，再介紹裝備和 4 種方案，最後請訪客留下 Email 等開賣通知。用 Next.js 製作，部署在 Vercel。

![預熱頁首頁：一次準備，七年安心](docs/screenshot.png)

## 解決什麼問題

群募開跑前，要先知道有沒有人想買。預熱頁要做到兩件事：一是讓人一眼看懂賣點，二是收集有興趣的人的 Email，在開賣前先驗證需求。

## 頁面內容

| 區塊 | 內容 |
|---|---|
| 主視覺 | 「一次準備，七年安心」、超早鳥 65 折 |
| 痛點 | 行動電源兩年就壞、瓶裝水喝完就沒了、口糧難吃又會過期 |
| 核心裝備 | 太陽能板、Sawyer Mini 濾水器、5 日份乾燥飯與即食肉類、排泄物處理袋等 |
| 方案 | 城市避難、全能民防、守護者、Apex，共 4 種組合 |
| 行動呼籲 | 留下 Email，拿早鳥折扣 |

畫面採用終端機和戰術介面的風格（黑底、螢光綠、等寬字），讓「防災」看起來是專業裝備，不是一般生活用品。

`src/data/` 放了企劃階段的資料和兩支 Python 小工具：

| 檔案 | 用途 |
|---|---|
| `generate_disaster_kit_report.py` | 用 pandas 和 openpyxl 產生附圖片的「防災包建議清單」Excel |
| `drive_structure_setup.py` | 用 Google Drive API 建立企劃用的資料夾結構（要用自己的 OAuth 憑證，repo 裡沒有附） |
| `防災概念包.json` | 企劃階段和 Gemini 討論視覺風格的對話紀錄（匯出檔） |

## 技術

Next.js 16（App Router）、React 19、TypeScript、Tailwind CSS 4，部署在 Vercel。

## 本機執行

```bash
npm install
npm run dev
```

然後打開 `http://localhost:3000`。

## 限制

- 這是預熱頁的**原型**。Email 表單只做了畫面，沒有接後端，按下送出不會傳出或儲存任何資料。
- 頁面上的裝備、方案和折扣都是企劃階段的構想，不是實際販售的商品。
- `generate_disaster_kit_report.py` 的圖片路徑寫死在作者電腦上，換電腦要先改路徑。

## AI 協助說明

| 部分 | 誰做的 |
|---|---|
| 產品企劃、頁面要講的賣點和方案 | 作者 |
| 頁面程式與 Python 小工具 | 和 AI 程式助理協作完成 |

## 我做的

（留給作者填寫）
