# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Nguyễn Vũ Thành
- **Lớp:** CNTT4
- **Link repository:** [Thahv-code/HN-KS25-CNTT4\_CTDL-GT\_H01](https://github.com/Thahv-code/HN-KS25-CNTT4_CTDL-GT_H01)
- **Hệ điều hành (Windows/macOS):** Win
- **Phiên bản Python (gõ `python --version`):** Python 3.15.2

## 4.1. Phân tích độ phức tạp


| Hàm           | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                |
| -------------- | --------------------------------------- | --------------------------------------------------------------------------------- |
| tim_khach_tiem | O(n)                                    | Tìm kiếm khách ở cuối danh sách hoặc khách không tồn tại              |
| loc_trung      | O(n)                                    | Duyệt qua từng phần tử trong danh sách, tìm kiếm khách có mã bị trùng |
| goi_het        | O(1)                                    | Chỉ một lần duyệt qua từng phần tử trong danh sách                        |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X]  enqueue
- [X]  dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X]  size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X]  huy_tiem
- [X]  hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X]  hoan_tac đẩy thao tác vào _lam_lai
- [ ]  lam_lai
- [ ]  dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
(Ghi mã đã thử vào đây – xoá dòng này)

```

### b) Tên lỗi Python báo

```text
(Dán dòng lỗi cuối cùng vào đây – xoá dòng này)

```

### b) Nguyên nhân

(Viết 1-2 câu – xoá dòng này)
