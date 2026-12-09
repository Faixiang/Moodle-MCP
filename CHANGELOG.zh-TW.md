# 版本日誌

**Moodle-MCP**（`moodle-mcp` / `server.py` / `SERVER_VERSION`）的完整變更記錄。

本文件同時服務兩類讀者：

1. **人**：每個版本包含什麼、**為什麼要這樣改**。
2. **AI Agent / MCP 用戶端**：每個版本**改變了該怎麼用**——先調哪個工具、按什麼順序、避開哪些坑。

日期依倉庫提交記錄與 `README.md` 既已公佈的條目。目前 `git` 未打 tag，版本號即 `server.py` 中的 `SERVER_VERSION`，與 bump 它的提交一一對應。

英文原版：[CHANGELOG.md](CHANGELOG.md) ｜ 工具手冊：[README.md](README.md)

---

## 版本總覽

| 版本 | 日期 | 類型 | 工具數 | 破壞性 | 一句話原因 |
|---|---|---|---|---|---|
| **1.5.0** | 2026-12-07 | 基礎設施 / 修復 | 10 | 否 | 站點前面加了 Cloudflare，`urllib` 的 TLS 指紋被判定為非瀏覽器，請求一律回 `403 Just a moment...`；改以 `curl_cffi` 加上瀏覽器指紋與 Session 復用重建請求層。 |
| **1.4.0** | 2026-11-01 | 功能 | 10 | 否 | 上手門檻集中在設定：`config.json` 壞了無法自檢、取 Token 沒有內建指引。新增 `moodle_config_status` 與 `moodle_setup_guide`，倉庫更名為 `Moodle-MCP`。 |
| **1.3.0** | 2026-10-27 | 功能 | 8 | 否 | Quiz 原本被歸為「無法核驗」，Agent 因此漏報未作答測驗；新增 `moodle_quiz_status`（基於 `mod_quiz_get_user_attempts`）。 |
| **1.2.0** | 2026-10-27 | 修復 | 7 | 否 | 檔案被放進錯誤的週目錄：`section_week()` 在標題解析失敗時按位置回退，`7. Binary Search Tree` 會被移位到前一週，`Online Judge Questions` 被硬編成週號。 |
| **1.1.0** | 2026-10-27 | 功能 | 7 | 否 | 只能逐個開連結，無法整週鏡像到本機；新增 `moodle_download_week`、檔案 URL 帶 Token、作業附件併入清單。 |
| **1.0.0** | 2026-10-27 | 首發 | 6 | — | 把 Moodle REST Web Service 封裝成六個唯讀 MCP 工具，僅用標準庫。 |

工具數演進：**6 → 7 → 7 → 8 → 10 → 10**。

---

## [1.5.0] — 2026-12-07

**類型**：基礎設施 / 修復 ｜ **工具**：10（不變）｜ **破壞性**：否 ｜ **提交**：`e126dfc`

### 為什麼要改

Moodle 站點移到 Cloudflare WAF 之後，伺服器用 `urllib.request` 發請求，TLS 指紋與標頭順序都不像瀏覽器，回應直接是 HTML 挑戰頁（`Just a moment...`）而不是 JSON，對外表現為 HTTP `403`。

這個故障極易誤判，因為三種情況表面一樣：

- Token 真的失效 → 回 `invalidtoken`；
- Token 有效但服務未獲函式授權 → 回 `webservice_access_exception`；
- 被 WAF 攔截 → 在 Moodle 看到 Token **之前**就回 `403`。

當時的判定依據：同一枚 Token 用瀏覽器指紋的客戶端（`stealthy_fetch` + 過 Cloudflare）呼叫完全正常，證明憑證與授權都健康，卡住的只是請求層。

### 改了什麼

**新增**

- 可選導入 `curl_cffi`（`from curl_cffi import requests as _cf_requests`），並以 `try/except` 包裹，缺失時伺服器照樣啟動。
- `IMPERSONATE = "chrome"`：瀏覽器 TLS 指紋與標頭。
- `cf_client(fresh=False)`：全進程共用一個 `requests.Session`，讓首次挑戰取得的 `cf_clearance` cookie 持續發送。
- `403` / `429` 時重建 Session 並透明重試一次。

**變更**

- `moodle_call()` 與 `fetch_to_file()` 改走共用的 `curl_cffi` Session。
- `SERVER_VERSION` → `1.5.0`。

**保留**

- 不新增**必需**依賴：沒有 `curl_cffi` 時沿用原 `urllib` 路徑。
- 工具名稱、參數、回傳結構、排版一律不變；對行為良好的 Agent 而言此版本「無感」。

### 發佈後實測

