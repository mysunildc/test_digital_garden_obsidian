---
{"dg-publish":true,"dg-permalink":"google-oauth2-service-account-setup","permalink":"/google-oauth2-service-account-setup/","title":"google-oauth2-service-account-setup","tags":["google-oauth2","service-account","domain-wide-delegation","oauth","https","tutorial"],"dgShowToc":true,"created":"2026-06-16T16:58:00.656+08:00","updated":"2026-06-16T17:41:32.702+08:00","dg-note-properties":{"title":"google-oauth2-service-account-setup","description":"一步步設定 Google OAuth2 網域登入與 Service Account 網域委派（domain-wide delegation）：建立 Cloud 專案、OAuth 用戶端、HTTPS 憑證（多語言）、讀取 Directory、用群組控管功能權限，含對照表與除錯表。","tags":["google-oauth2","service-account","domain-wide-delegation","oauth","https","tutorial"],"created":"2026-06-16T16:58","updated":"2026-06-16T17:37","date created":"2026-06-16 16:58:00","date modified":"2026-06-16 17:41:30"}}
---


教你替自己的網頁應用接上兩件事：
**(A)** 只允許「自家 Google Workspace 網域」的帳號登入
**(B)** 後端用 **Service Account + 網域委派（domain-wide delegation）** 讀取目錄資料（使用者、群組成員）
並進一步**用 Google 群組控管功能權限**。從建立 Cloud 專案、OAuth 用戶端、HTTPS 憑證（多語言做法），到網域委派授權，逐步、附對照表與除錯表。

> [!abstract] 適用範圍與前置需求
> - **適用**：任何後端框架（Java / Node / Python / .NET / Go / PHP / Ruby…）。
> - **前置**：一個 **Google Workspace** 網域、能進 Google Cloud Console 的帳號、一位**超級管理員**（最後委派那步要用）。
> - **產出**：`client-id` / `client-secret`、Service Account 金鑰 `sa.json`、TLS 憑證。
> - **難度 / 時間**：中等，約 30–60 分鐘（委派授權生效可能再等幾分鐘）。

```mermaid
flowchart TD
    U["使用者瀏覽器"] -->|"① 用 Google 登入 (OAuth2)"| APP["你的 App"]
    APP <-->|"client-id / client-secret"| G1["Google OAuth2 / OIDC"]
    APP -->|"② sa.json + 模擬管理員 (impersonate)"| G2["Directory API"]
    G2 -->|"讀使用者 / 群組成員"| APP
    APP -->|"hasMember 判斷功能權限"| U
```

---

## 先搞懂：你會用到兩組「完全不同」的憑證

這是初學者最常踩的雷 —— 把兩個都叫「Client ID」的東西搞混，導致登入成功卻讀不到資料，或群組判斷全失敗。

| 憑證 | 用途 | 產出 | 填到哪 |
| --- | --- | --- | --- |
| **(A) OAuth 用戶端** | 使用者「用 Google 登入」 | `client-id`（結尾 `.apps.googleusercontent.com`）+ `client-secret` | 你的 **App 設定** |
| **(B) Service Account** | 後端自己呼叫 Google API（讀使用者/群組） | 金鑰 `sa.json` + 一個 **21 位數字 Client ID** | 數字 ID 填 **管理主控台的網域委派** |

> [!danger] 最常見的雷：兩個 Client ID 別搞混
> **(A) 的 `...apps.googleusercontent.com`** 和 **(B) 的 21 位數字**都被稱作「Client ID」，但用途、填的地方完全不同。貼錯位置就會出現「登入沒問題、但讀不到名字 / 部門」或「群組權限全失效」。

---

## 佔位值對照（請換成你自己的）

本教學一律用下列佔位值，照做時請整段替換成你的實際值。

