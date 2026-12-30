# MAII 隱私權政策 / MAII Privacy Policy

## 繁體中文

最後更新：2026-12-25

### 關於 MAII

MAII 是一個 Discord 機器人，協助你記錄交易與投資論點，並與 AI 導師討論。它是由一位開發者（營運者，以下稱「我們」）為親友提供的試行服務。如有任何問題或要求，請寄信至 huang44@engineering.upenn.edu。

### MAII 儲存哪些資料、用途為何

MAII 只儲存它在你的伺服器中運作所需的資料：

- **你的 Discord 使用者 ID 與名稱、這個伺服器的 ID**：用來辨識你就是安裝 MAII 的伺服器擁有者，並且只為你服務。MAII 也會儲存它建立或處理的頻道與訊息的 ID，以便張貼與更新它的訊息。
- **你的語言**：你用 `/settings language` 選擇的語言，以及你使用指令時 Discord 應用程式傳來的語言設定（locale），讓 MAII 能用你的語言回覆。
- **你的交易**：股票代號、買進／賣出／放空、數量、價格與日期，以及你的修改歷程（`/trade add`、`/trade edit`、`/trade delete`），用來顯示你的持倉與部位。
- **你的投資論點**：每筆交易的投資論點與它先前的版本，以及每個股票頻道的置頂分析（MAII 的指令中稱為「置頂摘要」），讓導師能與你討論並追蹤這些論點。MAII 也會儲存每個論點的嵌入向量（embedding，一組由 Vertex AI 計算、代表論點內容的數值），用來找出與論點相關的新聞。
- **你的出場原因與出場檢討**：當你用 `/trade add` 結清一個部位時，導師會詢問你出場的原因，並比較原本的投資論點與實際發生的事。MAII 會把出場原因（如果你有說，由 AI 從你的回答整理而成）與出場檢討儲存在結清該部位的那筆交易上，用來向你顯示這份檢討（置頂訊息與 `/thesis`），並讓導師能與你討論。
- **你在股票頻道中與導師的對話**：你的訊息與導師的回覆，讓導師能延續對話。MAII 只處理你在它的股票頻道中寫的文字訊息；其他成員的訊息與其他頻道的訊息，MAII 都會忽略，也不會儲存。如果你編輯訊息，MAII 會保留它最初收到的版本；要移除訊息，請直接刪除它。
- **新聞提醒**：與你持有的股票相關的新聞標題、連結與來源，以及 AI 對這則新聞如何影響你的投資論點所做的評估。
- **技術紀錄**：排程中的工作與待送出的訊息，完成後 7 天刪除，失敗的則在 14 天後刪除。工作一完成，其中你的訊息文字就會被移除。

### 哪些第三方會收到資料

- **Google Cloud**：代管 MAII 運行的主機、資料庫、備份與日誌。主機、資料庫與備份位於美國愛荷華州（Google Cloud 的 `us-central1` 區域）。
- **Vertex AI**（Google 的 AI 服務）：處理你的交易、訊息、投資論點、出場原因與出場檢討，以撰寫導師回覆與出場檢討、判斷投資論點、出場原因與你對減碼的回答屬於哪種類型、評估新聞並計算嵌入向量。MAII 不會用出場原因或出場檢討計算嵌入向量，出場檢討所做的研究也不會使用你的出場原因。MAII 使用 Vertex AI 的全球端點（global endpoint），這個端點不保證請求會在哪個區域處理。Google 依 [Google Cloud 的資料條款](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance)處理這些資料，你的訊息內容絕不會被用來訓練模型。
- **Google 搜尋**（透過 Vertex AI）：導師在研究你的投資論點，或查詢你提到的投資人、機構或媒體的看法時，會用 Google 搜尋查找公開資料。搜尋字串由 AI 撰寫，除了股票代號或公司名稱，也可能反映你的投資論點、你提到的人物或機構，以及交易日期。MAII 不會在搜尋字串中加入你的 Discord ID 或名稱。依 [Google 的說明](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance)，Google 會將搜尋字串與隨附的內容保留最多 3 天，用於系統偵錯，且不會與任何客戶或其使用者建立關聯。這項保留無法關閉，刪除你在 MAII 的資料也不會刪除這些紀錄。
- **Finnhub 與 Alpha Vantage**：提供市場資料，只會收到股票代號，不會收到你的身分、交易或任何文字。
- **Discord**：你與 MAII 之間的所有訊息都經由 Discord 傳送，這部分適用 Discord 自己的隱私權政策。

