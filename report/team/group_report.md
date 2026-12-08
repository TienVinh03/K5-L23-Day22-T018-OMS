# Báo cáo nhóm Day 22 OMS — T018

## Seat map và bộ dữ liệu

Nhóm dùng ca sáng `class-a`, gói `class-a-student.zip`, 20 JPEG `d22_wa01.jpg`–`d22_wa20.jpg`. Manifest do install-pack tạo được giữ tại [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl); ảnh giữ cục bộ trong `data/images/`. Bộ pose gồm wa01, wa03, wa04, wa05, wa08, wa09, wa13, wa20. Ảnh render SVIRO / DFKI, giấy phép CC BY-NC-SA 4.0; không đưa ảnh bài làm, ZIP, prelabel hoặc thông tin đăng nhập lên fork public.

Seat map `zoe_rear_v1`: S3 bên trái ảnh, S4 giữa, S5 bên phải; S1/S2 không hiện diện. Seat lấy theo vị trí hông, không lấy theo đầu/tay. Các nhãn hiện tại dùng S3/S5; person và child_seat cùng ghế là bình thường. Tên repo hiện tại đã được Coach chấp thuận theo xác nhận của người dùng ngày 08/12/2026.

## Before/after và ca khó

Bản before được ghép từ XML lượt đầu của Nam (OMS wa01–05, pose wa01/03/04/05), Dũng (OMS wa06–10, pose wa08/09/13/20), Mạnh (OMS wa11–20). Bản độc lập `exports/members/03290/before/` có đúng 5 ảnh OMS wa08/11/13/15/17 và 3 ảnh pose wa08/13/20. Bản độc lập không phải gold. Giữ nguyên before và mọi XML nguồn của thành viên; SHA-256 được ghi trong [annotation_audit.json](../../qc/annotation_audit.json).

| Chỉ số | Before | After |
|---|---:|---:|
| Ảnh OMS / ảnh pose | 20 / 8 | 20 / 8 |
| Tổng box | 40 | 40 |
| Person adult / child | 15 / 7 | 12 / 8 |
| Child_seat / item | 14 / 4 | 14 / 6 |
| Skeleton / tổng điểm ID | 10 / 170 | 10 / 170 |
| Checker ERROR / REVIEW | 0 / 7 | 0 / 8 |

Các sửa đổi có bằng chứng ảnh, thực hiện cục bộ trong after OMS:

- wa08 b2: bật `can_review=true` cho child S3; lượt review cuối chốt belt=not_fastened vì không thấy dây chéo trên thân đang quan sát. Child_seat b1 và adult S5 b3 được đặt occluded=true (ghế bị người che, chân người lớn ngoài khung).
- wa15 b1: người nhỏ mặc áo xanh nằm/ngồi trên ghế trẻ S5; đổi `age=adult` thành `child`, bật `can_review=true`. Bản độc lập cũng gán child/S5. Lượt review cuối chốt belt=not_fastened cho child S5 và adult S3 theo thân trước nhìn thấy không có dây chéo; child_seat S5 đặt occluded=true vì bị người che.
- wa16 b2: túi/ba lô tối trên bệ ghế S3; đổi person thành item, bỏ age/belt/can_review, giữ box/seat. Ảnh rất tối, đã kiểm lại ảnh gốc và bản tăng sáng cục bộ; giữ item/S3.
- wa19 b2: ba lô đỏ có quai và ngăn kéo ở S3; đổi person thành item, bỏ thuộc tính riêng của person, giữ box/seat/occluded.

Các box child wa04/05/08/13/15/17/18/20 giữ cờ review đúng guideline. 8 REVIEW sau sửa là `R_PENDING`; không tắt cờ để làm sạch số liệu. Không còn `R_CHILD_REVIEW_FLAG`. Người dùng đã yêu cầu sửa trực tiếp XML, không dùng CVAT để sửa/xuất lại. Bản after đã lưu dưới cấu trúc CVAT for images 1.1, không có meta; không khai đã import hoặc export từ CVAT trong lượt này.