| 檢查 | 結果 |
|---|---|
| `moodle_site_info` | `200`，Saint Francis University，Moodle 4.3.6，435 個函式 |
| `moodle_list_courses` | 20 門課，含本學期 6 門 |
| `moodle_pending_assignments(ahead_days=30)` | 87 項 |
| `moodle_quiz_status(course_ids=[28295])` | 12 項測驗，含作答狀態與最佳分 |
| `moodle_download_week` 列舉模式 | 回檔案清單與所屬板塊 |
| `fetch_to_file` | 下載 4,824,654 位元組 PDF，`application/pdf` |

### Agent 使用要點

- **看到 `403 Just a moment...` 不要換 Token。** 先 `moodle_site_info`：WAF 回的是 HTML，不是 Moodle 例外。換 Token 不但無效，還會毀掉可用的憑證。
- **執行環境必須真的裝了 `curl_cffi`。** 沒有時伺服器會靜默降級回 `urllib`，`403` 重現。自架執行環境：`pip install curl_cffi`。工具清單看不出實際走哪條傳輸，要配一次真實呼叫才能確認。
- **切勿每次請求新建 Session。** 新 Session 沒有 `cf_clearance`，必被挑戰；共用 `cf_client()` 就是為了 cookie 連續性。
- **改完 `server.py` 必須重連 MCP**（disable → enable 或重啟用戶端）。stdio 伺服器在記憶體中保留舊模組，不重連等於沒改。
- **`403` / `429` 最多試兩次**即停並回報。伺服器內建重試刻意只做一次，反覆衝撞會升級為更長的封鎖。
- `webservice_access_exception` **不是**傳輸問題，而是 Token 所屬服務未獲該函式授權，不要當 Cloudflare 處理。

### 升級動作

```bash
pip install curl_cffi      # 可選；在 Cloudflare 後面實質必需
# 然後重連 MCP 伺服器
```

`config.json`、工具、輸出皆不變。

---

## [1.4.0] — 2026-11-01

**類型**：功能 ｜ **工具**：8 → 10 ｜ **破壞性**：否 ｜ **提交**：`1546a70`

### 為什麼要改

兩個支援問題反覆出現：

1. 伺服器能啟動但取不到資料，通常是 `config.json` 出問題（路徑錯、含 BOM、JSON 不合法、Token 仍是佔位符、被環境變數覆蓋）。當時無法分辨是哪一種，只能人工開檔讀。
2. 新用戶不知道怎麼取得 Web Service Token；SSO 登入路徑不直觀——Token 頁面必須在登入狀態下才能開，而瀏覽器的 SSO session 不會直接給你 Token。

原本這兩個問題都靠人在對話裡一步步帶。此版本把知識搬進伺服器本身。

### 改了什麼

**新增**

- `moodle_config_status`——無需 Token 的自檢：解析後的 `config.json` 路徑、是否存在、解析結果、`MOODLE_URL` / `MOODLE_TOKEN` 環境變數、生效 URL、Token 來源（檔案 / 環境變數 / 佔位符）、是否仍為佔位符、長度。**Token 僅顯示前 4 位。**
- `moodle_setup_guide`——逐步取得 Token（瀏覽器 UI 路徑、SSO 注意事項、`config.json` 與環境變數兩種方式），隨時可呼叫。

**變更**

- 倉庫更名為 **`Moodle-MCP`**；`SERVER_VERSION` → `1.4.0`。

### Agent 使用要點

- **`TOKEN_MISSING` 是路由指令，不是要直接回報的錯誤。** 先 `moodle_config_status`，依它的判定處理，最後才把 `moodle_setup_guide` 給用戶。多數情況 Token 存在，只是路徑錯或環境變數優先級問題。
- **絕不回顯 Token。** `config_status` 已打碼；寫入新 Token 時只報長度與打碼預覽（`3f26****`）。
- `moodle_setup_guide` **一步一步轉述**，不要一次貼全文；SSO 那一步最常被跳過。
- 同時存在檔案 Token 與 `MOODLE_TOKEN` 時，**環境變數優先**；先看 `config_status` 再改 `config.json`，否則會誤判「改了沒用」。

### 升級動作

無。重連 MCP 以註冊新工具（預期 `tool_count = 10`）。

---

## [1.3.0] — 2026-10-27

**類型**：功能 ｜ **工具**：7 → 8 ｜ **破壞性**：否 ｜ **提交**：`f7c8ce9`（文件 `72f13bf`）

### 為什麼要改

Quiz 資料在 `mod_quiz`，作業 API 不涵蓋。於是所有測驗一律被標成「無法核驗」，和 Turnitin 併入同一個盲區。實務後果是：Agent 可以做完一輪課程檢查、宣告一切正常，卻漏掉一個從未作答的測驗。

`mod_quiz_get_user_attempts` 補上了測驗這一塊，只剩 `turnitintooltwo` 真正落在標準 Web Service 之外。

### 改了什麼

**新增**

