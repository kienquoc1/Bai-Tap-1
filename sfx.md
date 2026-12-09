# SFX – Hướng dẫn âm thanh cho series PTE Writing (Open Questions)

Tài liệu tổng hợp phong cách SFX, bộ âm dùng lại và cue list của Part 3 (bản R1).
Tham chiếu chuẩn: **bản R0 của Part 2** (`vid_.mp4`, 5:53).

---

## 1. Phong cách SFX (rút ra từ R0)

| Tiêu chí | Giá trị |
|---|---|
| Độ to tổng (track chỉ có SFX) | khoảng **−32 đến −30 LUFS** (để chừa chỗ cho lời đọc) |
| Peak | không quá khoảng −10 dBFS |
| Mật độ | thưa, có nhiều khoảng lặng; âm chỉ xuất hiện khi có chuyển động chính |
| Âm nổi nhất | tiêu đề trong ngoặc (`[ Sample Answer ]`, `[ Analysis ]`), nhãn (tag), dấu tích |
| Tiếng gõ chữ | rất nhỏ (peak khoảng −25 dBFS), chạy liền suốt lúc chữ hiện |
| Căn thời gian | căn theo **lúc âm bắt đầu** trùng khung hình bắt đầu chuyển động; whoosh thì căn **đỉnh âm** trùng lúc hình chuyển nhanh nhất |

**Nguyên tắc:**
- Intro và outro dùng chung template giữa các Part, nên **tái sử dụng nguyên âm thanh intro/outro** của bản đã duyệt.
- Mỗi loại hiệu ứng dùng **một âm cố định** trong cả series để tạo "chữ ký âm thanh".
- Không thêm âm cho chuyển động phụ (chữ trôi nhẹ, nền chuyển màu).

---

## 2. Bảng âm theo loại hiệu ứng

Các âm dưới đây được tách từ R0 Part 2 (đã qua xử lý trong REAPER). Thời gian là vị trí trong R0.

| Loại hiệu ứng | Âm dùng | Nguồn trong R0 |
|---|---|---|
| Intro (Writing → Write Essay → cửa → Open Questions) | copy nguyên đoạn | 0:00 – 0:13.95 |
| Chuyển sang bố cục thẻ / thẻ xuất hiện | CARDS | 14.55 – 15.50 s |
| Phóng to một thẻ | ZOOM | 16.52 – 17.45 s |
| Hộp/quả cầu thu lại, chuyển động nhỏ | SHORT | 19.82 – 20.25 s |
| Icon `?` / quả cầu di chuyển, ngoặc thu lại | ICON | 50.25 – 50.75 s |
| Hộp chữ (pill) mở ra | PILL | 51.70 – 52.20 s |
| Ngoặc khép + tiêu đề (`Sample Answer`, `Sample Essay`) | TITLE | 70.12 – 71.30 s |
| Đường kẻ + tiêu đề (`Analysis`, `Sample Template`) | ANALYSIS | 76.70 – 78.75 s |
| Tiêu đề thu nhỏ, bố cục ổn định | LAYOUT | 78.80 – 79.30 s |
| Nhãn xuất hiện (`Main position`, `Opinion`…) | TAG | 79.70 – 80.30 s |
| Nhãn/thẻ rời đi, đổi thẻ | TAGMOVE | 95.05 – 95.65 s |
| Chữ hiện dần, tô sáng câu | TYPE (loop) | 2:22.10 – 2:27.40 |
| Dấu tích xanh | CHECK | 330.08 – 330.75 s |
| Lấp lánh, khung sáng lên | SPARKLE | 331.40 – 332.30 s |
| Các thẻ ghép lại / quay lại | INTROCARDS | 333.55 – 334.35 s |
| Cảnh báo `!` (Reminder) | kit: `notification_simpe-cute-alert.wav` (chỉnh to bằng TAG) | — |
| Outro (Open Questions → Write Essay → PTE → credits → logo) | copy nguyên đoạn | 5:36.04 – hết |

---

## 3. Bộ SFX Kit

