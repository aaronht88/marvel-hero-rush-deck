# Changelog

All notable changes to the Marvel Hero Rush Deck Builder.

> 版本編號格式：X.Y.Z-beta。此檔案只記錄最新版本改動；完整歷史見 Git commit log。

## [1.6.25-beta] — 2026-12-22

### 新料
- **香港賽事月曆**：新增系列「私賽」（簡中「私赛」、英文 Private）。圖例、圓點、標籤與左側色條使用獨立紫色，與周賽（金）、月賽（紅）、特別賽（藍）、其他（灰）分開。既有周賽、月賽、特別賽、其他的分類與顏色不變。
- **News**：香港新增 Card Lab 店舖公告「Card Lab｜Marvel Hero Rush 第一屆私賽」（2026-12-30 20:00，紅磡），以及 Billy’s Club 店舖公告「Billy’s Club TCG 開幕私賽｜Marvel Hero Rush」（2026-12-23 20:00，旺角）。兩場均列為私賽，來源為店舖公告，並非官方 Instagram。既有 2026-12-23 CARD SLASH、Card Lab、純白鎮週常賽維持不變。
- 版本／cache-bust **1.6.25-beta**

## [1.6.24-beta] — 2026-12-17

### 新料
- **卡庫**：收錄官方擴充包 DOOMSDAY【BP02】（官方 cardlist，2026-12-17）。175 張印刷（BP02-001～120：134 張角色 + 41 張 Rush Point），附官方卡圖。英文卡名與效果來自官方英文 API；簡中卡名、特徵與效果來自官方 zh-CN。繁中介面仍顯示官方英文卡文，因為 zh-TW 尚未刊出 BP02，站內沒有逐卡繁中卡文。
- **卡庫**：另收實體特典 `TB02-003`「Path to Salvation」Doctor Doom（TR，Lv3，綠，R-1／戰力 3500，Human/Latveria）。此卡不在官方 API。卡圖裁自公開 Carousell 原卡照片。沒有簡中或繁中譯名。`TR02-001`「Path to Revenge」Doctor Doom 的編號與分享碼字母 O 維持不變；該卡圖角位印的是 TB02-001 TR。卡庫 **684 → 860**（664 角色 + 196 Rush Point）。
- **分享碼**：新增系列字母 P＝BP02、Q＝TB02。舊有 A–O 分享碼的解讀方式不變。伺服器解析補上 1.6.23 客戶端已有的 O＝TR02。
- **未另造卡**：沒有 PB03。官方產品表仍只有 PB01-A、PB01-B、PB02。沒有 TB02-002，也沒有 GEA 評級磚。
- 版本／cache-bust **1.6.24-beta**

## [1.6.23-beta] — 2026-12-07

### 新料
- **卡庫**：收錄電影活動特典 `TR02-001`「Path to Revenge」Doctor Doom。卡圖為官方海報上的戲院 logo 版本，印刷稀有度為 TR。此卡與 `TB01-001`「Lord of Battleworld」Doctor Doom 是兩張不同的卡。卡庫 **683 → 684**（529 角色 + 155 Rush Point）。
- **分享碼**：新增系列字母 O＝TR02。舊有 A–N 分享碼的解讀方式不變。
- **News**：香港新增站內稿「今次 Doctor Doom 特典怎麼獲得？TB01-001 與「Path to Revenge」卡效整理」（`editorial-doctor-doom-promos-2026-12`）。提及卡牌為 `TB01-001`、`TB01-001-V2`、`TB01-001-V3`、`TR02-001`。
- 版本／cache-bust **1.6.23-beta**

## [1.6.22-beta] — 2026-11-30

### 新料
- **對戰助手先攻第一回合**：先攻玩家的第一個回合，行動呼叫最多一次，因此僅 Call 1 可以按下。Call 2 與 Call 3 呈灰色，不可按，不會開始計時，亦不會被標為已使用。基地部署維持每回合最多一次。已使用的 Call 1 或基地部署仍可再按一次改回。
- **結束回合之後**：行動標記重置，先攻限制解除。後攻玩家的第一個回合，以及其後雙方每個回合，均可使用 Call 1、Call 2、Call 3 與一次基地部署。
- **清空與重新載入**：清空後回到抽先後攻，下一局的先攻第一回合會再次套用上述限制。直向／橫向切換不會改變此限制。同一分頁內若仍處於先攻第一回合，重新載入後限制仍然保留。
- 版本 **1.6.22-beta**（對戰助手 cache-bust **1.6.22-beta.1**）

