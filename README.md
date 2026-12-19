# Nhóm 8: đề tài Internet ở Đông Nam Á
## 1.Tên thành viên-MSSV
  + Nguyễn Văn Bảo-0045571
  + Lê Tạ Công Minh-0045771
  + Trương Quân Việt-1252771
  + Phạm Sơn Tùng-1252671
  + Bùi Anh Tuấn-1252371

## 2.Phân công công việc:
  + Nguyễn Văn Bảo: Điều phối, kỹ sư dữ liệu
  + Lê Tạ Công Minh: Phân tích viên
  + Trương Quân Việt: Truy xuất dữ liệu, kỹ sư dữ liệu
  + Phạm Sơn Tùng:Kiểm định, tài liệu
  + Bùi Anh Tuấn: Trực quan, kể chuyện
Hầu hêt code là dùng Claude để dựng khung và mô hình để lọc dữ liệu, và tạo lập notebook. Gemini hỗ trợ sử dụng github.
## Câu hỏi
1. Tỷ lệ dùng Internet tăng nhanh nhất ở nước nào?
2. Mức tăng đó có liên quan đến đô thị hoá không?

## Dữ liệu
- Nguồn: World Bank WDI, chỉ số IT.NET.USER.ZS và SP.URB.TOTL.IN.ZS
- Ngày tải: (ghi ngày thật)
- Giấy phép: (kiểm tra trên trang World Bank, thường CC BY 4.0)
- Phạm vi: 10 nước ASEAN, năm 2000-2024

## Cách chạy lại từ đầu
1. Cài thư viện: `pip install pandas matplotlib`
2. Chạy lần lượt trong thư mục `notebooks/`:
   - `01_lay_du_lieu.ipynb`: kiểm tra dữ liệu gốc
   - `02_lam_sach.ipynb`: làm sạch, lưu vào `data/clean/`
   - `03_phan_tich.ipynb`: phân tích, vẽ biểu đồ vào `figures/`

## Kết quả chính
1. Philippines có tỷ lệ dùng Internet tăng nhanh nhất giai đoạn 2019-2023, từ 43.0% lên 77.9% (tăng 34.8 điểm phần trăm), tiếp theo là Thái Lan (22.9) và Indonesia (21.5).
2. Mức Internet và mức đô thị hoá có tương quan khá mạnh (0.74), nhưng mức tăng của hai chỉ số gần như không liên quan (0.22).
3. Hạn chế: tương quan không phải nhân quả; Myanmar bị loại ở câu 1 vì thiếu số liệu Internet từ 2021; Singapore đô thị hoá 100% nên mức tăng bằng 0; chỉ có 5 năm và 8 nước nên kết luận mang tính tham khảo; định nghĩa "đô thị" khác nhau giữa các nước.

![Internet theo năm](figures/internet_theo_nam.png)
![Mức tăng Internet](figures/muc_tang_internet.png)
![Internet và đô thị hoá](figures/internet_vs_urban.png)

## Kết quả chính
1. (nước tăng nhanh nhất và con số)
2. (mức tương quan với đô thị hoá)
3. (lưu ý: tương quan không phải nhân quả, dữ liệu thiếu ở nước nào)
