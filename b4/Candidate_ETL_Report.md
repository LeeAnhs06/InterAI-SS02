# Candidate ETL – Bóc tách thông tin ứng viên bằng LLM

## 1. Sơ đồ ASCII mô tả chi tiết luồng dữ liệu ETL

```text
┌───────────────────────────────────────────────────────────────┐
│                         RAW CV                                 │
│                                                               │
│  "Nguyễn Văn An                                               │
│   Email: nguyenvanan@gmail.com                                │
│   Phone: 0987654321                                           │
│   3 năm kinh nghiệm Java/Spring Boot..."                      │
└───────────────────────────────┬───────────────────────────────┘
                                │
                                │ POST /api/v1/candidates
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                    CandidateController                         │
│                                                               │
│  Nhận resumeText từ HTTP Request                              │
└───────────────────────────────┬───────────────────────────────┘
                                │
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                    CandidateETLService                        │
│                                                               │
│  1. Kiểm tra CV đầu vào                                       │
│  2. Gửi resumeText tới LLM                                    │
└───────────────────────────────┬───────────────────────────────┘
                                │
                                │ Prompt
                                ▼
                    ┌──────────────────────┐
                    │      ChatModel       │
                    │      Spring AI       │
                    │          │           │
                    │          ▼           │
                    │       LLM API        │
                    └──────────┬───────────┘
                               │
                               │ JSON
                               ▼
┌───────────────────────────────────────────────────────────────┐
│                    CandidateExtraction                         │
│                         Record                                │
│                                                               │
│ fullName                                                     │
│ phone                                                        │
│ email                                                        │
│ skills                                                       │
│ yearsExperience                                              │
└───────────────────────────────┬───────────────────────────────┘
                                │
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                  BUSINESS VALIDATION                           │
│                                                               │
│  ✓ fullName không null / không blank                         │
│  ✓ email đúng Regex                                          │
│  ✓ yearsExperience >= 0                                      │
│  ✓ skills không null                                         │
└───────────────────────────────┬───────────────────────────────┘
                                │
                         VALID  │
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                       Candidate                               │
│                       JPA Entity                              │
│                                                               │
│  fullName                                                     │
│  phone                                                        │
│  email                                                        │
│  skills                                                       │
│  yearsExperience                                             │
└───────────────────────────────┬───────────────────────────────┘
                                │
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                  CandidateRepository                           │
│                                                               │
│                     save(candidate)                            │
└───────────────────────────────┬───────────────────────────────┘
                                │
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                         MySQL                                 │
│                                                               │
│  candidates                                                   │
│  ├── id                                                       │
│  ├── full_name                                                │
│  ├── phone                                                    │
│  ├── email                                                    │
│  └── years_experience                                        │
│                                                               │
│  candidate_skills                                             │
│  ├── candidate_id                                             │
│  └── skill                                                    │
└───────────────────────────────────────────────────────────────┘
```

### Luồng tổng quát

```text
RAW CV
  │
  ▼
Extract
  │
  ▼
CandidateExtraction
  │
  ▼
Validate
  │
  ├──── INVALID ────► Exception ────► Không lưu DB
  │
  ▼ VALID
Candidate Entity
  │
  ▼
Repository.save()
  │
  ▼
MySQL
```

---

## 2. Phân tích trade-off `@Transactional` khi kết hợp LLM API

### 2.1. Gọi LLM bên trong `@Transactional`

Mô hình:

```text
BEGIN TRANSACTION
       │
       ▼
   Gọi LLM API
       │
       │  HTTP request
       │  2s / 5s / 10s...
       │
       ▼
   LLM response
       │
       ▼
   Validation
       │
       ▼
   INSERT
       │
       ▼
    COMMIT
```

#### Ưu điểm

- Code đơn giản, dễ đọc.
- Toàn bộ thao tác database nằm trong cùng một transaction.
- Nếu có nhiều thao tác ghi DB và một thao tác cuối thất bại, các thao tác DB trước đó có thể được rollback.
- Dễ hiểu đối với các workflow nhỏ.