Vị trí: `D:\bk 11.9\Media\SFX_Kit\` – 1405 âm (cập nhật 30/11/2026: thêm 592 âm từ `D:\Media`, bỏ 20 âm trùng; không lấy BGM, voice, file tự thu, bản render SFX). Bản đầu 833 âm tách từ thư mục Media, đã cắt khoảng lặng, cân âm lượng (RMS khoảng −24 dB, peak ≤ −1 dBFS), 48 kHz stereo.
Định dạng: file < 1 MB giữ WAV 16-bit; file ≥ 1 MB chuyển MP3 320 kbps (67 file).

| Thư mục | Nội dung |
|---|---|
| `01_transition` | whoosh, swoosh, sweep |
| `02_pop` | pop up, bubble, balloon |
| `03_ui_click` | click, button, HUD |
| `04_correct_wrong` | đúng/sai, error, deny |
| `05_success_reward` | ting, bell, chime, bling |
| `06_notification` | beep, tin nhắn, alert |
| `07_typing` | gõ phím |
| `08_writing` | bút chì, viết, vẽ |
| `09_count_tick_spin` | đếm số, tick, quay số |
| `10_infographic_motion` | motion graphic, laser, glitch |
| `11_cartoon_fun` | hoạt hình, vui nhộn |
| `12_foley` | cửa, camera, khoá, đồ vật |
| `99_misc` | khác |

`catalog.csv` liệt kê từng file: thời lượng, file gốc, vị trí cắt, giấy phép.

> Kit đã đủ 833 âm ở cả 13 thư mục (hoàn tất 25/11/2026). 50 âm `transition_rewind_*` đã bị xoá vì ít dùng và chưa rõ giấy phép; file gốc vẫn còn trong `Media`.
> 54 âm làm trước (`01_transition`, một phần `02_pop`) giữ mức âm lượng cũ, có thể lệch vài dB so với 779 âm làm sau.
> Lưu ý: lệnh `ffmpeg` mặc định trên máy là bản rút gọn (không có MP3, không có filter âm thanh); dùng bản đầy đủ ở `C:\Program Files\MediaHuman\YouTube to MP3 Converter\ffmpeg\ffmpeg.exe`.

---

## 4. Cue list – Part 3 (bản R1)

Video: `untitled.mp4` (2:17). Âm lượng giữ nguyên như R0 (0 dB), trừ chỗ ghi chú.

| Thời điểm | Âm | Cảnh |
|---|---|---|
| 0:00.00 | Intro (copy R0) | Writing, Write Essay, cửa, Open Questions |
| 0:13.83 | CARDS | Chuyển sang bố cục bài |
| 0:17.27 | ZOOM | Phóng to Conclusion |
| 0:18.91 | ICON | Quả cầu di chuyển |
| 0:20.24 | PILL | Hộp chữ mở |
| 0:20.50 | TYPE 0.8 s | Gõ chữ "Summarize…" |
| 0:23.51 | SHORT (−2 dB) | Hộp chữ thu lại |
| 0:24.87 | TITLE | Ngoặc + Sample Answer |
| 0:27.30 | TYPE 2.2 s | Gõ đoạn văn mẫu |
| 0:29.97 | ANALYSIS | Đường kẻ + Analysis |
| 0:32.99 | LAYOUT | Bố cục Analysis |
| 0:36.60 | TYPE 1.6 s | Tô sáng câu |
| 0:38.88 | TAG | Nhãn Main position |
| 0:42.60 | TYPE 7.8 s | Gõ chữ |
| 0:50.49 | TAGMOVE | Nhãn rời đi |
| 0:51.00 | TYPE 0.8 s | Tô sáng câu 2 |
| 0:51.77 | TAG | Nhãn 2 recommendations |
| 0:55.53 | TAGMOVE | Thu thẻ |
| 0:56.20 | TYPE 9.3 s | Gõ chữ |
| 1:06.37 | TAG | Nhãn Opinion |
| 1:07.60 | TAG | Nhãn Recommendations |
| 1:09.89 | TAGMOVE | Nhãn rời đi |
| 1:10.90 | SPARKLE | Khung vàng sáng lên |
| 1:13.34 | ANALYSIS | Đường kẻ + Sample Template |
| 1:17.63 | LAYOUT | Thu nhỏ tiêu đề |
| 1:19.40 | TYPE 7.8 s | Gõ câu mẫu |
| 1:27.51 | ICON | Ngoặc thu lại |
| 1:28.91 | SHORT | Quả cầu |
| 1:29.60 | PILL | Thẻ Conclusion mở |
| 1:30.73 | CHECK | Dấu tích xanh |
| 1:32.08 | INTROCARDS | Các thẻ quay lại |
| 1:36.15 | TITLE | Hộp Sample Essay |
| 1:38.15 | LAYOUT | Thu nhỏ tiêu đề |
| 1:39.00 | TYPE 6.3 s | Bài mẫu hiện dần |
| 1:45.52 | PILL | Hộp Reminder |
| 1:46.40 | ALERT (kit) | Dấu ! xuất hiện |
| 1:47.71 | CARDS | Thẻ Introduction |
| 1:50.77 | TAGMOVE | Đổi sang Body Paragraph |
| 1:54.61 | TAGMOVE | Đổi sang Conclusion |
| 1:58.36 | INTROCARDS | Ghép đủ 3 thẻ |
| 1:59.00 | SPARKLE (−2 dB) | Lấp lánh |
| 2:00.20 | Outro (copy R0) | Open Questions, Write Essay, PTE, credits, logo |

Thời điểm trong bảng là lúc **bắt đầu đặt file âm**, đã trừ phần trước onset để âm khớp đúng khung hình.

---

## 5. Quy trình cho video mới trong series

1. So khung hình video mới với bản đã duyệt → tìm đoạn hoạt hình giống hệt (thường là intro/outro) → copy nguyên âm thanh.
2. Liệt kê các chuyển động chính ở đoạn giữa (dò chuyển động theo từng khung hình + xem lại bằng mắt).
3. Gán mỗi chuyển động với một loại trong **bảng mục 2**; cảnh không có trong bảng thì lấy âm từ SFX Kit, chỉnh to bằng âm TAG.
4. Mix ở khoảng −32 đến −30 LUFS, peak ≤ −10 dBFS.
5. Xuất: video (để xem), track SFX `.flac` (kéo vào REAPER ở 0:00), cue list `.csv`.
6. Nghe lại, ghi các mốc cần sửa theo dạng `m:ss + việc cần sửa`.

---

## 6. File đầu ra (trong `D:\bk 11.9\Media\SFX_Output\`)

| File | Mô tả |
|---|---|
| `untitled_sfx_R1.mp4` | Part 3 kèm SFX bản R1 (theo phong cách R0) |
| `untitled_sfx_R1_track.flac` | Riêng track SFX R1 |
| `untitled_R1_cue_list.csv` | Cue list R1 |
| `untitled_sfx.mp4`, `untitled_sfx_track.flac`, `untitled_cue_list.csv` | Bản đầu tiên (dùng âm từ kit, to hơn khoảng 13 dB) |

---

## 7. Lưu ý giấy phép

- Âm **Epidemic Sound** (`ES_…`): chỉ dùng khi gói đăng ký còn hạn lúc đăng video.
- Âm **tải từ YouTube**: chưa rõ giấy phép, tránh dùng cho video thương mại.
- Âm từ **Pixabay** (`floraphonic`, `soundreality`): miễn phí, dùng thương mại được.
