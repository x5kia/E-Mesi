# 楊庭瑋 電子名片

左右滑動式的網頁名片，可以傳到 LINE、Messenger、WhatsApp 等聊天室。

## 資料夾內容

| 檔案 | 用途 |
|---|---|
| `index.html` | 名片網頁本體（所有文字都在這裡） |
| `terry-yang.vcf` | 「加入通訊錄」按鈕下載的聯絡人檔 |
| `img/portrait.jpg` | 封面人像 |
| `img/lh-logo.webp` | 農禾 Logo |
| `img/rammus.webp` | 拉姆斯 Logo |
| `img/ig-qr.png` | IG QR Code |
| `img/og.jpg` | 在聊天室貼連結時出現的預覽圖（1200×630） |

## 上線步驟（GitHub + Netlify，都免費）

### 1. 放上 GitHub
1. 到 github.com 註冊並登入。
2. 右上角「+」→ **New repository**，名稱例如 `terry-card`，選 **Public**，按 **Create repository**。
3. 在新的 repo 頁面點 **uploading an existing file**。
4. 把這個資料夾裡的**所有檔案和 img 資料夾**一起拖進去（注意是拖「內容」，不是外層資料夾）。
5. 按 **Commit changes**。

### 2. 用 Netlify 發布
1. 到 netlify.com，用 GitHub 帳號登入。
2. **Add new site** → **Import an existing project** → 選 **GitHub** → 授權後選 `terry-card`。
3. Build command 留空、Publish directory 留空（或填 `.`），按 **Deploy**。
4. 約 1 分鐘後會得到網址，例如 `https://xxxx.netlify.app`。
5. **Site configuration → Change site name** 可以改成好記的名字，例如 `terry-yang` → `https://woodtobar-terry.netlify.app`。

### 3. 修正聊天室預覽圖（重要）
`index.html` 第 12 行：
```html
<meta property="og:image" content="https://woodtobar-terry.netlify.app/img/og.jpg">
```
目前預設為 `woodtobar-terry`；如果你的 Netlify 網站名稱不同，請改成你的名稱。直接在 GitHub 網頁點檔案 → 鉛筆圖示編輯 → Commit，Netlify 會自動重新發布。

> LINE 會快取預覽圖，第一次貼的連結如果預覽不對，可在網址後面加 `?v=2` 再貼一次。

## 直接分享某一頁

網址後面加上 `#頁面名稱`，對方打開就直接看到那一頁：

| 網址結尾 | 打開的頁面 |
|---|---|
| （不加） | 封面 |
| `#wood` | 農禾木材：介紹與服務 |
| `#wood-pain` | 農禾：服務的痛點 × 甜蜜點 |
| `#wood-craft` | 庭瑋能給你的服務、板材比較 |
| `#wood-match` | 媒合範圍：選材→加工→職人→設計→統籌 |
| `#wood-value` | 農禾：價值與流程 |
| `#wood-contact` | 農禾：聯絡資訊 |
| `#bar` | 拉姆斯酒吧：介紹與服務 |
| `#bar-pain` | 拉姆斯：服務的痛點 × 甜蜜點 |
| `#bar-value` | 拉姆斯：價值與流程 |
| `#bar-contact` | 拉姆斯：預約洽詢 |

例：要給酒吧客戶，就傳 `https://woodtobar-terry.netlify.app/#bar`。

## 之後要改內容

- 文字：在 GitHub 打開 `index.html` 編輯。服務、痛點、價值、流程的文字都在檔案最下方的 `<script>` 裡，一行一項。
- 照片：用同檔名上傳覆蓋 `img/` 裡的檔案。
- 每次 Commit 後 Netlify 會自動更新，約 1 分鐘生效。

## 選用：綁定自己的網域
Netlify → **Domain management → Add a domain**，依畫面指示到網域商設定 DNS。

## LINE 卡片（Flex Message）

| 檔案 | 用途 |
|---|---|
| `flex.json` | 卡片內容本體（carousel），貼進 Flex Message Simulator 預覽用 |
| `flex-message.json` | 完整訊息（含 altText），分享頁送出用 |
| `share.html` | LIFF 分享頁：選好友/群組，把卡片送出去 |
| `img/lh-logo.png`、`img/rammus.png` | LINE 卡片用的 Logo（LINE 不支援 webp） |

修改卡片：改 `flex.json` 後，`flex-message.json` 的 `contents` 也要同步更新。