## [1.6.21-beta] — 2026-11-27

### 新料
- **對戰助手抽先後攻**：改為即時物理擲幣。金幣正面為 FIRST，背面為 SECOND。輕按後金幣在空間中沿隨機路徑騰空，繞三軸翻滾旋轉，受重力落下，並在落地時彈跳、搖晃後停穩；落下的一面即為結果，結果仍為公平隨機。先攻時畫面維持不動並顯示「先攻」；後攻時，待雙方看清幣面後，畫面旋轉 180 度並切換顏色，改由對手面向畫面並顯示「先攻」。計時仍於首次按下 Call 或基地部署時才開始。
- **清空**：仍將雙方計時與行動標記重置，並回到擲幣前的狀態。顯示選擇不會重置。
- **金幣質感**：幣身加厚，幣邊可見；幣面為會隨翻轉移動的金屬高光。
- **幣面文字**：一律為全大楷 FIRST／SECOND，不隨介面語言變更。字素加大，字體與站內標題相同。
- 版本 **1.6.21-beta**（對戰助手樣式 cache-bust **1.6.21-beta.6**）

## [1.6.20-beta] — 2026-11-27

### 新料
- **對戰助手清空**：新增「清空」按鈕，置於頂部，與「結束回合」分開。按下後雙方累計用時回到 00:00 並停止計時，Call 1／2／3 與基地部署標記一併重置，畫面方向與顏色回到開局，並再次顯示「抽先後攻」。直向／橫向的顯示選擇不會重置。
- **對戰助手抽先後攻**：新開一局或清空之後，先顯示「抽先後攻」。按一下即以公平隨機決定當前面向畫面的一方為先攻或後攻。若為先攻，畫面維持不動並顯示「先攻」；若為後攻，畫面旋轉 180 度並切換顏色，改由對手面向畫面並顯示「先攻」。計時仍於首次按下 Call 或基地部署時才開始。抽完後此按鈕會收起，直至下次清空。
- 同一分頁內重新載入仍會保留進行中的對局（累計用時、行動標記，以及已經抽過先後攻）。清空之後的狀態亦會保存，重新載入不會恢復清空前的時間。關閉分頁後清除。
- 版本／cache-bust **1.6.20-beta**

## [1.6.19-beta] — 2026-11-27

### 新料
- **對戰助手累計用時**：雙方各有一個累計計時，顯示於行動按鈕上方。進行中的一方持續計時。按下「結束回合」會停止該方並開始另一方，累計時間不會重置。畫面旋轉 180 度並切換顏色後，雙方用時仍可閱讀。直向／橫向切換不會重置計時或行動標記。開啟頁面不會自動計時：首次按下 Call 或基地部署時，當前一方開始計時；若尚未行動即按下「結束回合」，則開始下一位玩家的計時。同一分頁內重新載入會保留累計用時，關閉分頁後清除。
- 版本／cache-bust **1.6.19-beta**

## [1.6.18-beta] — 2026-11-26

### 新料
- **頂部對戰助手**：將頂部「對戰助手」小標籤改為紅底白字。「支持我」維持原有小標籤樣式。
- 版本／cache-bust **1.6.18-beta**

## [1.6.17-beta] — 2026-11-26

### 新料
- **頂部對戰助手**：將頂部「對戰助手」改為與「支持我」相同的小標籤樣式。仍連結至對戰助手頁面。
- 版本／cache-bust **1.6.17-beta**

## [1.6.16-beta] — 2026-11-26

### 新料
- **對戰助手（Battle companion）**：頁面頂部新增按鈕，開啟實體對戰用的回合計數器。可標記 Call 1、Call 2、Call 3 與基地部署是否已於本回合使用。「結束回合」會重置這些標記、將畫面旋轉 180 度面向對手，並切換顏色。另可切換直向或橫向顯示，該切換不會清除已標記的項目。此工具只作計數，不判定規則。
- 版本／cache-bust **1.6.16-beta**

## [1.6.15-beta] — 2026-11-16

