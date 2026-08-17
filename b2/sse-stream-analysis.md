# Bài 2: Phân Tích & Sửa Lỗi Endpoint Stream "Giả SSE"

## 1. Mã Nguồn Gốc (Có Lỗi)

```java
@GetMapping("/api/v1/ai/stream")
public Flux<String> getStreamResponse(@RequestParam String message) {
    return chatModel.stream(new Prompt(message))
            .map(response -> response.getResult().getOutput().getText());
}
```

---

## 2. Chỉ Ra Lỗi Logic / Cấu Hình

### Lỗi #1: Thiếu `produces = MediaType.TEXT_EVENT_STREAM_VALUE` (NGUYÊN NHÂN CHÍNH)

```java
// SAI — Không khai báo MediaType
@GetMapping("/api/v1/ai/stream")

// ĐÚNG — Phải chỉ định MediaType TEXT_EVENT_STREAM
@GetMapping(value = "/api/v1/ai/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
```

**Giải thích:**
Khi không khai báo `produces`, Spring Boot mặc định sử dụng `application/json` hoặc `text/plain`. Lúc này,即使 `Flux<String>` là reactive type, Spring MVC vẫn có thể đóng gói toàn bộ kết quả thành một HTTP response duy nhất thay vì stream từng chunk. Jackson serializer sẽ đợi `Flux` hoàn thành rồi serialize toàn bộ.

### Lỗi #2: Không xử lý chunk rỗng / null

```java
.map(response -> response.getResult().getOutput().getText());
```

Nếu một số chunk trả về `null` hoặc chuỗi rỗng `""`, client sẽ nhận được dữ liệu không liên tục hoặc出现 gap, gây mất ổn định stream.

### Lỗi #3: Không có `ServerSentEvent` wrapper

Trả về `Flux<String>` thuần sẽ khiến Spring Boot sử dụng `text/plain` streaming thay vì SSE protocol chuẩn. Client cần nhận đúng format:
```
data: nội dung chunk\n\n
```

---

## 3. Giải Trình Kỹ Thuật — Cơ Chế SSE Trong WebFlux

### 3.1. SSE (Server-Sent Events) là gì?

SSE là giao thức một chiều (unidirectional) cho phép server push dữ liệu dần dần đến client qua HTTP. Dữ liệu được gửi theo định dạng:

```
data: [nội dung]\n\n
```

- `data:` — field bắt buộc
- `\n\n` — двойной newline phân tách mỗi event
- `id:` — optional, đánh số thứ tự event
- `event:` — optional, tên loại event

### 3.2. Cơ Chế Hoạt Động Trong Spring WebFlux

```
Client (Browser/Postman)          Server (Spring WebFlux)
        |                                  |
        |--- GET /api/v1/ai/stream ------->|
        |    Accept: text/event-stream      |
        |                                  |
        |<--- HTTP 200 -------------------|  (Headers: Content-Type: text/event-stream)
        |     Transfer-Encoding: chunked    |
        |                                  |
        |<--- data: "Xin" ---------------|  (chunk 1)
        |<--- data: " chào" -------------|  (chunk 2)
        |<--- data: " bạn" --------------|  (chunk 3)
        |<--- data: "" ------------------|  (chunk cuối, rỗng)
        |                                  |
        |--- Connection: close ----------->|
```

**Quy trình chi tiết:**

1. **Client gửi request** với header `Accept: text/event-stream`
2. **Spring MVC** nhận diện `Flux<String>` hoặc `Flux<ServerSentEvent>` là reactive stream
3. **Nếu có `produces = TEXT_EVENT_STREAM_VALUE`**: Spring set header `Content-Type: text/event-stream` và bắt đầu stream
4. **Từng phần tử Flux** được gửi ngay khi có (non-blocking), mỗi phần tử là một HTTP chunk
5. **Khi Flux hoàn thành** (onComplete), server đóng kết nối

### 3.3. Tại Sao Client Bị Blocking Ở Mã Gốc?

```
┌─────────────────────────────────────────────────────────────────┐
│  NGUYÊN NHÂN BLOCKING                                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Không có produces = TEXT_EVENT_STREAM_VALUE                 │
│     → Spring đóng gói Flux thành JSON array                    │
│     → Phải đợi Flux hoàn thành mới serialize được              │
│                                                                 │
│  2. Flux<String> không có SSE event wrapper                     │
│     → Spring dùng Jackson serializer                           │
│     → Jackson serializer đợi toàn bộ Flux complete             │
│     → Tạo thành [{chunk1}, {chunk2}, ...] rồi gửi một lần      │
│                                                                 │
│  3. Không có Transfer-Encoding: chunked                         │
│     → HTTP response không được streaming                         │
│     → Client nhận toàn bộ response một lần                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Tóm lại:** Thiếu cấu hình `produces` khiến Spring treat `Flux<String>` như một collection bình thường, serialize bằng Jackson, và gửi toàn bộ kết quả khi Flux complete thay vì stream từng phần.

---

## 4. Mã Nguồn Đã Sửa — Hoàn Chỉnh

### 4.1. Controller

```java
package com.rlogistics.ai.controller;

