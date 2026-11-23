# Hướng dẫn dùng VideoMonster Studio (cho người mới)

Studio là trang web chạy trên máy bạn. Bạn **chọn, điền, bấm duyệt** trên web. Phần "suy nghĩ" (viết yêu cầu, kịch bản, kế hoạch) do **AI agent** (Claude Code) làm. Phần "làm video" do **Gemini** và `ffmpeg` làm.

> Ảnh trong tài liệu nằm ở `docs/ui-guide/img/`. Chụp từ bản Studio chạy ở `http://127.0.0.1:4751/studio/` (Docker mặc định: `http://localhost:4750/studio/`).

## 0. Chuẩn bị (làm 1 lần)

| Việc | Cách làm | Kiểm tra |
|---|---|---|
| Có key Gemini (trả phí) | Đặt `GEMINI_API_KEY` trong `.env`, khởi động lại server/container | Trang **Setup** hiện "Voice-over / AI images / AI video clips ✓" |
| Cài `ffmpeg` | Có sẵn trong Docker image | Trang Setup, mục "Editing & rendering" ✓ |
| Có Claude Code | Mở terminal tại thư mục dự án | Gõ `claude` chạy được |

Key Gemini phải thuộc Google project **đã bật billing**. Free tier sẽ bị lỗi `429 RESOURCE_EXHAUSTED` khi tạo ảnh/video.

## 1. Bức tranh tổng thể

Có 3 bên: **Bạn** (trên web), **Studio** (web + backend), **Agent** (Claude Code ở terminal). Bạn chỉ cần dán **1 lệnh** vào terminal. Mọi thao tác còn lại làm trên web.

```mermaid
flowchart TD
    A([Mở Studio]) --> B[New video: 4 bước wizard]
    B --> C[Create video]
    C --> D[/Studio hiện lệnh: claude '/spec-reel Continue Studio project ID'/]
    D --> E[Dán lệnh vào terminal, Agent bắt đầu]
    E --> F[Agent viết Requirements]
    F --> G{{GATE 1 trên web: Duyệt Requirements}}
    G -->|Request changes| F
    G -->|Approve| H[Agent viết Plan/Spec]
    H --> I{{GATE 2 trên web: Duyệt Plan}}
    I -->|Request changes| H
    I -->|Approve| J[Bấm Start making the video]
    J --> K[Gemini làm từng phần + kiểm tra + ffmpeg ghép]
    K --> L{Tất cả đạt?}
    L -->|Có| M([Result: xem + tải video])
    L -->|Một số lỗi| N[Agent sửa job lỗi]
    N --> O{{GATE 2': duyệt phần đã sửa}}
    O --> J
    G -->|Stop| Z([Dừng project])
    I -->|Stop| Z
```

Thứ tự bắt buộc: **Requirements → Plan → Make → Result**. Không bỏ qua, không duyệt gộp.

### Ai làm gì (sequence)

```mermaid
sequenceDiagram
    autonumber
    actor U as Bạn (trình duyệt)
    participant S as Studio (web + backend)
    participant A as Agent (Claude Code)
    participant G as Gemini + ffmpeg
    U->>S: New video, điền wizard, Create video
    S-->>U: Hiện lệnh /spec-reel Continue Studio project ID
    U->>A: Dán lệnh vào terminal
    A->>S: Ghi artifacts/requirements_brief.json
    S-->>U: Trang project hiện Step 1 (live, không cần F5)
    U->>S: Điền input, chọn improvement, bấm Approve requirements
    S->>A: Ghi quyết định (studio/decisions)
    A->>S: requirements approve, rồi ghi production_spec.json
    S-->>U: Step 2: Approve the plan
    U->>S: Bấm Approve plan
    A->>S: spec approve, rồi báo "bấm Make trên Studio"
    U->>S: Bấm Start making the video
    S->>G: Chạy từng job (ảnh, giọng, video), kiểm tra, ghép
    G-->>S: final.mp4 + report
    S-->>U: Step 4 Result: xem, tải
```

## 2. Từng màn hình

### 2.1 Home (`/studio/`)

![home](img/01-home.png)

| Thành phần | Bấm vào thì |
|---|---|
| **New video** (nút cam trên cùng, hoặc menu) | Mở wizard tạo video |
| Thẻ trong **Your videos** | Mở trang project đó (trạng thái hiện trên thẻ: *Not started*, *Waiting for you*, *Video ready*) |
| Bộ lọc **All / Waiting for you / In progress / Needs attention / Finished** | Lọc danh sách. **Waiting for you** là những project đang chờ bạn duyệt |
| **Try a demo** → *Render again* | Render video mẫu miễn phí, không cần key |
| **EN / VI** | Đổi ngôn ngữ giao diện |
| Chấm **Connected** | Xanh = web đang nối được backend |

