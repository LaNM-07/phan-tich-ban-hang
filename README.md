# Phân tích dữ liệu bán hàng và đánh giá hiệu quả kinh doanh

Bài tập lớn học phần Lập trình khoa học dữ liệu (AIS1401), Trường Đại học Thăng Long

- **Lớp học phần:** 261AIS140102
- **Giảng viên:** Ngô Mạnh Cường
- **Nhóm 3:** Trần Đình Lâm (A54836), lớp TA3802

## Các file

| File | Nội dung |
|---|---|
| `PhanTichBanHang.ipynb` | Code phân tích và kết quả |
| `BaoCao_PhanTichBanHang.pdf` | Báo cáo |
| `Slide_PhanTichBanHang.pptx` | Slide thuyết trình |
| `superstore.csv` | Dữ liệu |

## Dữ liệu

Sample Superstore: đơn hàng của một chuỗi bán lẻ giả định tại Mỹ, 2015-2018.
Nguồn: [github.com/leonism/sample-superstore](https://github.com/leonism/sample-superstore)

## Cách chạy

Mở `PhanTichBanHang.ipynb` bằng Google Colab rồi chọn **Runtime → Run all**. Notebook tự tải dữ liệu nên cần có mạng.

Nếu chạy trên máy, cài thư viện trước:

```
pip install numpy pandas matplotlib seaborn jupyter
```

## Kết quả chính

- Doanh thu năm 2018 cao hơn năm 2015 là 51,5%, tập trung vào tháng 9, 11 và 12.
- Nhóm Copiers lãi nhiều nhất; Tables, Bookcases và Supplies bị lỗ.
- Khu vực West lãi nhiều nhất nhưng có tỷ lệ đơn bị trả cao nhất (11,7%).
- Các dòng giảm giá trên 20% lỗ tổng cộng khoảng 135 nghìn USD.
