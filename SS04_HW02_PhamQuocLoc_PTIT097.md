# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

## Nội dung Prompt sau khi tối ưu

Hãy đóng vai trò là một Java Backend Developer có kinh nghiệm tích hợp cổng thanh toán VNPay.

Nhiệm vụ của bạn là viết lớp `VNPayPaymentService` bằng Java để hỗ trợ xử lý thanh toán trực tuyến thông qua VNPay.

### Ràng buộc bảo mật:

* Tuyệt đối không hardcode API Key, Secret Key hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
* Sử dụng biến môi trường (Environment Variable) thông qua hàm `System.getenv()` để đọc khóa bí mật.
* Tên biến môi trường sử dụng là `VNPAY_HASH_SECRET`.
* Nếu biến môi trường không tồn tại, bằng null hoặc là chuỗi rỗng thì phải ném ra ngoại lệ `IllegalStateException` với thông báo rõ ràng.
* Mã nguồn phải tương thích với Java 11.
* Tuân thủ nguyên tắc bảo mật và Clean Code.

### Định dạng đầu ra:

* Trả về mã nguồn Java hoàn chỉnh.
* Kèm giải thích ngắn bằng tiếng Việt.

---

## Mã nguồn Java hoàn chỉnh do AI sinh ra

```java
import java.util.Objects;

public class VNPayPaymentService {

    private final String hashSecret;

    public VNPayPaymentService() {
        this.hashSecret = loadHashSecret();
    }

    private String loadHashSecret() {
        String secret = System.getenv("VNPAY_HASH_SECRET");

        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                "Biến môi trường VNPAY_HASH_SECRET chưa được cấu hình."
            );
        }

        return secret;
    }

    public String createPayment(double amount) {

        Objects.requireNonNull(hashSecret);

        StringBuilder paymentInfo = new StringBuilder();

        paymentInfo.append("Tạo giao dịch VNPay với số tiền: ")
                   .append(amount)
                   .append(", sử dụng khóa bí mật được nạp từ Environment Variable.");

        return paymentInfo.toString();
    }

    public String getHashSecret() {
        return hashSecret;
    }
}
```

---

## Giải thích

### 1. Loại bỏ hardcode thông tin nhạy cảm

Thay vì viết:

```java
public static final String HASH_SECRET =
    "VNPAY_SECRET_KEY_123456_ABCD_XYZ";
```

mã nguồn sử dụng:

```java
System.getenv("VNPAY_HASH_SECRET");
```

để đọc khóa bí mật từ biến môi trường.

Điều này giúp tránh rò rỉ API Key khi chia sẻ mã nguồn lên GitHub hoặc gửi cho AI công cộng.

### 2. Kiểm tra an toàn khi khởi động hệ thống

Phương thức:

```java
loadHashSecret()
```

sẽ kiểm tra:

* Biến môi trường có tồn tại hay không.
* Giá trị có bị null hay không.
* Giá trị có rỗng hay không.

Nếu phát hiện lỗi, hệ thống sẽ ném:

```java
IllegalStateException
```

để ngăn ứng dụng chạy với cấu hình không hợp lệ.

### 3. Tuân thủ nguyên lý bảo mật

Giải pháp này đáp ứng các yêu cầu:

* Không gửi Secret Key thật cho AI.
* Không hardcode khóa bí mật trong mã nguồn.
* Sử dụng Environment Variable.
* Kiểm tra lỗi cấu hình ngay từ đầu.
* An toàn hơn khi triển khai thực tế.

---

## Kết luận

Prompt đã được tối ưu theo nguyên tắc bảo mật thông tin nhạy cảm bằng cách yêu cầu AI sử dụng Environment Variable thông qua `System.getenv()` thay vì hardcode Secret Key. Đồng thời mã nguồn sinh ra có cơ chế kiểm tra cấu hình và ném ngoại lệ khi thiếu khóa bí mật, giúp đảm bảo an toàn trong quá trình vận hành hệ thống.
