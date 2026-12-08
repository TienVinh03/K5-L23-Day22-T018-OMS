# Báo cáo cá nhân Day 22 OMS

- Họ tên: Vũ Hoàng Nam
- MSSV: 2A202603268
- Vai trò: A
- Nội dung tổng hợp từ XML và lịch sử Git, có hỗ trợ AI.

## Phần việc phụ trách

OMS wa01–wa05: 5 ảnh, 8 box. Pose wa01/wa03/wa04/wa05: 4 ảnh, 5 skeleton (85 ID). Tệp bàn giao nằm trong `exports/members/hoangnam312/before/`.

## Đóng góp và kiểm chéo

XML lượt đầu đã được ghép vào bản before của nhóm; bản nguồn giữ nguyên. Trong lượt review sau đó, wa05 được đối chiếu với ảnh gốc và giữ OUT_OF_SCOPE vì vùng đầu quá tối/che, không xác định được mốc đầu đáng tin cậy. Box OMS và skeleton nguồn được giữ, không tạo mốc đầu giả.

Các quyết định review cuối ghi trong review log. Nội dung này xác nhận thay hoạt động calibration và kiểm chéo chưa có bằng chứng của thành viên.

## Bằng chứng

- Commit bàn giao: `7d43356`.
- `exports/members/hoangnam312/before/oms.xml` và `pose.xml`.
- wa05 S3: 4 visible, 2 occluded, 11 outside; ID đầu 1–5 outside, xem [pose_scope.csv](../../qc/pose_scope.csv).
- [Báo cáo nhóm](group_report.md), [review log](../../qc/review_log.csv) và [phiếu QC](../../qc/qc_form.csv).
