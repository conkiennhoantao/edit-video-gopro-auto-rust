# edit-video-gopro-auto-rust
Dưới đây là 2 file **`README.md`** (giới thiệu dự án cho người dùng trên GitHub) và **`AGENTS.md`** (file hướng dẫn chuẩn cho các AI Coding Agent như Codex, Copilot, Claude Code, Cursor khi làm việc với repo của bạn — mình đoán từ *"agien"* bạn gõ nhầm là *agent*).

Bạn chỉ cần tạo 2 file này ở thư mục gốc của repository.

---

### 1. File `README.md`

```markdown
# GoPro Auto Editor

Ứng dụng desktop viết bằng **Rust (`eframe`/`egui`)** kết hợp **FFmpeg**, giúp tự động phân tích video GoPro, chọn những khoảnh khắc đẹp nhất, đồng bộ theo nhịp nhạc và xuất video highlight nhanh chóng.

> Giao diện tiếng Việt, gọn nhẹ, hỗ trợ tăng tốc phần cứng GPU AMD (`h264_amf`) và tận dụng trực tiếp file proxy `.LRV` / thumbnail `.THM` của GoPro.

---

## Tính năng hiện có

- **Nhập & Sắp xếp thông minh:** Hỗ trợ kéo-thả file `.MP4` hoặc cả thư mục; tự động sắp xếp đúng thứ tự clip & chapter của GoPro (`GX`/`GH`).
- **Tối ưu tốc độ với GoPro Proxy:** Tự động dùng file `.LRV` (`GLxxxxxx.LRV`) để phân tích hình ảnh và dựng bản xem nháp, đọc ảnh thu nhỏ từ `.THM`.
- **Tự động chọn cảnh (`analyze` & `build_timeline`):**
  - Chấm điểm từng đoạn `0.5s` dựa trên độ nét, chuyển động, loại bỏ cảnh tối/cháy sáng/đứng hình/rung lắc quá mức.
  - Dò nhịp năng lượng từ file nhạc nền để cắt cảnh khớp nhịp (`2.0s – 4.5s`).
  - Tự lưu tối đa 5 phương án thay thế (`Đổi đoạn`) cho mỗi cảnh.
- **Chỉnh sửa Timeline trực quan:**
  - Thanh Timeline tỷ lệ theo thời lượng thực, click để nhảy nhanh đến cảnh.
  - Chỉnh điểm bắt đầu, độ dài, tốc độ (`0.5x – 2.0x`), thứ tự lên/xuống và chọn trong **23 hiệu ứng chuyển cảnh** (`xfade`, gồm cả `blinds` và `curtain` tuỳ chỉnh).
  - Xem nhanh từng cảnh hoặc xem nháp toàn bộ qua `ffplay`.
- **Âm thanh, Màu sắc & Tiêu đề:**
  - 3 phong cách chuyển cảnh (`Travel`, `Sport`, `Cinematic`) và 5 bộ lọc màu (`Gốc`, `Vivid`, `Cinematic`, `Vintage`, `Đen trắng`).
  - Tự động giảm nhỏ nhạc nền khi có âm thanh gốc (**Audio Ducking** với `sidechaincompress`), hỗ trợ tiêu đề mở đầu.
- **Xuất video linh hoạt:**
  - Preset nhanh cho **TikTok / Reels (9:16)** và **YouTube 4K (16:9)**, tuỳ chọn 30/60 FPS.
  - Tự động thử mã hoá **GPU AMD (`h264_amf`)**, tự chuyển về CPU (`libx264`) nếu không hỗ trợ.
  - Lưu / mở lại dự án dưới dạng `.json`, hỗ trợ huỷ tiến trình bất kỳ lúc nào.

---

## Yêu cầu hệ thống

1. **Hệ điều hành:** Windows (tối ưu cho Windows; sử dụng font `C:\Windows\Fonts\segoeui.ttf` để hiển thị tiếng Việt và tiêu đề video).
2. **FFmpeg bộ đầy đủ** (`ffmpeg`, `ffprobe`, `ffplay`) đã được cài đặt và thêm vào biến môi trường `PATH`.
3. **Rust toolchain** (nếu tự biên dịch từ mã nguồn): [rustup.rs](https://rustup.rs/).

Kiểm tra nhanh FFmpeg trong terminal:
```bash
ffmpeg -version
ffprobe -version
ffplay -version
```

---

## Cài đặt & Chạy

```bash
# Clone repository
git clone https://github.com/<ten-cua-ban>/<ten-repo>.git
cd <ten-repo>

