# Phân công bài lab OMS — nhóm 2 người

> Tài liệu starter ghi nhóm 4–5 người; hướng dẫn trực tiếp trên lớp cho phép nhóm 1–5 người. Nhóm ARS chọn làm 2 người và ghi rõ ngoại lệ này trong hồ sơ.

## 1. Thành viên

| Ký hiệu | Họ tên | MSSV | Trách nhiệm điều phối |
|---|---|---|---|
| Người 1 | Trần Anh Tùng | 2A202603280 | Điều phối task OMS, ghép và xuất OMS trước/sau review |
| Người 2 | Phan Hải Đăng | 2A202603229 | Điều phối task Pose, QC, review log và kiểm bài nộp |

Hai người đều phải gán nhãn, gán độc lập, review chéo và viết báo cáo cá nhân. Sau khi chốt phân công, cập nhật cùng thông tin vào `TEAM.md`.

## 2. Nguyên tắc làm việc

1. Dùng đúng bộ ảnh ca chiều `class-b`: `d22_wb01.jpg` đến `d22_wb20.jpg`.
2. Không xem annotation của người còn lại trước khi hoàn tất và export lượt gán độc lập.
3. Gán độc lập trong task riêng, trực tiếp từ ảnh gốc. Không sao chép annotation từ task chính.
4. Chỉ sửa bản chính sau khi đã lưu đủ bản `before` và hai người bắt đầu review.
5. Mọi bất đồng phải được ghi vào `qc/review_log.csv`, kể cả khi đã thống nhất và sửa xong.
6. Không commit ZIP, JPEG lớp, prelabel hoặc thông tin đăng nhập CVAT lên Git.

## 3. Phân công OMS chính

Task OMS chính có đủ 20 ảnh. Ảnh `w01`–`w10` bắt đầu trống; ảnh `w11`–`w20` dùng prelabel từ `data/prelabels/work_noisy.xml` và phải được kiểm tra, sửa theo ảnh.

| Người phụ trách | Ảnh OMS chính | Loại công việc | Người review chéo |
|---|---|---|---|
| Người 1 | `w01`–`w05` | Vẽ box và điền thuộc tính từ đầu | Người 2 |
| Người 1 | `w11`–`w15` | Kiểm tra và sửa noisy prelabel | Người 2 |
| Người 2 | `w06`–`w10` | Vẽ box và điền thuộc tính từ đầu | Người 1 |
| Người 2 | `w16`–`w20` | Kiểm tra và sửa noisy prelabel | Người 1 |

Phân công này khớp đúng bốn job khi task OMS dùng segment size 5: Người 1 nhận job 1 và 3; Người 2 nhận job 2 và 4. Không giao hai người cùng sửa một job.

Với mỗi box, kiểm tra lớp, `seat`, `age`, `belt`, `can_review`, cờ `occluded` và độ ôm sát phần nhìn thấy. Ghế quan sát được chỉ gồm `S3`, `S4`, `S5`.

## 4. Phân công Pose chính

Task Pose chính chỉ có 8 ảnh: `w01`, `w03`, `w04`, `w05`, `w08`, `w09`, `w13`, `w20`.

| Người phụ trách | Ảnh Pose chính | Người review chéo |
|---|---|---|
| Người 1 | `w01`, `w03`, `w04`, `w05` | Người 2 |
| Người 2 | `w08`, `w09`, `w13`, `w20` | Người 1 |

Phân công này khớp đúng hai job khi task Pose dùng segment size 4: Người 1 nhận job 1; Người 2 nhận job 2. Mỗi người hoàn thành trọn một job để tránh xung đột quyền chỉnh sửa và trạng thái CVAT.

Mỗi person đủ scope phải có một skeleton đủ 17 ID. Thuộc tính `seat` của skeleton phải trùng với box person tương ứng. Điểm không xác định hoặc nằm ngoài ảnh phải đặt `outside=1`, không dùng tọa độ giả nhìn như điểm visible.

## 5. Gán độc lập lần hai

Tạo task OMS độc lập chỉ gồm 5 ảnh và task Pose độc lập chỉ gồm 3 ảnh. Hai task này không dùng annotation của task chính.

