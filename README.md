# AQI品質監測

## ver 1 (2026/12/16)

### 功能
- 監測空氣品質指數（AQI）
- 自OpenData網站獲取即時空氣品質數據
- 設計UI

## ver 2 (2026/12/17)

### 更新 AQI 監測 UI 與功能，新增圖表與資料處理

### 更新內容：
- 使用gemini輔助開發
- 調整 `MainWindow.xaml` 視窗屬性與佈局，新增圖表類型選擇、資料欄位選擇區與進度覆蓋層。
- 在 `MainWindow.xaml.cs` 中新增 API 資料讀取邏輯、動態圖表更新與欄位選擇功能。
- 新增 `AQIdata.cs` 定義 AQI 資料模型，支援 JSON 序列化與數值解析。
- 新增 `data.json` 作為本地測試用的 AQI 資料檔案。
