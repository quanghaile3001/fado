# Ghi chú làm việc – Fado

> File này tóm tắt các cuộc trò chuyện với Claude để máy khác (hoặc chat mới) nắm lại bối cảnh.
> **Không ghi mật khẩu, token hay API key vào đây.** Giờ ghi theo giờ Việt Nam.

## 02/12/2026 (làm trên máy Windows)

### Theo dõi Google Merchant Center (GMC)
- Tài khoản **Fado.vn (121191221)**, chỉ xem, không sửa gì trên GMC.
- Nhật ký tổng hợp: `gmc-logs/nhat-ky.md` (mỗi lần kiểm tra thêm 1 dòng). Chi tiết từng lần: `gmc-logs/chi-tiet/`.
- Đã kiểm tra 2 lần: 07:04 và 20:03 ngày 02/12.

### Tình hình lúc 20:03 02/12
- Tổng **760.244** sản phẩm:

  | Trạng thái | Số sản phẩm |
  |---|---|
  | Được duyệt | 750.916 |
  | Hạn chế | 5.281 |
  | Không được duyệt | 4.047 (giảm 28 so với sáng) |

- 31 nguồn dữ liệu, đợt tải gần nhất 00:00 02/12 (đợt kế tiếp dự kiến 00:00 03/12). Trong đó:
  - 29 nguồn không lỗi.
  - 1 nguồn cảnh báo.
  - 1 nguồn bị từ chối.

### Vấn đề cần xử lý
- Nguồn **DSA – High AOV 5M+** bị từ chối: **76.373 dòng** thiếu hoặc sai `id`.
- **PRODUCTS SOURCE 12:** 2.342 sản phẩm bị tải lên qua nhiều nguồn cấp (trùng).
- Các lỗi khác (số lượng):

  | Lỗi | Số lượng |
  |---|---|
  | Ảnh dưới 500×500 | ~35,7 nghìn (4,7%) |
  | Trang không xem được | 1.347 |
  | Ảnh có lớp phủ | 512 |
  | Lệch giá | 126 |
  | Deep link cấu hình sai | GMC không ghi số |

- "Thiếu kho địa phương" (~751 nghìn) là phạm vi riêng, **không cộng** vào số Online.
- Lưu ý: trang Tổng quan ở chế độ "Tất cả phương thức tiếp thị" cho số khác hẳn, **không dùng để so sánh**.
