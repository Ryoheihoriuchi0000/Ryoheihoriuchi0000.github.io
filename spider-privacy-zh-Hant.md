[日本語](spider-privacy.html) ・ [English](spider-privacy-en.html) ・ [한국어](spider-privacy-ko.html) ・ [简体中文](spider-privacy-zh-Hans.html) ・ [繁體中文](spider-privacy-zh-Hant.html)

# 隱私權政策

**TimeSpinner - Circle Calendar**（iOS，以下簡稱「本 App」）依照本隱私權政策妥善處理使用者的個人資料。

最後更新：2026年12月5日

---

## 1. 本 App 使用的資訊

### 1-1. 行程和標籤
在本 App 中建立的行程和標籤儲存在裝置中。未登入時，行程和標籤不會傳送到裝置以外。

### 1-2. 帳號與同步（可選）
僅在您從設定的「帳號」登入時，本 App 才會將以下資訊儲存到 Google 的 Firebase（Authentication 與 Cloud Firestore，儲存位置為東京區域），並在登入同一帳號的裝置之間同步行程和標籤。

- 電子郵件地址（以電子郵件地址註冊時；透過 Apple 登入時為從 Apple 取得的電子郵件地址；透過 Google 登入時為 Google 帳號的電子郵件地址）
- 帳號 ID
- 行程和標籤的內容

密碼由 Firebase 保管，開發者無法查看。透過 Apple 登入時，本 App 不會取得您的姓名。

即使未登入，為統計使用者人數，本 App 也會在啟動時建立 Firebase Authentication 的匿名帳號（隨機 ID）。匿名帳號不會與行程、標籤、電子郵件地址等可識別使用者的資訊連結。為按裝置種類統計使用者人數，本 App 會將使用的裝置種類和使用日期與帳號（包括匿名帳號）ID 一起保存。

### 1-3. 行事曆連動（TimeSpinner Plus）
**讀取行事曆**：在設定中開啟「讀取行事曆」並允許存取行事曆後，本 App 會讀取 iPhone 行事曆（包含在「設定」中加入的 iCloud、Google 等帳號）中的行程並顯示在圓盤上。讀取的行程僅在裝置上顯示，不會被儲存、同步或傳送。

**寫入行事曆 App**：在設定中開啟「寫入行事曆 App」並允許存取行事曆後，本 App 會將其行程（名稱、日期和時間、重複、備註、URL）寫入行事曆 App 的「TimeSpinner」行事曆。在「TimeSpinner」行事曆中編輯、加入或刪除行程後，也會反映到本 App 的行程中。「TimeSpinner」行事曆建立在行事曆 App 的預設帳號（如 iCloud）中，並依照該帳號的設定同步。不會傳送到開發者的伺服器。關閉後會刪除「TimeSpinner」行事曆，本 App 的行程會保留。

### 1-4. 儲存在裝置上的設定
顏色和顯示設定僅儲存在裝置上，不會同步。

### 1-5. 購買
TimeSpinner Plus 的購買由 Apple 處理。本 App 透過 Apple 確認購買狀態，不會取得付款資訊。在 App 內購買時，本 App 會在您登入的帳號中記錄所購商品的 ID 與到期時間，讓同一帳號的其他裝置與網頁版也能使用 Plus。

網頁版的購買由 Stripe 處理。為辦理購買手續，帳號 ID 和註冊的電子郵件地址會傳送給 Stripe，購買狀態會記錄在該帳號中。本 App 不會取得卡號等付款資訊。

在網頁版開始無需付款的試用時，本 App 會將已使用試用以及試用結束的日期和時間記錄在該帳號（包括匿名帳號）中。

### 1-6. 廣告
未使用 TimeSpinner Plus 時，本 App 會顯示 Google AdMob 廣告。為顯示和衡量廣告，Google 可能會收集裝置的廣告識別碼（僅在允許追蹤時）、IP 位址及由此推測的大致位置、廣告顯示與點按資訊，以及當機和效能診斷資訊。不允許追蹤時，廣告會在不使用廣告識別碼的情況下顯示。

本 App 不會收集姓名、聯絡人、精確位置或瀏覽記錄。電子郵件地址僅在登入時使用。

### 1-7. 使用情況記錄
本 App 使用 Google Analytics（分析，Google 的 Firebase）來確認使用情況，並衡量推廣本 App 的廣告成效。以下資訊會自動收集並傳送給 Google。

- 每次安裝本 App 的 ID、裝置型號和系統版本、語言、依 IP 位址推測的大致位置
- 首次開啟本 App 的日期和時間，以及使用情況（開啟次數和時間）
- App 內購買資訊（商品 ID、名稱和價格）
- 允許追蹤時為裝置的廣告識別碼，不允許時為供應商識別碼

分析資料與 Google Ads 連結。收集的資訊用於確認來自廣告的安裝次數，並最佳化廣告投放。

---

## 2. 使用目的

- 儲存您建立的行程並顯示在圓盤上
- 在同一帳號的裝置之間同步已登入使用者的行程和標籤
- 統計使用者人數
- 向購買 TimeSpinner Plus 的使用者提供功能
- 向未使用 TimeSpinner Plus 的使用者顯示廣告
- 確認使用情況，並衡量本 App 廣告的成效

---

## 3. 提供給第三方

除以下情況及法律規定的情況外，本 App 不會向第三方提供資訊。

| 服務 | 提供者 | 目的 |
|---|---|---|
| Google AdMob | Google LLC | 顯示廣告（僅在未使用 TimeSpinner Plus 時） |
| Firebase Authentication / Cloud Firestore | Google LLC | 帳號驗證、行程和標籤的儲存與同步、統計使用者人數 |
| Google 登入 | Google LLC | 使用 Google 帳號登入 |
| Google Analytics（Firebase） | Google LLC | 確認使用情況、衡量廣告成效 |
| Google Ads | Google LLC | 衡量本 App 廣告的成效並最佳化投放 |
| App Store / StoreKit | Apple Inc. | 購買 TimeSpinner Plus |

各公司的隱私權政策請參閱其官方頁面。

---

## 4. 刪除資料

行程和標籤可以在本 App 中刪除。登入時，在裝置上刪除的行程和標籤也會從雲端刪除。

在設定的「帳號」中點一下「刪除帳號」，會刪除儲存在雲端的行程、標籤以及帳號（包含電子郵件地址）。裝置上的行程和標籤會保留。登出時，裝置上的行程和標籤也會保留。

刪除本 App 後，儲存在裝置上的所有行程和設定都會被刪除。

---

## 5. 兒童隱私

本 App 不以13歲以下的兒童為對象。

---

## 6. 本政策的變更

本 App 可能會因應法律或服務的變化修訂本政策。重要變更將在本 App 內通知。

---

## 7. 聯絡方式

- 電子郵件：russell2026@outlook.jp

---

制定日期：2026年10月27日
