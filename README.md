# 我的網站專案

基於 Vue 3 + Vite 構建的現代化響應式網站，採用 SCSS 進行樣式管理。

## 🚀 快速開始

### 環境需求

- Node.js 16.0 或更高版本
- npm 或 yarn 套件管理器

### 安裝與啟動

```bash
# 安裝專案依賴
npm run 安裝套件

# macOS 如遇權限問題
npm run 安裝套件mac

# 啟動開發伺服器
npm run dev

# 建置生產版本
npm run build

# 預覽生產版本
npm run preview
```

開發伺服器將在 http://localhost:5173/ 啟動

## 📁 專案結構

```
src/
├── components/           # 可重用元件
│   ├── HeaderComponent.vue    # 網站標題與導航
│   └── FooterComponent.vue    # 網站頁尾
├── views/               # 頁面級元件
│   ├── HomeView.vue          # 首頁
│   └── AboutView.vue         # 關於我們
├── router/              # 路由配置
│   └── index.js             # 路由定義
├── styles/              # 樣式檔案
│   ├── variables.scss       # SCSS 變數
│   └── main.scss           # 全域樣式
├── App.vue             # 根元件
└── main.js             # 應用程式入口
```

## 🎨 開發規範

### Vue 元件開發

#### 命名規範
- **元件檔案**: 使用 PascalCase，如 `HeaderComponent.vue`
- **頁面元件**: 使用 PascalCase + View 後綴，如 `HomeView.vue`
- **元件 name 屬性**: 與檔案名稱一致

```vue
<script>
export default {
  name: 'HeaderComponent',  // 與檔案名一致
  // ...
}
</script>
```

#### 元件結構順序
1. `<template>` - HTML 模板
2. `<script>` - JavaScript 邏輯
3. `<style>` - 樣式定義

```vue
<template>
  <!-- HTML 模板 -->
</template>

<script>
export default {
  name: 'ComponentName',
  // 元件選項
}
</script>

<style lang="scss" scoped>
@import '../styles/variables.scss';
// 元件樣式
</style>
```

### 樣式開發規範

#### SCSS 變數使用
- 所有顏色、間距、斷點都定義在 `src/styles/variables.scss`
- 元件樣式必須引入變數檔案：`@import '../styles/variables.scss'`

#### 色彩系統
```scss
$primary-color: #646cff;      // 主要色彩
$secondary-color: #535bf2;    // 次要色彩
$background-color: #242424;   // 背景色
$text-color: #ffffff;         // 文字色
```

#### 響應式斷點
```scss
$mobile: 768px;    // 手機版
$tablet: 1024px;   // 平板
$desktop: 1200px;  // 桌面版
```

#### 間距系統
```scss
$spacing-xs: 0.25rem;  // 4px
$spacing-sm: 0.5rem;   // 8px
$spacing-md: 1rem;     // 16px
$spacing-lg: 1.5rem;   // 24px
$spacing-xl: 2rem;     // 32px
```

### 路由開發

#### 新增頁面流程
1. 在 `src/views/` 建立新的 Vue 元件
2. 在 `src/router/index.js` 新增路由定義
3. 在導航元件中新增連結

```javascript
// src/router/index.js
const routes = [
  {
    path: '/new-page',
    name: 'NewPage',
    component: () => import('../views/NewPageView.vue')  // 懶載入
  }
]
```

#### 導航連結
使用 `<router-link>` 而非 `<a>` 標籤：

```vue
<router-link to="/about" class="nav-link">關於我們</router-link>
```

### 程式碼風格

#### HTML/Template 規範
- 使用雙引號包裹屬性值
- 多行屬性使用適當的縮排
- 語意化 HTML 標籤

```vue
<template>
  <header class="header">
    <nav class="navigation" aria-label="主要導航">
      <!-- 內容 -->
    </nav>
  </header>
</template>
```

#### CSS/SCSS 規範
- 使用 kebab-case 命名 class
- 巢狀層級不超過 3 層
- 使用 scoped 樣式避免污染

```scss
.header {
  background-color: $background-color;

  .navigation {
    display: flex;

    .nav-list {
      list-style: none;
    }
  }
}
```

#### JavaScript 規範
- 使用 ES6+ 語法
- 變數命名使用 camelCase
- 常數使用 UPPER_SNAKE_CASE

## 🔧 開發工具配置

### 推薦 VSCode 擴充套件
- Vue Language Features (Volar)
- SCSS Formatter
- Auto Rename Tag
- Bracket Pair Colorizer

### Git 提交訊息規範
```
<類型>: <簡短描述>

feat: 新增功能
fix: 修復錯誤
style: 調整樣式
refactor: 重構程式碼
docs: 更新文件
```

範例：
```
feat: 新增聯絡我們頁面
fix: 修復手機版選單顯示問題
style: 調整首頁 hero 區塊樣式
```

## 📱 響應式設計指南

### 設計原則
- Mobile First：優先設計手機版，再向上擴展
- 彈性佈局：使用 Flexbox 和 CSS Grid
- 適當的觸控目標：按鈕最小 44px

### 媒體查詢範例
```scss
// 手機版優先
.component {
  width: 100%;

  // 平板以上
  @media (min-width: $tablet) {
    width: 50%;
  }

  // 桌面版
  @media (min-width: $desktop) {
    width: 33.333%;
  }
}
```

## 🚨 常見問題

### Q: 樣式沒有套用？
- 確認是否正確引入 SCSS 變數
- 檢查 CSS 選擇器權重
- 確認使用 `scoped` 樣式

### Q: 路由跳轉失效？
- 檢查路由路徑是否正確
- 確認元件是否正確匯入
- 查看瀏覽器控制台錯誤訊息

### Q: 手機版選單不顯示？
- 檢查 CSS 媒體查詢語法
- 確認 JavaScript 事件綁定
- 測試不同螢幕尺寸

## 📞 技術支援

如有技術問題，請聯絡：
- Email: dev@mywebsite.com
- 建立 Issue 在專案儲存庫

---

© 2024 我的網站. 版權所有.