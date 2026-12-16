# 簡繁轉換 · Hanzi Converter

一個單檔前端工具：簡體 ⇄ 繁體互轉 + 漢字轉拼音 + 部首筆畫查詢，無後端、不上傳、斷網可用。

- 簡繁：4,013 個簡體單字、9,823 條詞組，詞組優先 + 最長匹配
- 繁體輸出經異體字歸正（麪→麵、爲→為、羣→群）
- 一對多字（发／髮、干／乾／幹）在結果下方給出校對提示
- 拼音：20,924 個字的讀音 + 8,796 條多音字詞組（银行 háng、音乐 yuè、长大 zhǎng）
- 拼音四種格式：帶聲調（hàn zì）、數字聲調（han4 zi4）、不帶聲調、首字母
- 部首 / 筆畫：20,992 個字，輸出「字　部首　總筆畫（部外筆畫）」，並統計各部首出現次數
- 檔案只有一個 `index.html`，直接放上 GitHub Pages 即可

---

## 一、網頁上傳（不需要裝任何工具）

1. 登入 GitHub，右上角 `+` → **New repository**
2. Repository name 填 `hanzi-converter`，選 **Public**，其他保持預設，按 **Create repository**
   - 選 Public 是因為 GitHub Pages 免費版只支援公開倉庫
3. 進入新倉庫，點 **uploading an existing file**（或 Add file → Upload files），把 `index.html` 拖進去
4. 下方 **Commit changes** 按鈕按一下
5. 到倉庫 **Settings → Pages**
6. **Source** 選 `Deploy from a branch`；**Branch** 選 `main`，資料夾選 `/ (root)`，按 **Save**
7. 等 1–2 分鐘重新整理頁面，上方會出現網址：
   `https://<你的用戶名>.github.io/hanzi-converter/`

檔名必須是 `index.html`，否則網址首頁會 404。

---

## 二、命令列推送（倉庫已建好後）

```bash
# 進入放 index.html 的資料夾
cd hanzi-converter

# 初始化倉庫，並把預設分支命名為 main
git init -b main

git add index.html
git commit -m "add hanzi converter"

# 換成你自己的倉庫位址
git remote add origin https://github.com/<你的用戶名>/hanzi-converter.git

# 首次推送並綁定上游分支（-u 之後就能直接 git push）
git push -u origin main
```

推上去之後，仍要在 **Settings → Pages** 把 Branch 設為 `main` / `/ (root)`，Pages 才會開始部署。

之後每次改版：

```bash
git add index.html
git commit -m "update"
git push
```

GitHub Pages 約 1 分鐘後自動更新，CDN 可能再延遲數十秒。

---

## 三、想讓網址變成 `https://<用戶名>.github.io` 根路徑

倉庫名稱必須叫 `<你的用戶名>.github.io`（例如 `leotate.github.io`），推上去後自動成為個人主站，網址就是根路徑。

---

## 四、綁定自己的域名（選用）

1. 在倉庫根目錄新增一個純文字檔 `CNAME`，內容只有一行：`hanzi.yourdomain.com`
2. 到域名商的 DNS 加一筆 CNAME 記錄，主機名 `hanzi`，指向 `<你的用戶名>.github.io`
3. 回到 **Settings → Pages**，填入 Custom domain 並勾選 **Enforce HTTPS**

---

## 五、常見問題

**改了檔案但網站沒變**
等 1–2 分鐘，或開無痕視窗。Pages 有 CDN 快取，`Ctrl+F5` 強制重新整理通常能解決。

**出現 404**
檢查三件事：檔名是否為 `index.html`、Pages 的 Branch 是否已儲存、部署紀錄（Actions 分頁）是否顯示成功。

**能不能放多個頁面**
可以，再加 `about.html` 之類的檔案即可，網址是 `/about.html`。目前工具本身只需要一個檔案。

**資料會不會被傳走**
不會。所有轉換都在瀏覽器裡用內嵌字典完成，文字不會離開你的電腦。頁面唯一的外部請求是載入中文字體（`miaoda.feishu.cn`），字體載入失敗時會退回系統字體，功能照常。

---

## 六、加入 PayPal 贊助收款

頁面已內建贊助區（工具下方）。目前收款帳號留空，整區（連導航項）會自動隱藏，訪客看不到。要開啟只需改一行：

1. 登入 PayPal，到 [paypal.me](https://www.paypal.com/paypalme/) 建立自己的收款頁，記下用戶名
   （網址是 `paypal.me/你的用戶名`）
2. 打開 `index.html`，搜尋 `PAYPAL_HANDLE`
3. 把該行改成你的用戶名，例如：

   ```js
   var PAYPAL_HANDLE = 'hogame';        // 對應 https://paypal.me/hogame
   var PAYPAL_CURRENCY = 'HKD';         // 金額按鈕以此幣別結算
   ```

4. 存檔重新上傳即可。金額按鈕會產生 `paypal.me/hogame/50HKD` 這類連結，訪客點「自訂」則只帶到你的收款頁

注意事項：

- 頁面上只露出 `paypal.me` 用戶名，不會露出你的電郵或電話
- 收款有手續費，小額贊助的比例會比較明顯，金額可按自己的客群調整
- 若要「可自填金額的捐款按鈕」樣式，需 PayPal 商業帳戶的 Donate button；本頁用的是 PayPal.Me 連結，個人帳戶也能收
- 贊助收入屬應稅收入，記得留紀錄

---

## 七、商店連結（3388.HK）

頁面有兩處指向商店，都寫在 `index.html` 裡，搜尋 `3388` 就能一次找齊：

- 頂部固定導航最右邊的「3388.HK ↗」（另開新分頁）
- 工具下方的淺藍區塊：「遊戲商品 · AI 會員訂閱 · 點數卡」＋「進入 3388.HK」按鈕

日後換網址（例如改到 `uiduid.store`），把這幾處 `https://3388.hk` 一起換掉，再把區塊標題與按鈕文字改成新品牌即可。

---

## 八、Logo 與 favicon

左上角標記與瀏覽器頁籤圖標都是同一張「字」標誌（深墨綠 + 薄荷綠）。三個來源檔在 `_data/`：`logo-64.png`（favicon）、`logo-128.png`（頁面標記與 apple-touch-icon）。換圖時把新圖去背、置中裁成正方形、輸出同名的 64 與 128 兩張，再跑 `cd _data && python3 build.py` 即可。

---

## 九、頁面色調與頁尾吉祥物

頁面底色是淺藍灰 `--paper: #e4eaf2`（在 `index.html` 開頭的 `:root` 裡）。改深一點或改回白色，只改這一個值。

頁尾右下角那隻龍，是把原圖去背後內嵌成 base64 的 webp（`_data/mascot.webp`），由 `_data/build.py` 注入 `--mascot` 變數。要換圖：把去背後的 PNG 存成 `_data/mascot.webp`，再跑一次 `cd _data && python3 build.py`。

想改成整張圖鋪滿背景的話，把 `.bg-art` 那一段加回 CSS、並在 `<body>` 最前面加回 `<div class="bg-art"></div>`，但要注意兩張白色面板會把龍切成碎片。

---

## 十、授權

簡繁字典來自 [OpenCC](https://github.com/BYVoid/OpenCC)（Apache License 2.0）；
拼音字典來自 [pinyin-data](https://github.com/mozillazg/pinyin-data) 與
[phrase-pinyin-data](https://github.com/mozillazg/phrase-pinyin-data)。