- `moodle_quiz_status`——逐項回狀態（`submitted` / `in_progress` / `not_attempted` / `attempt_abandoned`）、作答次數、最佳分、開放窗口、時限與「窗口已關閉」標記。可用 `course_ids`、`only_pending` 過濾。

**變更**

- `moodle_weekly_digest` 改為指向 `moodle_quiz_status`，不再把測驗寫成無法核驗。
- `SERVER_VERSION` → `1.3.0`。

### Agent 使用要點

- **兩個呼叫要成對使用。** `moodle_pending_assignments` 只涵蓋作業；少了 `moodle_quiz_status` 的課程檢查在結構上就是不完整的。快速盤點用 `only_pending=true`。
- **`submitted` 即已完成，包含補考。** 較早的測驗出現較晚截止日屬正常的補考延期；一旦已交卷就記為完成，不要報漏做。
- **區分三種易混狀態**：`not_attempted` 且窗口開放＝可處理；`not_attempted` 且窗口關閉＝歷史遺漏，可回報但不可處理；`in_progress`＝有作答但未交卷，須在關窗前確認。
- 工具回的是**最佳分**，不是最後一次成績，不要自行按次數重算平均。
- Turnitin 仍是已知盲區，表述用「API 無法核驗」，不要寫成「未提交」。

### 升級動作

無。重連以註冊第 8 個工具。

---

## [1.2.0] — 2026-10-27

**類型**：修復 ｜ **工具**：7（不變）｜ **破壞性**：否 ｜ **提交**：`176a4b5`

### 為什麼要改

標題無法乾淨解析時，週號會按「位置 + 1」推斷。在真實課程上造成靜默錯位：

- `7. Binary Search Tree` 這類標題解析失敗時回退成前一節序號，落到錯誤的週；
- `General`、`Project Submission`、`Online Judge Questions` 這類總覽板塊本身沒有週號，卻被當成週重新編號，導致其後所有板塊整體偏移一週。

後果不只是顯示問題：下載到 `Week N` 的檔案被放進錯週，之後比對的是錯目錄，於是報出一堆假差異。

### 改了什麼

**修復**

- `section_week()` **只從標題讀週號**，移除位置回退。
- 新增 `section_label()`，無編號板塊保留自身名稱，不再被編成週號。
- 標題解析接受 `Week` / `Unit` / `Lesson` / `Chapter` / `Topic` 與純數字前綴（`7. Binary Search Tree`）。

**注意**

- 因此磁碟佈局會同時出現 `Week N/` 與非週目錄（如 `Online Judge Questions/`）。這是刻意設計，Agent 不得「修正」它。

### Agent 使用要點

- **不要用目錄順序推週號。** 以 `moodle_course_files` / `moodle_download_week` 列舉板塊，無編號的板塊名視為一等目錄。
- **鏡像前先驗證該週存在**：先不傳 `dest_root` 呼叫 `moodle_download_week`（列舉模式），它回「將要下載什麼」，該週不存在時低成本失敗。
- 檔名可能帶 `_<32位十六進制>` 後綴，比對本機目錄前先去後綴，否則每個檔案都會被當成缺失。
- 同名不同位元組 → 標記「待確認」，**不要覆蓋**；差異通常是改版 PDF。

### 升級動作

無。若曾用 1.1.0 同步過，重新跑一次列舉並複查週目錄——舊編號造成錯位的檔案**不會**自動搬移。

---

## [1.1.0] — 2026-10-27

**類型**：功能 ｜ **工具**：6 → 7 ｜ **破壞性**：否 ｜ **提交**：`8ccc46a`

### 為什麼要改

`moodle_course_files` 只回中繼資料。要讀一門課，等於讓 Agent 逐個開幾十條連結；而且兩件關鍵事情缺失：

- `pluginfile` 連結不帶 Token，無法直接抓取；
- 作業附件（`introattachments`）根本不在清單裡，學生最需要的檔案反而消失。

### 改了什麼

**新增**

- `moodle_download_week`——下載單週（`week=6`、`"Week 6"`）或全部（`week=all`）到本機根目錄，建立 `Week N` 子目錄、核對大小、跳過已存在的檔案。省略 `dest_root` 即為列舉（空跑）。
- 作業附件併入檔案清單（`mod_assign_get_assignments` → `introattachments`）。

**變更**

- `pluginfile` 連結帶上 Token，可直接抓取。
- `SERVER_VERSION` → `1.1.0`。

### Agent 使用要點

- **先空跑（不傳 `dest_root`）再下載**，是最省成本的「該週是否存在」驗證，也能預估規模。
- **同時比對檔名與大小。** 大小相同＝跳過；不同＝回報，不覆蓋。下載後複核位元組數，位數不符要刪掉殘檔，不要把壞檔留在目錄裡。
- `week=all` 屬批量操作：首次鏡像合適，例行檢查浪費。例行走「清單 vs 磁碟」差異，只補缺失。
- 下載器寫的是用戶要的檔案，不是快取。用戶期待課程目錄時，不要指到臨時目錄。

