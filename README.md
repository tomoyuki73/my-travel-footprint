# My Travel Footprint

第一版互動式旅行足跡地圖（繁體中文）。

## 檔案
- `index.html`：Leaflet + OpenStreetMap 互動地圖
- `travel-data.json`：107 筆旅行紀錄與有效 GPS 照片座標

## 本版資料範圍
- 旅行清單：107 筆，來源 `旅遊紀錄_2007-2026.xlsx`
- 相簿座標：25,581 筆原始紀錄，其中 20,223 筆具有有效且非 (0,0) GPS 座標
- 未猜測缺少的年月；城市未明或沒有座標的紀錄仍保留在清單中
- 城市代表位置為地圖示意座標，不等於照片拍攝點；照片 GPS 點使用原始 CSV 座標

## 本機預覽
將 `index.html` 和 `travel-data.json` 放在同一資料夾。用本機靜態伺服器或部署至 Cloudflare Pages/Workers 靜態資產即可；直接以 `file://` 開啟時，瀏覽器可能阻擋 JSON 載入。

## 部署
建立獨立 GitHub Repository，將這三個檔案放在 repository 根目錄，再連接 Cloudflare Pages。此版本尚未部署，也不會修改 Seoul-2027-Travel。

