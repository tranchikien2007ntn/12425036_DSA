# Buoi03_Stack_Queue

Chương trình C# dạng Console minh họa hai cấu trúc dữ liệu **Stack (ngăn xếp)** và **Queue (hàng đợi)**.

## 1. Cấu trúc thư mục

```text
Buoi03_Stack_Queue/
├── Buoi03_Stack_Queue.sln
├── Buoi03_Stack_Queue.csproj
├── Program.cs
├── Bai1.cs ... Bai6.cs
├── TH04.cs ... TH10.cs
├── README.md
└── .gitignore
```

## 2. Nội dung chương trình

| Tệp | Chức năng |
|---|---|
| `Program.cs` | Menu chính và gọi các bài tập |
| `Bai1.cs` | Kiểm tra các cặp dấu ngoặc `()`, `[]`, `{}` bằng Stack |
| `Bai2.cs` | Mô phỏng lịch sử trình duyệt Back/Forward bằng hai Stack |
| `Bai3.cs` | Mô phỏng Function Call Stack và đệ quy tính giai thừa |
| `Bai4.cs` | Mô phỏng hàng đợi in ấn bằng Queue |
| `Bai5.cs` | Mô phỏng gửi và nhận gói tin bằng Queue |
| `Bai6.cs` | Quản lý hàng đợi khách hàng bằng Queue |
| `TH04.cs` | Ôn tập: mô phỏng lịch sử trình duyệt |
| `TH05.cs` | Ôn tập: kiểm tra chuỗi ngoặc tròn |
| `TH06.cs` | Ôn tập: mô phỏng hệ thống in |
| `TH07.cs` | Ôn tập: mô phỏng đường truyền dữ liệu |
| `TH08.cs` | Ôn tập: mô phỏng dịch vụ khách hàng |
| `TH09.cs` | Ôn tập: tính giá trị biểu thức hậu tố |
| `TH10.cs` | Ôn tập: kiểm tra biểu thức trung tố |

## 3. Yêu cầu để chạy

- Windows và Visual Studio 2022.
- Workload **.NET desktop development**.
- **.NET Framework 4.8 Developer Pack**.

Project đang giữ nguyên `TargetFramework` là `net48` để tương thích với cấu hình ban đầu.

## 4. Cách biên dịch và chạy

1. Giải nén thư mục `Buoi03_Stack_Queue` vào repository DSA.
2. Mở `Buoi03_Stack_Queue.sln` bằng Visual Studio 2022.
3. Chọn cấu hình `Release` hoặc `Debug`.
4. Nhấn `Ctrl + Shift + B` để biên dịch.
5. Khi biên dịch không có lỗi, nhấn `Ctrl + F5` để chạy chương trình.

Có thể biên dịch bằng Developer Command Prompt for Visual Studio:

```bat
msbuild Buoi03_Stack_Queue.sln /p:Configuration=Release
```

File chạy sau khi biên dịch nằm trong `bin\Release\Buoi03_Stack_Queue.exe`.

## 5. Kết quả chạy mẫu

Các thao tác dưới đây dùng để kiểm tra nhanh chương trình sau khi chạy. Kết quả mong đợi:

### Kiểm tra dấu ngoặc (chọn 1 ở menu)

```text
Nhập biểu thức (Enter để thoát): {[()]}
=> Biểu thức hợp lệ

Nhập biểu thức (Enter để thoát): ([)]
=> Biểu thức không hợp lệ
```

### Tính biểu thức hậu tố (chọn 12 ở menu)

```text
Nhập biểu thức hậu tố (Enter để thoát): 3 4 2 * +
Giá trị biểu thức = 11
```

### Kiểm tra biểu thức trung tố (chọn 13 ở menu)

```text
Nhập biểu thức (Enter để thoát): {[(1+2)*3]-4}/5
=> Biểu thức hợp lệ

Nhập biểu thức (Enter để thoát): (1++2)
=> Biểu thức không hợp lệ (Toán tử '+' sai vị trí (đầu biểu thức, sau toán tử hoặc sau ngoặc mở))
```

**Ghi chú:** Đây là kết quả mẫu để đối chiếu với màn hình Console. Trước khi nộp, hãy chạy project trên máy có Visual Studio/.NET Framework 4.8 và chụp ảnh màn hình kết quả thực tế (nếu giảng viên yêu cầu ảnh minh chứng).

## 6. Quy tắc Git

Không đưa thư mục `bin/`, `obj/` hoặc `.vs/` lên Git. Các thư mục này đã được khai báo trong `.gitignore`.

Từ thư mục gốc repository, có thể cập nhật buổi này bằng các lệnh:

```bash
git pull
git add Buoi03_Stack_Queue
git commit -m "Buoi03: Stack va Queue"
git push
```

Nếu repository chưa có thư mục này thì lệnh `git add` sẽ thêm mới; nếu đã có thì sẽ cập nhật các thay đổi.
