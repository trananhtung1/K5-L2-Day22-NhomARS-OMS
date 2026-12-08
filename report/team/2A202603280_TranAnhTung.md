# Báo cáo cá nhân — Trần Anh Tùng

- MSSV: `2A202603280`
- Vai trò: Người 1, điều phối OMS và tổng hợp export nhóm.

## Phần việc phụ trách

- Gán OMS chính trên `w01`–`w05` và sửa prelabel trên `w11`–`w15`.
- Gán Pose chính trên `w01`, `w03`, `w04`, `w05`.
- Gán OMS độc lập lần hai trên `w08`, `w17`.
- Gán Pose độc lập lần hai trên `w08`, `w13`, `w20`.
- Cài gói class-b, kiểm manifest, ghép XML hai thành viên và chạy checker.

## Đóng góp và kiểm chéo

Đối chiếu Pose của Phan Hải Đăng trên `w08`, `w13`, `w20` với bản độc lập.
`w13` có chênh lệch tọa độ và trạng thái điểm lớn nhất; đã mở ảnh gốc, trao đổi
và thống nhất giữ bản chính. Đồng thời kiểm lại OMS `w06`–`w10`, `w16`–`w20`,
đặc biệt các ca trẻ và ghế trẻ trống.

## Bằng chứng

- `exports/before/oms.xml`, `exports/before/pose.xml`.
- `qc/review_log.csv`: các dòng `w08`, `w13`, `w20` về Pose.
- `qc/qc_form.csv`: kiểm seat map, age/can_review và tính đầy đủ XML.
- Checker: 20 ảnh, 39 box, 10 pose, 0 ERROR, 8 REVIEW.
