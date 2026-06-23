# BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

## Đáp án lựa chọn

**Chọn: Phương án B**

---

# 1. Phân tích tại sao phương án B là tối ưu nhất

Prompt B là lựa chọn tốt nhất vì áp dụng đầy đủ kỹ thuật **Chain-of-Thought (CoT)** và chứa đầy đủ **5 thành phần của một Prompt chất lượng cao**.

---

## 1.1. Đáp ứng đầy đủ 5 thành phần Prompt

### Vai trò (Role)

Prompt xác định rõ:

> "Hãy đóng vai trò là một Java Developer chuyên nghiệp kiêm chuyên gia tài chính"

Điều này giúp AI tiếp cận bài toán dưới cả hai góc độ:

- Kỹ thuật lập trình Java.
- Nghiệp vụ tài chính - thuế.

Trong khi đây là bài toán vừa mang tính kỹ thuật vừa mang tính nghiệp vụ.

---

### Mục tiêu (Objective)

Prompt yêu cầu rõ:

> Viết class Java tính thuế thu nhập cá nhân lũy tiến.

AI biết chính xác sản phẩm đầu ra cần tạo ra.

---

### Ngữ cảnh (Context)

Prompt cung cấp:

- Các bậc thuế cụ thể.
- Mức giảm trừ bản thân.
- Mức giảm trừ người phụ thuộc.
- Tỷ lệ bảo hiểm.

Nhờ đó AI không phải tự suy đoán các quy tắc nghiệp vụ.

---

### Ràng buộc (Constraints)

Prompt quy định:

- Java 17.
- Sử dụng BigDecimal.
- Phải tính đúng các bậc thuế.
- Phải thực hiện phân tích trước khi code.

Điều này làm giảm nguy cơ:

- Sai số số thực.
- Sai ranh giới bậc thuế.
- Sai công thức tính.

---

### Định dạng đầu ra (Output Format)

Prompt yêu cầu:

1. Phân tích thu nhập tính thuế.
2. Liệt kê công thức từng bậc.
3. Dry-run ví dụ cụ thể.
4. Sinh mã nguồn cuối cùng.

Đầu ra có cấu trúc rõ ràng và dễ kiểm chứng.

---

# 1.2. Tại sao CoT đặc biệt phù hợp với bài toán này

Bài toán tính thuế TNCN là bài toán nhiều bước:

```text
Tổng thu nhập
↓
Trừ bảo hiểm
↓
Trừ giảm trừ bản thân
↓
Trừ giảm trừ người phụ thuộc
↓
Thu nhập tính thuế
↓
Áp dụng thuế lũy tiến từng phần
↓
Thuế phải nộp
```

Nếu AI nhảy thẳng vào code thì rất dễ:

- Sai công thức.
- Sai bậc thuế.
- Sai ranh giới.
- Sai kết quả làm tròn.

Prompt B bắt AI:

```text
Phân tích
→ Tính thử
→ Kiểm chứng
→ Viết code
```

Đây chính là bản chất của kỹ thuật **Chain-of-Thought Prompting**.

---

# 2. Phân tích lý do loại trừ phương án A

Prompt A:

> "Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất."

## Nhược điểm

### Thiếu dữ liệu nghiệp vụ

Không nêu:

- Các bậc thuế.
- Mức giảm trừ.
- Công thức bảo hiểm.

AI có thể tự suy đoán hoặc dùng dữ liệu khác.

---

### Không có CoT

AI sẽ:

```text
Đọc yêu cầu
↓
Sinh code ngay
```

Không có bước:

- Phân tích.
- Kiểm tra.
- Dry-run.

Nguy cơ sai logic cao.

---

### Không có ràng buộc kỹ thuật

Không yêu cầu:

- BigDecimal.
- Java phiên bản nào.
- Quy tắc làm tròn.

Dễ dẫn đến lỗi tiền tệ.

---

## Kết luận

Prompt A quá ngắn và không phù hợp với bài toán tài chính có độ chính xác cao.

---

# 3. Phân tích lý do loại trừ phương án C

Prompt C:

> "Hãy đóng vai trò Senior Developer. Hãy viết một class Java tính thuế TNCN lũy tiến sử dụng Java Stream API song song để tính toán cực nhanh các bậc thuế lũy tiến nhằm tối ưu hiệu năng."

## Nhược điểm

