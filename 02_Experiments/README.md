# 02. Experimental Implementation

## MAC-SQL Lite v3.1

Triển khai thực nghiệm kiến trúc cộng tác đa tác tử
cho bài toán Text-to-SQL dựa trên MAC-SQL.

## Môi trường thực nghiệm

- Platform: Google Colab
- GPU: NVIDIA Tesla T4
- Model: Qwen2.5-Coder-3B-Instruct
- Precision: FP16
- Dataset: Spider 1.0
- Evaluation: Official Test Suite Execution Accuracy
- Random seed for sample selection: 42

## Cấu hình thực nghiệm

| ID | Configuration |
|---|---|
| C1 | Baseline |
| C2 | Selector + Generator |
| C3 | Decomposer + Generator |
| C4 | Baseline + Refiner |
| C5 | Full Multi-Agent Pipeline |

## Quy mô thực nghiệm

- 300 câu hỏi từ tập Spider Development.
- 19 cơ sở dữ liệu.
- 5 cấu hình thực nghiệm.
- 1.500 dự đoán SQL.
- Phân tích lỗi và hiệu năng.
- Kiểm định McNemar và hiệu chỉnh Holm.
- Bootstrap Confidence Interval.

## Phạm vi nghiên cứu

MAC-SQL Lite v3.1 là phiên bản triển khai thích nghi
từ kiến trúc MAC-SQL gốc, không phải bản tái lập
hoàn toàn bài báo.

Thực nghiệm chưa bao gồm fine-tuning, đánh giá trên
BIRD hoặc xác minh tái lập độc lập.

## Trạng thái

Completed with documented limitations.
