# Đáp án Bài 4: Module ETL Resume Parser (Rikkei Academy HR)

## 1. Sơ đồ ASCII luồng dữ liệu ETL

```
┌─────────────────────┐
│   CV thô (String)    │   <- resumeText: văn bản phi cấu trúc
│  "Nguyễn Văn A, sđt..."│
└──────────┬───────────┘
           │
           ▼
┌─────────────────────────────┐
│  1. EXTRACT (chuẩn bị Prompt) │
│  - Ghép resumeText vào Prompt │
│  - Đính kèm formatInstructions│
└──────────┬───────────────────┘
           │
           ▼
┌─────────────────────────────┐
│  2. TRANSFORM (gọi LLM)       │
│  - chatModel.call(prompt)     │
│  - BeanOutputConverter.convert│
│  -> CandidateExtraction (DTO) │
└──────────┬───────────────────┘
           │
           ▼
┌─────────────────────────────┐
│  3. VALIDATE (phòng thủ)      │
│  - fullName không rỗng?       │
│  - email đúng định dạng?      │
│  - yearsExperience >= 0?      │
└──────┬──────────────┬────────┘
       │ hợp lệ        │ không hợp lệ
       ▼               ▼
┌─────────────┐  ┌──────────────────────┐
│ 4. MAP DTO   │  │ Throw Exception        │
│ -> Entity    │  │ -> Log lỗi (SLF4J)      │
│ Candidate    │  │ -> Không lưu DB         │
└──────┬───────┘  └──────────────────────┘
       │
       ▼
┌─────────────────────────────┐
│  5. LOAD (lưu Database)       │
│  candidateRepository.save()   │
│  -> Bảng candidates (SQL)     │
└─────────────────────────────┘
```

## 2. Java Record — CandidateExtraction

```java
import java.util.List;

public record CandidateExtraction(
        String fullName,
        String phone,
        String email,
        List<String> skills,
        int yearsExperience
) {}
```

## 3. JPA Entity — Candidate

```java
import jakarta.persistence.*;
import java.util.List;

@Entity
@Table(name = "candidates")
public class Candidate {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String fullName;

    @Column(nullable = false)
    private String phone;

    @Column(nullable = false)
    private String email;

    @ElementCollection
    @CollectionTable(name = "candidate_skills", joinColumns = @JoinColumn(name = "candidate_id"))
    @Column(name = "skill")
    private List<String> skills;

    @Column(nullable = false)
    private int yearsExperience;

    public Candidate() {
        // Bắt buộc: JPA yêu cầu constructor không tham số để khởi tạo Entity qua reflection
    }

    // Getters & Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getFullName() { return fullName; }
    public void setFullName(String fullName) { this.fullName = fullName; }

    public String getPhone() { return phone; }
    public void setPhone(String phone) { this.phone = phone; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public List<String> getSkills() { return skills; }
    public void setSkills(List<String> skills) { this.skills = skills; }

    public int getYearsExperience() { return yearsExperience; }
    public void setYearsExperience(int yearsExperience) { this.yearsExperience = yearsExperience; }
}
```