我們不會出售你的資料，也不會將它用於廣告。

### 你的內容絕不會用來訓練 AI 模型

MAII 絕不會用你的訊息、投資論點或你提供的任何其他內容訓練 AI 模型，也不會允許任何人（包括 Google）這樣做。

### MAII 保留資料多久

- MAII 在你的伺服器中期間，你的資料會被保留，讓導師能持續陪你討論。
- MAII 被移出你的伺服器後，你的資料仍會保留，方便你重新邀請 MAII 並從上次的進度繼續。資料會在以下任一情況發生時刪除：你要求我們刪除、MAII 停止營運、Discord 要求我們刪除，或法律要求刪除。
- **日誌**：Google Cloud 中的日誌保留 30 天，主機上另有少量依大小輪替的本機日誌。日誌只以 MAII 的內部 ID 標示紀錄，絕不使用你的 Discord ID 或名稱，也絕不包含你的訊息、投資論點、出場原因或出場檢討。
- 資料庫的**備份**保留 14 天，之後會被自動刪除；Google Cloud 執行這項刪除可能會晚幾天。
- **已刪除的訊息**：你在 Discord 上刪除訊息後，MAII 會把它從你的對話中移除。等正在使用這則訊息的導師回覆完成，且較舊的對話快照被清除（每天執行）後，它就會離開 MAII 的資料庫；但備份中仍可能有它，直到備份在建立 14 天後被自動刪除為止。根據這些訊息寫成的投資論點、出場原因、分析或出場檢討，在訊息刪除後仍會保留。用 `/trade delete` 刪除一筆交易，會移除儲存在該筆交易上的投資論點、出場原因與出場檢討；導師在對話中寫過的回覆（例如分析與檢討）可能仍留在對話裡。股票頻道的置頂分析在交易刪除後也可能仍在描述那筆投資論點：你可以用 `/thesis-edit` 改寫或清空它；頻道顯示出場檢討時無法使用這個指令，這時請寄信給我們。你也可以寄信至 huang44@engineering.upenn.edu 要求刪除。

### 刪除資料之後

你刪除資料後（見下方「你的選擇」），MAII 會刪除它儲存的所有關於你的資料，但有以下例外：

- 刪除前建立的備份仍含有你的資料，直到備份在建立 14 天後被自動刪除為止；
- 一筆刪除紀錄會保留你的 Discord 使用者 ID 經金鑰雜湊處理後的值（絕不保留 ID 本身）與刪除時間，直到它在建立 14 天後被自動刪除為止，萬一日後還原備份，可以再次套用這次刪除；
- 日誌在 Google Cloud 中保留 30 天、在主機上依大小輪替，其中只有內部 ID；你的資料刪除後，這些 ID 不再指向任何人；
- 最多 14 天內，負責送出刪除確認訊息、讓 MAII 離開你的伺服器的工作紀錄，會保留目標頻道或伺服器的 ID；
- 匿名統計資料會保留（見下方）。

備份與刪除紀錄的自動刪除由 Google Cloud 執行，可能會晚幾天。

MAII 建立的頻道會留在你的伺服器中。你可以自行刪除，或重新邀請 MAII 從頭開始。

### 匿名統計

MAII 會統計一些事件，例如一次訪談經過幾輪對話、新聞對投資論點的影響，以及你買進、賣出（包括放空與回補）或減碼原因的類型（例如需要用錢），用來改善這個機器人。這些統計不含任何使用者 ID，也不含任何文字。只有在事件發生當時至少有 3 位使用者持有某檔股票，它的股票代號才會出現在統計中，否則一律計為「其他」。你刪除資料後，這些統計仍會保留。

### 你的選擇：查看、修改、刪除

