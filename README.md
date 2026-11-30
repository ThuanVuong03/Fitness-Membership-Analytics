# 🏋️‍♂️ Fitness Membership Analytics — MyGym

> **Tối ưu doanh thu, gắn kết dịch vụ & giữ chân hội viên tại chuỗi 10 chi nhánh MyGym (California)** bằng EDA, **Market Basket Analysis (Apriori)** và **RFM Segmentation**.

---

## 🎯 Tổng Quan Dự Án
Trong ngành Fitness & Wellness, thu hút hội viên mới chỉ là bước khởi đầu; tăng trưởng bền vững nằm ở **giữ chân (Retention)** và nâng cao **giá trị vòng đời hội viên (LTV)**. Dự án phân tích hành vi tập luyện, chi tiêu và dịch vụ bổ sung của hội viên **MyGym** để đưa ra các đề xuất kinh doanh và vận hành trực diện.

- **Dữ liệu đầu vào**: `Fitness_Membership_Analytics_Dataset.csv` (1,998 dòng ban đầu, 26 thuộc tính về gói thẻ `Basic / Standard / Elite / Premium`, mức giá & chiết khấu `final_price`, tần suất & giờ check-in, tập đa chi nhánh, dịch vụ `Sauna / Drink Subscription / Personal Training / Group Lesson`, ngày tham gia & tập gần nhất).
- **Công cụ chính**: Python 3.10+, `pandas`, `numpy`, `mlxtend`, `plotly` (`express` & `graph_objects`), `matplotlib`, `seaborn` (chạy trên Google Colab / Jupyter Notebook).

---

## 🔍 Quy Trình Thực Hiện
1. **Làm sạch & kiểm tra dữ liệu**: Dùng hàm `check_dataframe()` rà soát kiểu dữ liệu, trùng lặp, giá trị thiếu (`NA`), ngoại lệ bằng **IQR**, và chuẩn hóa cột ngày tháng (`datetime`).
2. **Phân tích mô tả**: Vẽ biểu đồ doanh thu theo loại thẻ, tỷ lệ tập đa chi nhánh, phân bố hội viên theo 10 chi nhánh và **Time Heatmap** theo thứ & giờ check-in trung bình.
3. **Khai phá luật liên kết (Apriori)**: Mã hóa One-Hot dịch vụ đi kèm, đánh giá qua `Support`, `Confidence` và `Lift`.
4. **Phân khúc RFM**: Chia điểm `R` (`last_visit_date`), `F` (`visit_per_week`), `M` (`final_price`) bằng `qcut`, nhóm thành 5 phân khúc chính và trực quan hóa bằng **Treemap**.

---

## ✨ Điểm Nhấn Kết Quả
- **Doanh thu & Chi nhánh**: Gói **Premium** dẫn đầu đóng góp doanh thu; khoảng **35–40%** hội viên tập đa chi nhánh (chủ yếu ở **Elite** và **Premium**); **Fresno, Sacramento và Long Beach** là các chi nhánh chủ lực.
- **Combo dịch vụ hút khách**: Nhóm dùng **Sauna** có khả năng đăng ký thêm **Drink Subscription** hoặc **Group Lesson** cao gấp **1.86 lần** mức ngẫu nhiên (`Lift = 1.86`). Combo *Standard + Sauna + Drink Subscription* có mức độ gắn kết nổi bật.
- **RFM & Rủi ro rời bỏ**: Khoảng **564 hội viên** rơi vào nhóm *High Churn Risk / Hibernating* (vắng mặt trên 60 ngày, tần suất dưới 1.5 buổi/tuần), song song với nhóm *Champions / VIP* có mức chi tiêu và sử dụng tiện ích cao nhất.

---

## 🚀 Hành Động Đề Xuất
- **Đóng gói combo**: Kèm ưu đãi *Sauna + Drink Subscription* khi nâng cấp từ *Basic / Standard* lên *Elite*.
- **Kích hoạt lại hội viên**: Gửi ưu đãi *"Welcome Back"* hoặc tặng 1 buổi *Personal Training* cho ~564 hội viên có nguy cơ rời bỏ cao.
- **Giãn giờ cao điểm**: Tăng lịch *Group Lessons* vào khung giờ check-in đông nhất để giảm tải khu vực tập tự do.

---

## ⚠️ Lưu Ý & Hạn Chế
- **Đơn vị tiền tệ**: Toàn bộ giá gói thẻ và chỉ số doanh thu (`Monetary`) tính theo **Đô la Mỹ ($)**.
- **Hạn chế kỹ thuật**: Thời gian check-in dựa trên giá trị trung bình (`avg_time_check_in`), chưa có log thời gian thực; việc lọc `NA` ở cột khuyến mãi đưa cỡ mẫu từ 1,998 còn 1,158 bản ghi (giảm khoảng 42%); RFM phản ánh ảnh chụp tại thời điểm phân tích, chưa tích hợp mô hình dự báo rời bỏ theo thời gian thực.

---
*(Dự án phục vụ mục đích học tập, nghiên cứu và phân tích ứng dụng trong lĩnh vực Fitness & Wellness Management.)*
