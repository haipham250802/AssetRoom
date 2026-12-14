# Asset Tidy Room — 450 level

Mở thư mục số `1` đến `450` tương ứng với level trong bộ `20261209_LevelFlowABControl_v2` đã trích xuất trước đó.

Trong mỗi thư mục:

- `background.png`: ảnh nền đúng Background ID của level.
- `items/`: các ảnh item PNG RGBA, giữ nền trong suốt, tên theo ID gốc (ví dụ `1121-1.png`).
- `level.json`: dữ liệu nguyên gốc của level, gồm từng vật phẩm, tọa độ, tỉ lệ, góc xoay và thứ tự yêu cầu.
- `asset_manifest.json`: danh sách ảnh, số lần mỗi ảnh xuất hiện trong màn và kết quả kiểm tra thiếu ảnh.

Một ảnh có thể xuất hiện nhiều lần trong cùng màn. Chỉ lưu một PNG cho mỗi ID trong thư mục items của màn đó; số lần xuất hiện và từng vị trí nằm trong các JSON. Ảnh được giữ ở kích thước asset, chưa áp ScaleX/ScaleY/Angle của từng lần đặt trên bàn.

Kết quả: **450/450 background**, **4.067 ID ảnh item khác nhau**; khi phân vào từng level có **71.624 file ảnh item**. Không thiếu ảnh so với dữ liệu Items của 450 level. Bảng kiểm tra từng màn nằm trong `asset_summary_450.csv`.

Nguồn là các gói art được manifest của release nêu rõ, tải từ CDN của game. Đã kiểm tra kích thước nén, SHA-256, kích thước giải nén, TRAF header, Id và Hash. 978 gói nguồn (528 nhóm item và 450 nền) đều kiểm tra thành công; xem `verification.json`.

Ảnh là asset của game được giải mã ASTC 6x6 sang PNG, không phải ảnh vẽ lại hay ảnh tạo bằng AI. Đã đảo chiều dọc theo cách mã hóa `-yflip` để ảnh PNG đúng chiều. Độ chi tiết và sai số nén ASTC vốn có của nguồn vẫn giữ lại. Pixel hoàn toàn trong suốt có thể chứa màu RGB ẩn; phần hiển thị bình thường dựa trên alpha.

Đây là asset rời, chưa ghép lại thành ảnh chụp hoàn chỉnh của từng màn và chưa xác minh render từng màn trong game. Không sửa save hoặc chơi qua màn để lấy ảnh.

Các file trùng giữa nhiều level dùng hard link NTFS để giảm dung lượng chiếm đĩa. Từng đường dẫn vẫn là file PNG truy cập trực tiếp; sao chép sang máy/ổ khác bằng cách sao chép file thông thường được. Tránh chỉnh sửa đè trực tiếp một PNG gốc vì nội dung hard link có thể được nhiều level dùng chung; hãy lưu bản chỉnh sửa sang file mới.

Nguồn nén và script giữ ngoài thư mục này, tại `D:\Analysis\TidyRoom_20261214\art_source` và `extract_art.py`. Thư mục asset này chứa đủ ảnh để sử dụng, không cần script hoặc bộ cài để mở ảnh.
