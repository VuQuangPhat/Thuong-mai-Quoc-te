# Trang Thương mại quốc tế (cụm Quốc tế, cum_id QT, mã bộ não HT-002)

## Bộ não
- Nội dung ở Google Sheet "Bộ não - Thương mại quốc tế" (ID lấy ở DANH_MUC_NAO, dòng HT-002, cột noi_ghi; không chép link sang nơi khác ngoài hằng SHEET trong đoạn nạp dữ liệu cuối index.html).
- Tab MUC (khối dữ liệu), NOI_DUNG (từng dòng), CSPL (căn cứ, cột ma_aqua trỏ mã Aqua), SUY_LUAN (gắn bước TDPL), HUONG_DAN (cách ghi). Sửa nội dung ở Sheet, không sửa cứng trong HTML.
- CSPL.dung_o và SUY_LUAN.nhom phải là mã nhom có ở NOI_DUNG (s0..s10, k1..k6, lb0, mã nhóm chương như tp-bai-ghi-3-n10); SUY_LUAN.muc phải là id ở MUC. Bảng kiểm báo mã lạ. Văn bản chưa có ở Aqua thì ghi tab Chờ duyệt của Aqua, ma_aqua ghi sẵn số hiệu dự kiến.
- Ghi vào tab Chờ duyệt của Aqua: dùng update_values với dải ô cụ thể ngay sau dòng cuối. Không dùng append_values: bảng có dòng trống ở dòng 34 nên lệnh nối chèn dòng vào giữa bảng (gặp 26/12/2026).
- Lập 25/12/2026 (LT-09): chuyển nguyên văn từ mã trang; kiểm khứ hồi (Sheet → dựng lại) khớp từng khối và chữ hiển thị khớp trang cũ.
- Sheet mở "ai có link, người xem" từ 25/12/2026 (anh Phát đồng ý) để trang đọc được; trang thật hiện "Dữ liệu: đọc trực tiếp từ Google Sheet", ?kiem=1 0 chỗ gãy. Không mở quyền sửa bằng link.

## Trang đọc Sheet thế nào
- Nạp bộ đọc chung: `<script src="/Ky-nang-lap-luan-phap-ly/bo-doc/bo-doc.js">` trong head (bản duy nhất ở repo Ky-nang-lap-luan-phap-ly).
- Trang này không theo khuôn trang cụm Dân sự (4 hằng SHEET_ID, CUM, TABS, snap). Giao diện riêng giữ nguyên; chỉ đổi nguồn dữ liệu:
  1. Các đoạn mã của trang để dạng `<script type="text/plain" data-tmqt>`, chưa chạy ngay.
  2. Đoạn nạp cuối trang gọi `BoDoc.docSheet` (tab MUC, NOI_DUNG bắt buộc; CSPL, SUY_LUAN không bắt buộc). Đọc được thì `TMQT_DUNG` dựng lại: phần tĩnh (thay các nút trong body trước đoạn mã đầu), `__TMQT.GROUPS/TRAPS/NUMS/CASES/LB_*`, `window.LB_DT`, `window.QT_DATA`, `window.LB_GT`. Không đọc được (Sheet chưa mở xem bằng link, mất mạng, quá 8 giây) thì giữ bản lưu.
  3. Rồi chạy các đoạn mã theo thứ tự; chân trang ghi "Dữ liệu: đọc trực tiếp từ Google Sheet" hoặc "bản lưu trong trang".
- Bản lưu = phần HTML viết sẵn trong body, các khối `TRAPS`, `NUMS`, `CASES`, `GROUPS`, `LB_*` (dạng `var X=(window.__TMQT&&__TMQT.X)||[...]`), tệp `lb-dethi.js`, `lb-qt.js`, `lb-giaotrinh.js`. Sửa nội dung ở Sheet thì làm mới bản lưu khi đẩy trang (chạy lại bản dựng từ Sheet), để hai bên không lệch.
- Đoạn nghe tin nhắn đổi chiều cao khung sơ đồ (`lbSodoFrame`) nằm trong head, không thuộc phần tĩnh.
- `?kiem=1`: bảng kiểm liên kết của bộ đọc chung (kiểm cả CSPL.dung_o, SUY_LUAN.nhom, SUY_LUAN.muc).
- `ganCanCu`: khi đọc được Sheet, gắn khối "Căn cứ pháp lý và suy luận" (details.cssl) vào cuối phần tử có id = mã nhom; mã nhóm chương (không có id trên trang) gom về một khối cuối tab môn (lb-main, cp-main, tp-main). Bản lưu không có khối này.
- MUC loai `html_trang`: khối của trang phụ, `TMQT_DUNG` bỏ qua (không nối vào trang chính).

## Trang sơ đồ Luật Biển (lb-sodo.html)
- Nạp bộ đọc chung trong head; nội dung đọc từ NOI_DUNG các dòng muc = lb-sodo (loai html), qua gviz có câu lệnh `select * where B = 'lb-sodo'` (không tải cả tab NOI_DUNG), nối theo thu_tu vào `<div class="wrap" id="sodo-goc">`.
- Phần trong #sodo-goc là bản lưu. Hai đoạn mã (nút PDF, mục lục theo cuộn) để `type="text/plain" data-sodo`, chạy sau khi thay nội dung. Đoạn báo chiều cao cho khung cha chạy ngay.
- Cuối khung có dòng "Dữ liệu: …". Đổi lb-sodo.html thì tăng số ?v= ở iframe lbSodoFrame trong index.html.

## Khuôn dòng (cột khung)
- `{"$":k}` là ô chữ thứ k (NOI_DUNG: noi_dung, cot_2..cot_7; MUC: tieu_de, mo_ta, cot_3, cot_4); `{"$con":1}` là chỗ gắn dòng con (nhóm vào chương, khối vào nhóm). Số, kích thước hình nằm thẳng trong khung.
- Bộ đọc chung cắt khoảng trắng đầu và cuối mỗi ô.

## Chưa làm
- Tệp lạc "index.html 1" (bản cũ, trang không dùng) đã xóa 25/12/2026 theo anh Phát duyệt.
- Phần giáo trình Luật Biển (lb-giaotrinh.js, nguon LB_GT) có trong Sheet nhưng trang chưa hiện. Commit 6ac6fec (15/11/2026) đã chủ ý bỏ phần này ("không cần thiết"); 26/12/2026 anh Phát chọn giữ như cũ: giáo trình chỉ nằm trong Sheet, không đưa lên trang.
- CSPL: 21/36 căn cứ còn "chưa xác minh" (26/12/2026); 11 văn bản chờ duyệt ở Aqua (Chờ duyệt dòng 198–208).

## Chuẩn web
- Tự co giãn; kiểm ở cỡ hẹp, thường, rộng trước khi đẩy.
