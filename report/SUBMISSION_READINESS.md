# Kiểm tra điều kiện nộp Lab 22 — T018

Ngày kiểm: 08/12/2026. **Hồ sơ cục bộ qua verify-submission; chưa phát hành commit/tag nộp trên GitHub.** Người dùng đã bổ sung MSSV và đã có đúng 5 báo cáo cá nhân. Tên repo hiện tại đã được Coach chấp thuận theo xác nhận của người dùng.

| Yêu cầu | Bằng chứng hiện có | Trạng thái | Việc còn lại |
|---|---|---|---|
| Đúng ca và manifest | class-a; 20 JPEG gốc khớp SHA/kích thước | Đạt | Giữ ảnh/ZIP cục bộ |
| Bốn XML đúng phạm vi | OMS 20 ảnh/lượt; pose 8 ảnh/lượt; 10 skeleton x17 ID | Đạt | Không sửa before |
| Schema và checker after | 40 box, 10 skeleton, 0 ERROR, 8 R_PENDING | Đạt | Giữ cờ child hợp lệ |
| Sửa tuổi/lớp | wa08 cờ child; wa15 child S5; wa16/19 item S3 đã kiểm lại ảnh | Đạt | Nhóm chịu trách nhiệm nhãn theo RULES |
| Belt/occluded | wa08/13/15 đã chốt; chuẩn hóa occluded wa06/07/09 | Đạt | Có lý do từng ca trong review_log |
| Pose và scope | Rà 68 ID/4 skeleton, sửa 66 ID; wa05 giữ OUT_OF_SCOPE có lý do | Đạt | Coach đối chiếu gold/độ chính xác |
| Hai lượt độc lập | Giữ nguyên nguồn OMS 5 ảnh/14 box và pose 3 ảnh/4 skeleton | Đạt về tệp | Thành viên mô tả đúng quá trình gán của mình |
| QC và review log | 8 mục yes có bằng chứng; 0 dòng open; 68 quyết định pose | Đạt |  |
| Lưu bản cuối | Đã lưu after theo CVAT XML 1.1 bằng chỉnh file trực tiếp, không meta | Đạt theo phương án người dùng yêu cầu |re-export CVAT trong lượt này |
| Báo cáo nhóm | Đủ 4 mục, kết quả/lệnh tái chạy và nguồn | Đạt | Thành viên xác nhận đóng góp thực tế của mình |
| TEAM và báo cáo mỗi MSSV | Đủ 5 MSSV, 5 báo cáo đúng tên; Nam 2A202603268, Khởi 2A202603290 | Đạt | Dùng báo cáo trong report/team/, không dùng bản nháp |
| verify-submission | Exit code 0: Submission format and final annotation schema OK | Đạt | Nếu đổi XML/hồ sơ, kiểm lại trước commit |
| Fork public, tên repo | Đã xác minh public/fork; Coach chấp thuận tên theo người dùng | Đạt | Kiểm tag cuối sau push |
| Commit/tag/LMS | Chưa thực hiện trong lượt này | Thiếu | Khi verify thành công: commit/push/tag rồi mỗi người nộp URL fork trên LMS |

## Việc còn lại để nộp

1. Rà các tệp stage: XML, TEAM, QC/bằng chứng và 5 báo cáo trong report/team/; không stage ảnh, ZIP, prelabel, work/, reports/ hoặc .env.
2. Commit/push bản đã kiểm; tạo/push tag `day22-submission` theo SUBMISSION.md. Remote main hiện còn c93c524 và chưa có tag nộp; XML và báo cáo cuối vẫn trên máy.
3. Mở tag trên GitHub khi chưa đăng nhập để xác nhận đủ tệp. Mỗi người nộp cùng URL fork trên LMS cá nhân; chỉ thêm SHA nếu LMS yêu cầu. Không cần ZIP và không đổi tên repo.

## Bằng chứng

- [Báo cáo nhóm và lệnh chạy lại](team/group_report.md).
- [Quyết định từng điểm pose](../qc/pose_review_decisions.csv), [review log](../qc/review_log.csv), [QC 8 mục](../qc/qc_form.csv).
- [Audit XML và SHA](../qc/annotation_audit.json), [tổng hợp review cuối](../qc/final_review.json), [kiểm định artifact](../qc/artifact_validation.json).
- Preflight/schema đạt; 33 test gốc qua; before 0 ERROR/7 REVIEW, after 0 ERROR/8 REVIEW. Không có điểm so gold của Coach; không tự công bố Release hay điểm C2.
- Bản before và XML thành viên giữ nguyên SHA. Chưa commit/push/tag/LMS.