### 新料
- **香港賽事月曆顏色**：周賽為金色、月賽為 Marvel 紅、特別賽（Gift from Doom、Infinity Clash 等官方單場）為藍色。非官方店舖賽（例如 Mato 的 Tournament）以灰色標為「其他」，不會當成特別賽。同一天若有多種系列，每種顯示一個圓點，並保留場數。賽事卡加左側色條及「周賽／月賽／特別賽／其他」標籤，原有構築／即開賽制標籤保留。月曆附圖例（繁體中文書面語、簡體中文、英文）。已結束賽事以各自的淡色顯示，仍可分辨。列表同步顯示系列標籤。
- 版本／cache-bust **1.6.15-beta**

## [1.6.14-beta] — 2026-11-15

### 新料
- **新系列**（官方 cardlist，2026-11-15）：SD05 SOUL、SD06 POWER、LP01 Lite Pack、PB02 Promotion Pack，以及簡中卡表先有、英文卡表未收的 CB01 命運相會。卡庫 **449 → 683**（528 角色 + 155 Rush Point）。
- **新顏色**：橙（Orange）、紫（Purple）可以篩選、計入牌組統計，繁中／簡中／英文都有標籤。構築規則不變：剛好 50 張、最多 2 色、同名最多 3 張。
- **分享碼新字母**（A–I 不變）：J=SD05、K=SD06、L=LP01、M=PB02、N=CB01。異畫張數 1–9 不再被讀進版本號，所以 `v23` 係 -V2 ×3，舊碼唔含 `v` 的不受影響。
- 版本／cache-bust **1.6.14-beta**

## [1.6.13-beta] — 2026-11-07

### 新料
- **組牌唔再被歡迎視窗擋住**：打開就係卡庫同牌組欄。本版更新、免責聲明同 Credit 改由頂部版本號打開。
- **點卡即入組**：點一下卡片就加入牌組，卡面顯示張數；左上角「i」先開效果。拖曳仍然可用。50 張、最多 2 色、同名最多 3 張規則不變。
- **畫面收乾淨**：去掉金色光暈同裝飾漸變，字號提高，卡名可以兩行。未登入只顯示登入，已登入只顯示同步同登出。
- **頂部分頁改名**：最右分頁改為 **Deck Ref**（繁中、簡中、英文都係呢個名），係參考牌組／匯入範例，唔係右邊牌組欄入面你自己嘅牌組。
- 版本／cache-bust **1.6.13-beta**

## [1.6.12-beta] — 2026-11-02

### 新料
- **SP01-065 英文效果更正**：「Echo of Fate」Spider-Man（GR 同 MR）英文效果之前係從 SP01-064「Dual Destiny」Scarlet Spider 複製過嚟（互換 → AIR STRIKE／BLOCK）。已改到同卡面及同名再錄 EB01-014 一致。
- 版本／cache-bust **1.6.12-beta**

## [1.6.11-beta] — 2026-10-30

### 新料
- **移除頂部賽事跑馬燈**：頁頂香港卡賽跑馬燈已拆除，騰出直向空間。News 分頁、月曆與消息資料維持不變。
- 版本／cache-bust **1.6.11-beta**

## [1.6.10-beta] — 2026-10-28

### 新料
- **構築／文案清理**：ASCC 冠軍（剩饭君 · YG Web Spider）Deck 參考整段備註刪走。卡表不變，SD04-002 Hawkeye 仍然 ×3。亞洲巔峰四強站內文（繁中／簡中／英文）冠軍段刪走「截圖角標被遮、以 ×3 推斷補足」句子；保留「綠軸補刀／削減 Power」。
- 版本／cache-bust **1.6.10-beta**

## [1.6.9-beta] — 2026-10-28

### Added
- **新料 · 賽事／構築**：廣州地區公開賽四強 Deck 參考。冠軍 猫岛-Icego（RB Avengers）、亞軍 魔王（RB Symbiote Knull）、季軍 猫岛-昊天（RB Avengers）、四強 番禺万磁王（BG Avengers Mill）。每副 50 張、3 張 keycards，可於 Deck 參考複製分享碼或匯入構築。
- 季軍末三張數量請用官方碼覆核（Deck 參考短註）。
- 版本／cache-bust **1.6.9-beta**

## [1.6.8-beta] — 2026-10-27

