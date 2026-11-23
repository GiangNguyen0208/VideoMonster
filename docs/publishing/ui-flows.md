# UI flows (new users can follow these)

Everything starts with **sign-in**. After that, the menu is: Home, New video, **Library** (tabs **Projects** and **Videos**), **Posting** (tabs **Accounts**, **Queue**, **History**), Setup, Settings. Entry also from a finished project's Result panel (**Post this video**). All text exists in English and Vietnamese.

## Flow overview

```mermaid
flowchart TD
    A([Open Studio]) --> B{Signed in?}
    B -->|No, no users yet| B1[Create first account: username, password, save recovery codes]
    B -->|No| B2[Sign in]
    B1 --> K
    B2 --> K{Has an AI key in Setup?}
    K -->|No| K1["Setup: add your Gemini key - encrypted, only your jobs use it"]
    K1 --> K
    K -->|Yes| N[New video -> Spec mode -> render with YOUR key]
    N --> W[Library > Videos: render appears automatically]
    U[Upload a video from your computer] --> W
    W --> C[Posting > Accounts: add platform app, Connect channel]
    C --> H[Post: choose channels, fill fields]
    H --> I{When?}
    I -->|Now| J[Queue]
    I -->|Schedule| J2[Queue: scheduled]
    J --> L{Platform}
    J2 --> L
    L -->|YouTube| M[Worker uploads, processing, published]
    L -->|TikTok| T[Awaiting confirm card -> Confirm]
    T --> M
    M --> O([History: link to the post])
```

## Sign-in, first run and keys

| Screen | Element | Does |
|---|---|---|
| First run | **Create account** (username, display name, password >= 12 chars) | Creates the admin, shows **8 recovery codes once** (Copy / Download, must tick "I saved them") |
| Sign-in | Username, Password, **Sign in** | Slows down after repeated failures; same message for wrong user or password |
| Sign-in | **Use a recovery code** | Reset password with one code (each works once) |
| Header menu | Account: **Change password**, **Sessions** (sign out everywhere), **Sign out** | |
| Setup > **Your keys** | Provider row (for example Gemini), **Paste key**, **Save and check** | Key is encrypted for your account; the row shows only `••••1234`, last check and last use. **Delete** removes it |
| Setup | Notice | "Only you can use this key. The agent in your terminal uses the machine's own login, not this vault." |
| New video / Render | Banner when no key | "Add your Gemini key to start" with a button to Setup (project create and render return `key_required`) |
| Admin > **Users** | List, create user, disable, reset password | Admin only |
| Admin > **Unassigned projects** | Projects found on disk with no owner (made by the agent or CLI) | **Assign to...** |

First time after upgrading: the first admin is asked "Assign your N existing projects to this account?" and "Import the keys from `.env` into your vault?".

## Library > Videos tab (your warehouse)

| Element | Does |
|---|---|
| Grid/list | Cards with thumbnail, title, duration, size, aspect, badge `Project` or `Upload`, icons of channels it was posted to, `Stale`/`Missing` badges |
| Filters | Text, source, aspect (vertical for Shorts/TikTok) |
| **Upload video** | Pick or drag a file from the computer; progress bar; duplicates reuse the existing card |
| **Refresh** | Re-scan your projects (renders made by the agent or CLI are picked up automatically too) |
| Card **Post** | Opens the composer with this video |
| Card menu | Preview, Delete (blocked while a post is pending) |

Only **your** videos are listed. Intermediate files (for example `body.mp4`, `assembled.mp4`) and the demos are not shown.

## Posting > Accounts

| Element | Does |
|---|---|
| **Add platform app** | Dialog: platform (YouTube / TikTok), label, client id, client secret (write-only). Shows the **redirect URI to paste** into the Google Cloud or TikTok developer console, with a Copy button and the checklist for that platform |
| **Connect** (on an app) | Opens the platform's consent page in a new tab; on return the channel card appears. Repeat for each channel (pick the brand account on the consent screen) |
| Channel card | Avatar, name, platform, badge: `Connected` / `Login expired` / `Private only (app not audited)` |
| **Re-login** | Shown on `Login expired` cards. Opens the platform's consent page for **this** account; picking a different one is rejected. Then **Resume N posts** appears |
| **Edit app** | Change label or client secret (write-only) |
| **Defaults** | Default tags, privacy, AI label for that channel |
| **Disconnect** | Revokes the token at the platform, deletes local tokens. Blocked while posts are pending |

YouTube checklist shown in the dialog: enable YouTube Data API v3; create OAuth client "Desktop app" or "Web" with the redirect URI; publish the consent screen to Production or tokens expire in 7 days; keep default private until ready.
TikTok checklist: add Login Kit and Content Posting API; add the redirect URI; add yourself as a sandbox/target user; note that public posting needs TikTok's audit.

## Posting > composer (opened from a video's Post button)

1. **Videos**: one or several (from your Videos tab).
2. **Channels**: tick any number, across platforms.
3. **Per-platform tabs** appear for the ticked platforms.
   - **YouTube**: Title (100), Description (5000), Tags, Category, Privacy (private default), Schedule date/time with timezone shown, Thumbnail upload, "Made for kids" (required, explicit), "Contains AI-generated or altered content" (ON for generated videos), "Notify subscribers".
   - **TikTok**: Title/caption (2200). The fields below load **live from the creator's options** and the page says so: Privacy dropdown (no default; only allowed values), Allow comments / Duet / Stitch (off by default, greyed when the creator disabled them), Commercial content toggle -> "Your brand" / "Branded content", AI-generated label (ON for generated). Cover frame slider.
