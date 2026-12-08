# Báo cáo cá nhân Day 22 OMS

- Họ tên: Nguyễn Mạnh Dũng
- MSSV: 2A202603197
- Vai trò: B
- Bản tổng hợp dựa trên XML/Git; thành viên cần đọc, chỉnh và xác nhận trước nộp.

## Phần việc phụ trách

OMS wa06–wa10: 5 ảnh, 8 box; pose wa08/wa09/wa13/wa20: 4 ảnh, 5 skeleton (85 ID). XML nguồn đã được bàn giao trong `exports/members/ngmanhdunggg/before/`.

## Đóng góp và kiểm chéo

Tệp nguồn chứng minh đã có nhãn lượt đầu cho đúng phạm vi. After OMS wa08 bật cờ child ; không sửa XML before của thành viên. Phối hợp C để seat pose wa13/wa20 khớp OMS: kiểm cấu trúc hiện tại khớp, tọa độ/trạng thái đã được Codex rà theo ảnh và chỉnh trực tiếp XML theo yêu cầu người dùng. Xem qc/pose_review_decisions.csv (68 điểm, 66 điểm sửa). Không khai đây là thao tác của thành viên B.

## Bằng chứng

Commit `5a8dd6c`, `1213dc4`; hai XML `exports/members/ngmanhdunggg/before/oms.xml` và `pose.xml`. wa08 child là box before b2; wa13 pose S3 và wa20 pose S5 đã được review và lưu quyết định theo từng ID.

Tham chiếu [báo cáo nhóm](group_report.md), `qc/review_log.csv`, `qc/pose_scope.csv`, `qc/independent_boxes.csv`, `qc/independent_pose.csv`. Review log hiện không còn open sau lượt review ; mỗi người vẫn ghi đóng góp và kiểm chéo thực tế của mình.
