# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh`, CloudFormation + ECR + ECS Fargate + CloudWatch) |
| Tên lab và Region | `day16-thinh-2a202603661` · `us-east-1` |
| Release, provider và model | `v1` · `openai` · `gpt-4.1-mini` |
| Image digest | `sha256:c5560a6b23327ff2561eb33a03d976bbfc44287a734f80cc2bbbf48f1e8cbc33` |

## Deploy và kiểm chứng API

Kết quả deploy (`./aws/lab.sh deploy v1`):

```text
Deployed v1 (sha256:c5560a6b23327ff2561eb33a03d976bbfc44287a734f80cc2bbbf48f1e8cbc33). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả kiểm chứng API (`./aws/lab.sh verify` — gọi `/healthz`, `/version`, `/chat`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "046ba89e84a44a98a35dbf307fb83e26", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính là: dùng ECR để lưu trữ image, ECS để lập lịch dịch vụ, Fargate cung cấp tài nguyên tính toán, và CloudWatch nhận nhật ký."}
```

## Đối chiếu log

Kết quả từ CloudWatch Logs (`./aws/lab.sh logs`):

```text
2026-11-30T09:52:17.480000+00:00 ecs/chatbot/c1c54b6db1b44086a61cee10be351659 INFO:     agent_ready version=v1 provider=openai model=gpt-4.1-mini
2026-11-30T09:56:10.135000+00:00 ecs/chatbot/c1c54b6db1b44086a61cee10be351659 INFO:     chat_ok request_id=046ba89e84a44a98a35dbf307fb83e26 version=v1 latency_ms=3150 tool_calls=1
```

Đối chiếu với response của `./aws/lab.sh verify`:
- `request_id`: `046ba89e84a44a98a35dbf307fb83e26` (khớp chính xác giữa API response và CloudWatch log)
- `release` (`version`): `v1`
- `latency_ms`: `3150`
- `tool_calls`: `1`

## Danh tính, đường request và secret

- **Danh tính triển khai (Deploy identity):** IAM user `day16-lab` trên AWS (đăng nhập qua AWS CLI profile `day16-sandbox`), chịu trách nhiệm tạo secret trong Secrets Manager, chạy CloudFormation stack để dựng hạ tầng (VPC, IAM, ECR, ECS, CloudWatch) và push Docker image lên ECR.
- **Danh tính chạy ứng dụng (Runtime identity):** ECS Task Execution Role do CloudFormation stack (`aws/infra.yaml`) tạo riêng cho lab. Role này chỉ có quyền tối thiểu để kéo image từ ECR repo của stack, ghi log vào CloudWatch Log Group `/ecs/day16-thinh-2a202603661`, và đọc đúng ARN của secret trong AWS Secrets Manager. Container không cần ECS task role riêng vì mã chatbot chỉ gọi ra ngoài tới OpenAI API qua HTTPS.
- **Đường đi của request:** Request đi từ máy học viên (IPv4 `/32` khai báo trong `STUDENT_CIDR`) → Internet Gateway → Public Subnet trong VPC của lab → Security Group (chỉ mở inbound TCP cổng `8080` từ đúng IPv4 `/32` của học viên, cho phép outbound HTTPS) → Public IPv4 của ECS Fargate task tại cổng `8080` → ứng dụng FastAPI/Uvicorn xử lý `/healthz`, `/version`, `/chat` → gọi outbound HTTPS tới OpenAI API (`gpt-4.1-mini`) và đẩy log qua driver `awslogs` về CloudWatch.
- **Cách lưu và nạp secret:** OpenAI API key được giữ cục bộ trong `.env` (không đưa vào repo) và tạo thành secret `day16/day16-thinh-2a202603661/llm-api-key/openai` trong **AWS Secrets Manager** bằng `./aws/lab.sh create-secret`. Khi khởi động Fargate task, ECS dùng Task Execution Role đọc giá trị từ Secrets Manager và inject vào biến môi trường `LLM_API_KEY` của container thông qua mục `Secrets` trong Task Definition.

## Dọn tài nguyên

- Lệnh thu hồi stack: `./aws/lab.sh destroy`
- Tên lab: `day16-thinh-2a202603661`
- Bằng chứng hoàn tất:

```text
cleanup_ok lab=day16-thinh-2a202603661
```

- Lệnh thu hồi Secrets Manager secret đã tạo riêng cho lab:

```bash
aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"
```

Secret `day16/day16-thinh-2a202603661/llm-api-key/openai` đã được lên lịch xóa (`DeletionDate: 2026-12-30`).

## Phần tự chọn hoặc lỗi còn gặp

- Chạy trên Windows bằng Git Bash (MINGW64): đã khắc phục lỗi shortcut `python3` của Microsoft Store và chuyển đổi đường dẫn `file://` / `MSYS_NO_PATHCONV=1` cho AWS CLI bằng wrapper cục bộ ngoài repo; toàn bộ quy trình CP0–CP4 hoàn tất thành công và không làm thay đổi file gốc của dự án.