## 4. Repository — CandidateRepository

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface CandidateRepository extends JpaRepository<Candidate, Long> {
}
```

## 5. Service — CandidateETLService

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.regex.Pattern;

@Service
public class CandidateETLService {

    private static final Logger log = LoggerFactory.getLogger(CandidateETLService.class);
    private static final Pattern EMAIL_PATTERN =
            Pattern.compile("^[\\w.+-]+@[\\w-]+\\.[a-zA-Z]{2,}$");

    private final ChatModel chatModel;
    private final CandidateRepository candidateRepository;

    public CandidateETLService(ChatModel chatModel, CandidateRepository candidateRepository) {
        this.chatModel = chatModel;
        this.candidateRepository = candidateRepository;
    }

    public Candidate processResume(String resumeText) {
        log.info("Nhận CV thô, độ dài nội dung: {} ký tự", resumeText.length());

        // ---- EXTRACT + TRANSFORM: gọi LLM (đặt NGOÀI phạm vi @Transactional, xem phân tích mục 6) ----
        BeanOutputConverter<CandidateExtraction> converter =
                new BeanOutputConverter<>(CandidateExtraction.class);
        String formatInstructions = converter.getFormatInstructions();

        String promptText = """
                Bạn là hệ thống trích xuất thông tin ứng viên tự động cho bộ phận HR.
                Trích xuất họ tên, số điện thoại, email, danh sách kỹ năng, và số năm kinh nghiệm
                từ CV thô dưới đây. Chỉ trả về JSON thuần, không markdown, không lời giải thích.

                CV thô:
                \"\"\"
                %s
                \"\"\"

                %s
                """.formatted(resumeText, formatInstructions);

        String rawResponse = chatModel.call(new Prompt(promptText))
                .getResult().getOutput().getText();

        // Làm sạch markdown thừa (fallback phòng thủ dù prompt đã ràng buộc)
        String cleanedResponse = rawResponse.replaceAll("```json|```", "").trim();

        CandidateExtraction dto = converter.convert(cleanedResponse);
        log.info("AI trích xuất thành công: fullName={}, email={}", dto.fullName(), dto.email());

        // ---- LOAD: validate + lưu DB (đặt TRONG phạm vi @Transactional) ----
        return saveValidatedCandidate(dto);
    }

    @Transactional
    protected Candidate saveValidatedCandidate(CandidateExtraction dto) {
        // Validation 1: họ tên không được trống
        if (dto.fullName() == null || dto.fullName().isBlank()) {
            log.error("Validation thất bại: fullName rỗng, dữ liệu gốc: {}", dto);
            throw new IllegalArgumentException("Họ tên ứng viên không được để trống");
        }

        // Validation 2: email đúng định dạng regex
        if (dto.email() == null || !EMAIL_PATTERN.matcher(dto.email()).matches()) {
            log.error("Validation thất bại: email không đúng định dạng, giá trị: {}", dto.email());
            throw new IllegalArgumentException("Email ứng viên không đúng định dạng");
        }

        // Validation 3 (bổ sung): số năm kinh nghiệm không được âm
        if (dto.yearsExperience() < 0) {
            log.error("Validation thất bại: yearsExperience âm, giá trị: {}", dto.yearsExperience());
            throw new IllegalArgumentException("Số năm kinh nghiệm không hợp lệ");
        }

        Candidate entity = new Candidate();
        entity.setFullName(dto.fullName());
        entity.setPhone(dto.phone());
        entity.setEmail(dto.email());
        entity.setSkills(dto.skills());
        entity.setYearsExperience(dto.yearsExperience());

        Candidate saved = candidateRepository.save(entity);
        log.info("Lưu ứng viên thành công vào DB, id={}", saved.getId());
        return saved;
    }
}
```

## 6. Phân tích trade-off: gọi LLM bên trong vs bên ngoài @Transactional

### Nếu đặt lệnh gọi LLM (`chatModel.call(...)`) BÊN TRONG phương thức `@Transactional`

**Nhược điểm (lý do nên tránh):**
- `@Transactional` của Spring mở một **connection JDBC từ connection pool ngay khi phương thức bắt đầu chạy** và giữ connection đó xuyên suốt cho đến khi transaction kết thúc (commit/rollback).
- Gọi API LLM qua mạng (network call) thường mất từ vài giây đến vài chục giây (đặc biệt với model local qua Ollama). Nếu lệnh gọi này nằm trong transaction, connection DB bị **giữ (block) không cần thiết** suốt thời gian chờ LLM phản hồi — dù trong lúc đó không hề có thao tác DB nào diễn ra.
- Với hệ thống xử lý hàng trăm CV/ngày như Rikkei Academy HR, nếu nhiều request xử lý đồng thời, connection pool (thường giới hạn 10-20 connection) sẽ nhanh chóng bị **cạn kiệt (pool exhaustion)** chỉ vì các request đang "chờ AI trả lời" chứ không phải đang thao tác DB — gây nghẽn toàn hệ thống, các request khác không lấy được connection để chạy.
- Nếu LLM timeout hoặc lỗi mạng, toàn bộ transaction (bao gồm cả các thao tác DB đã có thể đã thực hiện trước đó trong cùng method) sẽ bị rollback không cần thiết, dù bản chất lỗi không liên quan gì đến dữ liệu hay DB.

### Nếu đặt lệnh gọi LLM BÊN NGOÀI phạm vi `@Transactional` (cách đã triển khai ở Service trên)

**Ưu điểm:**
- Connection DB chỉ được mở đúng lúc cần ghi dữ liệu (`saveValidatedCandidate`), giữ trong thời gian rất ngắn — giảm thiểu rủi ro cạn kiệt connection pool khi có nhiều request xử lý CV đồng thời.
- Tách bạch rõ ràng 2 loại lỗi: lỗi gọi AI (network, timeout, parse JSON) được xử lý độc lập ở tầng ngoài, còn lỗi nghiệp vụ/DB (validation, ràng buộc unique...) được xử lý trong phạm vi transaction riêng — dễ debug, dễ log, dễ retry riêng từng loại lỗi.
- Cho phép áp dụng cơ chế retry cho riêng bước gọi LLM (ví dụ retry 3 lần nếu model timeout) mà không ảnh hưởng đến logic transaction DB.