### Tối ưu sai mục tiêu

Vấn đề chính của bài toán là:

```text
Độ chính xác
```

không phải:

```text
Hiệu năng
```

---

### Stream API không mang lại lợi ích

Tính thuế TNCN chỉ có:

```text
7 bậc thuế
```

Số lượng phép tính rất nhỏ.

Dùng Parallel Stream không làm chương trình nhanh hơn đáng kể.

---

### Tăng độ phức tạp

Parallel Stream có thể:

- Khó đọc.
- Khó debug.
- Khó kiểm thử.

---

### Không có CoT

Prompt yêu cầu viết code ngay.

AI không thực hiện:

- Phân tích.
- Dry-run.
- Kiểm chứng công thức.

Nguy cơ sai nghiệp vụ cao.

---

## Kết luận

Prompt C tập trung tối ưu hiệu năng thay vì tính đúng đắn của nghiệp vụ.

---

# 4. Mã nguồn Java hoàn chỉnh sinh ra từ Prompt B

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal PERSONAL_DEDUCTION =
            new BigDecimal("11000000");

    private static final BigDecimal DEPENDENT_DEDUCTION =
            new BigDecimal("4400000");

    private static final BigDecimal INSURANCE_RATE =
            new BigDecimal("0.105");

    public static BigDecimal calculateTax(
            BigDecimal grossIncome,
            int dependentCount,
            boolean hasInsurance) {

        BigDecimal insurance = BigDecimal.ZERO;

        if (hasInsurance) {
            insurance = grossIncome.multiply(INSURANCE_RATE);
        }

        BigDecimal taxableIncome =
                grossIncome
                        .subtract(insurance)
                        .subtract(PERSONAL_DEDUCTION)
                        .subtract(
                                DEPENDENT_DEDUCTION.multiply(
                                        BigDecimal.valueOf(dependentCount)
                                )
                        );

        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        return calculateProgressiveTax(taxableIncome);
    }

    private static BigDecimal calculateProgressiveTax(
            BigDecimal income) {

        BigDecimal tax = BigDecimal.ZERO;

        BigDecimal[] limits = {
                new BigDecimal("5000000"),
                new BigDecimal("10000000"),
                new BigDecimal("18000000"),
                new BigDecimal("32000000"),
                new BigDecimal("52000000"),
                new BigDecimal("80000000")
        };

        BigDecimal[] rates = {
                new BigDecimal("0.05"),
                new BigDecimal("0.10"),
                new BigDecimal("0.15"),
                new BigDecimal("0.20"),
                new BigDecimal("0.25"),
                new BigDecimal("0.30"),
                new BigDecimal("0.35")
        };

        BigDecimal previousLimit = BigDecimal.ZERO;

        for (int i = 0; i < limits.length; i++) {

            if (income.compareTo(limits[i]) > 0) {

                BigDecimal taxablePart =
                        limits[i].subtract(previousLimit);

                tax = tax.add(
                        taxablePart.multiply(rates[i])
                );

                previousLimit = limits[i];

            } else {

                BigDecimal taxablePart =
                        income.subtract(previousLimit);

                tax = tax.add(
                        taxablePart.multiply(rates[i])
                );

                return tax.setScale(
                        0,
                        RoundingMode.HALF_UP
                );
            }
        }

        BigDecimal remaining =
                income.subtract(previousLimit);

        tax = tax.add(
                remaining.multiply(rates[6])
        );

        return tax.setScale(
                0,
                RoundingMode.HALF_UP
        );
    }

    public static void main(String[] args) {

        BigDecimal grossIncome =
                new BigDecimal("30000000");

        BigDecimal tax =
                calculateTax(
                        grossIncome,
                        1,
                        false
                );

        System.out.println(
                "Thuế phải nộp: "
                        + tax + " VND"
        );
    }
}
```

# Kết luận

**Phương án B là đáp án đúng** vì:

- Áp dụng kỹ thuật **Chain-of-Thought (CoT)**.
- Có đầy đủ **Vai trò – Mục tiêu – Ngữ cảnh – Ràng buộc – Định dạng đầu ra**.
- Giảm nguy cơ sai công thức và sai ranh giới bậc thuế.
- Sử dụng **BigDecimal** để đảm bảo độ chính xác tài chính.
- Có bước **Dry-run** giúp kiểm chứng thuật toán trước khi sinh mã nguồn.
