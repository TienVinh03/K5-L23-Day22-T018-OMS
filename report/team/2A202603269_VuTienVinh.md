# Báo cáo cá nhân Day 22 OMS

- Họ tên: Vũ Tiến Vinh
- MSSV: 2A202603269
- Vai trò: E — tổng hợp/reviewer theo phân công
- Bản tổng hợp dựa trên XML/Git; thành viên cần đọc, chỉnh và xác nhận trước nộp.

## Phần việc phụ trách

Phụ trách môi trường, nhận XML thành viên, ghép 20 ảnh OMS/8 ảnh pose, chuẩn bị QC và hồ sơ của T018. Lượt này dùng Codex hỗ trợ rà tệp/ảnh và hoàn thiện tài liệu.

## Đóng góp và kiểm chéo

Đã yêu cầu công cụ kiểm phần thiếu, rà đúng phạm vi ảnh và soạn báo cáo từ kết quả thực tế. Các sửa after, chưa gán thành review thủ công của Vinh. Các bất đồng belt/occluded/pose đã được tự chốt, wa05 OUT_OF_SCOPE có lý do. Người dùng yêu cầu chỉnh XML trực tiếp, không CVAT. Đã bổ sung đủ MSSV và báo cáo của Nam/Khởi, verify-submission thành công. Còn phát hành commit/tag và nộp LMS; chưa thực hiện trong lượt kiểm này. Không khai đã hoàn thành calibration hoặc ký duyệt QC khi chưa có bằng chứng.

## Bằng chứng

4 XML exports/before và exports/after; manifest qc/pack_manifest.jsonl; qc/qc_form.csv; qc/review_log.csv; qc/annotation_audit.json và báo cáo nhóm. Nguồn before có thể truy về XML thành viên và SHA-256, không tái tạo từ after.

Tham chiếu [báo cáo nhóm](group_report.md), `qc/review_log.csv`, `qc/pose_scope.csv`, `qc/independent_boxes.csv`, `qc/independent_pose.csv`. Review log hiện không còn open sau lượt review; mỗi người vẫn ghi đóng góp và kiểm chéo thực tế của mình.
