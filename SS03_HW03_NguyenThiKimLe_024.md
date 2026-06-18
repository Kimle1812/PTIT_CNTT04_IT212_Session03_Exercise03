### **Phân tích lý do thất bại của prompt thô**

**Prompt gốc: "Code này có chạy được không?"**

* Quá chung chung: Chỉ hỏi về khả năng chạy, khiến AI tập trung vào cú pháp thay vì logic.  
* Thiếu Role: Không định vị AI là người kiểm thử, nên AI chỉ kiểm tra cú pháp thay vì phân tích tình huống biên.  
* Thiếu Context: Không nói rõ ngữ cảnh Java, danh sách đầu vào có thể rỗng hoặc null.  
* Thiếu Constraint: Không yêu cầu kiểm tra các trường hợp biên (empty list, null list).  
* Thiếu Format: Không yêu cầu output cụ thể (ví dụ: code sửa lỗi \+ test case).

**Hệ quả: AI trả lời “chạy bình thường” vì cú pháp đúng, nhưng bỏ qua lỗi logic NullPointerException và ArithmeticException.**

### **Prompt tối ưu mới (áp dụng 5 thành phần)**

Hãy đóng vai trò là một Chuyên gia Kiểm thử (QA/Tester) sắc bén. 

Nhiệm vụ của bạn: Kiểm tra đoạn code Java dưới đây để phát hiện các lỗi logic tiềm ẩn. 

Ngữ cảnh: Đây là hàm tính trung bình của một danh sách số nguyên trong Java. 

Ràng buộc: 

\- Phải chỉ ra các trường hợp biên có thể làm sập chương trình (ví dụ: danh sách null, danh sách rỗng). 

\- Phải sửa lại mã nguồn để xử lý an toàn các trường hợp này. 

\- Phải viết thêm JUnit test case để kiểm thử các tình huống biên đó. 

Định dạng đầu ra: 

\- Một khối mã nguồn Java đã sửa lỗi. 

\- Một khối mã nguồn JUnit test case minh họa. 

\- Có chú thích tiếng Việt giải thích logic xử lý.

### **Đoạn code Java đã sửa lỗi \+ JUnit test case**

**java**

**// AverageCalculator.java**

import java.util.List;

public class AverageCalculator {

    /\*\*

     \* Tính trung bình của danh sách số nguyên.

     \* \- Nếu danh sách null \-\> ném IllegalArgumentException

     \* \- Nếu danh sách rỗng \-\> ném IllegalArgumentException

     \* \- Ngược lại \-\> trả về giá trị trung bình

     \*/

    public static double calculateAverage(List\<Integer\> numbers) {

        if (numbers \== null) {

            throw new IllegalArgumentException("Danh sách không được null");

        }

        if (numbers.isEmpty()) {

            throw new IllegalArgumentException("Danh sách không được rỗng");

        }

        int sum \= 0;

        for (int num : numbers) {

            sum \+= num;

        }

        return (double) sum / numbers.size();

    }

}

java

// AverageCalculatorTest.java

import org.junit.jupiter.api.Test;

import java.util.Arrays;

import java.util.Collections;

import static org.junit.jupiter.api.Assertions.\*;

class AverageCalculatorTest {

    @Test

    void testCalculateAverageNormalCase() {

        assertEquals(3.0, AverageCalculator.calculateAverage(Arrays.asList(2, 3, 4)));

    }

    @Test

    void testCalculateAverageNullList() {

        Exception exception \= assertThrows(IllegalArgumentException.class, () \-\> {

            AverageCalculator.calculateAverage(null);

        });

        assertEquals("Danh sách không được null", exception.getMessage());

    }

    @Test

    void testCalculateAverageEmptyList() {

        Exception exception \= assertThrows(IllegalArgumentException.class, () \-\> {

            AverageCalculator.calculateAverage(Collections.emptyList());

        });

        assertEquals("Danh sách không được rỗng", exception.getMessage());

    }

}

### **Kết luận**

* Prompt thô thất bại vì thiếu cấu trúc 5 thành phần → AI chỉ kiểm tra cú pháp.  
* Prompt tối ưu mới định vị AI là QA Tester, thêm Context \+ Constraint \+ Format → AI phát hiện lỗi biên, sửa code, và sinh test case.  
* Kết quả: Có code an toàn và JUnit test case để kiểm chứng.