4. **Validation panel**: red errors block the button; yellow warnings do not (for example "vertical video under 3 min qualifies as a Short").
5. **Primary button**: **Publish now** or **Schedule** (date picker). A summary lists N videos x M channels and any TikTok posts that will wait for confirmation.

## Posting > Queue and History

| State chip | Meaning | Buttons |
|---|---|---|
| Scheduled | Waiting for its time | Edit, Cancel |
| Awaiting confirm (TikTok) | Due; needs you | **Review and confirm**, Cancel |
| Waiting for login | The account's login expired; post is kept | **Re-login**, then **Resume** |
| Queued / Uploading | Worker is on it, progress bar | Cancel (only before upload starts) |
| Processing | Platform is processing | none |
| Published | Done | **Open post** link |
| Failed | Error code + plain explanation | **Retry**, Edit |

### TikTok confirm dialog

Shows the video preview, the editable title/hashtags, the privacy dropdown (no default), the three toggles, commercial-content toggle, the **Music Usage Confirmation** text with a required checkbox, and **Confirm and post**. Studio re-queries creator info on open and refuses stale options.

## Sequence: connect a channel

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant UI as Studio UI
    participant API as Studio API
    participant DB as SQLite (.backlot/studio.db)
    participant P as Platform (Google / TikTok)
    U->>UI: Add platform app (client id + secret)
    UI->>API: POST /publish/apps
    API->>DB: insert platform_apps (secret encrypted)
    API-->>UI: app + redirect_uri to paste in console
    U->>UI: Connect
    UI->>API: POST /publish/channels/connect
    API->>DB: insert oauth_states (state, PKCE verifier)
    API-->>UI: authorize_url
    UI->>P: open consent page
    U->>P: approve
    P->>API: GET /publish/oauth/callback?code&state
    API->>DB: consume state (single use)
    API->>P: token exchange (+ verifier)
    API->>P: describe channel
    API->>DB: insert channels (tokens encrypted)
    API-->>UI: redirect /studio/channels?connected=id
```

## Sequence: Re-login after a login dies

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant UI as Studio UI
    participant API as Studio API
    participant DB as SQLite
    participant W as Publish worker (thread)
    participant P as Platform
    W->>P: refresh token
    P-->>W: invalid_grant
    W->>DB: account needs_reauth, its posts needs_login
    API-->>UI: banner "Login expired for <name>"
    U->>UI: Re-login
    UI->>API: POST /publish/channels/{id}/relogin
    API->>DB: oauth_states (bound to this account)
    API-->>UI: authorize_url
    U->>P: approve on the platform page
    P->>API: callback (code, state)
    API->>P: token exchange
    alt same account
      API->>DB: update tokens, status connected
      UI->>API: Resume N posts
      API->>DB: needs_login -> queued
    else different account
      API-->>UI: 409 wrong_account, nothing changed
    end
```

## Sequence: publish (YouTube) and schedule

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant UI as Studio UI
    participant API as Studio API
    participant DB as SQLite
    participant W as Publish worker (thread)
    participant Y as YouTube API
    U->>UI: Fill composer, Schedule 09:00
    UI->>API: POST /publish/posts (validate + create)
    API->>DB: insert publications (scheduled) + event
    API-->>UI: queue entry
    loop every poll
      W->>DB: claim due row (BEGIN IMMEDIATE ... RETURNING)
    end
    W->>Y: start resumable session (store upload_session)
    W->>Y: PUT chunks (heartbeat locked_until, bytes_sent)
    Y-->>W: 201 video resource
    W->>DB: state=processing -> published, external_url
    API-->>UI: SSE update (MAX updated_at poll), History shows link
```

## Sequence: TikTok confirm

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant UI as Studio UI
    participant API as Studio API
    participant DB as SQLite
    participant W as Publish worker (thread)
    participant T as TikTok API
    Note over DB: due time reached
    W->>DB: scheduled -> awaiting_confirm
    API-->>UI: SSE: awaiting confirm card
    U->>UI: Review and confirm
    UI->>API: GET creator options (live)
    API->>T: creator_info/query
    T-->>API: privacy options, toggles
    U->>UI: choose privacy, toggles, accept music declaration
    UI->>API: POST /publish/posts/{id}/confirm
    API->>DB: validate against fresh options, state=queued
    W->>DB: claim
    W->>T: video/init (FILE_UPLOAD)
    W->>T: PUT chunks
    loop poll
      W->>T: status/fetch
    end
    T-->>W: PUBLISH_COMPLETE
    W->>DB: published
```

## Use cases

| # | Situation | Path |
|---|---|---|
| UC0 | First launch | Create account -> save recovery codes -> Setup: add Gemini key -> make a video |
| UC1 | First YouTube upload | Posting > Accounts: Add app -> Connect -> Library > Videos -> Post (private) |
| UC2 | Same video to 3 channels, different titles | Composer, tick 3 channels, edit each tab |
| UC3 | Upload an existing file from the computer | Library > Videos > Upload video -> Post |
| UC4 | Weekly schedule | Composer -> Schedule per video |
| UC5 | TikTok post | Queue shows Awaiting confirm at due time -> Confirm |
| UC6 | Login expired | Banner and `Login expired` badge; pending posts wait as **Waiting for login**; Re-login, then **Resume N posts** |
| UC8 | A teammate on the same machine | They create their own account; they see only their own projects, videos, keys and channels |
| UC9 | Forgot password | Sign-in > Use a recovery code; if none left, the machine owner runs `python -m backlot reset-password <user>` |
| UC7 | Quota exceeded | Post moves to the next quota window automatically with an event in the timeline |