### Changed
- **介面改為 Broadcast（方向 D）**：近黑底、Marvel 紅、金色字，卡庫改成轉播選人卡面，牌組欄係 Loadout。頂部加香港卡賽跑馬燈，資料仍來自 `data/news.json`。
- 卡庫、組牌、分享碼、Google 同步、Vault、News 月曆、Deck 參考同社區投稿邏輯不變。
- 版本／cache-bust **1.6.8-beta**

## [1.6.7-beta] — 2026-10-27

### Added
- **卡賽月曆**：News「香港」預設係月曆。有賽事嘅日子會標出；揀一天就列出日期時間、店舖／地區、賽制（構築／即開；活動頁未寫明就標「未標明」）同報名／詳情連結。仍可切返列表。繁中書面語／簡中／英文跟 News 一齊轉。
- **已結束賽事預設隱藏**，可勾選「顯示已結束賽事」；顯示時以灰色標出。
- `scripts/fetch_news.py` 由 Mato 活動頁寫入地址、地區、完結時間同賽制，並保留已離開場地列表嘅賽事，等月曆可以翻查。
- 版本／cache-bust **1.6.7-beta**

## [1.6.6-beta] — 2026-10-19

### Fixed
- **Vault / News / Deck 參考分頁切唔走 Builder**：`css/styles.css` 殘低嘅 `<<<<<<< HEAD` 令 `.page[hidden] { display: none !important; }` 被瀏覽器丟棄，`.layout { display: grid }` 蓋過 `[hidden]`，Builder 一直留喺畫面
- 版本／cache-bust **1.6.6-beta**

## [1.6.5-beta] — 2026-10-19

### Removed
- **「包含 deck 名」剔選掣拆走**（Aaron：太重複）：分享碼一律帶 deck 名；既然撞名已經會自動變 `Name（1）`，cards-only 模式只係多餘 UI。舊 cards-only 分享碼仍然解碼得（向後兼容）
- 版本／cache-bust **1.6.5-beta**

## [1.6.4-beta] — 2026-10-19

### Added
- **匯入可以揀「新增一副」／「合併入現有」**：匯入視窗兩個掣，合併會將卡直接加落目前牌組（跟同名 3 張上限，超出會略過並提示合併了幾多張）
- **Deck Manager 每副加「⧉ 複製」**：一按即複製整副（卡 table 一樣），名自動變 `X（1）`，即刻切換去新副改
- 版本／cache-bust **1.6.4-beta**

### Changed
- 匯入命名簡化成純 Windows 式 `Name（1）`／`Name（2）`（唔再加 `（imported）`，同名先加號）

## [1.6.3-beta] — 2026-10-19

### Fixed
- **匯入分享碼唔會再靜靜雞「合併」**：以前如果匯入嘅卡同現有 deck 一模一樣，app 會直接跳去嗰副 deck、唔新增任何嘢，用戶就會以為「分享碼無效」。現在每次匯入都一定新增一副新 deck
- 匯入撞名自動加後綴（Windows 式）：`Deck A` → `Deck A 2（imported）` → `Deck A 3（imported）`，唔會再覆蓋或靜默跳 deck

### Added
- **「包含 deck 名」checkbox**（喺「複製分享碼」旁）：剔住（預設）= 分享碼含 deck 名；取消剔選 = 分享碼只含卡 data，照樣匯入得
- 版本／cache-bust **1.6.3-beta**

## [1.6.2-beta] — 2026-10-12

### Changed
- **唔再顯示官方卡組碼**：News 文內牌組區塊同 Deck 參考 meta 只保留本站分享碼／複製／匯入（官方碼需微信，唔對訪客顯示）；`data/decks.json` 仍可保留 `official_code` 作內部資料
- ASCC 四強站內文三語正文移除文末「官方卡組碼／官方卡组码／Official deck code」句子
- 版本／cache-bust **1.6.2-beta**

## [1.6.1-beta] — 2026-10-12

### Added
- **News 文內牌組區塊**：正文支援 `{{deck:DECK_ID}}` placeholder，渲染後插入 Deck Ref 名稱、3 keycards、本站分享碼與「複製／匯入」按鈕（重用既有 `data-news-copy-id` / `data-news-import-id`；唔顯示官方微信卡組碼）
- **複製文章連結**：文章標題下「複製文章連結」按鈕，複製 `https://mhrdeckbuild.duckdns.org/#news/<id>`（同 host 則用 `location.origin`）
- ASCC 四強站內文（三語）每副評論後插入對應 `{{deck:ascc-*}}`；有 inline embed 時略過底部大批 featured 卡牆，並隱藏已全部內嵌的 related 區塊

