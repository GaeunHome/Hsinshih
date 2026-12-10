# 信實宿舍

[![HTML](https://img.shields.io/badge/HTML-5-E34F26)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6)](https://developer.mozilla.org/docs/Web/CSS)

為中原大學新生提供一個介紹信實宿舍、校園周邊環境和推薦店家的平台，幫助他們更快速地融入大學生活。透過網頁設計和影片內容，提供實用的資訊並營造親切感。

🔗 網站：<https://gaeunhome.github.io/Hsinshih/>

## 網站內容

| 頁面 | 內容 |
|------|------|
| **首頁** | 宿舍主視覺輪播，以及通往各單元的導覽 |
| **宿舍影片介紹** | 自製的宿舍介紹影片與拍攝花絮（YouTube 嵌入），並可點選進入四個公共區域介紹：冰箱區、公共空間、洗衣房、炊膳室，說明位置、使用方式與規定 |
| **周遭環境** | 介紹宿舍所在的新中北校區與知行領航館 |
| **路線** | 從宿舍進入校園的四條路線（體育園區、全人村小門、商學小門、工學小門），每條路線搭配 Google 我的地圖，標出沿途的早午餐店與店家 |
| **成員介紹** | 組員的系級、經歷與負責的部分 |
| **聯繫我們** | 宿舍地址、男女宿舍電話與服務時間，以及問題／建議表單（示意用：收件人是佔位信箱 `abc@gmail.com`，不會真的寄到宿舍） |

## 設計說明

- **純靜態網站**：以 HTML 與 CSS 為主，只有 `404.html` 用一小段 JavaScript 把舊網址導向新檔名、周遭環境頁的「即時公車時刻表」按鈕用 `onclick` 開新視窗；沒有框架與建置流程，直接以 GitHub Pages 發佈。
- **手繪風格**：首頁與標題使用自行設計的插圖素材，並以 `@font-face` 載入蠟筆體字型（`assets/fonts/crayon.*`），營造親切、可愛的感覺。
- **動態效果**：首頁主視覺以 CSS `@keyframes` 做輪播；公共區域圖示與標題加上 hover 放大、搖擺等動畫，增加互動感。
- **樣式分頁管理**：依單元分樣式表，四個公共區域頁面共用 `facility.css`、路線總覽與四個路線頁共用 `line.css`、宿舍影片介紹頁使用 `introduction.css`，其餘頁面使用同名的樣式表（`404.html` 的樣式直接寫在頁面內），維持一致的版面。
- **嵌入外部內容**：影片使用 YouTube 嵌入，路線使用 Google 我的地圖嵌入，不需自行託管大型檔案。

## 本機瀏覽

直接用瀏覽器開啟 `index.html` 即可；或在專案根目錄啟動簡易伺服器：

```bash
python3 -m http.server 8000
```

再開啟 <http://localhost:8000/>。

## 團隊成員

| 角色 | 成員 |
|------|------|
| **網站設計** | 唐伃萱、侯文家、吳彥霖、張貝伃 |
| **影片拍攝暨剪輯** | 侯文家 |
| **影片參與人員** | 唐伃萱、侯文家、吳彥霖、張貝伃、方緯翔 |

### 拍攝器材

- Nikon Z50
- Nikon Z 16-50mm F3.5-6.3

## 技術資訊

| 項目 | 說明 |
|------|------|
| **前端** | HTML, CSS（純靜態網站，少量 JavaScript） |
| **課程** | 多媒體程式設計 (MI234D) |
| **學期** | 110學年度第1學期 |

## 專案結構

```
Hsinshih/
├── index.html                  # 首頁
├── 404.html                    # 找不到頁面（舊網址導向新檔名）
├── pages/                      # 子頁面
│   ├── video_introduction.html # 宿舍影片介紹
│   ├── refrigerator.html       # 冰箱區
│   ├── study_room.html         # 公共空間
│   ├── laundry_room.html       # 洗衣房
│   ├── cooking_room.html       # 炊膳室
│   ├── environment.html        # 周遭環境
│   ├── line.html               # 路線總覽
│   ├── sport_line.html         # 路線：體育園區
│   ├── breakfast_line.html     # 路線：全人村小門
│   ├── business_line.html      # 路線：商學小門
│   ├── ergonomics_line.html    # 路線：工學小門
│   ├── member.html             # 組員介紹
│   └── contact.html            # 聯繫我們
├── assets/
│   ├── css/                    # 樣式表（facility.css 供四個公共區域頁、line.css 供路線總覽與四個路線頁、introduction.css 供影片介紹頁，其餘對應同名頁面）
│   ├── images/                 # 圖片素材
│   └── fonts/                  # 自訂字體（crayon：蠟筆體）
└── README.md
```