Đối chiếu độc lập OMS ghép đủ 14/14 box, không có box chưa ghép ở ngưỡng IoU 0.50. Đã chốt các bất đồng belt/occluded wa08/13/15 bằng ảnh gốc và crop. wa13 child giữ belt=not_fastened, đổi occluded=true vì chân bị cắt bởi biên ảnh. Bbox item wa13 giữ theo bản chính: phần vượt sang trái là bóng túi chiếu lên ghế, không phải biên vật; không ép bbox khớp bản độc lập vốn ôm cả bóng. IoU nhỏ nhất 0.846486 chỉ là độ đồng thuận hai lượt, không phải điểm gold. Xem [independent_boxes.csv](../../qc/independent_boxes.csv) và lý do trong review log.

Đã rà lại overlay box cả 20 ảnh. Chuẩn hóa thêm occluded=true cho ghế wa06/wa07 và person wa09 do có phần ngoài khung. Quy ước này bao gồm vật bị vật khác che hoặc không hiện toàn bộ trong khung. Bbox vẫn ôm phần nhìn thấy; không thêm phần khuất hoặc tọa độ ngoài ảnh.

Pose độc lập có 4 skeleton/68 cặp ID. Trước review, 63 cặp có bất đồng theo ngưỡng 5px cho hai visible và 20px khi có occluded; outside không tính khoảng cách. Tự đối chiếu đủ **68/68 ID** với ảnh gốc/crop có tọa độ, sửa **66 ID** về tọa độ hoặc trạng thái, giữ 2 cổ chân ngoài khung của adult wa08. Bản độc lập không phải gold; không sao chép nguyên bản hay lấy trung bình. Mỗi điểm có cả hai nguồn, kết quả cuối và lý do tại [pose_review_decisions.csv](../../qc/pose_review_decisions.csv). Các skeleton/points sửa được đánh `source=auto`.

Những sửa chính: cổ tay đặt ở ranh giới tay áo/bàn tay thay vì ngón; cổ chân bị giày che được chuyển occluded thay vì đặt visible trên đế; mắt/tai bị tóc hoặc đầu che, hông bị áo/tay che dùng occluded khi còn căn cứ. wa08 S3 cổ tay trái ảnh nằm trên bàn tay đang đưa lên mặt, không nằm ở đùi như hai nguồn. wa20 gối chuyển về chỗ đùi gấp sang cẳng chân. Overlay sau sửa đã được xem lại cả 4 skeleton.

So với bản độc lập giữ nguyên, bản cuối còn 48/68 cặp khác trạng thái hoặc vượt ngưỡng sàng lọc, đều có quyết định review theo ảnh. `disagreement` biểu thị khác nguồn; `review_status=resolved` và `needs_review=false` chỉ khi kết quả trong CSV quyết định khớp chính xác XML cuối. Khác nguồn sau khi đã review không tự chứng minh điểm cuối đúng/sai gold; không giảm số này bằng cách ép trùng nhãn.

Pose cuối đủ 10 skeleton nối với 10 person theo seat trên 8 ảnh, mỗi skeleton đúng 17 ID. Chín skeleton IN_SCOPE theo trạng thái cuối. wa05 S3 giữ 4 visible, 2 occluded, 11 outside; ID đầu 1–5 outside. Ảnh gốc và tăng sáng cho thấy đầu quá tối/che để xác định mốc đáng tin cậy; hàm scope của đề trả `OUT_OF_SCOPE`. Giữ box OMS và skeleton nguồn, không tạo mốc đầu giả. Xem [pose_scope.csv](../../qc/pose_scope.csv).

## QC và quyết định bàn giao