### 2.2 Tạo video: wizard 4 bước (`/studio/new`)

#### Bước 1: What do you want to make?

![step1](img/02-new-step1-goal.png)

- **Chọn 1 thẻ loại video** (ví dụ *Trailer or teaser*, *Explain a topic*). Bấm thẻ là sang bước 2.
- Thẻ có nhãn *Uses your own video files* cần bạn có sẵn footage.
- Các tab **All / Animation & graphics / Stories & presenters / Your own footage / Tech & demos** chỉ để lọc thẻ.
- Ô **Make something like this** (dán link video mẫu) là tính năng *coming soon*.

#### Bước 2: Tell us about it

![step2](img/03-new-step2-topic.png)

| Trường | Bắt buộc | Điền gì |
|---|---|---|
| **What is the video about?** (`topic`) | **Có** | Mô tả video. Càng cụ thể càng tốt. Bấm câu **Try:** để dùng mẫu |
| **Who is it for?** | Không | Khán giả, ví dụ "dân văn phòng" |
| **Where will it be posted?** | Không | YouTube 16:9, Shorts/Reels/TikTok 9:16, LinkedIn 1:1. Quyết định tỉ lệ khung hình |
| **How long?** | Không | 15 / 30 / 60 / 90 s hoặc Custom |
| **Tone** | Không | Friendly, Energetic, Dramatic... (chọn được nhiều) |
| **Advanced** (mở ra) | Không | `must_include` (cụm bắt buộc có), `avoid` (cụm cấm), `language` (ngôn ngữ) |

Bấm **Next**. **Save draft** là *coming soon*.

#### Bước 3: Look & budget

![step3](img/04-new-step3-look.png)

| Mục | Ý nghĩa |
|---|---|
| **Visual style** | Chọn phong cách có sẵn, hoặc **Let the agent choose** (khuyên dùng khi chưa rõ) |
| **Music & sound** | Chọn nhạc từ thư viện hoặc kéo thả file vào. Để trống = agent đề xuất |
| **Budget limit (USD)** | Trần chi tiêu. Agent hỏi lại nếu vượt. Với spec-mode, tổng ước tính phải nhỏ hơn hoặc bằng số này |
| **Advanced** (mở ra) | Xem bên dưới |

![advanced](img/05-new-step3-advanced-spec-mode.png)

**Advanced, ô quan trọng nhất: _How it is made_**

| Lựa chọn | Dùng khi |
|---|---|
| **Step by step with the agent** | Quy trình cũ: agent làm và hỏi nhiều bước |
| **Plan once, Gemini makes it (saves AI cost)** | **Chế độ spec**: duyệt 2 lần rồi Gemini tự làm. Tiết kiệm token Claude. Cần key Gemini |

Các ô khác: **Rendering engine** (Remotion/HyperFrames, chỉ là ưu tiên), **Look**, **Review points** (*At key steps* hoặc *After every step*).

#### Bước 4: Review & create

![step4](img/06-new-step4-review.png)

- Kiểm tra lại. Mỗi dòng có nút **Change** để quay lại sửa.
- **Title**: tên hiện ở Library, có thể giữ gợi ý.
- Bấm **Create video**. Studio tạo thư mục `projects/<id>` và chuyển sang trang project. **Chưa tốn tiền.**

### 2.3 Trang project: gửi lệnh cho Agent

Sau khi tạo, trang project hiện **"1. Send this to your agent"** với các tab **Claude Code / Codex / Cursor**.

1. Chọn tab **Claude Code**.
2. Bấm **Copy**. Lệnh có dạng: `claude "/spec-reel Continue Studio project <id>"`.
3. Mở terminal ở thư mục dự án, dán và Enter.
4. Quay lại trình duyệt. Trang **tự cập nhật** (chữ *Live*), không cần F5.

Thanh tiến trình trên cùng gồm 4 bước:

| Bước | Trạng thái có thể gặp |
|---|---|
| **1 Requirements** | *waiting for the agent* → *needs you* → *approved* |
| **2 Plan** | *locked* (chưa tới lượt) → *needs you* → *approved* |
| **3 Make it** | *locked* → *ready* → *running* → *some parts failed* hoặc *done* |
| **4 Result** | *needs you* (chưa có video) → *delivered* |

Tab phụ: **Storyboard** (cảnh), **Decisions** (lịch sử bạn đã duyệt), **Activity** (nhật ký). Phần **Footage & links** cho upload file hoặc dán link video tham khảo.