# Chạy bản release để đạt hiệu năng tốt nhất
cargo run --release
```

Hoặc build file `.exe` độc lập:
```bash
cargo build --release
# File chạy nằm tại: target/release/<ten-binary>.exe
```

---

## Hướng dẫn sử dụng nhanh

1. **Thêm nguồn:** Kéo thả video GoPro `.MP4` (cùng thư mục chứa `.LRV`/`.THM` nếu có) vào cửa sổ và chọn file nhạc nền (`.mp3`, `.wav`, `.aac`, `.m4a`).
2. **Cấu hình:** Chọn preset (`TikTok / Reels` hoặc `YouTube 4K`), điều chỉnh thời lượng mục tiêu, phong cách, bộ lọc màu và tiêu đề mở đầu.
3. **Chọn cảnh tự động:** Bấm **`1. Tự động chọn cảnh`**, sau đó tinh chỉnh từng cảnh trên Timeline (đổi đoạn, đổi hiệu ứng chuyển cảnh, chỉnh tốc độ hoặc xem thử).
4. **Xuất video:** Bấm **`Xem nháp toàn bộ`** để kiểm tra nhanh hoặc **`2. Xuất MP4`** để render thành phẩm.

---

## Cấu trúc mã nguồn

```text
src/
├── main.rs      # Giao diện egui/eframe, quản lý trạng thái, luồng nền & cache thumbnail .THM
└── engine.rs    # Xử lý FFmpeg/FFprobe, chấm điểm khung hình, dò nhịp nhạc & render 2 bước
```

---

## Lộ trình phát triển (Roadmap)

- [ ] **GoPro HERO9 Telemetry Intelligence (GPMF):** Trích xuất `gpmd` (`GYRO`, `ACCL`, `GPS5`, `GRAV`) và HiLight Tags (`HMMT`) để lọc rung tay, ưu tiên cảnh hành động/tốc độ, phân chặng theo GPS và vẽ HUD tốc độ/bản đồ mini.
- [ ] **AI / Neural Networks (ONNX + DirectML):**
  - **Silero VAD:** Phân biệt giọng nói người với tiếng gió để audio ducking chính xác hơn.
  - **Smart Crop 9:16:** Theo dõi chủ thể (YOLOv8n/YuNet) khi xuất video dọc.
  - **MobileCLIP:** Chấm điểm thẩm mỹ, chống trùng lặp cảnh và tìm cảnh theo từ khoá.

---

## Giấy phép

Phát hành theo giấy phép **MIT License**.
```

---

### 2. File `AGENTS.md`

