# My Travel Footprint V2

個人旅行足跡互動世界地圖（繁體中文）。

## V2 改善
- 重新設計為 Travel Magazine × Personal Travel Journal 風格。
- 初始只顯示 107 筆旅行目的地，GPS 照片點預設關閉。
- 開啟 GPS 照片點時，依地圖可視範圍與縮放程度進行畫面網格群集，不再建立 20,223 個獨立 Leaflet 標記。
- 保留全部 20,223 筆有效 GPS 原始座標於 `travel-data.json`。
- 保留年份、月份、國家、城市篩選與旅行清單。

## 部署
將 `index.html`、`travel-data.json`、`README.md` 放在 GitHub repository 根目錄。Cloudflare Workers Builds 會依 GitHub commit 自動部署。

## 注意
- GPS 照片點按鈕預設關閉，以減少初始渲染負擔。
- GPS 群集依目前地圖可視範圍彙整；篩選年份／月份後會重新計算。
- 城市代表位置為約略座標，GPS 照片位置來自原始資料。
- 地圖底圖由 OpenStreetMap 提供，Leaflet 與底圖需連線載入。
