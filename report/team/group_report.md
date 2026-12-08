# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm ARS, Level L2, ca chiều sử dụng gói `class-b-student`, gồm 20 ảnh
`d22_wb01.jpg`–`d22_wb20.jpg`. Seat map áp dụng là
`config/seat_maps/zoe_rear.json`: camera chỉ quan sát `S3` (trái ảnh), `S4`
(giữa ảnh) và `S5` (phải ảnh); `S1`, `S2` không được gán.

Dữ liệu là ảnh cabin render SVIRO / DFKI, giấy phép CC BY-NC-SA 4.0. Nhóm giữ
JPEG, prelabel và gói ZIP ngoài phần Git được nộp; fork chỉ chứa XML, manifest,
QC và báo cáo theo `docs/DATA_USAGE.md`.

## Before/after và ca khó

`exports/before/oms.xml` có 20 ảnh và 39 box; `exports/before/pose.xml` có đúng
8 ảnh và 10 skeleton. Hai bản OMS độc lập trên `w08`, `w11`, `w13`, `w15`,
`w17` khớp lớp và thuộc tính; IoU giữa các box ghép được nằm trong khoảng
0.812–0.988. Hai reviewer mở lại ảnh gốc và chấp thuận box của bản chính.

Pose độc lập trên `w08`, `w13`, `w20` được đối chiếu theo từng ID và trạng thái
`visible/occluded/outside`. `w08` và `w20` chỉ khác một số trạng thái điểm.
`w13` khác đáng kể về tọa độ và cách đánh dấu điểm bị che; cả Trần Anh Tùng và
Phan Hải Đăng đã kiểm lại ảnh gốc, chấp thuận bản Pose chính và ghi lý do trong
`qc/review_log.csv`. Không có skeleton nào dưới ngưỡng scope: mỗi skeleton có
đủ 17 ID, ít nhất 6 điểm visible và ít nhất một mốc đầu visible hoặc occluded.

Review không yêu cầu sửa bản chính, vì vậy `exports/after` giữ nguyên annotation
của `exports/before`. Checker xác nhận cả hai lượt có 20 ảnh, 39 box, 10 pose,
0 ERROR và 8 REVIEW. Tám REVIEW là các ca trẻ đã chủ động bật `can_review`.

## QC và quyết định bàn giao

Phiếu tám mục nằm tại [`qc/qc_form.csv`](../../qc/qc_form.csv); các bất đồng và
quyết định review nằm tại [`qc/review_log.csv`](../../qc/review_log.csv). Nhóm
đã kiểm person, child seat kể cả ghế trống, seat map, age/can_review, belt,
item, occlusion và tính đầy đủ của export.

Nhóm **đề xuất Release** để bàn giao: checker cuối có 0 ERROR, hai lượt gán độc
lập đã được hai reviewer chấp thuận và mọi cảnh báo trẻ có bằng chứng. Quyết
định chính thức vẫn chờ Coach đối chiếu gold riêng của ca để xác nhận tỷ lệ lỗi
box ≤ 5% và độ chính xác thuộc tính ≥ 98% theo rubric.

## Phân công và lệnh chạy lại

Phân công chi tiết ở [`TEAM.md`](../../TEAM.md) và
[`PHAN_CONG_2_NGUOI.md`](../../PHAN_CONG_2_NGUOI.md). Nhóm được thực hiện bởi
hai thành viên theo hướng dẫn trực tiếp trên lớp cho phép nhóm 1–5 người.
Vì vậy, `verify-submission` của starter hiện dừng tại thông báo
`TEAM.md: list 4 or 5 members`; khi tạm bỏ qua riêng điều kiện roster trong bộ
nhớ, toàn bộ kiểm tra manifest, CSV, XML, schema cuối và liên kết Pose–OMS đều
đạt. Đây là độ lệch giữa checker trong starter và yêu cầu giảng viên công bố
trên lớp; nhóm giữ đúng hai thành viên thực tế và không thêm thành viên giả.

Các lệnh chạy lại từ gốc repo:

```bash
source .venv/bin/activate
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
