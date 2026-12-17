# hoso: làm hồ sơ tri thức bệnh lý bằng Claude

Bạn nói tên bệnh. Claude tìm tài liệu, điền các bảng, và trả về một file Excel `HO-SO-TRI-THUC`.

## Cần có

- Máy Mac (macOS 13 trở lên) hoặc Windows. Bản Windows chưa được thử kỹ.
- Ứng dụng **Claude trên máy tính**, tải ở [claude.ai/download](https://claude.ai/download). Không dùng được trên web hay điện thoại.
- Tài khoản Claude của bạn. Một bệnh cần vài trăm lượt gọi, nên dùng gói trả phí.
- **Khóa riêng** do người quản trị gửi, bắt đầu bằng `hs2_`. Không có khóa thì không chạy được.
- Khoảng 2 GB ổ đĩa trống và mạng vào được github.com, pypi.org.

**Không phải tự cài Python hay công cụ nào khác.** Phần mềm tự tải những gì nó cần.

## Cài đặt

1. Tải file: **[hoso.mcpb](hoso.mcpb?raw=true)**
2. Bấm đúp file vừa tải → **Install**. Nếu không mở được: trong Claude vào **Settings → Extensions**, kéo thả file vào đó.
3. Vẫn ở **Settings → Extensions**, chọn **Hồ sơ tri thức bệnh lý → Configure**, dán khóa, lưu, rồi bật công tắc.
4. Tắt hẳn Claude (Mac: Cmd + Q; Windows: Quit ở biểu tượng cạnh đồng hồ), rồi mở lại.
5. Thử: mở cuộc trò chuyện mới, nhắn `Hãy bắt đầu làm hồ sơ tri thức cho bệnh tăng huyết áp nguyên phát`. Claude đưa danh sách hiệp hội và hỏi bạn có đồng ý không là đã cài đúng.

Khi Claude hỏi có cho phép dùng công cụ của hoso không, chọn cho phép luôn, nếu không bạn phải bấm rất nhiều lần.

Khóa là của riêng bạn. Chỉ dán vào ô Configure, không dán vào khung trò chuyện, không chuyển cho người khác.

## Nói chuyện với Claude từng bước

| Bước | Bạn nhắn | Claude sẽ |
|---|---|---|
| 1. Bắt đầu | `Hãy bắt đầu làm hồ sơ tri thức cho bệnh thuyên tắc phổi` | Đưa tên bệnh, mã ICD-10, danh sách hiệp hội, rồi chờ bạn |
| 2. Chốt hiệp hội | `Đồng ý`, hoặc `Thêm hội … vào hạng A`, `Bỏ hội …` | Bắt đầu tìm và tải tài liệu ở chế độ nền |
| 3. Trong lúc tìm | `Xem tiến độ` (lâu lâu một lần) | Cho biết đang ở khâu nào |
| 4. Bổ sung tài liệu | Đặt file vào thư mục rồi nhắn `Tôi đã thêm tài liệu, làm tiếp`, hoặc `Làm tiếp với tài liệu hiện có` | Làm sạch tài liệu |
| 5. Điền bảng | `Điền lần lượt các bảng cho đến khi hết` | Điền và nộp từng bảng, tổng cộng 36 bảng |
| 6. Sang cuộc trò chuyện mới | `Làm tiếp hồ sơ bệnh …` | Làm tiếp từ bảng đang dở |
| 7. Kết thúc | `Nộp hồ sơ` | Kiểm cả hồ sơ, đạt thì trả file Excel |

### Bước 1–2: chốt hiệp hội

Hạng A là các hội bắt buộc phải có hướng dẫn mới nhất; hạng B là nên có. Đây là lúc dễ sửa nhất, nên đọc kỹ trước khi đồng ý.
Đôi khi Claude hỏi thêm **mã bệnh** vì tên bệnh trùng nhiều khái niệm. Bạn chọn một dòng trong danh sách; không chắc thì hỏi người quản trị.

### Bước 3: tìm tài liệu

Chạy trên máy bạn và có thể lâu. Giữ Claude mở, đừng để máy ngủ. Lần đầu tải thêm khoảng 600 MB.
Tìm xong, Claude tự rà danh sách (bỏ bài lạc đề, tìm thêm hướng dẫn còn thiếu) rồi mới tải. Bước này Claude làm trong cuộc trò chuyện, nên nhắn `Xem tiến độ` để Claude biết đã tới lượt mình.
Lỡ tắt Claude thì mở lại, nhắn `Xem tiến độ bệnh …`, máy làm tiếp từ khâu đang dở.

### Bước 4: bổ sung tài liệu

Nhiều nhà xuất bản chặn tải tự động, nên Claude sẽ liệt kê tài liệu còn thiếu kèm link.
Phải có **ít nhất một hướng dẫn hạng A đúng bệnh, bản toàn văn**, thì mới điền bảng được.

1. Mở link, tải PDF. Ưu tiên tài liệu hạng A.
2. Đổi tên file theo mã Claude đưa, VD `N02.pdf`.
3. Đặt vào thư mục Claude chỉ (trong `Documents/hoso/<mã bệnh>/tai-lieu/01_tai-lieu-goc`).
4. Nhắn `Tôi đã thêm tài liệu, làm tiếp`.

Phác đồ Bộ Y tế và tài liệu của hội Việt Nam **luôn phải tải tay**, nhận PDF hoặc Word. PDF chụp ảnh (không bôi đen được chữ) thì máy không đọc được, cần bản có chữ.
Thấy tài liệu lạc đề thì nhắn `Bỏ tài liệu N05, N12`. Thấy thiếu một hướng dẫn bạn biết thì nhắn `Tìm thêm hướng dẫn … của hội …`.

### Bước 5–6: điền bảng

Cứ khoảng 5 bảng Claude nhắc bạn mở cuộc trò chuyện mới cho nhẹ. Tiến độ luôn được lưu. Hết lượt dùng Claude thì chờ rồi nhắn `Làm tiếp hồ sơ bệnh …`.
Không cần tự sửa file trong thư mục `04_ho-so`: file bị sửa tay sẽ không đạt khi kiểm.

### Bước 7: nhận file

- **Đạt:** file `HO-SO-TRI-THUC_<mã bệnh>.xlsx` nằm trong `Documents/hoso/<mã bệnh>/`, thư mục tự mở ra.
- **Chưa đạt:** chưa có file. Claude nhận lại các bảng cần sửa; nhắn `Sửa các bảng chưa đạt rồi nộp lại`.

File là **bản nháp, phải được bác sĩ duyệt trước khi dùng**. Bảng B36 để trống cho bác sĩ điền. Bảng không tìm được tài liệu được ghi rõ là không có bằng chứng.

## Khi gặp trục trặc

| Thấy gì | Làm gì |
|---|---|
| "Khóa không đúng" | Dán lại đủ cả chuỗi khóa ở Configure, tắt hẳn Claude rồi mở lại |
| "Khóa đã hết hạn hoặc đã bị thu hồi" | Xin khóa mới từ người quản trị |
| "Không tải được ruột" | Kiểm mạng, mở lại Claude. Mạng cơ quan có thể chặn github.com |
| Không thấy ô dán khóa | Settings → Extensions → Hồ sơ tri thức bệnh lý → Configure |
| Claude trả lời mà không dùng hoso | Nhắn `Dùng công cụ hoso`, kiểm công tắc ở Settings → Extensions |
| "PubMed đang không trả lời" | Kiểm mạng, khoảng một giờ sau nhắn `Làm tiếp` |
| Claude báo bài dở từ bản cũ | Nhắn `Làm lại từ đầu`. Thư mục cũ được đổi tên và giữ lại |
| Khâu tìm tài liệu bị dừng | Nhắn `Làm tiếp` một lần. Vẫn dừng thì gửi người quản trị file `Documents/hoso/<mã bệnh>/tai-lieu/_nhat-ky-chay.txt` |

Khi chụp màn hình để hỏi, che khóa đi.

## Cập nhật và gỡ

- Nội dung quy trình tự cập nhật mỗi lần mở Claude. Chỉ khi người quản trị báo có bản cài mới thì tải lại `hoso.mcpb` và cài đè.
- Gỡ: Settings → Extensions → Hồ sơ tri thức bệnh lý → Uninstall. Hồ sơ đã làm vẫn còn trong `Documents/hoso`.

Không nhập thông tin người bệnh vào cuộc trò chuyện. Công cụ này chỉ làm việc với tài liệu y khoa.
