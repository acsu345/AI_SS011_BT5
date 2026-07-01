# BÀI 5: BÀI TẬP SÁNG TẠO - XÂY DỰNG WORKFLOW TÍCH HỢP

## 1. Thiết kế luồng (Input / Output & Sơ đồ xử lý)
### Dữ liệu đầu vào (Input):
*   `originalAmount` (double): Tổng số tiền thanh toán của đơn hàng (VNĐ).
*   `isWeekend` (boolean): Đơn hàng được mua vào cuối tuần (Thứ 7, Chủ Nhật) hay không.
*   `customerTier` (enum/String): Hạng khách hàng (`VIP` hoặc các hạng khác như `NORMAL`).

### Dữ liệu đầu ra (Output):
*   `loyaltyPoints` (int): Số điểm thưởng tích lũy được sau khi tính toán.

### Sơ đồ xử lý logic (ASCII diagram):
```text
[Input: Order Amount, Weekend flag, Customer Tier]
                      │
                      ▼
            ┌───────────────────┐
            │   Tính điểm nền   │  ---> Điểm nền = Order Amount / 100,000 (Làm tròn xuống)
            └─────────┬─────────┘
                      │
                      ▼
             /─────────────────\
            <  Có phải cuối tuần? >
             \─────────────────/
              /               \
         Có  /                 \ Không
            ▼                   ▼
    ┌───────────────┐     ┌───────────────┐
    │ Nhân đôi điểm │     │ Giữ nguyên    │
    └───────┬───────┘     └───────┬───────┘
            │                     │
            └─────────┬───────────┘
                      │
                      ▼
             /─────────────────\
            <   Khách hạng VIP? >
             \─────────────────/
              /               \
         Có  /                 \ Không
            ▼                   ▼
    ┌───────────────┐     ┌───────────────┐
    │ Cộng thêm 20% │     │ Giữ nguyên    │
    └───────┬───────┘     └───────┬───────┘
            │                     │
            └─────────┬───────────┘
                      │
                      ▼
           [Kết quả: Điểm thưởng] ---> Trả về điểm thưởng (Làm tròn số nguyên)
```

## 2. Kịch bản Mega-Prompt chuyên nghiệp cho Workflow
```markdown
Vai trò: Bạn là một AI Solutions Architect và Lead Developer tại TechShop.

Bối cảnh nghiệp vụ: Ban giám đốc TechShop muốn tích hợp tính năng "Tính điểm thưởng (Loyalty Points)" trong đợt Sale cuối tuần. Các quy tắc tính toán điểm thưởng như sau:
1. Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng (lấy phần nguyên, ví dụ 150.000 VNĐ -> 1 điểm).
2. Nếu mua hàng vào cuối tuần (Thứ 7, Chủ Nhật) thì tổng số điểm được nhân đôi.
3. Khách hàng thuộc hạng VIP luôn được cộng thêm 20% vào số điểm cuối cùng sau khi áp dụng tất cả ưu đãi trước đó.

Nhiệm vụ:
1. Thiết kế và triển khai Class Java `LoyaltyPointCalculator`.
2. Viết Javadoc giải thích chi tiết logic nghiệp vụ của các tham số đầu vào và đầu ra.
3. Viết mã nguồn JUnit 5 bao phủ toàn bộ các trường hợp thông thường cũng như các Edge Cases sau:
   - Đơn hàng có giá trị nhỏ hơn 100.000 VNĐ (Mong đợi: 0 điểm).
   - Đơn hàng có giá trị âm (Ném ngoại lệ IllegalArgumentException).
   - Khách VIP mua hàng ngày thường.
   - Khách thường mua hàng ngày cuối tuần.
   - Khách VIP mua hàng ngày cuối tuần (Kiểm tra xem thứ tự tính toán nhân đôi trước rồi mới cộng 20% có chính xác không).

Ràng buộc chất lượng:
- Dùng Java 17, JUnit 5.
- Code sạch (Clean Code), định nghĩa hằng số rõ ràng cho các tỷ lệ điểm thưởng.

Trả về kết quả gồm:
- Phần 1: Mã nguồn class `LoyaltyPointCalculator`.
- Phần 2: Mã nguồn class kiểm thử `LoyaltyPointCalculatorTest`.
```