### OMS độc lập

| Ảnh | Người gán chính | Người gán độc lập lần hai |
|---|---|---|
| `w08` | Người 2 | Người 1 |
| `w11` | Người 1 | Người 2 |
| `w13` | Người 1 | Người 2 |
| `w15` | Người 1 | Người 2 |
| `w17` | Người 2 | Người 1 |

### Pose độc lập

| Ảnh | Người gán chính | Người gán độc lập lần hai |
|---|---|---|
| `w08` | Người 2 | Người 1 |
| `w13` | Người 2 | Người 1 |
| `w20` | Người 2 | Người 1 |

Sau khi cả hai phía đã export, đối chiếu box, lớp, thuộc tính, phạm vi pose, vị trí 17 điểm và cờ visibility. Giữ bản export độc lập trên máy để làm bằng chứng; không đặt chúng vào bốn XML chính trong `exports/`.

## 6. Review và sản phẩm bàn giao

| Sản phẩm | Người làm chính | Người kiểm lại |
|---|---|---|
| `exports/before/oms.xml` | Người 1 | Người 2 |
| `exports/before/pose.xml` | Người 2 | Người 1 |
| Review OMS và sửa bản cuối | Mỗi người sửa hai job OMS đã được giao; Người 1 điều phối | Hai người đối chiếu chéo |
| Review Pose và sửa bản cuối | Mỗi người sửa job Pose đã được giao; Người 2 điều phối | Hai người đối chiếu chéo |
| `exports/after/oms.xml` | Người 1 | Người 2 |
| `exports/after/pose.xml` | Người 2 | Người 1 |
| `qc/qc_form.csv` | Người 2 tổng hợp | Người 1 bổ sung bằng chứng |
| `qc/review_log.csv` | Cả hai ghi theo ảnh mình review | Cả hai chốt trạng thái |
| `TEAM.md` | Người 1 | Người 2 |
| `report/team/group_report.md` | Người 2 tổng hợp | Người 1 kiểm lệnh và bằng chứng |
| Báo cáo cá nhân | Mỗi người tự viết | Người còn lại kiểm tên file/MSSV |
| Chạy checker và tạo tag nộp | Người 2 | Người 1 xác nhận trên GitHub |

## 7. Trình tự thực hiện

- [x] Xác nhận quy mô theo hướng dẫn trực tiếp trên lớp: nhóm 1–5 người.
- [ ] Điền tên và MSSV ở file này và `TEAM.md`.
- [ ] Cả hai cùng xem 4 ảnh calibration và thống nhất guideline.
- [ ] Tạo task OMS chính: 20 ảnh, segment size 5, overlap 0; nạp noisy prelabel.
- [ ] Tạo task Pose chính: đúng 8 ảnh, segment size 4, overlap 0; bắt đầu trống.
- [ ] Tạo task OMS độc lập 5 ảnh và Pose độc lập 3 ảnh.
- [ ] Hai người làm song song job chính và task độc lập được giao; chưa xem bài của nhau.
- [ ] Khi tất cả job chính hoàn tất, export `exports/before/oms.xml` và `exports/before/pose.xml`; đồng thời lưu hai bản độc lập trên máy.
- [ ] Đóng băng hai file `before`, không xuất đè sau khi bắt đầu review.
- [ ] Review chéo, ghi từng bất đồng, sửa task chính rồi export `after`.
- [ ] Điền QC, review log, báo cáo nhóm và hai báo cáo cá nhân.
- [ ] Chạy normalize, check, compare, strip metadata và verify submission.
- [ ] Commit, tạo tag `day22-submission`, push và mở fork ở chế độ chưa đăng nhập để kiểm tra.

Hai người chỉ cần chờ nhau tại hai mốc: export bản `before` và export bản `after`. Ngoài hai mốc này, mỗi người làm trên job hoặc task riêng nên không bị chặn và không ghi đè annotation của nhau.

## 8. Lệnh kiểm cuối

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

Chỉ đề xuất Release, Hold hoặc Rework sau khi hai người đã đối chiếu ảnh gốc, kết quả gán độc lập, cảnh báo checker, phiếu QC và review log.
