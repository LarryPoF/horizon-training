# HORIZON 自主訓練平台 v0.2

## 本機預覽
直接以瀏覽器開啟 `index.html` 即可使用。

## GitHub Pages 部署
1. 登入 GitHub，建立一個新的 Public repository，例如 `horizon-training`。
2. 將 `index.html` 上傳到 repository 根目錄。
3. 進入 Settings → Pages。
4. 在 Build and deployment 選擇 Deploy from a branch。
5. Branch 選 `main`，資料夾選 `/ (root)`，按 Save。
6. 等待部署完成，網址通常為 `https://你的帳號.github.io/horizon-training/`。

## v0.2 已包含
- GeoLab XY 平面座標幾何練習
- 手動輸入座標與點擊網格兩種作答方式
- 2D 平面／3D 透視檢視切換
- 作答後顯示標準點、作答點及平面幾何偏差

## v0.1 原有功能
- 手機優先深色介面
- 基礎課程：角度、三角函數、畢氏定理、比例尺、坡度
- 隨機數值練習與即時解題說明
- 10 題選擇式模擬測驗
- 本機瀏覽器學習紀錄（localStorage）

## 重要限制
這是通用數學與測量基礎的示範版，不是陸軍步訓部正式教材或正式考題。待取得受訓講義後，應依正式課綱校正術語、公式、精度、單位、觀測程序與評分方式。
學習紀錄目前只存在單一瀏覽器/裝置，不會自動同步。


GeoLab 為一般座標幾何教學模擬，不含武器瞄準、射擊解算或彈道預測功能。3D 透視目前只是 XY 平面（Z=0）的視角呈現，XYZ 高程題型尚未實作。
