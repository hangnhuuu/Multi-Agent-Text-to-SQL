# Multi-Agent Text-to-SQL

## Đề tài tiểu luận học phần NLP

**Nghiên cứu kiến trúc cộng tác đa tác tử cho bài toán
Text-to-SQL dựa trên mô hình MAC-SQL**

- Trường: Đại học Quy Nhơn
- Khoa: Công nghệ thông tin
- Ngành: Trí tuệ nhân tạo
- Giảng viên hướng dẫn: TS. Lê Quang Hùng

## 1. Tổng quan nghiên cứu

Đề tài kết hợp nghiên cứu hai bài báo khảo sát,
phân tích bài báo kỹ thuật MAC-SQL, minh họa Algorithm 1
và triển khai thực nghiệm MAC-SQL Lite v3.1.

Mục tiêu là nghiên cứu hiệu quả của kiến trúc cộng tác
đa tác tử đối với bài toán Text-to-SQL.

## 2. Cấu trúc repository

| Thư mục | Nội dung |
|---|---|
| [Literature Review](01_Literature_Review/) | Nghiên cứu tổng quan |
| [Algorithm Demo](01_Algorithm_Demo/) | Minh họa Algorithm 1 |
| [Experiments](02_Experiments/) | Code thực nghiệm |
| [Results](03_Results/) | Kết quả nghiên cứu |
| [Figures](04_Figures/) | Hình ảnh và biểu đồ |

## 3. Môi trường thực nghiệm

- Google Colab
- NVIDIA Tesla T4
- Qwen2.5-Coder-3B-Instruct
- FP16
- Python và SQLite
- Spider 1.0
- Official Test Suite SQL Evaluation

## 4. Quy mô thực nghiệm

- 300 câu hỏi.
- 19 cơ sở dữ liệu.
- 5 cấu hình thực nghiệm.
- 1.500 dự đoán SQL.

## 5. Kết quả thực nghiệm

| ID | Configuration | EX |
|---|---|---:|
| C1 | Baseline | 56.67% |
| C2 | Selector + Generator | 61.67% |
| C3 | Decomposer + Generator | 51.33% |
| C4 | Baseline + Refiner | 59.33% |
| C5 | Full Multi-Agent Pipeline | 57.33% |

C2 đạt EX cao nhất quan sát được trong thực nghiệm.

Các so sánh chính chưa đạt ý nghĩa thống kê
sau hiệu chỉnh Holm.

## 6. Hướng dẫn sử dụng

### Minh họa thuật toán

Mở notebook trong thư mục 01_Algorithm_Demo.

Notebook minh họa nguyên lý Algorithm 1 trên
cơ sở dữ liệu SQLite đơn giản, không sử dụng LLM.

### Thực nghiệm

Mở notebook trong thư mục 02_Experiments
bằng Google Colab.

Cần chuẩn bị dữ liệu, thư viện, mô hình và điều chỉnh
đường dẫn lưu trữ theo môi trường sử dụng.

Kết quả đã lưu được cung cấp trong thư mục 03_Results.

## 7. Phạm vi và hạn chế

MAC-SQL Lite v3.1 là phiên bản triển khai thích nghi
từ MAC-SQL, không phải bản tái lập hoàn toàn bài báo gốc.

- Phạm vi đánh giá: 300 mẫu Spider Development.
- Chưa đánh giá trên BIRD.
- Chưa thực hiện fine-tuning.
- Chưa xác minh tái lập độc lập.
- Còn hạn chế trong xử lý FK Bridge.
- Refiner thực hiện tối đa một lần sửa lỗi.

## 8. Tài liệu tham khảo

- MAC-SQL: A Multi-Agent Collaborative Framework
  for Text-to-SQL.
- A Survey on Employing Large Language Models
  for Text-to-SQL Tasks.
- Các bài báo khảo sát và nghiên cứu liên quan.

Danh mục tài liệu tham khảo đầy đủ sẽ được cập nhật
cùng báo cáo tiểu luận.

## 9. Trạng thái nghiên cứu

- Algorithm demonstration: Completed.
- Experimental implementation: Completed.
- Experimental evaluation: Completed.
- Statistical analysis: Completed.
- Research report: In progress.

Completed with documented experimental limitations.
# Multi-Agent-Text-to-SQL
NLP course research project on multi-agent collaborative architectures for Text-to-SQL: literature review, MAC-SQL analysis, experimental implementation, and evaluation.