### Changed
- 版本／cache-bust **1.6.1-beta**

## [1.6.0-beta] — 2026-10-12

### Added
- **ASCC 亞洲巔峰邀請賽四強** 編輯群 Deck 參考：冠軍 剩饭君（YG Web Spider）、亞軍 YOGIE（GR Attach Tempo）、四強 RADIAN（RB Symbiote Knull）、四強 落雨啦（BG Cap/Chaos Story）；含完整卡表、3 keycards、官方卡組碼 `official_code` 與本站 share `code`
- **News 站內全文**：`editorial-ascc-asia-peak-top4-2026-10-12` 三語（zh-HK／zh-CN／en）四強卡組一覽；每副附引擎／勝勢／注意（構築評論＋玩法講解）；`featured_cards` 11 張；`related_deck_ids` 對應四副 ASCC Deck Ref；`fetch_news.py` 會保留／注入 `editorial-*` stub
- Deck 參考資料可存 `official_code`（內部用；UI 唔再顯示，因官方碼需微信）
- 冠軍鷹眼 SD04-002 數量推斷註記（截圖角標被遮）

### Changed
- 版本／cache-bust **1.6.0-beta**

## [Unreleased]

## [1.5.9-beta] — 2026-10-12

### Added
- **卡詳情左右切換**：`#card-modal` 兩側圓形箭嘴（‹ ›）＋底部位置指示（如 `12 / 248 · 篩選結果內`）；跟住目前篩選／圖鑑／Vault／模擬器／News featured 列表順序；鍵盤 ← → 支援（input／textarea 唔偷鍵）；兩端 disable、唔 wrap

### Changed
- 版本／cache-bust **1.5.9-beta**

## [1.5.8-beta] — 2026-10-12

### Added
- **Deck 參考 keycard 預覽**：每副編輯群牌組顯示 3 張關鍵卡小圖（三欄並排）；資料來源 `data/decks.json` 的 `keycards`，卡面沿用 `img/cards/<id>.webp`（與 Vault／News featured 相同解析）

### Changed
- 版本／cache-bust **1.5.8-beta**

## [1.5.7-beta] — 2026-10-12

### Fixed
- **Deck 參考桌面版 layout**：`#ref-decks.ref-decks` 改為 flex column，唔再當 card grid；只有 `.ref-decks-grid` 排牌組卡；subtabs／intro 全寬

### Changed
- 認同／不認同掣改為 **👍／👎** ＋數字（`aria-label`／`title` 仍用 i18n 文案）
- 版本／cache-bust **1.5.7-beta**

## [1.5.6-beta] — 2026-10-12

### Added
- **編輯群牌組投票**：Deck 參考「MHR 編輯群」靜態牌組顯示認同／不認同（須 Google 登入；每用戶每牌組一票、再按可取消）。Worker 表 `editorial_votes` 與社區票分開；`GET /api/editorial/votes?ids=`、`POST /api/editorial/votes/:deckId`
- **News 站內全文（多語 scaffold）**：`title_i18n`／`summary_i18n`／`body_i18n`（zh-HK／zh-CN／en）；有正文則 `#news/<id>` 站內閱讀並隨語言切換；頁底「來源／原文連結」；`related_deck_ids`／`related_decks` 可匯入構築。流程：`docs/NEWS_ARTICLES.md`
- **News 提及卡牌＋分享碼**：`featured_cards` 以模擬器風格顯示本地卡面；`related_decks[].code` 顯示分享碼＋複製／匯入至構築
- 範例：SP01 六張卡牌調整公告三語正文＋`featured_cards`（含蜘蛛俠候選卡號）

### Changed
- 版本／cache-bust **1.5.6-beta**

## [1.5.4-beta] — 2026-10-12

### Fixed
- Bump cache-bust so Vault tab label updates.

### Changed
- Top tab label **Vault** only; Vault promoted to main tab（詳見 commit log）.

## [1.5.1-beta] — 2026-10-11 (Google auth)

