# Mây Care
### Trợ lý hỗ trợ khách hàng có nguồn đối chiếu và xác nhận trước khi hành động

Mây Care là dự án portfolio về AI application engineering. Khách hàng của cửa hàng âm thanh giả lập Mây Audio có thể tra đơn, đọc chính sách và nhờ soạn yêu cầu hỗ trợ. Quyền truy cập và việc ghi dữ liệu được kiểm ở backend.

Một luồng có thể trình diễn từ đầu đến cuối: **hỏi → tra dữ liệu → mở nguồn → xem đề xuất → xác nhận → theo dõi yêu cầu**.

## Mã nguồn và demo

[Tải mã nguồn Mây Care](may-care-source.zip), giải nén và mở terminal trong thư mục `may-care` để chạy các lệnh bên dưới. Gói mã nguồn gồm ứng dụng, tài liệu kiến trúc, bài kiểm thử và kết quả đánh giá.

## Chạy trong 2 phút

Cần Python 3.11+. Windows PowerShell, trong thư mục dự án:

~~~powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
.\.venv\Scripts\python.exe app.py --mode demo
~~~

Nếu dùng Python Launcher, thay lệnh đầu bằng `py -m venv .venv`.
macOS/Linux: tạo môi trường bằng `python3`, sau đó dùng `.venv/bin/python`.

| Đường dẫn | Mục đích |
| --- | --- |
| http://127.0.0.1:8765/ | Sản phẩm Mây Care |
| http://127.0.0.1:8765/engineering | Thiết kế, bằng chứng, đánh đổi |
| http://127.0.0.1:8765/lab | 5 tầng kiến trúc và 3 pattern phối hợp |
| http://127.0.0.1:8765/guide | Giáo trình, bài tập và nguồn |

Demo theo quy tắc, không cần API key. Cài gói cần mạng. Ctrl+C để dừng.

## Demo 3 phút

1. Hỏi **“Kiểm tra DH001 và chính sách đổi trả”**. Mở từng nguồn.
2. Hỏi **“Còn đơn đó thì sao?”** để thấy context.
3. Nhập **“Tạo yêu cầu hỗ trợ cho đơn DH001”**. Ticket chưa tồn tại.
4. Tải lại: checkpoint chưa hết hạn vẫn tiếp tục được.
5. Xác nhận, mở **Yêu cầu của tôi**.
6. Thử **DH002**: không hiển thị thông tin thuộc chủ khác.

Không có yêu cầu nào gửi tới cửa hàng thật. Dữ liệu đều giả lập.

## Những phần đã xây

- **Product UI:** hội thoại, nguồn dạng hộp thoại, chính sách, danh sách yêu cầu và tùy chọn trả lời.
- **Orchestration:** planning, tool loop, policy/orders workers, review có giới hạn và các trạng thái dừng.
- **Tools:** allowlist theo vai trò, Pydantic strict, SQL có tham số và kiểm chủ đơn.
- **Memory:** 8 tin gần nhất, trích đoạn cũ tối đa 2.000 ký tự, last_order và tùy chọn theo phiên.
- **Evidence:** lưu nguồn cùng tin nhắn để mở lại sau reload; không nhét metadata vào lịch sử model.
- **Actions:** payload bất biến, gắn session, TTL 15 phút; transaction và idempotency.
- **Observability:** prompt version/hash, tool metadata, usage và latency; không log raw prompt hoặc đối số.
- **Evaluation:** kiểm thử phần mềm, smoke agent và retrieval được báo cáo riêng.

## Tái tạo kết quả

~~~powershell
.\.venv\Scripts\python.exe verify.py
~~~

Lệnh không gọi API có phí. `validation/checks.json` được trang /engineering đọc trực tiếp.

Lần kiểm chứng đi kèm: **37 tests, 8/8 smoke demo, 14/14 retrieval cases**. Retrieval chỉ có 4 tài liệu và 14 câu hỏi tự biên soạn, chưa phải held-out. Các số này không đại diện chất lượng model thật.