## 3. Text Log kết quả chạy thực tế của AI
Dưới đây là mã nguồn và test case được sinh bởi AI tuân thủ đúng yêu cầu nghiệp vụ:

### Phần 1: Class `LoyaltyPointCalculator`
```java
package com.techshop.loyalty;

/**
 * Service to calculate loyalty points based on transaction details and customer tiers.
 */
public class LoyaltyPointCalculator {

    // Business constants
    public static final double VND_PER_POINT = 100000.0;
    public static final double VIP_BONUS_MULTIPLIER = 1.20;
    public static final int WEEKEND_MULTIPLIER = 2;

    /**
     * Calculates the final loyalty points earned for a purchase.
     *
     * @param purchaseAmount the total amount spent in VND. Must be non-negative.
     * @param isWeekend      true if the purchase is made on Saturday or Sunday.
     * @param isVip          true if the customer has VIP status.
     * @return the final calculated loyalty points.
     * @throws IllegalArgumentException if the purchaseAmount is negative.
     */
    public int calculatePoints(double purchaseAmount, boolean isWeekend, boolean isVip) {
        if (purchaseAmount < 0) {
            throw new IllegalArgumentException("Purchase amount cannot be negative.");
        }

        // 1. Calculate base points (1 point per 100,000 VND, rounded down)
        int points = (int) (purchaseAmount / VND_PER_POINT);

        // 2. Double the points if it is weekend
        if (isWeekend) {
            points *= WEEKEND_MULTIPLIER;
        }

        // 3. Add 20% bonus if client is VIP
        if (isVip) {
            points = (int) (points * VIP_BONUS_MULTIPLIER);
        }

        return points;
    }
}
```

### Phần 2: Class kiểm thử `LoyaltyPointCalculatorTest`
```java
package com.techshop.loyalty;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

public class LoyaltyPointCalculatorTest {

    private LoyaltyPointCalculator calculator;

    @BeforeEach
    void setUp() {
        calculator = new LoyaltyPointCalculator();
    }

    @Test
    @DisplayName("Normal Case: Regular customer purchases on weekday")
    void testNormalWeekdayRegularCustomer() {
        int points = calculator.calculatePoints(250000, false, false);
        assertEquals(2, points, "250,000 VND should yield 2 base points");
    }

    @Test
    @DisplayName("Edge Case: Purchase amount less than 100,000 VND")
    void testAmountLessThanOnePointLimit() {
        int points = calculator.calculatePoints(95000, true, true);
        assertEquals(0, points, "Any purchase below 100,000 VND must return 0 points");
    }

    @Test
    @DisplayName("Edge Case: Purchase amount is negative - Expect Exception")
    void testNegativeAmountThrowsException() {
        assertThrows(IllegalArgumentException.class, () -> {
            calculator.calculatePoints(-100000, false, false);
        }, "Should throw IllegalArgumentException for negative amounts");
    }

    @Test
    @DisplayName("Promotion Case: VIP customer weekday")
    void testVipCustomerWeekday() {
        // Base points for 1,000,000 VND = 10 points. 10 * 1.2 = 12 points
        int points = calculator.calculatePoints(1000000, false, true);
        assertEquals(12, points);
    }

    @Test
    @DisplayName("Promotion Case: Regular customer weekend")
    void testRegularCustomerWeekend() {
        // Base points for 500,000 VND = 5 points. Weekend double = 10 points
        int points = calculator.calculatePoints(500000, true, false);
        assertEquals(10, points);
    }

    @Test
    @DisplayName("Combo Case: VIP customer weekend purchase")
    void testVipCustomerWeekend() {
        // Base points for 500,000 VND = 5 points.
        // Weekend double = 10 points.
        // VIP bonus: 10 * 1.2 = 12 points.
        int points = calculator.calculatePoints(500000, true, true);
        assertEquals(12, points);
    }
}
```