### 2.4 Gate 1: duyệt Requirements

![gate1](img/07-gate1-requirements.png)

Agent viết xong, trang hiện **Step 1 · Check we understood your request**. Đọc từ trên xuống:

| Khối | Là gì | Bạn làm |
|---|---|---|
| **What we will make** | Tóm tắt, thời lượng, tỉ lệ, ngân sách | Kiểm tra đúng ý chưa |
| **Goals** | Mục tiêu, kèm "Done when" (cách kiểm tra đạt) | Đọc |
| **Not included** | Những thứ **không** làm | Đọc |
| **Who watches, and what happens** | Kịch bản người xem | Đọc |
| **Assumptions** | Điều agent tự giả định | Sai chỗ nào thì bấm *Request changes* |
| **What we need from you** | **Ô nhập của bạn** | **Điền (xem bảng dưới)** |
| **Improvements** | Đề xuất nâng cấp, kèm giá và rủi ro | Tick cái muốn. Mục **Recommended** được chọn sẵn |

**What we need from you: các ô nhập**

| Ô | Loại | Ý nghĩa |
|---|---|---|
| **Narration and subtitle language** (`required`) | chọn `en` / `vi` | Ngôn ngữ lời đọc và phụ đề |
| **Where does the voice come from?** (`required`) | `gemini` / `upload` | Giọng Gemini hay file ghi âm của bạn |
| **Gemini voice** | Kore, Puck, Charon, Aoede, Fenrir | Chỉ dùng khi chọn `gemini` |
| **Voice style note** | text | Ví dụ "fierce, fast, like a coach" |
| **Your voice recording** | upload mp3/wav/m4a | **Bắt buộc nếu** chọn `upload`. Một file cho cả bài, nên video thành 1 cảnh |
| **Your own line** | text | Câu thoại của bạn, dùng nguyên văn. Để trống thì agent viết |
| **Character image** | upload ảnh | Ảnh nhân vật **hư cấu**. Không dùng ảnh người thật |
| **Look notes** | text | Màu đồ, tóc, kiểu phòng |
| **Background music** | `none` / `file` / `generate` | `none` rẻ nhất, `generate` khoảng $0.10, `file` là nhạc của bạn |
| **Your music file** | chọn từ thư viện / upload | Bắt buộc nếu chọn `file` |
| **Show subtitles** | tick | Phụ đề lấy từ kịch bản |
| **Logo for the last scene**, **Logo position** | upload PNG, chọn góc | Logo hiện ở cảnh cuối |

Ô **required** để trống thì nút Approve bị khoá. Dòng nhắc *"Fill in first: ..."* dưới nút cho biết còn thiếu gì.

**3 nút cuối:**

| Nút | Hiệu ứng |
|---|---|
| **Approve requirements** | Gửi lựa chọn cho agent, sang bước Plan |
| **Request changes** | Mở ô ghi chú, agent sửa rồi trình lại |
| **Stop** | Dừng project |

### 2.5 Gate 2: duyệt Plan

![gate2](img/08-gate2-plan.png)

**Step 2 · Approve the plan** cho thấy **chính xác** thứ Gemini sẽ làm:

- Dòng tổng: thời lượng, tỉ lệ, **estimated $**, số lượng ảnh / giọng / video.
- Đoạn mô tả phong cách (lặp lại trong mọi prompt).
- Từng **Scene**: khung giờ, mục tiêu phục vụ (g1, g2...), mô tả, **lời thoại trong ngoặc kép**, số item cần tạo.
- Nút **Approve plan (about $X)**: duyệt. Sau đó kế hoạch bị **khoá**: sửa gì cũng phải hỏi lại bạn.
- **Request changes**: ghi chú muốn đổi gì (ví dụ "cảnh 2 đổi thành hít xà"). **Stop**: dừng.

### 2.6 Make it: tạo video

![render](img/10-render-progress.png)

Sau khi Agent báo "đã duyệt", bấm **Start making the video**. Studio chạy ngầm, bạn có thể rời trang.

- Hiện **N of M parts done** và trạng thái từng job: `img_ref` (ảnh tham chiếu), `tts_sN` (giọng), `vid_sN` (video cảnh N).
- Bên phải có khối **Cost**: Spent, Reserved, Remaining.
- Không có nút huỷ giữa chừng. Muốn dừng thì đóng server.

Nếu có phần lỗi:

![partial](img/09-project-partial.png)

