# Báo cáo cá nhân — Phan Hải Đăng

- MSSV: `2A202603229`
- Vai trò: Người 2, điều phối Pose, QC và review log.

## Phần việc phụ trách

- Gán OMS chính trên `w06`–`w10` và sửa prelabel trên `w16`–`w20`.
- Gán Pose chính trên `w08`, `w09`, `w13`, `w20`.
- Gán OMS độc lập lần hai trên `w11`, `w13`, `w15`.
- Đối chiếu phiếu QC và cung cấp ba XML before của phần được giao.

## Đóng góp và kiểm chéo

Đối chiếu OMS chính của Trần Anh Tùng với bản độc lập trên `w11`, `w13`, `w15`
và kiểm thêm `w08`, `w17`. Các lượt gán khớp lớp, seat và thuộc tính; khác biệt
box được kiểm lại trên ảnh gốc và chấp thuận. Cùng review Pose `w13`, xác nhận
bản chính sau khi kiểm trạng thái visible/occluded/outside.

## Bằng chứng

- `exports/before/oms.xml`, `exports/before/pose.xml`.
- `qc/review_log.csv`: các dòng review OMS `w08`, `w11`, `w13`, `w15`, `w17`.
- `qc/qc_form.csv`: tám mục QC có xác nhận của cả hai reviewer.
- Checker: 20 ảnh, 39 box, 10 pose, 0 ERROR, 8 REVIEW.
