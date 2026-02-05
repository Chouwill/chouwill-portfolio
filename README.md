# chouwill-portfolio

個人作品集網站 - 使用 Vue 3 + Tailwind CSS 開發

## 專案簡介

這是一個個人作品集網站，展示我的專案作品、技能專長、工作經驗等資訊。

## 技術棧

- Vue 3
- Vue Router
- Tailwind CSS
- Feather Icons

## 開發

```bash
# 安裝依賴
npm install

# 啟動開發伺服器
npm run serve

# 建置生產版本
npm run build

# 部署到 GitHub Pages
npm run deploy
```

## GitHub Pages 部署

網站已設定為可部署到 GitHub Pages：

1. 執行部署腳本：
   ```bash
   npm run deploy
   ```

2. 或手動部署：
   ```bash
   npm run build
   cd dist
   git init
   git add -A
   git commit -m 'deploy'
   git push -f git@github.com:Chouwill/chouwill-portfolio.git master:gh-pages
   ```

3. 在 GitHub 儲存庫設定中啟用 GitHub Pages：
   - 前往 Settings > Pages
   - Source 選擇 `gh-pages` 分支
   - 網站將在 `https://chouwill.github.io/chouwill-portfolio/` 上線

## 專案結構

```
src/
├── components/     # Vue 組件
├── views/          # 頁面視圖
├── router/         # 路由設定
├── data/           # 資料檔案
└── assets/         # 靜態資源
```

## License

MIT
