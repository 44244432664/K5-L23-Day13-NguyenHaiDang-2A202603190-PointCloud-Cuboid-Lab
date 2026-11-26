# Bảng A, phiếu tự kiểm và bản chuẩn bị Day 13

## Kết quả chạy lệnh hoàn tất — 27/11/2026

Theo yêu cầu tiếp theo của học viên, đã chạy `python scripts/lab.py sync`, `python scripts/lab.py pack` và `python scripts/check_submission.py` bằng môi trường Python của repo. Checker báo **0 lỗi**. Bảng A mới và phiếu tự kiểm mới được sinh trực tiếp bằng công cụ lab, không sửa tay; vẫn có 74 cuboid trên 10 frame. Ba đáy đã lưu (s01f11 #6, s01f11 #8, s03f53 #5) đều được xuất là −1,750 m.

Phiếu tự kiểm sau sync có 11/74 hộp được cờ. Con số 12/74 trong báo cáo học viên là số lịch sử trước lần chỉnh đáy, đúng như câu học viên đã viết. README, cấu hình và toàn bộ báo cáo cá nhân được giữ nguyên byte theo yêu cầu **không sửa phần học viên đã chỉnh**. Những câu mô tả điểm dừng cũ trong báo cáo cũng được giữ nguyên; trạng thái thực thi mới được ghi riêng tại đây.

ZIP nộp LMS: `work/K5-L23-DAY13-2A202603190-images.zip`, gồm đúng 11 PNG, đã đọc kiểm tra tính toàn vẹn; các PNG gốc không thay đổi. Ảnh, ZIP, `.env` và dữ liệu làm việc không được đưa vào Git. Các ghi chú bên dưới là lịch sử những lần chuẩn bị trước khi chạy các lệnh này.

Hai CSV trong thư mục này do công cụ lab sinh từ lần xuất trước. Không sửa tay và không lưu đè bằng Excel. Ba chỉnh đáy đã Save vào CVAT ngày 27/11/2026 theo yêu cầu tiếp theo của học viên; hai CSV chưa được sync lại.

## Cập nhật: đã lưu bản chỉnh đáy

Đã khôi phục đúng ba thay đổi từ bản dự phòng và Save vào task/job #19: server ID 3401, 3403, 3477, đáy −1,750 m. Đọc lại API xác nhận cả ba giá trị đã nằm trên server, tổng vẫn 74 hộp và phiên không còn thay đổi chưa lưu. Biên nhận riêng: `work/day13-ground-save-receipt.json`.

Chưa chạy sync cuối, validator/check_submission, pack, commit/push hoặc nộp LMS. Các ghi chú chuẩn bị bên dưới mô tả thời điểm trước yêu cầu Save này.

## Đã chuẩn bị ngày 27/11/2026

- Đọc toàn bộ 20 file Markdown hiện có, gồm hướng dẫn, rubric, quy tắc, báo cáo và tài liệu công cụ; xem cấu hình, mã công cụ lab, lịch sử Git và các ghi chú tiến độ trong work/.
- Dùng thông tin trong `.env` để xác thực API CVAT local; đối chiếu task/job #19, server 2.84.0 và 74 cuboid Shape. Không chép mật khẩu vào báo cáo hay cấu hình.
- Xem hai frame đầu cùng bảy hướng camera; lướt tám frame còn lại. Bộ nhãn hiện có đủ số lượng tối thiểu từng frame; phiên này không thêm hoặc xóa cuboid.
- Chỉnh đáy ba hộp trong bộ nhớ phiên CVAT: s01f11 #6 (server 3401), s01f11 #8 (3403), s03f53 #5 (3477). Đáy dự thảo −1,750 m, giữ class/kích thước/yaw. Autosave tắt; **chưa Save**.
- Điền sáu mục báo cáo `report/individual/2A202603190_NguyenHaiDang.md`, ghi nguồn số liệu cũ và tách riêng bảng chỉnh chưa lưu. Giữ việc rà soát của học viên; khai báo đúng phần AI hỗ trợ.
- Bỏ QC chéo với lý do đúng yêu cầu: “không tìm được peer phù hơp để QC chéo”. Không ghi kết quả kiểm chéo hoặc hiệu chuẩn lớp chưa có bằng chứng.
- Chụp đủ **11 PNG thật từ CVAT** trong `report/individual/images/`, đúng tên theo SUBMISSION.md; hai ảnh top có trục, bốn hiện tượng có nguồn và nguyên nhân là giả thuyết. **Không nén ZIP**.
- Bản sao khôi phục phiên chưa lưu: `work/day13-unsaved-session.json`; bản gốc đọc từ server: `work/day13-current-server.json`. Đây là dữ liệu làm việc riêng, không phải Bảng A/phiếu mới và không đưa lên Git.
- Ảnh riêng để review ba thay đổi: `work/qc-s01f11-idx6-ground.png`, `work/qc-s01f11-idx8-ground.png`, `work/qc-s03f53-idx5-ground.png`.

## Điểm dừng trước khi Save (lịch sử)

Mở báo cáo và 11 ảnh, đối chiếu ba thay đổi trong CVAT. Giữ nguyên tab CVAT đang chứa chỉnh sửa chưa lưu; đóng hoặc tải lại tab có thể mất thay đổi. Bản JSON trong work/ phục vụ khôi phục, không tự động lưu lên server.

Chưa thực hiện: **Save CVAT, sync cuối, validator/check_submission, pack, commit, push hoặc nộp LMS**. Chưa tuyên bố bài đủ điều kiện nộp. Nếu sau này học viên quyết định lưu, số liệu và ảnh liên quan phải được đối chiếu lại với trạng thái đã lưu trước khi chốt.

## Tiến độ trước phiên này

Lần rà soát 26/11/2026 đã sửa định danh README/cấu hình, đổi tên mẫu báo cáo, chạy dry thấy đủ 10 frame × 7 camera, xuất 74 hộp và phiếu có 12 hộp được cờ; có 10 ảnh preview trong work/xem/. Checker lúc đó báo báo cáo còn TODO và thiếu ZIP. Những kết quả này là lịch sử, không phải kiểm định cuối của phiên 27/11/2026.

Bảng A và phiếu tự kiểm được giữ nguyên byte trong phiên này; không sửa các mã nguồn lab được bảo vệ. Hình ảnh, JSON làm việc và `.env` nằm ngoài tập Git public.
