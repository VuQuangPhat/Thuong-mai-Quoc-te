# Trang Thương mại quốc tế (cụm Quốc tế, cum_id QT, mã bộ não HT-002)

## Bộ não
- Nội dung ở Google Sheet "Bộ não - Thương mại quốc tế" (ID lấy ở DANH_MUC_NAO, dòng HT-002, cột noi_ghi; không chép link sang nơi khác ngoài hằng SHEET trong đoạn nạp dữ liệu cuối index.html).
- Tab MUC (khối dữ liệu), NOI_DUNG (từng dòng), HUONG_DAN (cách ghi). Sửa nội dung ở Sheet, không sửa cứng trong HTML.
- Lập 25/12/2026 (LT-09): chuyển nguyên văn từ mã trang; kiểm khứ hồi (Sheet → dựng lại) khớp từng khối và chữ hiển thị khớp trang cũ.
- Sheet mở "ai có link, người xem" từ 25/12/2026 (anh Phát đồng ý) để trang đọc được; trang thật hiện "Dữ liệu: đọc trực tiếp từ Google Sheet", ?kiem=1 0 chỗ gãy. Không mở quyền sửa bằng link.

## Trang đọc Sheet thế nào
- Nạp bộ đọc chung: `<script src="/Ky-nang-lap-luan-phap-ly/bo-doc/bo-doc.js">` trong head (bản duy nhất ở repo Ky-nang-lap-luan-phap-ly).
- Trang này không theo khuôn trang cụm Dân sự (4 hằng SHEET_ID, CUM, TABS, snap). Giao diện riêng giữ nguyên; chỉ đổi nguồn dữ liệu:
  1. Các đoạn mã của trang để dạng `<script type="text/plain" data-tmqt>`, chưa chạy ngay.
  2. Đoạn nạp cuối trang gọi `BoDoc.docSheet` (tab MUC, NOI_DUNG). Đọc được thì `TMQT_DUNG` dựng lại: phần tĩnh (thay các nút trong body trước đoạn mã đầu), `__TMQT.GROUPS/TRAPS/NUMS/CASES/LB_*`, `window.LB_DT`, `window.QT_DATA`, `window.LB_GT`. Không đọc được (Sheet chưa mở xem bằng link, mất mạng, quá 8 giây) thì giữ bản lưu.
  3. Rồi chạy các đoạn mã theo thứ tự; chân trang ghi "Dữ liệu: đọc trực tiếp từ Google Sheet" hoặc "bản lưu trong trang".
- Bản lưu = phần HTML viết sẵn trong body, các khối `TRAPS`, `NUMS`, `CASES`, `GROUPS`, `LB_*` (dạng `var X=(window.__TMQT&&__TMQT.X)||[...]`), tệp `lb-dethi.js`, `lb-qt.js`, `lb-giaotrinh.js`. Sửa nội dung ở Sheet thì làm mới bản lưu khi đẩy trang (chạy lại bản dựng từ Sheet), để hai bên không lệch.
- Đoạn nghe tin nhắn đổi chiều cao khung sơ đồ (`lbSodoFrame`) nằm trong head, không thuộc phần tĩnh.
- `?kiem=1`: bảng kiểm liên kết của bộ đọc chung.

## Khuôn dòng (cột khung)
- `{"$":k}` là ô chữ thứ k (NOI_DUNG: noi_dung, cot_2..cot_7; MUC: tieu_de, mo_ta, cot_3, cot_4); `{"$con":1}` là chỗ gắn dòng con (nhóm vào chương, khối vào nhóm). Số, kích thước hình nằm thẳng trong khung.
- Bộ đọc chung cắt khoảng trắng đầu và cuối mỗi ô.

## Chưa làm
- Tab CSPL (căn cứ trỏ mã Aqua), SUY_LUAN như khuôn HT-006.
- lb-sodo.html (trang sơ đồ Luật Biển trong khung) vẫn là HTML riêng, chưa vào Sheet.
- Tệp lạc "index.html 1" (bản cũ, trang không dùng) đã xóa 25/12/2026 theo anh Phát duyệt.
- Phần giáo trình Luật Biển (lb-giaotrinh.js, nguon LB_GT) có trong Sheet nhưng trang chưa hiện (index.html không nạp tệp này, không có khung #lbGT).

## Chuẩn web
- Tự co giãn; kiểm ở cỡ hẹp, thường, rộng trước khi đẩy.
