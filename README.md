# 清醒IG（calm_ig）

**calm_ig is a personal iPhone app that wraps the Instagram website in a filtered web view: stories, DMs and the people you follow stay, while Reels, Explore and suggested or sponsored posts are hidden.**
An iOS Shortcuts automation sends you back to it whenever the native Instagram app opens, unless you have started a short "pass" (for example, to post a story).
Built with Flutter for my own use; not affiliated with Instagram or Meta.
This is a pure vibe-coding project: all of the code was written by Claude Code from the author's requests.

> 🤖 **純 vibe coding 專案**：程式碼全部是透過與 AI（[Claude Code](https://claude.com/claude-code)）對話產生的，作者沒有手寫程式；作者負責提需求、做產品決定、在自己的裝置上實際使用並回報問題。想照自己的需求改，見〈[用你自己的 AI agent 修改](#用你自己的-ai-agent-修改)〉。

---

一個只給自己用的 iPhone app：看限動、回私訊照常，**Reels、探索、推薦貼文一律看不到**。

## 為什麼做這個

- 打開 IG 本來只是想回個私訊、看朋友的限動，結果一滑 Reels 就是半小時（doom scrolling）。
- 刪掉 IG 不實際：朋友的限動、私訊、自己發限動都還是要用 IG。
- iOS 不讓一個 app 去改另一個 app：沒辦法在原生 IG 裡把 Reels 藏起來，Screen Time 也只能整個 app 鎖住。
- 所以換個做法：平常用 app 裡的「乾淨版 IG」（過濾過的網頁版），原生 IG 一打開就被捷徑導回來；
  真的需要原生 IG（例如發限動）時，再「放行」幾分鐘。

## 截圖

| 捷徑設定教學 | 開場「這次要做什麼？」 | 放行額度用完 | 今日紀錄與趨勢圖 |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/setup.png" width="200" alt="捷徑設定教學"> | <img src="docs/screenshots/intent.png" width="200" alt="開場選單：這次要做什麼？"> | <img src="docs/screenshots/over-quota.png" width="200" alt="放行額度用完，要輸入「我真的需要發限動」"> | <img src="docs/screenshots/stats.png" width="200" alt="今日紀錄與 7 天趨勢圖"> |

截圖是 iOS 模擬器上 app 自己的畫面，紀錄頁的數字是假資料；刻意沒有拍 Instagram 網頁的內容。
上方列的黃色 ⚠ 是「過濾失效警告」：模擬器沒有登入 IG，頁面和過濾腳本預期的不一樣，所以亮了起來。

## 解決了哪些麻煩

| 痛點 | 怎麼解決 |
|---|---|
| 只是想看朋友的限動、回個私訊，結果被 Reels 吸走半小時 | Reels、探索、推薦和贊助貼文整塊藏掉；首頁只剩限動列和「看追蹤中的貼文」連結 |
| 直接刪掉 IG，就收不到私訊的通知 | 原生 IG 留著收推播；點通知或打開原生 IG 時，捷徑自動化會把你導回清醒IG |
| 偶爾真的要用原生 IG 發限動 | 按「發限動」放行 5／10 分鐘；每天有額度，用完要親手打一句話才放行；時間到起每分鐘提醒一次、共 5 次 |
| 不知道自己一天花多少時間在 IG | 上方碼錶顯示今天的 IG 時間；紀錄頁有 7／30 天趨勢圖，也記下原生 IG 被擋回幾次 |
| 一打開 IG 就無意識地開始滑 | 剛打開或離開 5 分鐘以上，先問「這次要做什麼？」；選「隨便看看」要先等 5 秒 |
| IG 改版後過濾默默失效，自己卻沒發現 | 過濾腳本每次換頁都會自我檢查，失效時上方列亮出黃色 ⚠ |

## 功能

- **乾淨版 IG**：在 app 裡用 WebView 開 instagram.com，頁面一開始載入就注入過濾腳本；登入狀態會保留。
- **擋掉滑不完的東西**：`/reels` 直接擋下、`/explore` 改導到搜尋頁、推薦貼文和贊助貼文藏起來。
  朋友傳來的單支 reel 還是能看，只是不能往下滑到下一支。
- **首頁＝限動列＋追蹤中**：首頁的演算法動態整塊藏掉，只留限動列和一個「看追蹤中的貼文 →」連結（`/?variant=following`）。
- **放行原生 IG**：按上方的「發限動」選 5 或 10 分鐘，這段時間打開原生 IG 不會被導回來。
  - 每日放行額度（預設 3 次，可以改）。用完之後要親手打「我真的需要發限動」才放行，並記成「超額放行」。
  - 當天已經放行過才調高額度，要隔天才生效，不能拿來繞過那句話。
- **放行結束的連續提醒**：iOS 不准 app 把你從原生 IG 拉回來，所以時間到起每分鐘通知一次、共 5 次，回到清醒IG 就全部取消。
  沒有通知權限時 iOS 一則都不會排，所以放行前會先檢查並提示去設定打開。
- **今天的 IG 時間碼錶**：上方列顯示今天花在 IG 的時間（清醒IG 在前景的時間＋放行的時間），本地午夜自動歸零。
- **今日紀錄頁**：點碼錶進入，看今天的使用時間、放行／超額／超時、被擋回幾次、開場選了什麼；
  下面有 7 天／30 天的趨勢圖（使用時間、放行、被擋回）。紀錄保留 120 天，只存在手機裡。
- **被擋回次數**：捷徑每把原生 IG 導回來一次，App Intent 就記一筆。
- **開場「這次要做什麼？」**：剛打開或離開 5 分鐘以上才問，放行回來不問。
  「回私訊」「看限動」直接帶到那一頁、「發限動」開始放行、「隨便看看」要先等 5 秒深呼吸。選項可以自訂，清空就不再問。
- **過濾失效警告**：IG 改版讓過濾失效時（Reels 入口沒藏住、首頁貼文沒藏住、找不到限動列），上方列會出現黃色驚嘆號。
- **重新載入**：下拉、上方 ↻、載入失敗畫面都可以重載；WebView 的網頁程序被 iOS 收掉時會自動重載。

## 運作方式

### 過濾：一份規則，Dart 和 JS 共用

```
lib/filter/filter_config.dart          assets/filters/instagram.js
  FilterConfig ──── 轉成 JSON ────▶  window.__CALM_IG_CONFIG__
                                       （在 instagram.com 載入一開始注入）
```

- 規則只寫在一個地方：`FilterConfig`（要擋的路徑、要改導到搜尋的路徑、要藏的貼文標籤〔中英文〕、允許的網域…）。
- app 把它轉成 JSON，和 `assets/filters/instagram.js` 一起在頁面開始載入時注入。
- IG 網頁是單頁應用，換頁不會重新載入，所以 JS 會攔 `pushState`／`replaceState`／`popstate`，
  遇到 `/reels` 就擋、`/explore` 改去 `/explore/search/`；再用 `MutationObserver` 持續把推薦／贊助貼文藏掉。
- WebView 的導航攔截（`shouldOverrideUrlLoading`）用 Dart 版的同一套判斷（`lib/filter/url_rules.dart`）。
  `test/js/filter_rules.test.mjs` 用 Node 確保 Dart 和 JS 兩邊的判斷結果一致。
- 每次換頁 5 秒後做一次健康檢查，結果有變才回報給 Dart，顯示在上方列。

### 把原生 IG 導回來：捷徑自動化＋App Intent

```
打開原生 Instagram
 └─▶ 捷徑自動化「當 App 已打開：Instagram」
      └─▶ 清醒IG 的 App Intent「放行中嗎？」
           ├─ 是 → 什麼都不做，留在原生 IG
           └─ 否 → 打開清醒IG（並記一次「被擋回」）
```

- 放行到期時間存在 shared_preferences 的 `pass_until_ms`（也就是 UserDefaults 的 `flutter.pass_until_ms`），
  Swift 寫的 App Intent（`ios/Runner/InstagramPassIntent.swift`）直接讀它，不用把 app 打開。
- **通知還是來自原生 IG**：app 裡的網頁版不能推播，所以原生 IG 要留著、通知要開。
  捷徑導流不會擋通知（Screen Time 才會）；點通知 → 原生 IG 打開 → 被導回清醒IG。

### 為什麼不用 Screen Time API 或截圖監控

- **Screen Time API（Family Controls）**：免費 Apple ID 不能用；而且它只能把整個 app 擋掉，沒辦法只擋 Reels、留下限動和私訊。
- **用 ReplayKit 截圖監控 Reels**：每次都要手動開始錄影、耗電發熱、會被系統殺掉，就算偵測到 Reels 也沒辦法把 IG 關掉。

## 需求

- iPhone，**iOS 17 以上**（App Intent 需要）；只做 iPhone，沒有 iPad／Mac 版
- Flutter 3.47 以上（Dart 3.13）
- Xcode 與 CocoaPods
- Apple ID（免費的就可以），用來簽章裝到自己的 iPhone
- iPhone 上要留著原生 Instagram app（發限動、收通知用）

## 建置與安裝

```bash
git clone https://github.com/Bobcorn1026/calm_ig.git
cd calm_ig
flutter pub get
```

第一次裝之前，設定你自己的簽章 Team（免費帳號是「Personal Team」）：

```bash
cp ios/Flutter/Team.xcconfig.example ios/Flutter/Team.xcconfig
# 在 Team.xcconfig 填入 DEVELOPMENT_TEAM = <你的 Team ID>（這個檔不進 git）
```

不知道 Team ID 的話：用 Xcode 打開 `ios/Runner.xcworkspace`，在 Runner →「Signing & Capabilities」選一次你的 Team，
`git diff ios/Runner.xcodeproj/project.pbxproj` 裡的 `DEVELOPMENT_TEAM = …` 就是它；抄進 `Team.xcconfig` 後用 `git checkout ios/Runner.xcodeproj/project.pbxproj` 還原。
Bundle Identifier（`com.satori.calmIg`）也要改成你自己的，免得跟原作者撞名。

```bash
flutter devices                    # 查 iPhone 的 id
flutter build ios --release
xcrun devicectl device install app --device <iPhone id> build/ios/iphoneos/Runner.app
```

> [!WARNING]
> **不要用 `flutter install`。** 它會先把 app 解除安裝，app 裡的 IG 登入、通知權限和設定會全部被清掉。
> 用上面的 `devicectl` 覆蓋安裝，資料會保留。

免費 Apple ID 簽的 app 7 天後就打不開，再跑一次 `flutter build` 和 `devicectl` 那兩行就好。

只想看介面的話，`flutter run` 跑在 iOS 模擬器也可以；但模擬器沒有原生 IG，捷徑導流那一段只能在實機上試。

## 設定捷徑自動化

app 第一次打開會顯示這份教學，之後可以按上方列的「?」再打開。以下是 iOS 27 新版「捷徑」的步驟：

1. **打開「捷徑」→ 下方「＋」→ 右上「編輯」**：跳過「描述捷徑」，直接手動編輯。
2. **加入觸發條件「App」**：在下方搜尋列點「自動化」分類，往下找到「App」並加入。最上面會出現「當 App 已打開」，點「App」選 Instagram。
3. **加入「放行中嗎？」**：在搜尋列輸入「IG」→ 點「清醒IG」→ 加入「放行中嗎？」。
4. **加入「如果」**：搜尋「如果」並加入，條件設成「放行中嗎？」「為」「否」。
5. **在「如果」裡加入「打開 App」**：把「打開 App」放進「如果」和「否則」中間，App 選「清醒IG」。完成！

**iOS 26 以前**：改從「捷徑」下方的「自動化」分頁按「＋」→「App」→ 選 Instagram、勾「已打開」、
選「立即執行」→「新增空白自動化」，再做第 3–5 步。

> 按鈕名稱是從英文介面翻過來的，繁中介面上的用字可能略有不同。

## 限制與已知問題

- **IG 改版可能讓過濾失效**：IG 網頁版的結構隨時會變，到時候上方列會出現黃色驚嘆號，要更新 `FilterConfig` 或 `instagram.js`。
- 網頁版不能推播，通知要靠原生 IG。
- 網頁上方的「Use the app」橫幅目前沒藏，可以按 X 關掉。
- `flutter_inappwebview_ios` 還不支援 Swift Package Manager，build 時 Flutter 會警告「未來會變成錯誤」；到時候要換套件或等它更新。
- App 圖示還是 Flutter 預設的。
- 免費 Apple ID 簽章 7 天就失效，要重新安裝。
- 這是給自己用的個人專案，沒有要上架。**與 Instagram／Meta 沒有任何關係**，也沒有得到它們的授權或背書；使用時請自行遵守 Instagram 的使用條款。

## 專案結構

```
lib/
├── main.dart          # 啟動、組裝各部分；首頁是教學頁或瀏覽器
├── browser/           # WebView 殼：載入 IG、注入腳本、下拉重新整理、載入失敗畫面
├── filter/            # FilterConfig（規則）、url_rules（Dart 端導航判斷）、組裝注入腳本、過濾健康狀態
├── intent/            # 開場「這次要做什麼？」與選項編輯頁
├── onboarding/        # 捷徑自動化設定教學
├── pass/              # 放行：上方列、時長／額度流程、到期提醒通知、打開原生 IG
├── settings/          # 使用者設定（放行額度、開場選項）
└── stats/             # 今天的 IG 時間、每日紀錄、紀錄頁與趨勢圖
assets/filters/instagram.js          # 注入 instagram.com 的過濾腳本
ios/Runner/InstagramPassIntent.swift # App Intent「放行中嗎？」＋記錄被擋回次數
test/                                # 單元與 widget 測試；test/js/ 是 Node 跑的 JS 規則測試
integration_test/                    # 在模擬器的 WKWebView 裡跑過濾腳本、測放行提醒
```

## 測試

```bash
flutter test                                  # 單元＋widget 測試；有裝 Node 時也會跑 test/js/filter_rules.test.mjs
flutter test integration_test -d <模擬器 id>   # 在 WKWebView 裡對假的 IG 頁面跑過濾腳本
```

- `integration_test/filter_in_webkit_test.dart` 用 `integration_test/fixtures/fake_ig.dart` 做出一個假的 IG 頁面，
  在真的 WKWebView 裡確認 Reels 入口被藏、跳去 Reels 會被攔下、健康檢查會回報給 Flutter、載入失敗會顯示「重新載入」，
  不需要登入真的 IG。
- `integration_test/reminders_test.dart` 確認放行提醒真的排進 iOS；跑的時候會跳出系統的通知權限對話框，要手動按「允許」。
- 跑完 `integration_test` 後 app 會被解除安裝，模擬器裡的設定會重置。

## 用你自己的 AI agent 修改

這個專案本來就是跟 AI agent 對話寫出來的，所以最順的改法也是交給你自己的 agent。以下用 [Claude Code](https://claude.com/claude-code) 示範，Codex CLI、Gemini CLI、Cursor 等工具的流程也差不多。

### 1. 準備環境

1. 安裝 Xcode、Flutter（3.47 以上），跑 `flutter doctor`，確認 Xcode（含 iOS 模擬器）和 CocoaPods 那幾項是綠勾
2. 照官網說明安裝你的 AI agent（例如 Claude Code），並登入
3. 下載專案、打開 agent：

```bash
git clone https://github.com/Bobcorn1026/calm_ig.git
cd calm_ig
flutter pub get
claude          # 在專案根目錄啟動 Claude Code
```

### 2. 讓 agent 認識這個專案

- 根目錄的 [`CLAUDE.md`](CLAUDE.md) 是**寫給 AI 看的專案說明**：目標、技術決定、已知的坑、常用指令。Claude Code 每次對話都會自動讀它，所以你不用重新解釋專案
- 用其他 agent 時，讓它讀同一份檔案就好：
  - Codex CLI 讀 `AGENTS.md`、Gemini CLI 讀 `GEMINI.md` → `ln -s CLAUDE.md AGENTS.md`（或 `GEMINI.md`）
  - Cursor 等編輯器 → 第一句話說「先讀 CLAUDE.md」
- `CLAUDE.md` 提到的幾個東西只存在作者的電腦上，你那邊沒有是正常的，跟 agent 說「CLAUDE.md 裡提到但不存在的檔案就略過」即可：
  - 上層的 `~/Developer/CLAUDE.md`（作者所有專案共用的規則）
  - `HANDOFF.md`（換對話時的進度交接，不進 git）
  - `~/Developer/tools/flutter_check.sh`（等於 `dart format . && flutter analyze && flutter test`）
  - `~/.claude/plans/` 的計畫檔
- 第一次可以先問它：「讀過 CLAUDE.md 和 lib/，用 10 行跟我說這個 app 怎麼運作」

### 3. 一次修改的流程（作者實際的做法）

1. **用白話說你要什麼、為什麼**：描述痛點和想要的結果就好，不用指定怎麼寫
2. **大功能先規劃**：「先不要改程式，提出做法和要改哪些檔案，等我確認」（Claude Code 可切到 plan mode）。有好幾種做法時，叫它列選項並附推薦
3. **先寫測試**：新功能先寫測試；修 bug 先寫一個會失敗的測試把 bug 重現出來
4. **改完一定跑檢查**：`dart format . && flutter analyze && flutter test`，0 個 error／warning、測試全過才算完成。讓 agent 自己跑指令、自己讀結果，比你複製貼上快
5. **改到畫面就實際跑起來看**：`flutter build ios --simulator --debug` 後用 `xcrun simctl install booted build/ios/iphonesimulator/Runner.app` 裝進 iOS 模擬器打開，
   叫 agent 用 `xcrun simctl io booted screenshot` 截圖檢查，不要只相信測試
6. **自己用一次**：有問題直接把現象、截圖、錯誤訊息貼給它
7. **小步 commit**：能跑、測試會過就 commit 一次（例如 `feat: …`、`fix: …`）；改壞了用 git 退回，不要叫它手動拼回去
8. **一個對話做一件事**：做完一件事、或對話太長時開新對話；有新的決定或踩到新的坑，叫它更新進 `CLAUDE.md`，下次的對話就會記得

卡住時：叫它整理「試過什麼、看到什麼、懷疑什麼」再提下一步；同一個方法試了 3 次還不行就換方向。

### 4. 可以直接拿去用的指令範例

```text
網頁上方的「Use the app」橫幅也藏起來。規則加在 FilterConfig，不要在 JS 另外寫死，Node 的規則一致性測試要過。

紀錄頁加一張「本週摘要」卡片：這週總共用了多久、跟上週比多還是少、最常選的開場選項。

放行時間現在固定 5／10 分鐘，改成可以在紀錄頁的設定區自己選（例如 3、5、15 分鐘）。先規劃，等我確認。

放行結束的提醒改成可以設定次數和間隔，預設維持每分鐘一次、共 5 次。
```

### 5. 改這個專案之前要知道的

- **過濾規則只有一份**：要擋的路徑、要藏的貼文標籤都在 `lib/filter/filter_config.dart` 的 `FilterConfig`，轉成 JSON 注入 `assets/filters/instagram.js`。
  改規則時改這裡，不要在 JS 裡再寫死一份；`test/js/filter_rules.test.mjs` 要保持通過（它用 Node 跑，沒裝 Node 會被略過，所以先裝 Node）
- **不要用 `flutter install` 裝到手機**：它會先解除安裝，清掉 IG 登入、通知權限和設定。叫 agent 用 `flutter build ios --release` 加 `xcrun devicectl device install app`
- **Info.plist 的相機、麥克風、相簿說明文字不能刪**：IG 私訊上傳會開相機，少了這些 iOS 會直接讓 app 閃退；`test/ios_privacy_keys_test.dart` 守著
- **`flutter test integration_test` 跑完會把模擬器上的 app 解除安裝**，設定會重置；`reminders_test.dart` 還會停在通知權限對話框，要手動按「允許」
- **要對真的 IG 驗證過濾，得自己在模擬器裡登入 IG**：帳號密碼自己輸入，不要叫 agent 打。也提醒它別點開私訊對話或別人的限動，會留下已讀
- **IG 改版會讓過濾失效**：上方列出現黃色 ⚠ 就是健康檢查抓到了。debug build 可以把 JS 寫進 app 的 `tmp/debug_eval.js`，直接在 IG 頁面上執行（見 `lib/browser/debug_js_bridge.dart`），讓 agent 看真的 DOM 再改規則
- **新增 Swift 檔要加進 Runner target**：叫它用 CocoaPods 附的 `xcodeproj` ruby gem 加，不要手改 `project.pbxproj`
- **捷徑導流那一段只能在實機測**：模擬器沒有原生 IG
- **這是公開 repo 的話**：自己的 Apple Team ID、email 不要 commit

## 技術棧

- **Flutter／Dart**（Material 3）
- [flutter_inappwebview](https://pub.dev/packages/flutter_inappwebview)：WKWebView、注入腳本、攔截導航
- [shared_preferences](https://pub.dev/packages/shared_preferences)：設定、放行狀態、每日紀錄（全部只存本機，沒有伺服器）
- [flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications)＋[timezone](https://pub.dev/packages/timezone)：放行結束提醒
- [url_launcher](https://pub.dev/packages/url_launcher)：打開原生 IG（`instagram://`）
- [fl_chart](https://pub.dev/packages/fl_chart)：趨勢圖
- **Swift App Intents**：給捷徑用的「放行中嗎？」

## 授權

[MIT License](LICENSE)：可以自由使用、修改、散布（包括商用），只要保留原本的版權與授權聲明。