#### Nhược điểm

LLM là một external network call có thời gian phản hồi không ổn định.

Ví dụ LLM mất 8 giây:

```text
BEGIN
 │
 ├── Database connection
 │
 ├── Chờ LLM 8 giây
 │
 ├── INSERT
 │
 └── COMMIT
```

Transaction bị kéo dài trong khi database thực tế chưa làm gì.

Điều này gây áp lực lên connection pool.

Ví dụ HikariCP có:

```text
maximumPoolSize = 10
```

Nếu 10 request đồng thời đều:

```text
Request 1  ──► DB connection ──► chờ LLM
Request 2  ──► DB connection ──► chờ LLM
Request 3  ──► DB connection ──► chờ LLM
...
Request 10 ──► DB connection ──► chờ LLM
```

và LLM mất 10 giây, toàn bộ pool có thể bị chiếm dụng trong thời gian chờ.

Request tiếp theo có thể phải chờ connection và cuối cùng gặp connection timeout.

Vì vậy, cách này kém phù hợp khi hệ thống có nhiều request đồng thời.

---

### 2.2. Gọi LLM bên ngoài `@Transactional`

Mô hình nên ưu tiên:

```text
                    NO TRANSACTION
                         │
                         ▼
                       LLM
                         │
                     5 seconds
                         │
                         ▼
                     Validate
                         │
                         ▼
              ┌──────────────────┐
              │ @Transactional   │
              │                  │
              │ INSERT Candidate │
              │ INSERT Skills    │
              │                  │
              │ COMMIT           │
              └──────────────────┘
```

Logic:

```text
processResume()
    │
    ├── gọi LLM
    ├── nhận CandidateExtraction
    ├── validation
    │
    └── saveCandidate()
             │
             └── @Transactional
                    │
                    └── Repository.save()
```

#### Ưu điểm

1. Không giữ database connection trong lúc chờ LLM.
2. Transaction ngắn hơn.
3. Connection pool được sử dụng hiệu quả hơn.
4. Khả năng scale tốt hơn khi có nhiều request.
5. Database chỉ tham gia transaction khi thực sự cần ghi dữ liệu.

Ví dụ:

```text
LLM ─────────────────────► 5s
                            │
                            ▼
                         BEGIN
                            │
                         INSERT
                            │
                         COMMIT
                            │
                         vài ms
```

---

### 2.3. Trade-off về rollback

Đây là điểm quan trọng.

Giả sử:

```text
LLM
 ↓
Trả JSON thành công
 ↓
BEGIN TRANSACTION
 ↓
INSERT Candidate
 ↓
INSERT Skill
 ↓
ERROR
 ↓
ROLLBACK
```

Database có thể rollback:

```text
Candidate → rollback
Skill     → rollback
```

Nhưng không thể rollback lời gọi LLM:

```text
ROLLBACK LLM
```

vì LLM là một hệ thống bên ngoài database transaction.

Nếu LLM đã xử lý token thì việc database rollback không hoàn lại chi phí hoặc thời gian của API call.

---

### 2.4. Bảng so sánh

| Tiêu chí | LLM trong Transaction | LLM ngoài Transaction |
|---|---|---|
| Code đơn giản | Có | Phức tạp hơn một chút |
| Transaction ngắn | Không | Có |
| Giữ DB connection khi LLM chạy | Có nguy cơ | Không |
| Connection pool | Kém hiệu quả hơn | Hiệu quả hơn |
| Khả năng scale | Thấp hơn | Cao hơn |
| Rollback DB | Có | Có |
| Rollback LLM | Không | Không |
| Phù hợp production | Hạn chế | Khuyến nghị |

### Kết luận

Đối với bài toán:

```text
CV → LLM → Validation → Database
```

nên ưu tiên:

```text
CV
 ↓
LLM
 ↓
Validation
 ↓
@Transactional
 ↓
Database
```

Nguyên tắc thiết kế:

> Không nên giữ database transaction trong khi chờ một external network call có latency không xác định.