### 升級動作

無。

---

## [1.0.0] — 2026-10-27

**類型**：首發 ｜ **工具**：6 ｜ **提交**：`d3dcf70`

### 為什麼要有

用瀏覽器讀 Moodle 慢、有狀態、難自動化：儀表板藏起截止日、檔案樹要一層層點，而「什麼快到截止」沒有機器可讀的答案。Moodle Web Service 本身已提供 REST，但沒有 MCP 前端。

### 交付內容

六個唯讀工具，走 `webservice/rest/server.php`，僅用標準庫：

| 工具 | 用途 |
|---|---|
| `moodle_site_info` | 驗證 Token；站名、版本、當前用戶、可呼叫函式 |
| `moodle_list_courses` | 列出所有選修課程（id、shortname、fullname） |
| `moodle_recent_updates` | 近 N 天新增／更新的內容 |
| `moodle_pending_assignments` | 未提交項目，分臨期／逾期／無壓力 |
| `moodle_course_files` | 單門課的板塊結構與檔案（僅中繼資料） |
| `moodle_weekly_digest` | 一次性簡報：近期新增＋臨期＋逾期＋統計 |

至今仍成立的設計約束：stdio JSON-RPC 2.0、所有日誌走 `stderr`（stdout 只放訊框）、`config.json` 置於 `server.py` 同目錄、`MOODLE_URL` / `MOODLE_TOKEN` 可覆蓋，且**完全不具備寫入能力**。

### Agent 使用要點

- **新安裝一律先 `moodle_site_info`**，它兼作健康檢查與能力清單：帳號無權呼叫的函式不會出現在列表中。
- **`moodle_weekly_digest` 是「現在什麼狀況」的最佳單一入口**，一次往返就集齊新增、臨期、逾期與統計。
- **全部工具唯讀**，無法提交、編輯或刪除課業。用戶要求提交時要明確說做不到，不要嘗試。
- `moodle_recent_updates` 可能回傳沒有名稱的項目（`configuration`、`discussions`）與 `未设置` / null 時間戳：`core_course_get_updates_since` 未必回 `name` / `url`。這是站點端資料缺口，不是伺服器故障。

### 升級動作

不適用。

---

## 升級路徑

| 從 → 到 | 必要動作 | 說明 |
|---|---|---|
| 1.0.x → 1.1.x | 重連 | 新增 `moodle_download_week`，並含 URL 帶 Token 與作業附件修復 |
| 1.1.x → 1.2.x | 重連，並複查週目錄 | 週號邏輯變更，已下載檔案**不會**自動搬移 |
| 1.2.x → 1.3.x | 重連 | 新增 `moodle_quiz_status`，課程檢查應納入 |
| 1.3.x → 1.4.x | 重連 | 新增 `moodle_config_status`、`moodle_setup_guide`，倉庫更名 |
| 1.4.x → 1.5.x | `pip install curl_cffi` + 重連 | 在 Cloudflare 後面該庫實質必需；缺失會降級回 `urllib` 並回 `403` |
| 1.0.x → 1.5.x | 上述全部 | `config.json` 格式自始至終未變 |

本專案從未需要遷移 `config.json`，Token 始終是 `{ "url": ..., "token": ... }`。

---

## 已知限制（全版本）

| 限制 | 影響 | 變通方式 |
|---|---|---|
| Turnitin（`turnitintooltwo`）不在標準 Web Service 範圍 | 無法核驗提交狀態 | 表述為「API 無法核驗」；請用戶自行查看 Turnitin 區塊 |
| `core_course_get_updates_since` 可能不含 `name` / `url` | 簡報出現 `configuration`、`discussions`、`未设置` | 視為站點資料缺口；要辨識須按 component 解析 `itemids` |
| 無週結構課程（板塊制） | 不存在 `Week N` 目錄 | 工具照原樣回板塊，不要臆造週號 |
| 設計上唯讀 | 無法提交、編輯、刪除 | 刻意的範圍劃分——Token 洩漏也無法破壞課業 |
| Cloudflare 站點依賴 `curl_cffi` | 缺庫則 `403` | `pip install curl_cffi` 後重連 |

---

## 版本規則

- `MAJOR`：移除工具，或參數／回傳結構發生不相容變更。
- `MINOR`：新增工具，或既有工具出現新行為。
- `PATCH`：無介面變更的修復與文件。

`server.py` 的 `SERVER_VERSION` 是唯一事實來源，必須與本檔同步 bump。目前 `git` 未打 tag，版本常數與 bump 它的提交即作為標記。