### Added
- **Google 登入 + 雲端同步（骨架）**：GIS `id_token` 登入；可選 Cloudflare Workers + D1 按 Google `sub` 儲存牌組／最愛／語言（`feat/google-auth-sync`）
  - 前端：`js/google-config.js`、`js/google-auth.js`；`SYNC_API_BASE` 未設定時仍可登入顯示身分，不同步
  - 後端骨架：`workers/`（須自行 `wrangler` 建立 D1 並部署）
  - 說明：`docs/GOOGLE_AUTH_SYNC.md`；私隱政策：`privacy.html`
- 本機與雲端資料衝突時可選擇保留本機／使用雲端

> 注意：此功能須部署 Worker 並填入 `SYNC_API_BASE` 後才會真正跨裝置同步；與舊實驗分支 `feat/google-drive-sync`（Drive API）無關。

## [1.5.0-beta] — 2026-10-08

### Added
- **頂部分頁**：Deck Builder／News／Deck 參考，可用 `#news`、`#decks` 直接開
- **News Tab**：香港（代理 Saka Saka 喺 Mato 嘅賽事活動）＋國際（官方網站新聞 API，簡中）
  - `scripts/fetch_news.py` 抓取並寫入 `data/news.json`；每日自動更新嘅 workflow 暫放 `docs/news-workflow.yml`，搬去 `.github/workflows/news.yml` 先會啟用
  - `data/news_overrides.json` 可按 id 加廣東話標題（`title_zh`）同摘要（`summary_zh`），每次抓取都會保留
- **Deck 參考 Tab**：讀 `data/decks.json`，一鍵匯入做新 Deck（唔覆蓋現有牌組）或複製分享碼；第一批為 4 副 SP01 構築

### Changed
- 篩選由常駐 chips 改為**下拉選單**：㩒開先多項剔選，按鈕顯示已揀項目（多過 2 項顯示「已揀 N 項」）；㩒外面或 Esc 收起；手機版面板全寬
- 篩選邏輯不變（同類 OR、跨類 AND）

## [1.4.6-beta] — 2026-09-28

### Changed
- **篩選改為 Checkbox 多選**：系列／稀有度／等級／攻擊範圍／顏色由單一 `<select>` 改為勾選 chips
  - 同類別內：**OR**（例如勾 Red + Blue → 紅或藍）
  - 跨類別：**AND**（例如再勾 SR → 只顯示紅 SR 與藍 SR）
  - 某類別零勾選＝不限（等同舊「全部」）
  - 搜尋文字與最愛視圖仍與篩選 AND；Rush Point 圖鑑 tab 不變
- 新增「清除篩選」按鈕；語言切換時同步更新等級／範圍／顏色標籤

## [1.4.5-beta] — 2026-08-18

### Added
- **簡中介面顯示官方簡中卡名 / 特徵 / 效果**（js/cards_cn.js，官方 API zh-CN 448 條）：切換去簡中就自動用中文卡文字（如「毒液」「蜘蛛侠」）；搜尋同時支援中英文；繁中/英文維持英文卡資料

## [1.4.4-beta] — 2026-08-18

### Added
- **SP01「Era of Spiders」蜘蛛紀元全卡表**（官方 API 首發，297 → **449 張**）
  - SP01-001~080：80 個角色 — Spider-Man 宇宙全陣容（Venom 與共生體群 / Spider-Gwen / Ghost-Spider / Spider-Ham / Spider-Man 2099 / Superior Spider-Man / Doc Ock / Green Goblin / Kingpin / Knull / Black Cat / Silk 等）
  - SP01-081~100：20 張 Rush Point（含 MR / SEC 稀有度 print）
  - **HR** 新稀有度（chip 顏色 + filter + 分享碼 I=SP01 支援）
  - 152 張卡圖全部本地 WebP，0 缺圖

### Changed
- 卡庫 **297 → 449**（377 角色 + 72 Rush Point）；Rush Point 圖鑑由 39 → 72 張
- subtitle / 捐款自介 / welcome overlay 卡數字眼三語同步

### Removed
- 卡牌詳情 3D + Holo 效果 prototype（效果一般，roll back）
- 「⚔️ 試玩對戰」按鈕（battle sim 尚未適合公開）

---

*上一版：v1.3.11-beta（EB01 / PB01 / TB01 新系列）。完整歷史見 Git commit log。*