Có cấu hình CI Windows/Linux ở `.github/workflows/checks.yml`, dùng [checkout](https://github.com/actions/checkout) và [setup-python](https://github.com/actions/setup-python) chính thức. Chưa có kết quả chạy trên GitHub.

## Kết nối model thật

Đặt `OPENAI_API_KEY` bằng biến môi trường phía server. Dừng demo rồi:

~~~powershell
$env:OPENAI_MODEL = "gpt-6.2-astra"
.\.venv\Scripts\python.exe app.py --mode openai
~~~

Có thể đổi model nếu tài khoản có quyền và hỗ trợ Responses API, function calling, structured outputs. App không tự nạp .env. Hội thoại, bộ nhớ cần dùng và dữ liệu truy xuất được gửi tới API.

Adapter kiểm bằng phản hồi giả; **chưa gọi API thật trong lần bàn giao**. Chạy live eval với tài khoản của bạn:

~~~powershell
.\.venv\Scripts\python.exe evals.py --mode openai --output runtime/evals-live.json
~~~

Xem [OpenAI quickstart](https://developers.openai.com/api/docs/quickstart) và [Function Calling](https://developers.openai.com/api/docs/guides/function-calling).

## Bản đồ mã nguồn

~~~text
app.py                     HTTP, session, API, routes
agentlab/engine.py          State, roles, review, budget, trace
agentlab/providers.py       DemoProvider / OpenAIProvider
agentlab/schemas.py         Pydantic và JSON Schema
agentlab/tools.py           Quyền, validation, lexical retrieval
agentlab/store.py           SQLite, migrations, memory, checkpoint
static/product.*           Giao diện sản phẩm
static/index.html          Phòng thực hành (/lab)
docs/engineering.*         Case study
docs/guide.*               Giáo trình 5 tầng
data/                      Chính sách, retrieval gold cases
tests/                     Tests backend và HTTP
evals.py                   Smoke evals agent
retrieval_evals.py          Đánh giá retriever trực tiếp
verify.py                  Tái tạo báo cáo offline
validation/                Kết quả có thể kiểm lại
~~~

- `DECISIONS.md`: lý do thiết kế, đánh đổi, phần chưa làm.
- `INTERVIEW.md`: demo, file cần đọc và câu hỏi nên tự giải thích.
- `Giáo trình`: khái niệm, nguồn và bài tập.

## Phạm vi hiện tại

Ứng dụng mẫu chỉ lắng nghe loopback. Cookie cô lập hội thoại/ticket; mọi phiên dùng cùng một principal khách hàng giả lập. Chưa có đăng nhập, đa tenant, HTTPS, rate limit phân tán hoặc triển khai public.

Retrieval là từ khóa và quy tắc, chưa có embedding, vector DB hoặc BM25. Checkpoint bền vững chỉ dành cho action; chưa resume toàn bộ reasoning khi process chết. Vai trò chạy tuần tự; consensus chỉ đối chiếu hai nháp.

Reviewer và source membership chưa thay kiểm chứng ngữ nghĩa. Cần live eval, nhãn người và so single-agent/multi-agent trước khi chọn cấu hình production.

## Ngân sách và dữ liệu

Mỗi lượt tối đa 12 model calls, 6 tool calls, 8 bước/worker, 2 truy vấn/worker; chặn lời gọi lặp. API timeout 25 giây, kiểm 90 giây giữa các bước. 20 POST/phút/phiên. Không retry tự động của SDK.

`MAX_TOKEN_BUDGET` mặc định 50000. Preflight ước tính từ bytes, usage thực lấy từ API.
`INPUT_USD_PER_MILLION`, `OUTPUT_USD_PER_MILLION` cấu hình giá; `MAX_RUN_USD` kiểm chi phí dự kiến trước lượt gọi tiếp.

SQLite và trace ở `runtime/`, có thể đổi bằng `--runtime PATH`. Không đưa runtime lên Git. Hội thoại chưa mã hóa. Cuộc trò chuyện mới xóa context và hủy đề xuất chờ, giữ tùy chọn và ticket.

Migrations chỉ thêm cột để giữ dữ liệu từ phiên bản Agent Lab cũ.


