# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)

# 1. Mô tả bối cảnh và ý đồ thiết kế

Trong hệ thống bán vé xe khách trực tuyến **GreenBus**, chức năng kiểm tra mã vé cần đảm bảo cả định dạng và tính hợp lệ của ngày đi.

Quy trình được thiết kế theo mô hình **AI Generation → AI Verification** gồm hai bước:

* **Bước 1:** AI sinh mã nguồn Java theo đúng yêu cầu nghiệp vụ.
* **Bước 2:** Một AI khác đóng vai trò **Kiểm thử viên/Kiểm toán viên độc lập (AI Verifier)** để rà soát mã nguồn, tìm lỗi logic, lỗi biên và đề xuất cải tiến.

Cách làm này giúp giảm nguy cơ AI sinh ra mã nguồn có lỗi nhưng vẫn biên dịch được, đồng thời nâng cao chất lượng và độ tin cậy của chương trình.

---

# 2. Prompt sinh mã nguồn (Bước 1)

```text
Bạn là lập trình viên Java Backend có kinh nghiệm.

Hãy viết lớp TicketValidator bằng Java để kiểm tra tính hợp lệ của mã vé GreenBus.

Quy tắc:

- Mã vé phải có dạng:
BUS-XX-YYMMDD

Trong đó:

- BUS- là tiền tố bắt buộc.
- XX là đúng 2 chữ cái in hoa.
- YYMMDD là ngày đi theo định dạng năm-tháng-ngày.

Yêu cầu:

1. Trả về true nếu hợp lệ, false nếu không hợp lệ.
2. Kiểm tra ticketCode bằng null hoặc chuỗi rỗng.
3. Kiểm tra đúng định dạng bằng Regular Expression.
4. Kiểm tra ngày tháng hợp lệ (không chấp nhận ngày 32, tháng 13...).
5. Kiểm tra ngày đi không được nhỏ hơn ngày hiện tại.
6. Sử dụng thư viện java.time.LocalDate và DateTimeFormatter.
7. Viết mã rõ ràng, có chú thích.
8. Có hàm main minh họa nhiều trường hợp kiểm thử.
```

---

# 3. Prompt kiểm chứng độc lập (Bước 2)

```text
Bạn đóng vai trò là Kỹ sư kiểm thử phần mềm và Kiểm toán bảo mật độc lập.

Hãy xem xét mã nguồn Java dưới đây và thực hiện các nhiệm vụ sau:

1. Tìm lỗi logic.
2. Tìm các lỗi biên (Edge Cases).
3. Kiểm tra khả năng xảy ra NullPointerException.
4. Kiểm tra việc xử lý định dạng ngày.
5. Kiểm tra trường hợp chuyển giao năm mới.
6. Kiểm tra việc sử dụng múi giờ hệ thống.
7. Kiểm tra Regular Expression có bao phủ đầy đủ yêu cầu hay không.
8. Đề xuất cải tiến nếu có.
9. Sau khi phân tích, hãy viết lại phiên bản tối ưu nhất sử dụng java.time.LocalDate.
```

---

# 4. Minh chứng thực tế

## Bước 1 - Prompt

```text
Bạn là lập trình viên Java Backend có kinh nghiệm.

Hãy viết lớp TicketValidator bằng Java để kiểm tra tính hợp lệ của mã vé GreenBus.

Quy tắc:
- BUS-XX-YYMMDD
- Kiểm tra null.
- Kiểm tra chuỗi rỗng.
- Kiểm tra Regex.
- Kiểm tra ngày hợp lệ.
- Kiểm tra ngày không trong quá khứ.
- Sử dụng LocalDate.
- Có hàm main.
```

---

## AI Response (Mã nguồn sinh ra lần đầu)

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class TicketValidator {

    public static boolean isValid(String ticketCode) {

        if(ticketCode==null||ticketCode.isBlank()){
            return false;
        }

        if(!ticketCode.matches("^BUS-[A-Z]{2}-\\d{6}$")){
            return false;
        }

        String date=ticketCode.substring(7);

        try{

            DateTimeFormatter formatter=
                    DateTimeFormatter.ofPattern("yyMMdd");

            LocalDate travelDate=
                    LocalDate.parse(date,formatter);

            return !travelDate.isBefore(LocalDate.now());

        }catch(DateTimeParseException e){

            return false;
        }
    }
}
```

---

## Bước 2 - AI Verifier

### Prompt

```text
Hãy đóng vai trò là AI Reviewer.

Kiểm tra đoạn mã TicketValidator và tìm tất cả lỗi logic, lỗi biên và đề xuất cải tiến.
```

### AI Review

```text
Các vấn đề phát hiện:

1. substring(7) phụ thuộc vào độ dài chuỗi.
Nên cắt sau khi Regex thành công.

2. DateTimeFormatter mặc định có thể xử lý năm 2 chữ số theo mốc mặc định, cần xác định rõ phạm vi năm.

3. Chưa khai báo ResolverStyle.STRICT nên cần dùng STRICT để loại bỏ các ngày không hợp lệ như 260231.

4. LocalDate.now() phụ thuộc múi giờ hệ thống.
Nếu triển khai nhiều quốc gia nên sử dụng Clock hoặc ZoneId.

5. Chưa có đầy đủ test cho:
- null
- ""
- BUS-HN-261332
- BUS-HN-260229
- BUS-HN-991231
```

---

## Mã nguồn tối ưu sau kiểm duyệt

```java
import java.time.Clock;
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeFormatterBuilder;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;
import java.time.temporal.ChronoField;

public class TicketValidator {

    private static final DateTimeFormatter FORMATTER =
            new DateTimeFormatterBuilder()
                    .appendValueReduced(ChronoField.YEAR, 2, 2, 2000)
                    .appendPattern("MMdd")
                    .toFormatter()
                    .withResolverStyle(ResolverStyle.STRICT);

    private static final Clock CLOCK =
            Clock.system(ZoneId.systemDefault());

    public static boolean isValid(String ticketCode) {

        if (ticketCode == null || ticketCode.isBlank()) {
            return false;
        }

        if (!ticketCode.matches("^BUS-[A-Z]{2}-\\d{6}$")) {
            return false;
        }

        String datePart = ticketCode.substring(7);

        try {

            LocalDate travelDate =
                    LocalDate.parse(datePart, FORMATTER);

            return !travelDate.isBefore(LocalDate.now(CLOCK));

        } catch (DateTimeParseException e) {

            return false;
        }
    }

    public static void main(String[] args) {

        System.out.println(isValid("BUS-HN-260620"));
        System.out.println(isValid("BUS-HN-261332"));
        System.out.println(isValid("BUS-HN-260229"));
        System.out.println(isValid(""));
        System.out.println(isValid(null));
    }
}
```

---

# Kết luận

Quy trình **AI Generation → AI Verification** giúp phát hiện sớm các lỗi logic, lỗi biên và cải thiện chất lượng mã nguồn trước khi đưa vào sử dụng. Việc sử dụng `java.time.LocalDate` cùng `ResolverStyle.STRICT` giúp kiểm tra ngày tháng chính xác hơn, trong khi `Clock` hỗ trợ quản lý thời gian hệ thống linh hoạt và dễ kiểm thử.