```markdown
# AGENTS.md

Instructions for AI coding agents working on **GoPro Auto Editor**.

## Project Overview

**GoPro Auto Editor** is a lightweight Windows-first desktop video highlight editor written in **Rust** using **`eframe` / `egui`** and external **`ffmpeg` / `ffprobe` / `ffplay`** CLI processes. It analyzes GoPro footage (preferring `.LRV` proxies and `.THM` thumbnails), detects audio beats, automatically selects non-overlapping highlight segments, and exports edited MP4 videos.

## Repository Structure

- `src/main.rs` — GUI (`App` implementing `eframe::App`), drag-and-drop handling, `.THM` thumbnail loading/caching, project JSON save/load, and background job orchestration via `std::sync::mpsc`.
- `src/engine.rs` — Core media engine: FFmpeg/FFprobe wrappers, proxy resolution (`lrv`), frame scoring (`analyze`), audio beat detection (`beat_lengths`), timeline generation (`build_timeline`), and two-stage rendering (`export` / `render`).

## Build & Verification Commands

Run these after making changes:
```bash
cargo check
cargo clippy --all-targets
cargo build --release
```
*(Note: Requires `ffmpeg`, `ffprobe`, and `ffplay` in `PATH` for runtime testing.)*

## Architecture & Key Conventions

1. **Strict Separation of UI and Engine**
   - Keep `src/engine.rs` free of `egui` / `eframe` dependencies.
   - Communication from worker threads to UI happens solely through `engine::Msg` (`Progress`, `Timeline`, `Done`).
   - Long-running operations in `engine.rs` must respect `cancel: &Arc<AtomicBool>` and terminate spawned child processes cleanly when canceled.

2. **UI State & Responsiveness (`src/main.rs`)**
   - Never run `ffmpeg` or `ffprobe` synchronously inside `eframe::App::update`. Always spawn via `App::start`.
   - While `self.rx.is_some()` (`busy == true`), interactive controls must remain disabled and `ctx.request_repaint_after(...)` should keep progress updating.
   - **Language:** Keep all user-facing UI labels, status updates, and error messages in **Vietnamese**.

3. **GoPro Proxy & Naming Conventions**
   - `key()` sorts GoPro filenames (`GX` / `GH`) by `(clip_id, chapter)` (`4..8`, `2..4`).
   - `lrv(p)` resolves `GXxxxxxx.MP4` / `GHxxxxxx.MP4` to `GLxxxxxx.LRV` in the same directory. Keep using `.LRV` for fast analysis and draft preview when present, while ensuring full-resolution `.MP4` is used for final exports (and for any future GPMF telemetry extraction, since `.LRV` lacks full `gpmd` metadata).

4. **FFmpeg Pipeline Rules (`src/engine.rs`)**
   - **Two-pass render:**
     1. Cut and normalize each segment into temporary `.mkv` files (`pcm_s16le` audio + `h264_amf`/`libx264` video) inside a unique temp working directory (`std::env::temp_dir()/gopro_auto_<pid>`).
     2. Concatenate with `xfade` / `acrossfade`, mix & duck music (`sidechaincompress`), burn optional `drawtext`, and encode final `.mp4`.
   - **Filter script safety:** Write complex filtergraphs to `filters.txt` (`-/filter_complex`) and intro titles to `title.txt` (`expansion=none`) inside the temp `work` directory to avoid CLI escaping issues.
   - **Hardware encoder fallback:** `render()` probes `h264_amf` using a short `lavfi` test before use and falls back to `libx264` if AMF fails. Preserve this fallback.
   - **Never overwrite source files:** Keep the check preventing `out` from matching any input in `p.videos`, and always clean up the temp `work` directory after `render()`.
   - **Transition safety:** Note that `p.timeline[i - 1].transition` defines the transition *after* segment `i - 1`. The final segment has no outgoing transition.

5. **Windows Compatibility**
   - All subprocesses should be created via `engine::cmd()` so `creation_flags(0x0800_0000)` (`CREATE_NO_WINDOW`) prevents flashing console windows on Windows.
   - `segoeui.ttf` is loaded from `C:\Windows\Fonts\segoeui.ttf` for Vietnamese glyph support in both `egui` and FFmpeg `drawtext`. Do not remove Windows guards (`#[cfg(windows)]`) or break cross-platform compilation where avoidable.

6. **Backward-Compatible Project Files**
   - `Project` and `Segment` derive `Serialize`, `Deserialize`, and use `#[serde(default)]`. Any new fields added to these structs must have sensible `Default` values so existing `.json` project files continue to load cleanly.
```

---

### Mẹo nhỏ trước khi đẩy lên GitHub:
1. Nếu bạn dùng `Cargo.toml` có tên package khác `gopro_auto_editor`, nhớ sửa lại `<ten-repo>` và `<ten-binary>` trong `README.md`.
2. Nếu bạn có chụp 1–2 ảnh màn hình app đang chạy (có cả Thumbnail + Thanh Timeline màu xanh), chèn vào ngay dưới phần tiêu đề của `README.md` (`![Screenshot](screenshot.png)`) sẽ giúp repo thu hút hơn rất nhiều.