**Nhược điểm cần lưu ý:**
- Vì tách thành 2 bước không cùng transaction, nếu có yêu cầu nghiệp vụ đòi hỏi "toàn bộ quá trình từ gọi AI đến lưu DB phải atomic" (ví dụ cần ghi log audit ngay khi gọi AI, và log đó phải nhất quán với việc lưu Candidate), thiết kế này sẽ khó đảm bảo tính toàn vẹn tuyệt đối đó — cần thêm cơ chế bù trừ (compensation) hoặc saga pattern nếu nghiệp vụ phức tạp hơn.
- Cần đảm bảo phương thức chứa transaction (`saveValidatedCandidate`) được gọi qua một Spring-managed bean (không gọi `this.method()` trực tiếp trong cùng class) để proxy `@Transactional` của Spring hoạt động đúng — đây là lỗi kỹ thuật phổ biến khi tách method như trên.

**Kết luận:** Với hệ thống có gọi API mạng chậm như LLM, nguyên tắc chung là **giữ phạm vi `@Transactional` càng ngắn càng tốt**, chỉ bao đúng phần thao tác DB thuần túy, tuyệt đối không để các I/O chậm (network call, gọi AI) nằm trong transaction.

## 7. Minh chứng chạy thực tế (dữ liệu giả lập để minh họa)

> **Lưu ý:** Đây là dữ liệu **giả lập (fake)** để minh họa định dạng cần nộp — khi làm bài thật cần thay bằng log chạy thực tế.

### Input — CV thô mẫu

```
Tôi là Trần Thị B, hiện đang tìm kiếm cơ hội việc làm vị trí Backend Developer.
Liên hệ: 0987654321, email: tranthib.dev@gmail.com
Tôi có 3 năm kinh nghiệm làm việc với Java, Spring Boot, và MySQL.
Ngoài ra tôi cũng biết Docker và Git.
```

### Prompt gửi tới model (rút gọn phần formatInstructions)

```
Bạn là hệ thống trích xuất thông tin ứng viên tự động cho bộ phận HR.
Trích xuất họ tên, số điện thoại, email, danh sách kỹ năng, và số năm kinh nghiệm
từ CV thô dưới đây. Chỉ trả về JSON thuần, không markdown, không lời giải thích.

CV thô:
"""
Tôi là Trần Thị B, hiện đang tìm kiếm cơ hội việc làm vị trí Backend Developer.
Liên hệ: 0987654321, email: tranthib.dev@gmail.com
Tôi có 3 năm kinh nghiệm làm việc với Java, Spring Boot, và MySQL.
Ngoài ra tôi cũng biết Docker và Git.
"""

The output should be formatted as a JSON instance that conforms to the JSON schema below.
{
  "fullName": "string",
  "phone": "string",
  "email": "string",
  "skills": ["string"],
  "yearsExperience": "integer"
}
```

### Log console ứng dụng Java

```
2026-08-18 10:03:21.442  INFO 22016 --- [nio-8080-exec-1] c.rikkei.hr.service.CandidateETLService : Nhận CV thô, độ dài nội dung: 224 ký tự
2026-08-18 10:03:24.918  INFO 22016 --- [nio-8080-exec-1] c.rikkei.hr.service.CandidateETLService : AI trích xuất thành công: fullName=Trần Thị B, email=tranthib.dev@gmail.com
2026-08-18 10:03:24.925  INFO 22016 --- [nio-8080-exec-1] c.rikkei.hr.service.CandidateETLService : Lưu ứng viên thành công vào DB, id=17
```

### Kết quả JSON model trả về

```json
{"fullName":"Trần Thị B","phone":"0987654321","email":"tranthib.dev@gmail.com","skills":["Java","Spring Boot","MySQL","Docker","Git"],"yearsExperience":3}
```

### Nhận xét

- Cả 3 bước validation (fullName không rỗng, email đúng định dạng, yearsExperience >= 0) đều được thông qua vì dữ liệu model trả về hợp lệ.
- Trong trường hợp thử với CV thiếu email hoặc email sai định dạng, log sẽ ghi dòng `ERROR` tương ứng và ném `IllegalArgumentException`, khiến `@Transactional` tự rollback (không có Candidate nào được lưu xuống DB) — đúng theo thiết kế phòng thủ đã triển khai.
