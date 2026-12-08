# Báo cáo cá nhân Day 22 OMS

- Họ tên: Hoàng Quốc Mạnh
- MSSV: 2A202603219
- Vai trò: C
- Bản tổng hợp dựa trên XML/Git; thành viên cần đọc, chỉnh và xác nhận trước nộp.

## Phần việc phụ trách

Sửa prelabel OMS cho wa11–wa20: 10 ảnh, 24 box lượt đầu. Nguồn `exports/members/quocmanh0502/before/oms.xml`, commit `c93c524`.

## Đóng góp và kiểm chéo

Đã có XML lượt đầu được ghép vào before. Lượt rà phát hiện tuổi/lớp nêu trên, giữ nguyên nguồn của thành viên. Codex đã kiểm lại các sửa đổi trên ảnh, chốt belt/occluded wa13/wa15 và sửa pose wa13/wa20 theo từng ID. Người dùng chọn chỉnh XML trực tiếp thay CVAT; không khai C đã thao tác CVAT hoặc tự thực hiện review này.

## Bằng chứng

wa15 b1 trước là adult/S5, after sửa child + can_review. wa16 b2 và wa19 b2 trước là person/S3, after đổi item. Xem bản before/after và các dòng VISUAL_AGE/VISUAL_CLASS trong qc/review_log.csv.

Tham chiếu [báo cáo nhóm](group_report.md), `qc/review_log.csv`, `qc/pose_scope.csv`, `qc/independent_boxes.csv`, `qc/independent_pose.csv`. Review log hiện không còn open sau lượt review; mỗi người vẫn ghi đóng góp và kiểm chéo thực tế của mình.
