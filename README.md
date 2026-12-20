# Sham Tseng Bus & Weather Dashboard / 深井巴士天氣 Dashboard

A glanceable living-room dashboard for people about to head out from Sham Tseng, Hong Kong. Designed to run full-screen on an old iPad mini 2 (iOS 12 Safari) in landscape, 1024×768, one screen, no scrolling.

一個放喺廳、出門口之前望一眼就知點走嘅 dashboard，專為深井居民而設。設計俾舊 iPad mini 2（iOS 12 Safari）橫放全屏顯示，1024×768 一屏睇晒，唔使碌。

## What it shows / 顯示內容

- **Bus ETAs / 巴士到站時間** — next three buses with minutes and clock times / 之後三班車，分鐘加實際時間
  - 海韻花園站 / 碧堤半島站：52X, 234A, 234B, 952, A38
  - `lido/` version for 麗都花園 neighbours / 版俾麗都花園鄰居：深井村站 both directions / 來回兩個方向，same routes / 路線一樣
- **Weather / 天氣** — current temperature, short forecast, and outing tips (umbrella? thick coat? wind?) from the Hong Kong Observatory / 現時氣溫、簡短預測，同出門提示（使唔使帶遮？著唔著厚外套？大唔大風？），數據來自香港天文台
- **Driving traffic / 揸車塞車情況** — a hand-drawn schematic from Sham Tseng to Tuen Mun, Tsuen Wan, Tsing Yi, Sha Tin, Lai Chi Kok, Mong Kok, Wong Tai Sin and Tsim Sha Tsui, coloured green/yellow/red by live road speeds with approximate driving minutes. Each destination maps to a trunk road (Route 9 / 5 / 7 / 3), so a coloured segment shows which trunk road is congested. / 手繪示意圖，由深井去屯門、荃灣、青衣、沙田、荔枝角、旺角、黃大仙、尖沙咀，用運輸署實時車速上色（綠暢順、黃緩慢、紅擠塞）加大約揸車分鐘。每個目的地對應一條幹線（9 號 / 5 號 / 7 號 / 3 號），邊段變色就知邊條幹線塞緊。

## Details / 技術細節

- Plain ES5 JavaScript, single HTML file, no build step, no API keys / 純 ES5 JavaScript，單一 HTML 檔案，唔使 build，唔使 API key
- Data: KMB/LWB and Citybus open ETA APIs, HKO open weather data, Transport Department road detector speeds / 數據來源：九巴／龍運同城巴開放到站 API、天文台開放天氣數據、運輸署路面車速偵測器
- Refresh: buses every 30 s, traffic every 3 min, weather every 10 min / 更新頻率：巴士每 30 秒、車速每 3 分鐘、天氣每 10 分鐘
- Theme: white by day, dark at night, switching automatically at Hong Kong sunrise/sunset, with a manual 自動 / 淺色 / 深色 toggle / 主題：日頭白底、夜晚黑底，跟香港日出日落自動切換，右上角有手動切換掣
- Hidden Folks-inspired hand-drawn style to match a white iPad bezel / Hidden Folks 風格手繪線條，襯白色邊框嘅 iPad

## Usage / 使用方法

Open the GitHub Pages link on a tablet, add it to the Home Screen for full-screen, set Auto-Lock to Never, and keep it plugged in.

用平板開 GitHub Pages 條 link，加去主畫面全屏顯示，設定自動鎖定做「永不」，長插電源就得。