| 佔位值 | 代表 | 你的範例 |
| --- | --- | --- |
| `example.com` | 你的 Google Workspace 網域 | 如 `yourschool.edu` / `yourcompany.com` |
| `app.example.com` | 你的 App 對外網域（FQDN） | 如 `portal.yourcompany.com` |
| `admin@example.com` | 被模擬的管理員帳號 | 有讀目錄權限的管理員 |
| `staff@example.com` | 允許登入的群組（選用） | 如全體員工群組 |
| `My App` / `my-app` | App 顯示名稱 / 專案 ID | 自取 |
| `myapp` / `changeit` | keystore alias / 憑證密碼 | 自取（密碼請用強密碼） |

> [!info] 安全提醒
> 本文所有金鑰、密碼皆為**佔位範例**。正式環境請用自己的強密碼，且**不要把 `client-secret`、`sa.json`、憑證私鑰提交進版本庫**（加入 `.gitignore`）。

---

## 步驟 1：建立 / 選擇 Google Cloud 專案

1. **開 Google Cloud Console** — 開 [console.cloud.google.com](https://console.cloud.google.com/)，用能管理的帳號登入。
2. **建立專案** — 左上角專案下拉 →「新增專案 / NEW PROJECT」→ 名稱填如 `my-app`，**機構（Organization）選你的 `example.com`**（這樣才能把同意畫面設成「內部」、免 Google 審查）→ 建立。建立後確認右上角已切到此專案。

---

## 步驟 2：啟用 Admin SDK API

只有「後端要讀使用者 / 群組」時才需要這步（即 (B) Service Account 的用途）。純做登入可略過。

1. **開 API 程式庫** — 開 [Admin SDK API 啟用頁](https://console.cloud.google.com/apis/library/admin.googleapis.com)（或搜尋「Admin SDK API」）。確認上方是你的專案。
2. **按「啟用 / ENABLE」** — 沒啟用，後端查群組成員 / 讀使用者資料會失敗。

---

## 步驟 3：設定 OAuth 同意畫面（Audience = 內部）

1. **開 Google Auth Platform** — 開 [console.cloud.google.com/auth/overview](https://console.cloud.google.com/auth/overview)（舊稱「OAuth consent screen」，2025 起併入「Google Auth Platform」）。第一次進會請你按「開始設定 / Get started」。
2. **填基本資料（Branding）** — App name 填 `My App`；User support email、開發者聯絡 email 選 / 填你的信箱 → 儲存。
3. **Audience 選「內部 Internal」** — 只有 `example.com` 帳號能用、**免 Google 驗證審查**。登入只用到 `openid / email / profile` 等非敏感範圍，免額外加 scope。

> [!info] 沒有 Workspace？
> 若你**沒有** Workspace、要開放任意 Gmail 帳號登入 → 只能選 **External**，且用到敏感範圍時需送 Google 審查。本教學以「自家網域內部使用」為主。

---

## 步驟 4：建立 OAuth 用戶端 →（A）取得 client-id / client-secret

1. **開「用戶端 Clients」** — 開 [console.cloud.google.com/auth/clients](https://console.cloud.google.com/auth/clients)（舊路徑：APIs & Services → Credentials → Create Credentials → OAuth client ID）。
2. **建立用戶端** — 按「建立用戶端 / CREATE CLIENT」→ **類型選「網頁應用程式 / Web application」**，名稱自取。
3. **⭐ 填「已授權的重新導向 URI」** — 路徑**由你的框架決定**（見下表），但規則一致：**必須是 HTTPS、要一字不差**。例（Spring Security）：

    ```text
    https://app.example.com/login/oauth2/code/google
    ```

    「已授權的 JavaScript 來源」一般 server-side 流程可留空。
4. **⭐ 複製兩個 KEY** — 建立後對話框會顯示 **Client ID**（`...apps.googleusercontent.com`）與 **Client secret**（`GOCSPX-...`），兩個都複製 / 下載 JSON 留存，填進你的 App 設定。

### 各框架的「預設 redirect URI 路徑」對照

| 框架 / 函式庫 | 預設 callback 路徑 |
| --- | --- |
| Spring Security (Java) | `/login/oauth2/code/google` |
| NextAuth.js / Auth.js (Node) | `/api/auth/callback/google` |
| Passport (passport-google-oauth20) | 自訂，常見 `/auth/google/callback` |
| django-allauth (Python) | `/accounts/google/login/callback/` |
| Flask-Dance / Authlib (Python) | 自訂，如 `/login/google/authorized` |
| ASP.NET Core Google 驗證 (.NET) | `/signin-google` |
| OmniAuth (Ruby) | `/auth/google_oauth2/callback` |
| Google API Client (PHP) | 由你 `setRedirectUri()` 設定 |

> [!warning] redirect_uri_mismatch
> redirect URI 與實際差一個字（少 `s`、少連接埠、host 用 IP、路徑打錯）就會出 `redirect_uri_mismatch`。Console 填的，要和你 App 實際送出的**完全一致**。可以填多條（dev / 正式各一）。

---

## HTTPS 與憑證（OAuth 強制）

**Google OAuth2 強制 redirect URI 必須是 `https`**（只有 `http://localhost` 開發例外）。所以你的 App 對外一定要走 HTTPS，不能用純 http、不能用 IP。要跑 HTTPS 就得有一張 **TLS 憑證**。下面三種做法擇一：

| 做法 | 說明 |
| --- | --- |
| **🧩 反向代理（推薦・最通用）** | 用 nginx / Caddy 在前面終結 TLS，後端照舊跑 http。**與你用什麼語言無關**，最省事。 |
| **🧰 由 App 直接提供 TLS** | 各語言自己讀憑證起 HTTPS（Java keystore、Node/Go PEM、.NET pfx…）。少一層代理但要處理憑證格式。 |
| **🪪 憑證來源** | 公開網域→用 **Let's Encrypt**（免費、免警告）；內部 / 開發→**自簽**（會有一次瀏覽器警告）。 |

### 做法一：反向代理終結 TLS（通用，推薦）

不論後端是哪種語言，這是最簡單、最不會出錯的方式。代理負責 HTTPS，後端只跑 http。

**Caddy（自動 Let's Encrypt，最省事）** —— 會**自動申請與續期**憑證（需公開 DNS 指到本機、且 80/443 對外可達）：

```text
app.example.com {
    reverse_proxy localhost:8080
}
```

**nginx + certbot（Let's Encrypt）**：

```nginx
server {
    listen 443 ssl;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-Proto https;   # 關鍵：讓後端知道外層是 https
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    }
}
```

> [!warning] 在代理後面：務必讓 App 信任轉發標頭
> 否則 App 可能用 http 去組 redirect URI 而對不上：
> - **Spring Boot**：設 `server.forward-headers-strategy=framework`（或 native）。
> - **Express (Node)**：`app.set('trust proxy', true)`。
> - **Django**：`SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO','https')`。
> - **ASP.NET Core**：用 `UseForwardedHeaders`。

### 做法二：自簽憑證（內部 / 開發用，openssl 通用）

`openssl` 跨平台、產出的 PEM 幾乎任何語言都吃；Java / .NET 再轉成 PKCS12 即可。自簽會讓瀏覽器首次跳一次「不是私人連線」警告（按繼續即可，或把憑證匯入信任根 / 用 MDM 推送以免警告）。

**產生自簽 PEM（key.pem + cert.pem）**：

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
  -keyout key.pem -out cert.pem \
  -subj "/CN=app.example.com" \
  -addext "subjectAltName=DNS:app.example.com"
```

> [!info] 一定要設 SAN
> 現代瀏覽器看的是 **SAN（subjectAltName）**，不是 CN，所以 `-addext "subjectAltName=DNS:..."` 一定要加，且要與你的對外網域一致。

**轉成 PKCS12（給 Java keystore / .NET pfx 用）**：

```bash
openssl pkcs12 -export \
  -in cert.pem -inkey key.pem \
  -out keystore.p12 -name myapp \
  -passout pass:changeit
```

### 做法三：各語言「直接」提供 HTTPS（不用代理）

若你不想架代理、要讓 App 自己起 HTTPS，依語言挑下面對應做法。

**Java（Spring Boot，PKCS12 keystore）** — `application.properties`：

```properties
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12   # 或 file:/path/to/keystore.p12
server.ssl.key-store-type=PKCS12
server.ssl.key-store-password=changeit
server.ssl.key-alias=myapp
```

用 keytool 直接產自簽 keystore：

```bash
keytool -genkeypair -alias myapp -keyalg RSA -keysize 2048 -validity 3650 \
  -storetype PKCS12 -keystore keystore.p12 \
  -storepass changeit -keypass changeit \
  -dname "CN=app.example.com" -ext "SAN=dns:app.example.com"
```

> [!danger] Java 版本相容陷阱
> 用**較新版 JDK** 的 keytool 產的 PKCS12，預設用較新的加密演算法（PBE），**較舊的 JRE 可能讀不到**、載入時 TLS 交握失敗。解法：用與「執行環境相符（或更舊）」版本的 keytool 產生；或用 openssl 產 PKCS12 並指定相容演算法（加 `-keypbe PBE-SHA1-3DES -certpbe PBE-SHA1-3DES -macalg sha1`）。另外注意：機器上 `keytool` 指到的 Java 版本，未必等於你 `java` 的版本，最好用**絕對路徑**指定正確的 keytool。

**Node.js（PEM）**：

```javascript
const https = require('https');
const fs = require('fs');
const app = require('./app'); // 你的 Express app

https.createServer({
  key:  fs.readFileSync('key.pem'),
  cert: fs.readFileSync('cert.pem'),
}, app).listen(8443, () => console.log('HTTPS on :8443'));
```

**Python**：

```python
# Flask（開發用）
app.run(host="0.0.0.0", port=8443, ssl_context=("cert.pem", "key.pem"))
# 或臨時自簽：ssl_context="adhoc"（需 pip install pyopenssl）

# 正式：建議用 gunicorn/uvicorn 跑 http，前面交給 nginx 終結 TLS（做法一）
```

**.NET（Kestrel，PKCS12 / pfx）** — `appsettings.json`：

```json
"Kestrel": {
  "Endpoints": {
    "Https": {
      "Url": "https://0.0.0.0:8443",
      "Certificate": { "Path": "keystore.p12", "Password": "changeit" }
    }
  }
}
```

**Go（PEM）**：

```go
log.Fatal(http.ListenAndServeTLS(":8443", "cert.pem", "key.pem", handler))
```

---

## 步驟 5：建立 Service Account →（B）下載金鑰 JSON

1. **開「服務帳戶」** — 開 [console.cloud.google.com/iam-admin/serviceaccounts](https://console.cloud.google.com/iam-admin/serviceaccounts)（確認專案正確）。
2. **建立服務帳戶** — 按「建立服務帳戶」→ 名稱自取 → 建立並繼續 → 角色（Role）這步可**留空**（讀目錄不靠專案 IAM 角色，靠下一步的網域委派）→ 完成。
3. **⭐ 產生金鑰（JSON）** — 點進該服務帳戶 →「金鑰 / KEYS」→「新增金鑰」→「建立新的金鑰」→ 類型選 **JSON** → 建立，瀏覽器會下載一個 `.json`。改名 `sa.json` 放到 App 讀得到的地方（**勿入版控**）。

### 各語言載入 sa.json 並「模擬管理員」的函式庫

| 語言 | 函式庫 / 關鍵呼叫 |
| --- | --- |
| Java | `google-auth-library` + `google-api-services-admin-directory`；`GoogleCredentials.fromStream(..).createScoped(..).createDelegated(admin)` |
| Node.js | `googleapis`；`new google.auth.JWT({ keyFile, scopes, subject: admin })` 或 `GoogleAuth({ clientOptions:{ subject } })` |
| Python | `google-api-python-client` + `google-auth`；`Credentials.from_service_account_file(..., scopes=..).with_subject(admin)` |
| Go | `google.golang.org/api/admin/directory/v1`；JWT config 設 `Subject = admin` |
| .NET | `Google.Apis.Admin.Directory.directory_v1`；`GoogleCredential.FromFile(..).CreateScoped(..).CreateWithUser(admin)` |

> [!info] 「模擬（impersonate / subject）」是網域委派的核心
> 服務帳戶**不是用自己身分**讀資料，而是「代表某位管理員」去讀。所以一定要指定 `subject = admin@example.com`，而那位管理員要有讀目錄的權限（步驟 8）。

---

## 步驟 6：記下服務帳戶的「數字 Client ID」

在服務帳戶「詳細資料 / DETAILS」分頁，找到 **Unique ID / 用戶端 ID**（約 21 位純數字，**不是** `.apps.googleusercontent.com` 那個）。複製它，下一步要貼到管理主控台。

> [!info] 也可從 sa.json 找
> 這個數字也在 `sa.json` 的 `"client_id"` 欄位。

---

## 步驟 7：網域委派授權（管理主控台，需超級管理員）

1. **開網域委派頁** — 用**超級管理員**開 [admin.google.com/ac/owl/domainwidedelegation](https://admin.google.com/ac/owl/domainwidedelegation)（路徑：admin.google.com → 安全性 → 存取權與資料控管 → API 控制項 → 網域整體委派）。
2. **新增** — 按「新增 / Add new」。
3. **⭐ 貼數字 Client ID** — 「用戶端 ID」欄貼**步驟 6 的 21 位數字**。
4. **⭐ 貼 OAuth 範圍（逗號分隔）** — 貼上你的 App 真正需要的 scope。例如「唯讀使用者 + 唯讀群組成員」：

    ```text
    https://www.googleapis.com/auth/admin.directory.user.readonly,https://www.googleapis.com/auth/admin.directory.group.member.readonly
    ```

    按「授權 / Authorise」。**範圍給愈窄愈安全**，需要寫入才用非 readonly。

> [!warning] 委派授權注意事項
> - Google 對部分高權限管理動作有**多方核准（multi-party approval）**，這筆授權可能需要**第二位超級管理員**核准才生效。
> - 授權生效有時要等幾分鐘到一小時；剛設好就讀不到，先別急著改設定。
> - DWD 設定的 scope 要與程式碼 `createScoped` / `scopes` 要求的**一致**，否則會 401 / 403。

---

## 步驟 8：確認被模擬管理員有讀取權

你在程式裡指定的 `subject`（`admin@example.com`）必須在 Workspace 具備**讀取使用者與群組**的管理權（超級管理員可，或具「使用者讀取＋群組讀取」的自訂管理員角色）。後端是「以服務帳戶代表這位管理員」查資料，這位管理員沒權限就一樣讀不到。

---

## 實用延伸：用 Google 群組控管「功能權限」

既然後端已能讀群組成員（步驟 5～8），一個超實用的應用就是**用 Google 群組決定誰能用哪個功能**（feature gating）：把人加進群組＝給權限、移除＝收回。集中、即時、免改程式、免發名單。

**運作模式**：每個受保護功能對應**一個群組**；請求進來時，後端呼叫 Directory API 的 `members.hasMember(groupEmail, userEmail)`，是成員才放行。例如：

| 功能 | 對應群組（範例） |
| --- | --- |
| 能登入 / 一般功能 | `staff@example.com` |
| 進階功能（如批次匯入、管理頁） | `app-admins@example.com` |

> [!warning] 這不是 Google Workspace 的「管理員角色」
> 這是「你 App 自己的授權邏輯」，用 Google 群組當名單 —— **不是** Workspace 的 Admin roles。被授權者**不需要**是 Workspace 管理員，只要在那個一般群組裡即可。

### 在 admin.google.com 設定

1. **開「群組」** — [admin.google.com/ac/groups](https://admin.google.com/ac/groups)（admin.google.com → Directory → Groups）。
2. **建立群組** — 「Create group」→ 設名稱與**群組 email**（如 `app-admins@example.com`）。
3. **加成員 = 授權** — 進群組 → **Members** → **Add members** → 加人；移除即收回。
4. **在 App 設定對應** — 把該群組 email 設成你功能對應的設定值，程式裡用 `hasMember` 檢查。

### 後端檢查（各語言呼叫 `members.hasMember`）

```java
// Java
directory.members().hasMember(group, email).execute().getIsMember();
```

```javascript
// Node (googleapis)
await admin.members.hasMember({ groupKey: group, memberKey: email });
```

```python
# Python (google-api-python-client)
service.members().hasMember(groupKey=group, memberKey=email).execute()["isMember"]
```

> [!danger] 務必在後端檢查，不能只靠前端隱藏按鈕
> 正確做法：UI 隱藏入口 **且** 每個受保護 API 端點都再驗一次群組成員，非成員回 403 / 轉走。

> [!info] scope、生效時間與巢狀群組
> `hasMember` 需要 `admin.directory.group.member.readonly` 範圍（步驟 7 已授權）。成員變更近即時，但 Directory 查詢可能有**短暫快取**；群組支援**巢狀**成員一併認列。

---

## 對照總表：哪個值 → 填到哪裡

| 取得的值 | 範例格式 | 填到哪裡 |
| --- | --- | --- |
| (A) OAuth **Client ID** | `...apps.googleusercontent.com` | 你的 App 設定（OAuth client-id） |
| (A) OAuth **Client secret** | `GOCSPX-...` | 你的 App 設定（OAuth client-secret） |
| (A) 重新導向 URI | `` `https://app.example.com/<框架 callback 路徑>` `` | OAuth 用戶端設定頁（Console） |
| (B) Service Account 金鑰 | 下載檔 → `sa.json` | App 讀得到處（勿入版控） |
| (B) Service Account **數字 ID** | 21 位數字 | **管理主控台**網域委派 |
| (B) 委派 scopes | `admin.directory.*.readonly` | 管理主控台網域委派 |
| 被模擬管理員 | `admin@example.com` | 程式碼 `subject` / impersonate 設定 |
| TLS 憑證 | PEM / PKCS12 / pfx | 反向代理 或 App TLS 設定 |

---

## 常見錯誤除錯

| 症狀 | 多半是這裡沒設好 |
| --- | --- |
| `redirect_uri_mismatch` | Console 的重新導向 URI 與 App 實際送出的不一致（少 `s` / 少連接埠 / 用了 IP / 框架 callback 路徑打錯）。要一字不差。 |
| 登入後又被導回 http / URI 變 http | 在反向代理後面，App 沒信任 `X-Forwarded-Proto`。設好 forwarded-headers（見做法一）。 |
| HTTPS 連不上 / TLS 交握失敗 / keystore 載入錯誤 | 憑證格式或密碼 / alias 不符；Java 用了較新 JDK 的 keytool 致舊 JRE 讀不到；SAN 與網域不符。 |
| 讀目錄 401 / 403 / `unauthorized_client` | 網域委派的**數字 ID** 或 **scope** 沒設對 / 沒生效；或程式要求的 scope 比委派的多。 |
| 登入正常但讀不到使用者名字 / 部門 / 群組 | 被模擬管理員沒讀目錄權；DWD 還沒生效（等幾分鐘）；或該欄位在 Workspace 本來就空白。 |
| 只想「擋住外部帳號」卻擋不掉 | 用 OIDC 的 `hd` claim 比對你的網域，並在**後端**驗證（前端參數可被偽造，務必後端再驗一次）。 |