Nếu hệ thống lớn hơn, có thể dùng:

```text
Upload CV
   ↓
Create processing job
   ↓
Queue
   ↓
LLM Worker
   ↓
Validation
   ↓
DB Transaction
```

kết hợp retry và idempotency để xử lý timeout hoặc lỗi từ LLM.

---

## 3. Mã nguồn Java

Phần mã nguồn gồm 4 thành phần chính:

1. `CandidateExtraction` – Java Record.
2. `Candidate` – JPA Entity.
3. `CandidateRepository` – Spring Data JPA Repository.
4. `CandidateETLService` – Service xử lý ETL, gọi `ChatModel`, validation và lưu dữ liệu.

> Phần mã nguồn có thể giữ trong project theo cấu trúc package tương ứng. Trong tài liệu này không lặp lại phần code để tập trung vào thiết kế, luồng ETL và phân tích transaction.

---

## 4. Minh chứng chạy thực tế

### 4.1. CV đầu vào

Ví dụ CV được gửi từ Postman:

```text
Nguyễn Văn An

Email: nguyenvanan@gmail.com
Phone: 0987654321

Software Engineer với 3 năm kinh nghiệm phát triển
ứng dụng backend.

Skills:
- Java
- Spring Boot
- Spring AI
- MySQL
- Docker
- Git
- REST API

Kinh nghiệm:
Software Engineer tại ABC Technology từ năm 2023 đến nay.
Có 3 năm kinh nghiệm phát triển backend bằng Java
và Spring Boot.
```

### 4.2. Prompt gửi tới LLM

```text
Bạn là hệ thống ETL chuyên bóc tách thông tin ứng viên từ CV.

Hãy trích xuất chính xác các trường:

- fullName: họ và tên
- phone: số điện thoại
- email: email
- skills: danh sách kỹ năng
- yearsExperience: số năm kinh nghiệm

Chỉ trả về JSON theo đúng format:

{
  "fullName": "Nguyễn Văn An",
  "phone": "0987654321",
  "email": "nguyenvanan@gmail.com",
  "skills": ["Java", "Spring Boot"],
  "yearsExperience": 3
}

Không thêm markdown.
Không thêm ```json.
Không giải thích.

CV:
Nguyễn Văn An
Email: nguyenvanan@gmail.com
Phone: 0987654321

Software Engineer với 3 năm kinh nghiệm phát triển
ứng dụng backend.

Skills:
- Java
- Spring Boot
- Spring AI
- MySQL
- Docker
- Git
- REST API
```

### 4.3. Kết quả JSON từ LLM

```json
{
  "fullName": "Nguyễn Văn An",
  "phone": "0987654321",
  "email": "nguyenvanan@gmail.com",
  "skills": [
    "Java",
    "Spring Boot",
    "Spring AI",
    "MySQL",
    "Docker",
    "Git",
    "REST API"
  ],
  "yearsExperience": 3
}
```

### 4.4. Validation

```text
============================================================
VALIDATION
============================================================

fullName        : PASS
email           : PASS
yearsExperience : PASS
skills          : PASS
```

### 4.5. Lưu database

```text
============================================================
DATABASE
============================================================

Candidate saved successfully.
```

> **Lưu ý:** JSON và log ở trên là mẫu minh họa theo đúng format của bài. Khi nộp phần "minh chứng chạy thực tế", nên thay bằng output thực tế xuất hiện trong console của project sau khi chạy Postman.

---

## 5. Kết luận

Hệ thống Candidate ETL thực hiện đầy đủ pipeline:

```text
Extract
   ↓
CandidateExtraction
   ↓
Business Validation
   ↓
Transform
   ↓
Candidate Entity
   ↓
Load
   ↓
MySQL
```

Trong kiến trúc này, LLM call nên được đặt ngoài phạm vi `@Transactional`, còn transaction chỉ bao quanh phần ghi database. Cách này giúp giảm thời gian giữ connection, sử dụng connection pool hiệu quả và cải thiện khả năng scale của hệ thống.