- **查看**：使用 `/trade list`、`/positions` 與 `/thesis`。
- **修改**：使用 `/trade edit`（數量、價格或日期）、`/trade delete`、`/thesis-edit`（置頂分析）與 `/settings language`。若要修改導師追蹤的投資論點，請在股票頻道中告訴導師。
- **刪除**：使用 `/forget-me` 刪除所有資料，或寄信至 huang44@engineering.upenn.edu。來信請附上你的 Discord 名稱，以便我們找到你的資料；刪除前，我們可能會透過 Discord 向你確認。Discord 也可以要求我們刪除你的資料，我們也會配合法律上的要求。

### 資料安全

- Google Cloud 會對 MAII 的資料庫磁碟與備份進行靜態加密（encryption at rest）。
- MAII 與 Discord、Google、Finnhub 及 Alpha Vantage 之間的連線都經過加密（HTTPS/TLS）。
- 只有營運者能存取 MAII 的主機與備份。主機只能寫入備份，無法讀取。

### 資安事件

若我們發現或合理懷疑有人未經授權存取 MAII 從 Discord 取得的資料，會儘速通知 Discord 與每一位受影響的使用者。

### 政策變更

本政策變更時，我們會更新本頁與頁首的日期。

### 聯絡方式

huang44@engineering.upenn.edu

## English

Last updated: 2026-12-25

### About MAII

MAII is a Discord bot that helps you record your trades and investment theses and discuss them with an AI mentor. It is a pilot that a single developer (the operator, "we") runs for friends and family. For questions or requests, email huang44@engineering.upenn.edu.

### What MAII stores and why

MAII stores only what it needs to work in your server:

