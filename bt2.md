## 1. Nội dung Prompt sau khi tối ưu

```text id="fa2v35"
[Role]
Bạn là một Java Debugger/Senior Java Developer có kinh nghiệm gỡ lỗi runtime trong dự án Spring Boot.

[Goal]
Hãy phân tích lỗi NullPointerException trong lớp PaymentProcessor, tìm nguyên nhân gốc rễ và sửa mã nguồn theo cách an toàn, đúng nguyên tắc OOP.

[Context]
Tôi đang chạy thử nghiệm lớp PaymentProcessor trong dự án Spring Boot. Chương trình bị sập khi gọi phương thức processPayment.

Mã nguồn gây lỗi:

import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {

        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException

        return amount * rate;

    }
}

Stack Trace thực tế:

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null 
at PaymentProcessor.processPayment(PaymentProcessor.java:7) 
at Main.main(Main.java:8)

[Constraints]
- Không được đoán lỗi chung chung.
- Phải giải thích Root Cause dựa trên Stack Trace và mã nguồn.
- Sửa lỗi bằng cách khởi tạo exchangeRates bằng ConcurrentHashMap.
- Không phá vỡ tính bao đóng Encapsulation: không để field exchangeRates public, không trả trực tiếp Map nội bộ ra ngoài.
- Cần kiểm tra thêm dữ liệu đầu vào: currency null/rỗng, amount âm, currency không tồn tại trong exchangeRates.
- Không dùng thư viện ngoài, chỉ dùng Java chuẩn.
- Giữ phương thức public processPayment(String currency, double amount).

[Output Format]
Hãy trả lời theo cấu trúc:
1. Phân tích Stack Trace.
2. Nguyên nhân gốc rễ của lỗi.
3. Mã nguồn Java đã sửa hoàn chỉnh.
4. Giải thích vì sao bản sửa an toàn hơn.
```

## 2. Mã nguồn Java đã sửa hoàn chỉnh

```java id="nzvqji"
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();
    }

    public PaymentProcessor(Map<String, Double> initialRates) {
        this.exchangeRates = new ConcurrentHashMap<>();

        if (initialRates != null) {
            for (Map.Entry<String, Double> entry : initialRates.entrySet()) {
                addOrUpdateExchangeRate(entry.getKey(), entry.getValue());
            }
        }
    }

    public void addOrUpdateExchangeRate(String currency, Double rate) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Currency must not be null or blank");
        }

        if (rate == null || rate <= 0) {
            throw new IllegalArgumentException("Exchange rate must be greater than 0");
        }

        exchangeRates.put(currency.trim().toUpperCase(), rate);
    }

    public double processPayment(String currency, double amount) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Currency must not be null or blank");
        }

        if (amount < 0) {
            throw new IllegalArgumentException("Amount must not be negative");
        }

        Double rate = exchangeRates.get(currency.trim().toUpperCase());

        if (rate == null) {
            throw new IllegalArgumentException("Unsupported currency: " + currency);
        }

        return amount * rate;
    }
}
```

## 3. Giải thích lỗi

Stack Trace cho biết chương trình bị lỗi:

```text id="m1u1xz"
java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
```

Điều này có nghĩa là biến `exchangeRates` chưa được khởi tạo, nên giá trị của nó là `null`. Khi chương trình chạy đến dòng:

```java id="98ng2j"
double rate = exchangeRates.get(currency);
```

Java cố gọi phương thức `.get()` trên một đối tượng đang `null`, vì vậy chương trình bị sập với lỗi `NullPointerException`.

Nguyên nhân gốc rễ không nằm ở biến `currency`, mà nằm ở field:

```java id="lw09lg"
private Map<String, Double> exchangeRates;
```

Field này chỉ được khai báo nhưng chưa được gán giá trị bằng một đối tượng Map cụ thể.

## 4. Vì sao bản sửa an toàn hơn?

Bản sửa an toàn hơn vì `exchangeRates` đã được khởi tạo ngay trong constructor bằng:

```java id="fax4ds"
this.exchangeRates = new ConcurrentHashMap<>();
```

Nhờ đó, biến này không còn bị `null` khi gọi `processPayment()`.

Ngoài ra, bản sửa vẫn giữ đúng tính bao đóng của OOP vì `exchangeRates` là `private final`, không bị truy cập trực tiếp từ bên ngoài class. Việc thêm hoặc cập nhật tỷ giá được thực hiện thông qua phương thức public có kiểm soát:

```java id="5k0mgb"
addOrUpdateExchangeRate(String currency, Double rate)
```

Bản sửa cũng kiểm tra thêm các trường hợp biên như `currency` rỗng, `amount` âm, `rate` không hợp lệ và loại tiền không tồn tại. Vì vậy, chương trình không còn bị sập bất ngờ mà sẽ ném ra ngoại lệ rõ ràng, dễ debug và an toàn hơn trong môi trường thực tế.
