# LaptopCheck

Công cụ **miễn phí** giúp kiểm tra laptop cũ trên **Windows** trước khi mua. Chạy trên chính máy đang xem — không gửi dữ liệu lên internet; giao diện mở tại `http://127.0.0.1` trên máy đó.

Giao diện **Tiếng Việt / English** (chọn trên thanh menu).

---

## Tải bản mới nhất

**[→ Releases (tải ZIP)](https://github.com/nhndev/laptopcheck/releases/latest)**

1. Tải file `LaptopCheck-….zip` (hoặc EXE trong release).
2. Giải nén (ZIP: chuột phải → **Extract All**).
3. Chuột phải `LaptopCheck.exe` → **Run as administrator** (bắt buộc để đọc đủ thông tin ổ đĩa, BitLocker, v.v.).

Trình duyệt sẽ mở trang kiểm tra trên máy bạn. Nếu không tự mở: vào `http://127.0.0.1:3000` (hoặc cổng app báo).

---

## Windows SmartScreen / Defender

File **chưa ký số** (phát hành cộng đồng). Windows có thể cảnh báo:

**More info** → **Run anyway**

Đây là hành vi bình thường, không phải lỗi GitHub.

---

## Cách dùng nhanh (10–15 phút — Quick)

1. Chọn **Quick Inspection**.
2. Tab **Quét Agent** → **Chạy quét tự động**.
3. Tab **Thủ công**: kiểm tra **màn hình**, **bàn phím**, **webcam/mic**; đánh dấu checklist.
4. Trên Agent: xác minh **CRITICAL** (BIOS không khóa, Computrace/MDM…) với người bán.
5. Xem điểm / cảnh báo / gợi ý mua.

**Full** (~45–60 phút): thêm test CPU stress, cổng/ngoại hình, benchmark đĩa lớn hơn.

**Live**: theo dõi CPU, RAM, GPU, pin theo thời gian thực khi stress tay.

---

## Những gì app làm / không làm

| Làm được | Không thay hẳn |
|----------|----------------|
| CPU, RAM, GPU, pin, model ổ, SMART/health qua Windows | CrystalDiskInfo / HWiNFO (wear TBW chi tiết, nhiệt CPU một số máy Dell) |
| Cảnh báo Computrace (đang chạy), MDM/Azure AD, BitLocker | Gỡ Computrace/MDM thay bạn |
| Test RAM nhanh, đo tốc độ đọc/ghi file tạm | MemTest86 qua đêm |
| Checklist màn hình, phím, cam, mic | Sửa phần cứng |

Dữ liệu chỉ lưu trên trình duyệt máy kiểm tra (phiên local); tắt app là hết server local.

---

## Yêu cầu

- **Windows 10/11** (64-bit khuyến nghị)
- Quyền **Administrator** khi chạy EXE
- Trình duyệt (Edge/Chrome) cho giao diện

---

## Phản hồi

Mở **Issue** trên repo nếu gặp lỗi (mô tả model laptop, đã chạy Admin hay chưa, ảnh màn hình lỗi).

---

## Giấy phép & trách nhiệm

Công cụ hỗ trợ **quyết định mua**; kết quả mang tính tham khảo. Người dùng tự chịu trách nhiệm khi giao dịch. Không thu thập dữ liệu máy qua mạng từ phía tác giả phát hành bản EXE này.
