# Buoi04_Cay - Bài tập cây nhị phân

Chương trình C# Console thực hành cây nhị phân tìm kiếm (BST), gồm Bài 1 đến Bài 8 và phần tự thực hành TH3 đến TH8.

## Cấu trúc cây mẫu

Chương trình tạo cây bằng cách lần lượt thêm các giá trị: `50, 30, 70, 20, 40, 60, 80, 24, 35`.

```text
              50
            /    \
          30      70
         /  \    /  \
       20   40  60   80
         \  /
         24 35
```

## Cách mở và chạy

1. Mở file `Buoi04_Cay.slnx` bằng Visual Studio.
2. Chọn cấu hình `Debug` và nhấn `F5` hoặc `Ctrl + F5`.
3. Chương trình hiển thị kết quả ở cửa sổ Console. Nhấn một phím bất kỳ để kết thúc.

## Kết quả chạy

```text
================ PHẦN 1: BÀI TẬP ÁP DỤNG (1 - 8) ================

--- Bài 1: Đếm số nút trên cây nhị phân ---
Số nút: 9

--- Bài 2: Tính tổng giá trị các nút ---
Tổng giá trị: 409

--- Bài 3: Hiển thị giá trị các nút ---
Các nút: 50 30 20 24 40 35 70 60 80

--- Bài 4: Hiển thị giá trị các nút chẵn ---
Các nút chẵn: 50 30 20 24 40 70 60 80

--- Bài 5: Đếm số nút có giá trị chẵn ---
Số nút chẵn: 8

--- Bài 6: Đếm số con của một nút (ví dụ nút 30 và nút 20) ---
Số con của nút 30: 2
Số con của nút 20: 1

--- Bài 7: Hiển thị các nút trên cây con trái ---
Cây con trái: 30 20 24 40 35

--- Bài 8: Duyệt cây nhị phân theo các thứ tự ---
NLR: 50 30 20 24 40 35 70 60 80
LNR: 20 24 30 35 40 50 60 70 80
LRN: 24 20 35 40 30 60 80 70 50

================ PHẦN 2: BÀI TẬP TỰ THỰC HÀNH (TH3 - TH8) ================

--- TH3: Count(T) - Đếm tổng số nút ---
Tổng số nút: 9

--- TH4: Duyệt cây NLR, LNR, LRN ---
NLR (Pre-order):  50 30 20 24 40 35 70 60 80
LNR (In-order):   20 24 30 35 40 50 60 70 80
LRN (Post-order): 24 20 35 40 30 60 80 70 50

--- TH5: Sum(T) - Tính tổng giá trị các nút ---
Tổng giá trị: 409

--- TH6: PrintEven(T) - In các giá trị chẵn (NLR) ---
Các giá trị chẵn: 50 30 20 24 40 70 60 80

--- TH7: CountEven(T) - Đếm số nút có giá trị chẵn ---
Số nút chẵn: 8

--- TH8: PrintLeftSubtree(T) - In cây con trái của gốc (LNR) ---
Cây con trái (LNR): 20 24 30 35 40

Nhấn phím bất kỳ để thoát...
```

## Các bài đã thực hiện

| Bài | Nội dung | Kết quả |
|---|---|---|
| Bài 1 / TH3 | Đếm tổng số nút | 9 |
| Bài 2 / TH5 | Tính tổng giá trị các nút | 409 |
| Bài 3 | Hiển thị các nút theo NLR | `50 30 20 24 40 35 70 60 80` |
| Bài 4 / TH6 | Hiển thị các nút chẵn | `50 30 20 24 40 70 60 80` |
| Bài 5 / TH7 | Đếm số nút chẵn | 8 |
| Bài 6 | Đếm số con của nút 30 và nút 20 | 2 và 1 |
| Bài 7 | Hiển thị cây con trái theo NLR | `30 20 24 40 35` |
| Bài 8 / TH4 | Duyệt cây theo NLR, LNR, LRN | Xem kết quả chạy ở trên |
| TH8 | Hiển thị cây con trái theo LNR | `20 24 30 35 40` |

## Ghi chú cách duyệt cây

- `NLR`: Nút gốc, cây con trái, cây con phải.
- `LNR`: Cây con trái, nút gốc, cây con phải.
- `LRN`: Cây con trái, cây con phải, nút gốc.

## Git và nộp bài

- Giữ thư mục buổi có tên `Buoi04_Cay`.
- Commit message nên ghi rõ buổi và nội dung, ví dụ: `Buoi04: Bai tap cay nhi phan`.
- Không đưa thư mục `bin/` và `obj/` lên GitHub; các thư mục này đã được loại trừ trong `.gitignore`.
- Giữ repository ở chế độ Public đến hết học kỳ; không đổi tên hoặc xóa repository.
- Nếu đã sửa file trực tiếp trên GitHub, chạy `git pull` trước khi tiếp tục sửa trên máy.

Lưu ý: tên repository phải được đặt đúng theo yêu cầu tên ở mục 1 của đề bài. Gói bài tập này không có thông tin về tên repository đó.
