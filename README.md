# U-Turn 羽你輪轉 官網

U-Turn 羽你輪轉 iOS App 的官方網站、隱私權政策與支援頁面，透過 GitHub Pages 發布：
<https://milk88084.github.io/uturn/>

| 檔案 | 說明 |
|---|---|
| `index.html` | 首頁 |
| `privacy.html` | 隱私權政策（App Store Connect 的隱私權政策網址） |
| `support.html` | 常見問題與聯絡方式（App Store Connect 的支援網址） |
| `assets/` | 樣式、圖示、App 畫面截圖 |

- 純靜態 HTML/CSS，沒有建置步驟，也不載入任何外部資源（字型、CDN、分析工具都沒有）。
- 修改隱私權政策時，記得一併更新頁面上的「最後更新」日期。
- 截圖裡的球友都是虛構的示範資料。

本機預覽：

```bash
python -m http.server 8000
# 開 http://localhost:8000
```
