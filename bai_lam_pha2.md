# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Nguyễn Vũ Thành
- **Lớp:** CNTT4
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [X]  roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
..                                                                                                                                                                                     [100%]
2 passed in 0.04s

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
PS C:\Users\vutha\OneDrive\Desktop\Hackathon\starter-kit\starter-kit\vaxpoint> python .\kiem_chung.py
TH1. Hàng rỗng, gọi roi_hang("VX-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có VX-111, khách tiêm đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng VX-111, VX-222, VX-333; khách tiêm cuối rời hàng, sau đó thêm VX-444
   roi_hang trả True; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm VX-444: to_list() = ['VX-111', 'VX-222', 'VX-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng VX-111, VX-222; gọi roi_hang("VX-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
```


| Trường hợp                                                          | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
| ---------------------------------------------------------------------- | --------------------------- | ------------------ |
| TH1. Hàng rỗng                                                       | Đúng                      |                    |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng       | Đúng                      |                    |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới | Đúng                      |                    |
| TH4. Mã tiêm chủng không có trong hàng                           | Đúng                      |                    |

### b) Độ phức tạp của roi_hang


| Bước                                                              | Độ phức tạp (xấu nhất) | Lý do (một câu)                                                                                                                                       |
| ------------------------------------------------------------------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tìm node có giá trị value                                       | O(n)                         | vì trong trường hợp xấu nhất value nằm ở cuối hàng hoặc không tồn tại, thuật toán phải duyệt tuần tự qua toàn bộ n node từ head |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1)                         | vì chỉ cần cập nhật lại một vài con trỏ prev.next, head, tail và giảm _size với số phép toán cố định, không phụ thuộc vào n        |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?


**Không**, độ phức tạp xấu nhất của cả phương thức roi_hang(value) vẫn là O(n) (không giảm).

Vì roi_hang nhận vào giá trị value chứ không nhận sẵn con trỏ tới node cần xóa. Dù danh sách liên kết đôi có con trỏ prev giúp gỡ node trực tiếp trong \$O(1)\$ (không cần dùng biến phụ prev khi duyệt), thuật toán vẫn phải duyệt tuần tự từ head (hoặc tail) qua tối đa \$n\$ node để **tìm** node chứa giá trị value