- Trạng thái **some parts failed** và khung **Some parts could not be made** nêu lỗi từng job (ví dụ `429 RESOURCE_EXHAUSTED`).
- Lỗi hạ tầng (key, billing, quota): sửa gốc rồi bấm lại **Start making the video**. Job đã đạt **được bỏ qua**, không tính tiền lại.
- Lỗi do kế hoạch (prompt bị từ chối): Agent sửa job lỗi, bạn duyệt lại phần đã sửa (**Gate 2'**), rồi chạy lại.

### 2.7 Result

Khi xong, **Step 4 · Result** hiện video để xem trực tiếp, nút tải về, đường dẫn `renders/final.mp4`, thời lượng, chi phí và cảnh báo (nếu có).

### 2.8 Library, Setup, Settings

| Trang | Dùng để |
|---|---|
| ![library](img/11-library.png) **Library** | Tìm, xem, tải mọi video đã làm |
| ![setup](img/12-setup.png) **Setup** | Xem máy này làm được gì (*Works now*), loại video nào *Ready*, và dán key mới ở **Unlock more with one key** (ô *Paste your key* → **Save and check**). Key lưu vào `.env` trên máy |
| ![settings](img/13-settings.png) **Settings** | Giới hạn chi phí, thư mục... |

## 3. Use case

| # | Tình huống | Làm thế nào |
|---|---|---|
| UC1 | Tạo reel ngắn lần đầu | Mục 2.2, chọn *Plan once*, rồi 2.3 → 2.4 → 2.5 → 2.6 |
| UC2 | Dùng **giọng của mình** | Gate 1: *Where does the voice come from?* = `upload`, upload file vào **Your voice recording**. Video sẽ là 1 cảnh |
| UC3 | Dùng **nhân vật/logo của mình** | Gate 1: upload **Character image** (nhân vật hư cấu) và **Logo** (PNG nền trong suốt) |
| UC4 | Đổi ý sau khi xem Plan | Gate 2: **Request changes**, ghi chú. Agent sửa và trình lại bản mới |
| UC5 | Chi phí vượt dự kiến | Xem **estimated $** ở Gate 2 trước khi duyệt. Chọn *Request changes*: "bỏ improvement i3" hoặc "giảm còn 2 cảnh" |
| UC6 | Render lỗi một phần | Đọc lỗi ở 2.6, sửa nguyên nhân, **Start making the video** lại |
| UC7 | Trả lời ngay trong terminal thay vì web | Được. Chat và web áp dụng như nhau. Quyết định nào đến trước thì thắng |

```mermaid
flowchart LR
    subgraph NB[Người dùng]
      U1[Tạo video]
      U2[Duyệt Requirements]
      U3[Duyệt Plan]
      U4[Bấm Make]
      U5[Xem và tải video]
    end
    subgraph AG[Agent]
      A1[Viết Requirements]
      A2[Viết Plan]
    end
    subgraph WK[Gemini + ffmpeg]
      W1[Tạo ảnh/giọng/video]
      W2[Kiểm tra và ghép]
    end
    U1 --> A1 --> U2 --> A2 --> U3 --> U4 --> W1 --> W2 --> U5
```

## 4. Xử lý sự cố nhanh

| Dấu hiệu | Nguyên nhân | Cách xử lý |
|---|---|---|
| Trang project mãi *waiting for the agent* | Chưa dán lệnh vào terminal | Làm mục 2.3 |
| Nút **Approve requirements** bị mờ | Còn ô `required` trống | Đọc dòng *Fill in first* |
| Báo `gemini_key_missing` khi bấm Make | Chưa có key | Đặt `GEMINI_API_KEY` ở `.env` hoặc Setup, khởi động lại |
| `429 RESOURCE_EXHAUSTED` | Key free tier | Bật billing cho Google project |
| Báo "spec changed / requirements changed" | Agent vừa sửa, quyết định của bạn bị cũ | Tải lại trang, duyệt bản mới |
| Mở `/studio/` ra bản UI cũ | Container Docker chạy image cũ | `docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build` (UI ở `http://localhost:5173/studio/`) |

## 5. Từ điển nhanh

| Từ | Nghĩa |
|---|---|
| **Gate** | Điểm dừng chờ bạn duyệt |
| **Requirements (brief)** | Bản yêu cầu: mục tiêu, giới hạn, input cần bạn cung cấp |
| **Plan (spec)** | Bản kế hoạch chi tiết, được niêm phong bằng mã hash. Sửa là mất duyệt |
| **Improvement** | Đề xuất nâng cấp có giá |
| **Job** | Một phần cần tạo: ảnh, giọng, video hay nhạc |
| **Worker** | Phần mềm tự chạy theo Plan, không có "ý kiến" riêng |