import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.http.codec.ServerSentEvent;

@RestController
public class CustomsChatController {

    private final ChatModel chatModel;

    public CustomsChatController(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    /**
     * SSE Stream endpoint — trả về ServerSentEvent<String>
     * để client nhận từng chunk chữ dần dần.
     *
     * Flow:
     * 1. Client gửi GET với Accept: text/event-stream
     * 2. Server set Content-Type: text/event-stream
     * 3. Từng chunk từ LLM được wrap thành ServerSentEvent
     * 4. Spring WebFlux tự động format và gửi từng event
     */
    @GetMapping(
        value = "/api/v1/ai/stream",
        produces = MediaType.TEXT_EVENT_STREAM_VALUE
    )
    public Flux<ServerSentEvent<String>> getStreamResponse(
            @RequestParam String message) {

        return chatModel.stream(new Prompt(message))
                .map(response -> {
                    String text = response.getResult().getOutput().getText();
                    // Bỏ qua chunk rỗng
                    if (text == null || text.isBlank()) {
                        return ServerSentEvent.<String>builder().build();
                    }
                    return ServerSentEvent.<String>builder()
                            .id(String.valueOf(System.nanoTime()))
                            .event("message")
                            .data(text)
                            .build();
                })
                .filter(sse -> sse.data() != null && !sse.data().isEmpty());
    }
}
```

### 4.2. Cách Hoạt Động Sau Khi Sửa

```
Client (Browser)                     Server (Spring WebFlux)
     |                                       |
     |-- GET /api/v1/ai/stream?message=...-->|
     |   Accept: text/event-stream           |
     |                                       |
     |<-- 200 OK ----------------------------|
     |    Content-Type: text/event-stream    |
     |    Transfer-Encoding: chunked         |
     |                                       |
     |<-- id:123\nevent:message\ndata: Xin --|  (chunk 1)
     |                                       |
     |<-- id:456\nevent:message\ndata: chào -|  (chunk 2)
     |                                       |
     |<-- id:789\nevent:message\ndata: bạn --|  (chunk 3)
     |                                       |
     |<-- [DONE] ----------------------------|  (Flux complete)
```

### 4.3. Response Format (Client Nhận Được)

```
id:1721234567890
event:message
data: Xin

id:1721234567891
event:message
data: chào

id:1721234567892
event:message
data: bạn
```

### 4.4. Cách Đọc SSE Ở Client (JavaScript)

```javascript
const eventSource = new EventSource(
  '/api/v1/ai/stream?message=Tra cứu quy trình thông quan'
);

eventSource.addEventListener('message', (event) => {
  // event.data chứa nội dung chunk
  document.getElementById('chat-box').textContent += event.data;
});

eventSource.onerror = (error) => {
  console.error('SSE Error:', error);
  eventSource.close();
};
```

---

## 5. Tóm Tắt So Sánh

| Tiêu chí | Mã Gốc (Sai) | Mã Đã Sửa (Đúng) |
|---|---|---|
| `produces` | Không có | `TEXT_EVENT_STREAM_VALUE` |
| Kiểu trả về | `Flux<String>` | `Flux<ServerSentEvent<String>>` |
| Xử lý chunk rỗng | Không có | `filter()` bỏ chunk null/blank |
| Content-Type | `text/plain` hoặc `application/json` | `text/event-stream` |
| Client nhận | Toại bộ cùng lúc (blocking) | Từng chunk dần dần (streaming) |
| SSE event id | Không có | Có, dùng `System.nanoTime()` |
| SSE event type | Không có | Có, đặt là `"message"` |

---

## 6. Lưu Ý Quan Trọng

1. **Không sử dụng `@RestController` + `ResponseEntity`** — sẽ serialize Flux thành JSON array
2. **Luôn dùng `ServerSentEvent<T>`** thay vì `String` thuần để đảm bảo SSE format chuẩn
3. **Luôn xử lý null/blank** trong `.map()` để tránh gửi chunk rỗng
4. **Test bằng `curl`**: 
   ```bash
   curl -N http://localhost:8080/api/v1/ai/stream?message=hello
   ```
   Nếu thấy chữ xuất hiện dần dần → SSE hoạt động đúng
5. **Test bằng Postman**: Chọn tab "SSE" hoặc dùng `Accept: text/event-stream` header
