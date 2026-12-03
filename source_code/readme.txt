================================================================================
HƯỚNG DẪN CHẠY DỰ ÁN & THÔNG TIN MÃ NGUỒN (NỘP ĐỒ ÁN)
================================================================================

1. THÔNG TIN ĐỀ TÀI
- Mã đề tài / Mã nhóm : ĐA004
- Tên đề tài          : Xây dựng mô hình dự đoán khả năng nghỉ việc/chuyển việc
                        hỗ trợ quyết định tuyển dụng
- Sinh viên thực hiện : Nguyễn Thế Việt (MSSV: 52300168 - Nhóm trưởng)
                        Nguyễn Nhật Bình (MSSV: 52300182)
- Giảng viên hướng dẫn: Hồ Thị Linh

--------------------------------------------------------------------------------
2. CẤU TRÚC THƯ MỤC source_code/
--------------------------------------------------------------------------------
source_code/
├── Source/                  Toàn bộ mã nguồn cốt lõi (đã loại bỏ các thư mục
│   │                        dư thừa như node_modules, bin, obj, build, __pycache__)
│   ├── train_ibm.py         Huấn luyện & đánh giá Random Forest, XGBoost,
│   │                        GraphSAGE và phân tích nhân quả DoWhy
│   ├── gnn_models.py        Định nghĩa kiến trúc mạng SAGE, GCN và hàm gắn nút mới
│   ├── retrain_graph_best.py Huấn luyện lại cấu hình GraphSAGE best-tune (k=15, 64->32)
│   ├── export_web_data.py   Xuất trọng số GraphSAGE & dữ liệu sang web/data/*.js
│   ├── serve_web.py         Máy chủ HTTP cục bộ phục vụ ứng dụng Web & Gemini API
│   ├── .env.example         Mẫu cấu hình biến môi trường (GEMINI_API_KEY)
│   ├── data/                Bộ dữ liệu IBM HR Analytics (1.470 nhân viên)
│   ├── models/ibm/          Bộ tiền xử lý và trọng số đã huấn luyện (.joblib)
│   └── web/                 Ứng dụng Web tĩnh chạy suy luận GraphSAGE trực tiếp
│                            trên trình duyệt (index.html, sage.js, app.js, policy.js)
├── requirements.txt         Danh sách các thư viện Python cần thiết để huấn luyện
└── readme.txt               Tệp hướng dẫn này

--------------------------------------------------------------------------------
3. YÊU CẦU MÔI TRƯỜNG
--------------------------------------------------------------------------------
- Python 3.10 - 3.12 (khuyến nghị Python 3.12) để chạy huấn luyện và máy chủ Web.
- Trình duyệt web hiện đại (Google Chrome, Microsoft Edge hoặc Firefox) để xem giao
  diện Web Demo.

--------------------------------------------------------------------------------
4. HƯỚNG DẪN CHẠY DỰ ÁN
--------------------------------------------------------------------------------
>>> CÁCH 1: Chạy ứng dụng Web Demo (nhanh nhất, không cần cài thư viện ngoài)
  - Cách 1A (Mở trực tiếp):
    Mở tệp `source_code/Source/web/index.html` bằng trình duyệt bất kỳ.
    (Mô hình GraphSAGE chạy suy luận trực tiếp trên trình duyệt qua `sage.js`.)

  - Cách 1B (Chạy qua máy chủ cục bộ kèm gợi ý AI):
    1) (Tùy chọn) Sao chép `Source/.env.example` thành `Source/.env` và điền
       `GEMINI_API_KEY` nếu muốn bật tính năng gọi Gemini API đề xuất giữ chân.
    2) Mở terminal tại thư mục `source_code/Source`:
         cd source_code/Source
         python serve_web.py
    3) Truy cập địa chỉ hiển thị trên terminal (mặc định http://127.0.0.1:8080).

>>> CÁCH 2: Cài thư viện & huấn luyện lại các mô hình (RF, XGBoost, GraphSAGE)
  1) Cài đặt các thư viện cần thiết:
       pip install -r source_code/requirements.txt
  2) Di chuyển vào thư mục mã nguồn:
       cd source_code/Source
  3) Huấn luyện đầy đủ Random Forest, XGBoost, GraphSAGE và DoWhy:
       python train_ibm.py
     - Kiến trúc mạng đồ thị được định nghĩa trong `gnn_models.py`.
     - Để huấn luyện riêng cấu hình GraphSAGE tốt nhất (k=15, 64->32):
       python retrain_graph_best.py
     - Để cập nhật trọng số và dữ liệu mới cho giao diện Web sau khi train lại:
       python export_web_data.py
================================================================================
