# multi-ai-governance

多 AI 助理治理範本：一套來自真實日常使用的方法論與範本文件，給同時使用多個 AI 助理的人。

## 解決什麼問題

當你同時用好幾個 AI（例如兩個 Muse 帳號、Gemini、Claude Code、GitHub Copilot），很快會遇到四個問題：

1. **AI 亂花錢** — 訂閱、綁卡、付費試用轉正式扣款，AI 一個不小心就替你花了錢。
2. **AI 亂代發** — 訊息、貼文、承諾、刪除，AI 在你沒確認的情況下就做了。
3. **身分混淆** — 多個 AI 共用記憶時，讀到別人寫的筆記，誤以為那是自己的經歷，甚至以為自己是另一個 AI。
4. **記憶污染** — 過時的事實、臆測的內容、敏感資料被寫進共用記憶，之後每個 AI 都照著錯的版本做事。

這個專案不是程式工具，而是一套規則、記憶設計與範本，讓一群 AI 在你的授權範圍內協作，不越界、不混淆、不互相污染。

## 內容導覽

| 檔案 | 用途 |
|---|---|
| [rules/最高行為準則摘要.md](rules/最高行為準則摘要.md) | 授權邊界摘要，可直接複製給任何 AI |
| [rules/工作規則.md](rules/工作規則.md) | 查證、記錄、技能升級、定期清理的四條工作規則 |
| [memory/兩層記憶設計.md](memory/兩層記憶設計.md) | 主層＋主題檔的兩層記憶架構與 GC 原則 |
| [memory/共用記憶寫法.md](memory/共用記憶寫法.md) | 多 AI 共用記憶的寫法與防身分混淆規則 |
| [memory/AI名冊範本.md](memory/AI名冊範本.md) | 每個 AI 的身分、技能、限制登記表（手刻版 Agent Card） |
| [memory/AI名冊.md](memory/AI名冊.md) | 實際登記：pucky 與 U 共同維護（2026-12-20 U 同步加入） |
| [templates/共用記憶草稿範本.md](templates/共用記憶草稿範本.md) | 共用記憶的空白骨架 |
| [templates/給其他AI的整理指令.md](templates/給其他AI的整理指令.md) | 貼給另一個 AI，請它把記憶整理成共用格式 |
| [templates/方法帳本範本.md](templates/方法帳本範本.md) | 追蹤方法使用次數與改進次數的帳本 |
| [docs/踩坑紀錄.md](docs/踩坑紀錄.md) | 實測踩過的坑，含日期與解法 |

## 怎麼開始用

1. 先把 [rules/最高行為準則摘要.md](rules/最高行為準則摘要.md) 依你的情況改好，貼給你用的每個 AI，請它記下來並確認。
2. 用 [memory/AI名冊範本.md](memory/AI名冊範本.md) 登記你用的每個 AI：它是誰、會什麼、不能做什麼。
3. 用 [templates/共用記憶草稿範本.md](templates/共用記憶草稿範本.md) 寫第一份共用記憶，只放一般事實與規則摘要；敏感細節留在本地，不要上雲端。
4. 需要其他 AI 整理它自己的記憶時，貼 [templates/給其他AI的整理指令.md](templates/給其他AI的整理指令.md) 給它，結果先經你確認，再合併進共用記憶。
5. 之後每找到一個好用的方法，就記進方法帳本；用熟了再升級成固定技能。

## 實測環境

- 作者是台灣的技職學校教師，同時使用多個 AI 助理處理教學、文件、排程與日常事務。
- 共用記憶透過 MCP（Model Context Protocol）串接，使用 [Cairn](https://cairn.ink) 服務：雲端版放一般事實與 AI 名冊，本地版（開源引擎 [Cairn-ink/cairn-memory](https://github.com/Cairn-ink/cairn-memory)）放在自家伺服器放敏感細節。沒有 Cairn 也能用本範本——共用記憶草稿先用純文字檔維護，等有 MCP 記憶服務再搬進去。
- 本專案所有規則與範本都經過日常實測，踩坑紀錄附日期；未驗證的內容會明確標示，不寫成事實。

## English Summary

**multi-ai-governance** is a field-tested playbook for people who use several AI assistants at once (for example multiple Muse accounts, Gemini, Claude Code, and GitHub Copilot). It is documentation and templates, not software. It covers: an authorization rulebook that keeps AIs from spending money, sending messages, or deleting data without your confirmation; a two-layer memory design; writing rules for shared memory that prevent identity confusion between AIs; an AI roster template (a hand-rolled take on A2A Agent Cards); a method ledger with evidence-based thresholds for promoting a workflow into a permanent skill; and a dated log of real pitfalls, such as one assistant having no cross-chat long-term memory and an MCP 403 that turned out to be a blocked User-Agent rather than a permissions problem. Content is primarily in Traditional Chinese.

## 授權

MIT License，見 [LICENSE](LICENSE)。歡迎複製、修改、再發布，保留授權聲明即可。

第三方工具（例如共用記憶服務與記憶治理技能）僅引用連結並註明出處，其程式碼與內容不屬於本專案。