Phiếu [QC 8 mục](../../qc/qc_form.csv) hiện có 8 đáp án yes kèm bằng chứng và reviewer ghi rõ từng người. Mục 8 xác nhận đã lưu đủ XML hợp lệ bằng chỉnh file trực tiếp theo yêu cầu người dùng; không xác nhận một thao tác CVAT chưa xảy ra. [Review log](../../qc/review_log.csv) không còn dòng open; kết quả từng điểm tại [pose_review_decisions.csv](../../qc/pose_review_decisions.csv), tổng hợp sửa tại [final_review.json](../../qc/final_review.json).

**Quyết định đề xuất: Release hồ sơ để bàn giao Coach chấm.** Hồ sơ cục bộ đã đủ 5 MSSV, 5 báo cáo cá nhân và qua verify-submission; chưa phát hành commit/tag nộp trên GitHub. Các vấn đề review kỹ thuật đã được xử lý trong lượt review; không còn yêu cầu thao tác CVAT trong phương án người dùng chọn. Checker 0 ERROR xác nhận các quy tắc tự động; chưa có gold của Coach nên không tự công bố n_bad/n, điểm C2 hay kết quả Release theo chấm gold. Nhóm chịu trách nhiệm kiểm và giải thích nhãn theo RULES.md;

## Phân công và lệnh chạy lại

Phân công và danh sách ở [TEAM.md](../../TEAM.md). Nam/Dũng gán OMS từ ảnh trống; Mạnh sửa prelabel 10 ảnh cuối; Khởi bàn giao bản độc lập 03290; Vinh tổng hợp hồ sơ. Việc này được suy từ tệp và lịch sử Git, không xác nhận thay hoạt động của từng người. Báo cáo cá nhân đã điền phần có bằng chứng; từng thành viên cần đọc lại, bổ sung phần tự kiểm thực tế. Người dùng đã điền đủ MSSV. Báo cáo Nam là [2A202603268_VuHoangNam.md](2A202603268_VuHoangNam.md), báo cáo Khởi là [2A202603290_LeVanKhoi.md](2A202603290_LeVanKhoi.md); đủ đúng một báo cáo cho mỗi MSSV trong TEAM.

Chạy từ gốc repo bằng PowerShell:

```powershell
& .\.venv\Scripts\python.exe -m oms_lab preflight --config config/lab.yaml
& .\.venv\Scripts\python.exe -m oms_lab strip-metadata
& .\.venv\Scripts\python.exe -m oms_lab normalize --input exports/before --manifest qc/pack_manifest.jsonl --out work/before
& .\.venv\Scripts\python.exe -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
& .\.venv\Scripts\python.exe -m oms_lab normalize --input exports/after --manifest qc/pack_manifest.jsonl --out work/after
& .\.venv\Scripts\python.exe -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
& .\.venv\Scripts\python.exe -m oms_lab compare --before reports/before --after reports/after --out reports/compare
& .\.venv\Scripts\python.exe -m oms_lab verify-submission
```

`verify-submission` đã chạy thành công sau khi đủ MSSV và đúng một báo cáo cá nhân cho mỗi thành viên. Không dùng MSSV giả hoặc bớt thành viên để qua checker. Báo cáo `reports/` và ảnh overlay nằm cục bộ; bằng chứng CSV/JSON trong `qc/` có thể nộp, không chứa JPEG hoặc tài khoản CVAT. Nhóm đọc yêu cầu, đối chiếu XML/ảnh, sửa after và soạn hồ sơ; nguồn là guideline, checker và mã có sẵn trong repo. Không dùng gold hay mô hình ngoài. Quy ước occluded tham khảo thêm tài liệu CVAT chính thức được liên kết ở trên; không tải JPEG ra dịch vụ bên ngoài.

Hồ sơ cục bộ đã qua checker; để phát hành bản nộp: rà `git status`, stage đúng tệp, commit/push nhánh, tạo/push tag `day22-submission` theo SUBMISSION.md rồi mỗi thành viên nộp URL fork trên LMS cá nhân. Lượt chuẩn bị này chưa commit/push/tag hay nộp LMS. Không cần ZIP nộp theo yêu cầu hiện tại.