- **Your Discord user id and username, and your server's id**, to recognize you as the server owner who installed MAII and to serve only you. MAII also stores the ids of the channels and messages it creates or handles, so it can post and update its messages.
- **Your language**: the language you choose with `/settings language`, and the language setting (locale) your Discord app sends when you use a command, so MAII can reply in your language.
- **Your trades**: ticker, buy, sell or short, quantity, price and date, and a history of your changes (`/trade add`, `/trade edit`, `/trade delete`), to show your holdings and positions.
- **Your investment theses**: each trade's thesis and its earlier versions, and each stock channel's pinned analysis (called the "pinned summary" in MAII's commands), so the mentor can discuss and monitor them. MAII also stores an embedding of each thesis, a list of numbers that Vertex AI computes to represent its content, to find news relevant to it.
- **Your exit reasons and exit reviews**: when you close a position with `/trade add`, the mentor asks why you closed it and compares your original thesis with what happened. MAII stores the reason (if you give one, as the AI summarizes it from your answers) and the review with the trade that closed the position, to show you the review (in the pinned message and `/thesis`) and so the mentor can discuss it with you.
- **Your conversations with the mentor in the stock channels**: your messages and the mentor's replies, so the mentor can continue the conversation. MAII handles only the text messages you write in its stock channels. It ignores, and does not store, messages from other members and messages in other channels. If you edit a message, MAII keeps the version it first received; delete the message to remove it.
- **News alerts**: for the stocks you hold, the headline, link and source of relevant news, and the AI's assessment of how the news affects your thesis.
- **Technical records**: queued tasks and outgoing messages, deleted 7 days after they finish, or 14 days after they fail. The text of your messages is removed from a task as soon as the task finishes.

### Who else receives data

- **Google Cloud** hosts MAII: the machine it runs on, its database, backups and logs. The machine, the database and the backups are located in Iowa, USA (Google Cloud's `us-central1` region).
- **Vertex AI**, Google's AI service, processes your trades, messages, theses, exit reasons and exit reviews to write the mentor's replies and reviews, to tell what type a thesis, an exit reason or your answer about a trimmed position is, to assess news and to compute embeddings. MAII computes no embedding from an exit reason or an exit review, and the research for an exit review does not use your exit reason. MAII uses Vertex AI's global endpoint, which does not guarantee in which region a request is processed. Google processes this data under [Google Cloud's data terms](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance), and your message content is never used to train models.
- **Google Search**, through Vertex AI, finds public information when the mentor researches your thesis or looks up the view of an investor, firm or publication you mention. An AI model writes the search queries. Besides the ticker or company name, a query can reflect your thesis, a person or firm you mention, and the trade date. MAII never adds your Discord id or username to a query. According to [Google](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance), it keeps the queries and the context sent with them for up to 3 days to debug its systems, not associated with any customer or its users. This cannot be turned off, and deleting your data from MAII does not delete these logs.
- **Finnhub and Alpha Vantage** provide market data and receive only ticker symbols, never your identity, trades or text.
- **Discord** carries all messages between you and MAII; Discord's own privacy policy covers that.

We do not sell your data or use it for advertising.

### Your content never trains AI models

MAII never uses your messages, theses or any other content you provide to train AI models, and never permits anyone, including Google, to do so.

### How long MAII keeps data

- While MAII is in your server, your data is kept so the mentor can keep working with you.
- If MAII is removed from your server, your data is still kept, so that you can re-invite MAII and continue where you left off. It is deleted when you ask us to delete it, when MAII stops operating, when Discord asks us to delete it, or when the law requires it.
- **Logs** are kept for 30 days in Google Cloud; the host machine also keeps a small local log that is rotated by size. They identify records only by MAII's internal ids, never by your Discord id or username, and they never contain your messages, theses, exit reasons or exit reviews.
- **Backups** of the database are kept for 14 days and then deleted automatically; Google Cloud may carry out this deletion a few days late.
- **Deleted messages:** when you delete a message on Discord, MAII removes it from your conversation. It leaves MAII's database once any mentor reply that is using it has finished and older snapshots of the conversation have been pruned, which happens daily. Backups can still contain it until they are deleted automatically, 14 days after they were made. A thesis, exit reason, analysis or review written from your messages is kept when you delete them. Deleting a trade with `/trade delete` removes the thesis, exit reason and review stored with that trade; the mentor's replies in your conversation, such as an analysis or review, may remain there. The channel's pinned analysis can also still describe the thesis after the trade is deleted. You can rewrite or clear it with `/thesis-edit`; that command is not available while the channel shows an exit review, so email us then. You can also ask us to delete them by emailing huang44@engineering.upenn.edu.

### After you delete your data

When you delete your data (see "Your choices" below), MAII deletes everything it stores about you, with these exceptions:

- backups taken before the deletion still contain your data until they are deleted automatically, 14 days after they were made;
- a deletion record keeps a keyed hash of your Discord user id (never the id itself) and the time of the deletion until it is deleted automatically, 14 days after it was made, so that the deletion is applied again if a backup is ever restored;
- log lines, kept for 30 days in Google Cloud and rotated by size on the host machine, carry only internal ids, which point to nothing once your data is gone;
- for up to 14 days, the records of the tasks that sent the deletion confirmation and made MAII leave your server keep the id of that channel or server;
- anonymous statistics remain (see below).

Google Cloud carries out the automatic deletion of backups and deletion records, and may do so a few days late.

The channels MAII created stay in your server. You can delete them, or re-invite MAII to start fresh.

### Anonymous statistics

MAII counts events, for example how many turns an interview took, how news affected theses, or what type your reason for buying, selling (including shorting and covering) or trimming was (for example, needing the money), to improve the bot. These counts contain no user ids and no text. A ticker is included only if at least 3 users hold it when the event happens; otherwise it is counted as "other". The counts remain after you delete your data.

### Your choices: view, change, delete

- **View** your data with `/trade list`, `/positions` and `/thesis`.
- **Change** it with `/trade edit` (quantity, price or date), `/trade delete`, `/thesis-edit` (the pinned analysis) and `/settings language`. To change the thesis the mentor monitors, tell the mentor in the stock channel.
- **Delete** all of it with `/forget-me`, or by emailing huang44@engineering.upenn.edu. Include your Discord username so we can find your data; we may confirm the request with you on Discord before deleting. Discord can also ask us to delete your data, and we follow legal requests.

### Security

- Google Cloud encrypts MAII's database disk and its backups at rest.
- MAII's connections to Discord, Google, Finnhub and Alpha Vantage are encrypted (HTTPS/TLS).
- Only the operator can access the machine MAII runs on and its backups. That machine can write backups but cannot read them.

### Security incidents

If we find or reasonably suspect that anyone gained unauthorized access to data MAII obtained from Discord, we will promptly notify Discord and every affected user.

### Changes to this policy

When this policy changes, we update this page and the date at the top.

### Contact

huang44@engineering.upenn.edu
