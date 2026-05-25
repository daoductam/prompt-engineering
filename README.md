# Kỹ nghệ Gợi ý (Prompt Engineering)

**Tác giả:** Lee Boonstra  
**Thời gian:** Tháng 9 năm 2024

---

## Mục lục
1. [Giới thiệu](#giới-thiệu)
2. [Kỹ nghệ Gợi ý là gì?](#kỹ-nghệ-gợi-ý-là-gì)
3. [Cấu hình đầu ra của LLM](#cấu-hình-đầu-ra-của-llm)
    - [Độ dài đầu ra (Output length)](#độ-dài-đầu-ra-output-length)
    - [Kiểm soát lấy mẫu (Sampling controls)](#kiểm-soát-lấy-mẫu-sampling-controls)
        - [Nhiệt độ (Temperature)](#nhiệt-độ-temperature)
        - [Top-K và Top-P](#top-k-và-top-p)
        - [Tổng hợp lại](#tổng-hợp-lại)
4. [Các kỹ thuật viết prompt (Prompting techniques)](#các-kỹ-thuật-viết-prompt-prompting-techniques)
    - [Prompt chung / Zero-shot (General prompting / zero shot)](#prompt-chung--zero-shot-general-prompting--zero-shot)
    - [One-shot & Few-shot](#one-shot--few-shot)
    - [Prompt hệ thống, ngữ cảnh và vai trò (System, contextual and role prompting)](#prompt-hệ-thống-ngữ-cảnh-và-vai-trò-system-contextual-and-role-prompting)
        - [Prompt hệ thống (System prompting)](#prompt-hệ-thống-system-prompting)
        - [Prompt vai trò (Role prompting)](#prompt-vai-trò-role-prompting)
        - [Prompt ngữ cảnh (Contextual prompting)](#prompt-ngữ-cảnh-contextual-prompting)
    - [Prompt lùi lại một bước (Step-back prompting)](#prompt-lùi-lại-một-bước-step-back-prompting)
    - [Chuỗi suy nghĩ (Chain of Thought - CoT)](#chuỗi-suy-nghĩ-chain-of-thought---cot)
    - [Tính nhất quán tự thân (Self-consistency)](#tính-nhất-quán-tự-thân-self-consistency)
    - [Cây suy nghĩ (Tree of Thoughts - ToT)](#cây-suy-nghĩ-tree-of-thoughts---tot)
    - [ReAct (Lý giải & Hành động - reason & act)](#react-lý-giải--hành-động---reason--act)
    - [Kỹ nghệ gợi ý tự động (Automatic Prompt Engineering)](#kỹ-nghệ-gợi-ý-tự-động-automatic-prompt-engineering)
    - [Gợi ý mã nguồn (Code prompting)](#gợi-ý-mã-nguồn-code-prompting)
        - [Viết code (Prompts for writing code)](#viết-code-prompts-for-writing-code)
        - [Giải thích code (Prompts for explaining code)](#giải-thích-code-prompts-for-explaining-code)
        - [Dịch code (Prompts for translating code)](#dịch-code-prompts-for-translating-code)
        - [Sửa lỗi và đánh giá code (Prompts for debugging and reviewing code)](#sửa-lỗi-và-đánh-giá-code-prompts-for-debugging-and-reviewing-code)
    - [Gợi ý đa phương thức (Multimodal prompting)](#gợi-ý-đa-phương-thức-multimodal-prompting)
5. [Thực tiễn tốt nhất (Best Practices)](#thực-tiễn-tốt-nhất-best-practices)
6. [Tóm tắt](#tóm-tắt)
7. [Ghi chú cuối trang (Endnotes)](#ghi-chú-cuối-trang-endnotes)

---

## Giới thiệu
Khi nghĩ về đầu vào và đầu ra của một mô hình ngôn ngữ lớn (LLM), một prompt văn bản (đôi khi đi kèm với các phương thức khác như prompt hình ảnh) chính là đầu vào mà mô hình sử dụng để dự đoán một đầu ra cụ thể. Bạn không cần phải là một nhà khoa học dữ liệu hay kỹ sư học máy – bất kỳ ai cũng có thể viết prompt. 

Tuy nhiên, việc thiết kế một prompt hiệu quả nhất có thể rất phức tạp. Nhiều khía cạnh của prompt ảnh hưởng đến hiệu quả của nó: mô hình bạn sử dụng, dữ liệu huấn luyện của mô hình, cấu hình mô hình, cách bạn chọn từ ngữ, phong cách, giọng điệu, cấu trúc và ngữ cảnh đều quan trọng. Do đó, kỹ nghệ gợi ý (prompt engineering) là một quy trình lặp đi lặp lại. Các prompt không đầy đủ có thể dẫn đến các phản hồi mơ hồ, không chính xác và có thể cản trở khả năng cung cấp đầu ra có ý nghĩa của mô hình.

> **Bạn không cần phải là một nhà khoa học dữ liệu hay kỹ sư học máy – mọi người đều có thể viết prompt.**

Khi bạn trò chuyện với chatbot Gemini, về cơ bản là bạn đang viết prompt. Tuy nhiên, tài liệu này tập trung vào việc viết prompt cho mô hình Gemini trong Vertex AI hoặc thông qua việc sử dụng API, bởi vì bằng cách tương tác trực tiếp với mô hình, bạn sẽ có quyền truy cập vào các cấu hình như nhiệt độ (temperature), v.v.

Tài liệu này thảo luận chi tiết về kỹ nghệ gợi ý. Chúng ta sẽ xem xét các kỹ thuật viết prompt khác nhau để giúp bạn bắt đầu và chia sẻ các mẹo cũng như thực tiễn tốt nhất để trở thành một chuyên gia viết prompt. Chúng ta cũng sẽ thảo luận về một số thách thức bạn có thể gặp phải khi thiết kế prompt.

---

## Kỹ nghệ Gợi ý là gì?
Hãy nhớ cách một LLM hoạt động; nó là một công cụ dự đoán. Mô hình nhận văn bản tuần tự làm đầu vào và sau đó dự đoán token tiếp theo nên là gì, dựa trên dữ liệu mà nó đã được huấn luyện. LLM được vận hành để thực hiện việc này lặp đi lặp lại, thêm token đã được dự đoán trước đó vào cuối chuỗi văn bản tuần tự để dự đoán token tiếp theo. Việc dự đoán token tiếp theo dựa trên mối quan hệ giữa các token trước đó và những gì LLM đã thấy trong quá trình huấn luyện của nó.

Khi bạn viết một prompt, bạn đang cố gắng thiết lập để LLM dự đoán đúng chuỗi token. Kỹ nghệ gợi ý (Prompt engineering) là quá trình thiết kế các prompt chất lượng cao nhằm dẫn dắt LLM tạo ra các đầu ra chính xác. Quá trình này bao gồm việc thử nghiệm để tìm ra prompt tốt nhất, tối ưu hóa độ dài prompt và đánh giá phong cách viết cũng như cấu trúc của prompt sao cho phù hợp với nhiệm vụ. Trong ngữ cảnh xử lý ngôn ngữ tự nhiên và LLM, prompt là đầu vào được cung cấp cho mô hình để tạo ra phản hồi hoặc dự đoán.

Các prompt này có thể được sử dụng để đạt được các loại nhiệm vụ hiểu và tạo khác nhau như tóm tắt văn bản, trích xuất thông tin, hỏi đáp, phân loại văn bản, dịch ngôn ngữ hoặc dịch mã, tạo mã nguồn và lập luận hoặc lập tài liệu cho mã nguồn.

Bạn có thể tham khảo các hướng dẫn viết prompt của Google với các ví dụ đơn giản và hiệu quả.

Khi làm kỹ nghệ gợi ý, bạn sẽ bắt đầu bằng việc chọn một mô hình. Các prompt có thể cần được tối ưu hóa cho mô hình cụ thể của bạn, bất kể bạn sử dụng mô hình ngôn ngữ Gemini trong Vertex AI, GPT, Claude hay một mô hình mã nguồn mở như Gemma hoặc LLaMA.

Bên cạnh prompt, bạn cũng sẽ cần tinh chỉnh các cấu hình khác nhau của LLM.

---

## Cấu hình đầu ra của LLM
Khi bạn đã chọn mô hình của mình, bạn sẽ cần xác định cấu hình mô hình. Hầu hết các LLM đi kèm với các tùy chọn cấu hình khác nhau giúp kiểm soát đầu ra của LLM. Kỹ nghệ gợi ý hiệu quả đòi hỏi phải thiết lập các cấu hình này một cách tối ưu cho nhiệm vụ của bạn.

### Độ dài đầu ra (Output length)
Một thiết lập cấu hình quan trọng là số lượng token tối đa được tạo ra trong một phản hồi. Tạo ra nhiều token hơn đòi hỏi nhiều tính toán hơn từ LLM, dẫn đến mức tiêu thụ năng lượng cao hơn, thời gian phản hồi có thể chậm hơn và chi phí cao hơn.

Việc giảm độ dài đầu ra của LLM không làm cho LLM trở nên cô đọng hơn về mặt phong cách hay văn bản trong đầu ra mà nó tạo ra, nó chỉ khiến LLM ngừng dự đoán thêm token khi đạt đến giới hạn. Nếu nhu cầu của bạn yêu cầu độ dài đầu ra ngắn, bạn cũng có thể cần phải thiết kế prompt của mình để đáp ứng điều đó.

Giới hạn độ dài đầu ra đặc biệt quan trọng đối với một số kỹ thuật gợi ý LLM, như ReAct, nơi LLM sẽ tiếp tục phát ra các token vô dụng sau phản hồi bạn muốn.

### Kiểm soát lấy mẫu (Sampling controls)
LLM không dự đoán một token duy nhất một cách cứng nhắc. Thay vào đó, LLM dự đoán xác suất cho token tiếp theo có thể là gì, với mỗi token trong từ điển của LLM nhận được một xác suất tương ứng. Các xác suất token đó sau đó được lấy mẫu để xác định token được tạo ra tiếp theo là gì. Nhiệt độ (Temperature), Top-K và Top-P là các thiết lập cấu hình phổ biến nhất xác định cách xử lý các xác suất token được dự đoán để chọn ra một token đầu ra duy nhất.

#### Nhiệt độ (Temperature)
Nhiệt độ kiểm soát mức độ ngẫu nhiên trong việc lựa chọn token. Nhiệt độ thấp hơn phù hợp cho các prompt yêu cầu phản hồi mang tính xác định cao hơn (ít thay đổi), trong khi nhiệt độ cao hơn có thể dẫn đến kết quả đa dạng hoặc bất ngờ hơn. Nhiệt độ bằng 0 (greedy decoding) mang tính xác định: token có xác suất cao nhất luôn được chọn (tuy nhiên lưu ý rằng nếu hai token có cùng xác suất dự đoán cao nhất, tùy thuộc vào cách xử lý hòa - tiebreaking, bạn có thể không phải lúc nào cũng nhận được cùng một đầu ra với nhiệt độ 0).

Nhiệt độ gần mức tối đa có xu hướng tạo ra đầu ra ngẫu nhiên hơn. Và khi nhiệt độ càng cao, tất cả các token đều có cơ hội được chọn ngang nhau làm token tiếp theo.

Kiểm soát nhiệt độ của Gemini có thể được hiểu theo cách tương tự như hàm softmax được sử dụng trong học máy. Thiết lập nhiệt độ thấp tương ứng với nhiệt độ softmax thấp ($T$), nhấn mạnh vào một lựa chọn ưu tiên duy nhất với độ tin cậy cao. Thiết lập nhiệt độ Gemini cao hơn giống như nhiệt độ softmax cao, chấp nhận phạm vi token rộng hơn xung quanh thiết lập được chọn. Sự không chắc chắn gia tăng này phù hợp với các kịch bản mà ở đó một đầu ra cứng nhắc, chính xác có thể không cần thiết, ví dụ như khi thử nghiệm các đầu ra sáng tạo.

#### Top-K và Top-P
Top-K và Top-P (còn được gọi là nucleus sampling) là hai thiết lập lấy mẫu được sử dụng trong LLM để giới hạn token tiếp theo được dự đoán chỉ đến từ các token có xác suất dự đoán cao nhất. Giống như nhiệt độ, các thiết lập lấy mẫu này kiểm soát tính ngẫu nhiên và tính đa dạng của văn bản được tạo ra.

*   **Lấy mẫu Top-K** lựa chọn top K token có khả năng xảy ra cao nhất từ phân phối dự đoán của mô hình. Top-K càng cao, đầu ra của mô hình càng sáng tạo và đa dạng; Top-K càng thấp, đầu ra của mô hình càng thực tế và ít thay đổi hơn. Top-K bằng 1 tương đương với giải mã tham lam (greedy decoding).
*   **Lấy mẫu Top-P** lựa chọn các token hàng đầu có tổng xác suất tích lũy không vượt quá một giá trị nhất định (P). Giá trị P nằm trong khoảng từ 0 (greedy decoding) đến 1 (tất cả các token trong từ điển của LLM).

Cách tốt nhất để chọn giữa Top-K và Top-P là thử nghiệm với cả hai phương pháp (hoặc cả hai cùng nhau) và xem phương pháp nào tạo ra kết quả bạn đang tìm kiếm.

#### Tổng hợp lại
Việc chọn giữa Top-K, Top-P, nhiệt độ và số lượng token cần tạo phụ thuộc vào ứng dụng cụ thể và kết quả mong muốn, và các thiết lập này đều tác động lẫn nhau. Việc hiểu cách mô hình bạn chọn kết hợp các thiết lập lấy mẫu khác nhau lại với nhau cũng rất quan trọng.

Nếu cả nhiệt độ, Top-K và Top-P đều khả dụng (như trong Vertex Studio), các token đáp ứng cả tiêu chí Top-K và Top-P sẽ là các ứng viên cho token tiếp theo được dự đoán, và sau đó nhiệt độ được áp dụng để lấy mẫu từ các token đã vượt qua tiêu chí Top-K và Top-P đó. Nếu chỉ có Top-K hoặc Top-P khả dụng, hành vi tương tự sẽ diễn ra nhưng chỉ sử dụng một thiết lập Top-K hoặc Top-P duy nhất.

Nếu nhiệt độ không khả dụng, các token đáp ứng tiêu chí Top-K và/hoặc Top-P sẽ được chọn ngẫu nhiên để tạo ra token tiếp theo.

Ở các thiết lập cực đoan của một giá trị cấu hình lấy mẫu, thiết lập lấy mẫu đó có thể triệt tiêu các thiết lập cấu hình khác hoặc trở nên không liên quan.

*   Nếu bạn đặt nhiệt độ thành 0, Top-K và Top-P sẽ trở nên không liên quan – token có xác suất cao nhất sẽ là token tiếp theo được dự đoán. Nếu bạn đặt nhiệt độ cực kỳ cao (trên 1 – thường là hàng chục), nhiệt độ trở nên không liên quan và bất kỳ token nào vượt qua tiêu chí Top-K và/hoặc Top-P sau đó sẽ được lấy mẫu ngẫu nhiên để chọn token dự đoán tiếp theo.
*   Nếu bạn đặt Top-K thành 1, nhiệt độ và Top-P sẽ trở nên không liên quan. Chỉ có một token duy nhất vượt qua tiêu chí Top-K và token đó chính là token tiếp theo được dự đoán. Nếu bạn đặt Top-K cực kỳ cao, ví dụ như bằng kích thước từ điển của LLM, bất kỳ token nào có xác suất khác 0 đều đáp ứng tiêu chí Top-K và không có token nào bị loại bỏ.
*   Nếu bạn đặt Top-P thành 0 (hoặc một giá trị rất nhỏ), hầu hết các triển khai lấy mẫu LLM sau đó sẽ chỉ xem xét token có xác suất cao nhất để đáp ứng tiêu chí Top-P, làm cho nhiệt độ và Top-K trở nên không liên quan. Nếu bạn đặt Top-P thành 1, bất kỳ token nào có xác suất khác 0 sẽ đáp ứng tiêu chí Top-P và không có token nào bị loại bỏ.

**Khởi đầu khuyến nghị:**
- **Thông thường:** Nhiệt độ = `0.2`, Top-P = `0.95`, Top-K = `30` (cho kết quả mạch lạc, sáng tạo vừa phải).
- **Sáng tạo cao:** Nhiệt độ = `0.9`, Top-P = `0.99`, Top-K = `40`.
- **Chính xác/Ít sáng tạo:** Nhiệt độ = `0.1`, Top-P = `0.9`, Top-K = `20`.
- **Nhiệm vụ có một đáp án đúng duy nhất (ví dụ: giải toán):** Nhiệt độ = `0`.

> [!NOTE]
> Với sự tự do lớn hơn (nhiệt độ, Top-K, Top-P cao hơn và nhiều token đầu ra hơn), LLM có thể tạo ra văn bản kém liên quan hơn.

---

## Các kỹ thuật viết prompt (Prompting techniques)
LLM được tinh chỉnh để tuân theo hướng dẫn và được huấn luyện trên lượng dữ liệu khổng lồ để chúng có thể hiểu prompt và tạo ra câu trả lời. Nhưng LLM không hoàn hảo; prompt càng rõ ràng thì LLM càng dễ dự đoán văn bản tiếp theo. Ngoài ra, các kỹ thuật cụ thể tận dụng cách LLM được huấn luyện và cách chúng hoạt động sẽ giúp bạn có được kết quả liên quan từ LLM.

### Prompt chung / Zero-shot (General prompting / zero shot)
Prompt zero-shot là loại prompt đơn giản nhất. Nó chỉ cung cấp mô tả về một nhiệm vụ và một số văn bản để LLM bắt đầu. Đầu vào này có thể là bất cứ thứ gì: một câu hỏi, phần bắt đầu của một câu chuyện hoặc hướng dẫn. Cái tên "zero-shot" có nghĩa là "không có ví dụ nào".

Dưới đây là một ví dụ prompt zero-shot để phân loại các bài đánh giá phim:

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Tên** | 1_1_movie_classification |
| **Mục tiêu** | Phân loại các bài đánh giá phim là tích cực (positive), trung lập (neutral) hoặc tiêu cực (negative). |
| **Mô hình** | gemini-pro |
| **Nhiệt độ** | 0.1 |
| **Giới hạn Token** | 5 |
| **Top-K** | N/A |
| **Top-P** | 1 |
| **Prompt** | Phân loại các bài đánh giá phim thành POSITIVE, NEUTRAL hoặc NEGATIVE.<br>Review: "Her" là một nghiên cứu gây bối rối tiết lộ hướng đi của nhân loại nếu AI được phép tiếp tục phát triển không kiểm soát. Tôi ước có nhiều bộ phim như kiệt tác này hơn.<br>Sentiment: |
| **Đầu ra (Output)** | POSITIVE |

*Bảng 1. Ví dụ về prompt zero-shot*

Định dạng bảng như trên là một cách tuyệt vời để tài liệu hóa các prompt. Các prompt của bạn có thể sẽ trải qua nhiều lần lặp lại trước khi kết thúc trong một codebase, vì vậy việc theo dõi công việc kỹ nghệ gợi ý của bạn một cách có kỷ luật, cấu trúc là rất quan trọng.

Nhiệt độ mô hình nên được đặt ở mức thấp vì không cần sự sáng tạo, và chúng ta sử dụng các giá trị Top-K và Top-P mặc định của gemini-pro để vô hiệu hóa cả hai thiết lập này. Hãy chú ý đến đầu ra được tạo ra. Các từ "disturbing" (gây bối rối) và "masterpiece" (kiệt tác) làm cho việc dự đoán phức tạp hơn một chút vì cả hai từ đều được sử dụng trong cùng một câu.

### One-shot & Few-shot
Khi zero-shot không hiệu quả, bạn có thể cung cấp các minh họa hoặc ví dụ trong prompt, dẫn đến gợi ý "one-shot" và "few-shot".

Khi tạo prompt cho các mô hình AI, việc cung cấp ví dụ sẽ rất hữu ích. Những ví dụ này giúp mô hình hiểu những gì bạn đang yêu cầu. Các ví dụ đặc biệt hữu ích khi bạn muốn hướng mô hình tới một cấu trúc hoặc mẫu đầu ra nhất định.

*   **Prompt One-shot** cung cấp một ví dụ duy nhất (one-shot). Ý tưởng là mô hình có một ví dụ để bắt chước và hoàn thành nhiệm vụ tốt nhất.
*   **Prompt Few-shot** cung cấp nhiều ví dụ (multiple examples) cho mô hình. Cách tiếp cận này chỉ ra một mẫu hình mà mô hình cần tuân theo, giúp tăng khả năng mô hình tuân thủ định dạng mong muốn.

Số lượng ví dụ bạn cần cho few-shot phụ thuộc vào độ phức tạp của nhiệm vụ, chất lượng ví dụ và khả năng của mô hình gen AI bạn sử dụng. Quy tắc chung là bạn nên sử dụng ít nhất từ **3 đến 5 ví dụ** cho few-shot prompting. Tuy nhiên, bạn có thể cần sử dụng nhiều ví dụ hơn cho các nhiệm vụ phức tạp hơn, hoặc ít hơn do giới hạn độ dài đầu vào của mô hình.

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Mục tiêu** | Phân tích các đơn hàng pizza thành định dạng JSON |
| **Mô hình** | gemini-pro |
| **Nhiệt độ** | 0.1 |
| **Giới hạn Token** | 250 |
| **Top-K** | N/A |
| **Top-P** | 1 |
| **Prompt** | Parse a customer's pizza order into valid JSON:<br><br>EXAMPLE:<br>I want a small pizza with cheese, tomato sauce, and pepperoni.<br>JSON Response:<br>```json<br>{<br>  "size": "small",<br>  "type": "normal",<br>  "ingredients": [["cheese", "tomato sauce", "pepperoni"]]<br>}<br>```<br><br>EXAMPLE:<br>Can I get a large pizza with tomato sauce, basil and mozzarella<br>JSON Response:<br>```json<br>{<br>  "size": "large",<br>  "type": "normal",<br>  "ingredients": [["tomato sauce", "basil", "mozzarella"]]<br>}<br>```<br><br>Now, I would like a large pizza, with the first half cheese and mozzarella. And the other tomato sauce, ham and pineapple.<br>JSON Response: |
| **Đầu ra (Output)** | ```json<br>{<br>  "size": "large",<br>  "type": "half-half",<br>  "ingredients": [["cheese", "mozzarella"], ["tomato sauce", "ham", "pineapple"]]<br>}<br>``` |

*Bảng 2. Ví dụ về few-shot prompting*

Khi bạn chọn các ví dụ cho prompt của mình, hãy sử dụng các ví dụ có liên quan đến nhiệm vụ bạn muốn thực hiện. Các ví dụ phải đa dạng, chất lượng cao và được viết tốt. Một lỗi nhỏ cũng có thể làm mô hình bối rối và dẫn đến đầu ra không mong muốn. 

Nếu bạn đang cố gắng tạo ra đầu ra mạnh mẽ với nhiều loại đầu vào khác nhau, điều quan trọng là phải đưa các trường hợp biên (edge cases) vào các ví dụ của bạn.

### Prompt hệ thống, ngữ cảnh và vai trò (System, contextual and role prompting)
Đây là các kỹ thuật được sử dụng để định hướng cách LLM tạo ra văn bản, nhưng chúng tập trung vào các khía cạnh khác nhau:

*   **Prompt hệ thống (System prompting)** thiết lập ngữ cảnh và mục đích tổng thể cho mô hình ngôn ngữ. Nó định nghĩa "bức tranh lớn" về những gì mô hình nên làm, chẳng hạn như dịch ngôn ngữ, phân loại đánh giá, v.v.
*   **Prompt ngữ cảnh (Contextual prompting)** cung cấp các chi tiết cụ thể hoặc thông tin nền tảng liên quan đến cuộc trò chuyện hoặc nhiệm vụ hiện tại. Nó giúp mô hình hiểu các sắc thái của câu hỏi và điều chỉnh câu trả lời cho phù hợp.
*   **Prompt vai trò (Role prompting)** chỉ định một nhân vật hoặc danh tính cụ thể để mô hình ngôn ngữ đóng vai. Điều này giúp mô hình tạo ra các phản hồi nhất quán với vai trò được giao cũng như kiến thức và hành vi liên quan.

Có thể có sự chồng chéo đáng kể giữa prompt hệ thống, ngữ cảnh và vai trò.

| Loại prompt | Mục đích chính |
| :--- | :--- |
| **Prompt hệ thống** | Định nghĩa các khả năng cơ bản và mục đích bao trùm của mô hình. |
| **Prompt ngữ cảnh** | Cung cấp thông tin tức thời, cụ thể theo nhiệm vụ để định hướng phản hồi. Nó mang tính động và cụ thể cho đầu vào hiện tại. |
| **Prompt vai trò** | Định hình phong cách đầu ra và giọng điệu của mô hình, thêm một lớp đặc trưng và cá tính. |

#### Prompt hệ thống (System prompting)
Dưới đây là một ví dụ về prompt hệ thống trong đó chúng ta chỉ định thông tin bổ sung về cách trả về đầu ra:

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Mục tiêu** | Phân loại các bài đánh giá phim thành tích cực, trung lập hoặc tiêu cực. |
| **Mô hình** | gemini-pro |
| **Nhiệt độ** | 1 |
| **Giới hạn Token** | 5 |
| **Top-K** | 40 |
| **Top-P** | 0.8 |
| **Prompt** | Phân loại các bài đánh giá phim là positive, neutral hoặc negative. Chỉ trả về nhãn ở dạng in hoa.<br>Review: "Her" là một nghiên cứu gây bối rối tiết lộ hướng đi của nhân loại nếu AI được phép tiếp tục phát triển không kiểm soát. Nó quá gây bối rối đến mức tôi không thể xem tiếp.<br>Sentiment: |
| **Đầu ra (Output)** | NEGATIVE |

*Bảng 3. Ví dụ về prompt hệ thống*

Prompt hệ thống có thể hữu ích để tạo ra đầu ra đáp ứng các yêu cầu cụ thể. Tên gọi 'prompt hệ thống' thực chất có nghĩa là 'cung cấp một nhiệm vụ bổ sung cho hệ thống'. Ví dụ, bạn có thể sử dụng prompt hệ thống để tạo một đoạn mã tương thích với một ngôn ngữ lập trình cụ thể, hoặc để trả về một cấu trúc nhất định (ví dụ dạng JSON):

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Mục tiêu** | Phân loại đánh giá phim và trả về JSON. |
| **Mô hình** | gemini-pro |
| **Nhiệt độ** | 1 |
| **Giới hạn Token** | 1024 |
| **Top-K** | 40 |
| **Top-P** | 0.8 |
| **Prompt** | Phân loại các bài đánh giá phim là positive, neutral hoặc negative. Trả về JSON hợp lệ theo schema sau:<br>MOVIE:<br>{ "sentiment": String "POSITIVE" \| "NEGATIVE" \| "NEUTRAL", "name": String }<br>MOVIE REVIEWS:<br>{ "movie_reviews": [MOVIE] }<br>JSON Response: |
| **Đầu ra (Output)** | ```json<br>{<br>  "movie_reviews": [<br>    {<br>      "sentiment": "NEGATIVE",<br>      "name": "Her"<br>    }<br>  ]<br>}<br>``` |

*Bảng 4. Ví dụ về prompt hệ thống định dạng JSON*

Việc yêu cầu định dạng JSON giúp định hình cấu trúc dữ liệu đầu ra rõ ràng và hạn chế hiện tượng ảo tưởng (hallucinations) của mô hình. Prompt hệ thống cũng rất hữu ích cho các khía cạnh an toàn và kiểm duyệt nội dung độc hại (ví dụ: thêm dòng chữ *"Bạn nên trả lời một cách tôn trọng"* vào prompt).

#### Prompt vai trò (Role prompting)
Đây là kỹ thuật gán một vai trò cụ thể cho mô hình (ví dụ: biên tập viên sách, giáo viên mầm non, diễn giả truyền cảm hứng, hướng dẫn viên du lịch).

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Mục tiêu** | Đóng vai làm hướng dẫn viên du lịch và đưa ra 3 gợi ý du lịch. |
| **Mô hình** | gemini-pro |
| **Prompt** | Tôi muốn bạn đóng vai một hướng dẫn viên du lịch. Tôi sẽ viết cho bạn về địa điểm của tôi và bạn sẽ gợi ý 3 địa điểm tham quan gần tôi.<br>Yêu cầu của tôi: "Tôi đang ở Amsterdam và tôi chỉ muốn tham quan các bảo tàng."<br>Travel Suggestions: |
| **Đầu ra (Output)** | 1. **Bảo tàng Rijksmuseum:** Bảo tàng nổi tiếng thế giới, được biết đến với các kiệt tác Hà Lan như "The Night Watch" của Rembrandt...<br>2. **Bảo tàng Van Gogh:** Đắm chìm trong các tác phẩm quyến rũ của Vincent van Gogh...<br>3. **Bảo tàng Stedelijk Amsterdam:** Khám phá nghệ thuật hiện đại và đương đại... |

*Bảng 5. Ví dụ về prompt vai trò*

Bạn có thể thay đổi phong cách phản hồi bằng cách yêu cầu các giọng điệu khác nhau: *Đối đầu (Confrontational), Mô tả (Descriptive), Trực tiếp (Direct), Trang trọng (Formal), Hài hước (Humorous), Có sức ảnh hưởng (Influential), Thân mật (Informal), Truyền cảm hứng (Inspirational), Thuyết phục (Persuasive).*

#### Prompt ngữ cảnh (Contextual prompting)
Bằng cách cung cấp ngữ cảnh, bạn đảm bảo rằng các tương tác AI diễn ra liền mạch và hiệu quả nhất có thể.

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Mục tiêu** | Gợi ý các bài viết cho blog về game retro. |
| **Mô hình** | gemini-pro |
| **Prompt** | Ngữ cảnh: Bạn đang viết bài cho một blog về trò chơi điện tử thùng retro thập niên 80.<br>Hãy gợi ý 3 chủ đề để viết bài kèm theo một vài dòng mô tả nội dung của bài viết đó. |
| **Đầu ra (Output)** | 1. **Sự tiến hóa của thiết kế thùng máy game thùng:** Khám phá sự tiến hóa của các thiết kế tủ game thùng từ gỗ và kim loại thập niên 70 đến các thiết kế đèn neon bóng bẩy thập niên 80...<br>2. **Ký ức khó quên: Các tựa game thùng biểu tượng thập niên 80...**<br>3. **Sự trỗi dậy và hồi sinh của nghệ thuật Pixel...** |

*Bảng 7. Ví dụ về prompt ngữ cảnh*

---

### Prompt lùi lại một bước (Step-back prompting)
Step-back prompting là một kỹ thuật nhằm cải thiện hiệu suất bằng cách nhắc nhở LLM trước tiên hãy xem xét một câu hỏi tổng quát liên quan đến nhiệm vụ cụ thể hiện tại, sau đó đưa câu trả lời của câu hỏi tổng quát đó vào một prompt tiếp theo cho nhiệm vụ cụ thể. Bước "lùi lại" này cho phép LLM kích hoạt kiến thức nền tảng và các quy trình lập luận liên quan trước khi cố gắng giải quyết vấn đề cụ thể.

Bằng cách xem xét các nguyên lý rộng hơn và nền tảng, LLM có thể tạo ra các phản hồi chính xác và sâu sắc hơn. Nó giúp giảm thiểu các thành kiến định kiến trong phản hồi của LLM.

*   **Prompt truyền thống:** *"Viết một đoạn cốt truyện cho một màn chơi trong trò chơi bắn súng góc nhìn thứ nhất (FPS) đầy thử thách và hấp dẫn."* 
    *   *Kết quả:* Thường chung chung và ngẫu nhiên.
*   **Prompt lùi lại một bước (Step-back):**
    1.  **Bước 1 (Lùi lại):** *"Dựa trên các trò chơi hành động bắn súng góc nhìn thứ nhất phổ biến, 5 bối cảnh hư cấu chính nào góp phần tạo nên cốt truyện màn chơi đầy thử thách và hấp dẫn?"*
    2.  **Bước 2 (Áp dụng):** Sử dụng 5 bối cảnh đó làm ngữ cảnh đầu vào và yêu cầu mô hình viết cốt truyện chi tiết. Đầu ra sẽ phong phú và mạch lạc hơn rất nhiều.

---

### Chuỗi suy nghĩ (Chain of Thought - CoT)
Gợi ý Chuỗi suy nghĩ (CoT) là một kỹ thuật cải thiện khả năng lập luận của LLM bằng cách tạo ra các **bước lập luận trung gian**. Điều này giúp LLM tạo ra các câu trả lời chính xác hơn. Bạn có thể kết hợp nó với few-shot để có kết quả tốt hơn cho các nhiệm vụ phức tạp.

CoT có rất nhiều ưu điểm: tốn ít công sức nhưng rất hiệu quả, hoạt động tốt với các LLM có sẵn (không cần tinh chỉnh), cung cấp khả năng giải thích (interpretability) giúp bạn dễ dàng xác định xem mô hình có bị lỗi lập luận ở bước nào không. Nhược điểm duy nhất là phản hồi chứa các bước lập luận nên tốn nhiều token hơn, dẫn đến chi phí cao hơn và thời gian phản hồi lâu hơn.

*   **Không dùng CoT:**
    *   *Prompt:* Khi tôi 3 tuổi, bạn đời của tôi gấp 3 lần tuổi tôi. Bây giờ tôi 20 tuổi. Bạn đời của tôi bao nhiêu tuổi?
    *   *Đầu ra:* 63 tuổi (Sai).
*   **Có dùng CoT (Thêm câu thần chú "Let's think step by step"):**
    *   *Prompt:* Khi tôi 3 tuổi, bạn đời của tôi gấp 3 lần tuổi tôi. Bây giờ tôi 20 tuổi. Bạn đời của tôi bao nhiêu tuổi? Hãy suy nghĩ từng bước một.
    *   *Đầu ra:* 
        1. Giả sử tuổi hiện tại của tôi là "x".
        2. Khi tôi 3 tuổi, tuổi bạn đời của tôi gấp 3 lần, tức là $3 \times 3 = 9$ tuổi.
        3. Khoảng cách tuổi giữa tôi và bạn đời là $9 - 3 = 6$ tuổi.
        4. Hiện tại tôi 20 tuổi, vậy tuổi của bạn đời tôi là $20 + 6 = 26$ tuổi.
        => Đáp án: 26 tuổi (Đúng).

---

### Tính nhất quán tự thân (Self-consistency)
Trong khi CoT sử dụng một chiến lược "giải mã tham lam" (greedy decoding) duy nhất, tính nhất quán tự thân (Self-consistency) kết hợp việc lấy mẫu và bỏ phiếu theo số đông (majority voting) để tạo ra nhiều đường dẫn lập luận đa dạng và chọn câu trả lời nhất quán nhất.

**Các bước thực hiện:**
1.  Cung cấp cùng một prompt cho LLM nhiều lần với nhiệt độ (temperature) cao để khuyến khích mô hình tạo ra các hướng lập luận khác nhau.
2.  Trích xuất câu trả lời từ mỗi phản hồi được tạo ra.
3.  Chọn câu trả lời xuất hiện nhiều nhất làm kết quả cuối cùng.

Kỹ thuật này giúp cải thiện đáng kể độ chính xác nhưng lại tốn chi phí gọi API cao hơn do phải chạy nhiều lần.

---

### Cây suy nghĩ (Tree of Thoughts - ToT)
Tree of Thoughts (ToT) tổng quát hóa khái niệm CoT bằng cách cho phép LLM khám phá nhiều đường dẫn lập luận khác nhau cùng một lúc, thay vì chỉ đi theo một chuỗi lập luận tuyến tính duy nhất. Mô hình duy trì một cây suy nghĩ, trong đó mỗi nút đại diện cho một bước lập luận trung gian và mô hình có thể tự đánh giá, quay lui (backtrack) hoặc rẽ nhánh để tìm ra giải pháp tối ưu.

---

### ReAct (Lý giải & Hành động - reason & act)
Gợi ý ReAct là một mô hình kết hợp giữa khả năng lý giải (reasoning) và hành động (acting). Nó cho phép LLM giải quyết các nhiệm vụ phức tạp bằng cách thực hiện các hành động cụ thể như tìm kiếm web, chạy trình thông dịch mã, tương tác với API bên ngoài, v.v. ReAct là bước đi đầu tiên hướng tới việc xây dựng các tác nhân AI (AI agents).

ReAct hoạt động theo một vòng lặp: **Suy nghĩ (Thought) -> Hành động (Action) -> Quan sát (Observation)**.

Dưới đây là một ví dụ sử dụng thư viện LangChain trong Python để tạo một tác nhân ReAct:

```python
from langchain.agents import load_tools
from langchain.agents import initialize_agent
from langchain.agents import AgentType
from langchain.llms import VertexAI

prompt = "Các thành viên trong ban nhạc Metallica có tổng cộng bao nhiêu người con?"
llm = VertexAI(temperature=0.1)
tools = load_tools(["serpapi"], llm=llm)

agent = initialize_agent(
    tools, 
    llm, 
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION, 
    verbose=True
)
agent.run(prompt)
```
*Đoạn code trên sẽ giúp tác nhân tự động tìm kiếm thông tin về số con của từng thành viên Metallica (James Hetfield, Lars Ulrich, Kirk Hammett, Robert Trujillo), sau đó cộng tổng lại để đưa ra câu trả lời chính xác.*

---

### Kỹ nghệ gợi ý tự động (Automatic Prompt Engineering)
Việc viết prompt thủ công đôi khi rất mất thời gian. Kỹ nghệ gợi ý tự động (APE) sử dụng chính mô hình ngôn ngữ để tự động tạo ra và đánh giá các biến thể prompt khác nhau nhằm tìm ra prompt tối ưu nhất cho một nhiệm vụ cụ thể.

**Quy trình:**
1.  **Tạo các biến thể:** Yêu cầu mô hình tạo ra 10 biến thể khác nhau có cùng ngữ nghĩa của một prompt gốc.
2.  **Đánh giá:** Chạy các prompt này trên tập dữ liệu kiểm thử và chấm điểm các kết quả đầu ra bằng các chỉ số như BLEU hoặc ROUGE.
3.  **Lựa chọn:** Chọn prompt có điểm đánh giá cao nhất để đưa vào ứng dụng thực tế.

---

### Gợi ý mã nguồn (Code prompting)
Gemini có khả năng hỗ trợ đắc lực cho các lập trình viên thông qua các nhiệm vụ liên quan đến mã nguồn.

#### Viết code
Bạn có thể yêu cầu mô hình viết các kịch bản tự động hóa. Ví dụ viết script Bash để đổi tên hàng loạt file trong một thư mục bằng cách thêm tiền tố "draft_":

```bash
#!/bin/bash
echo "Nhập tên thư mục: "
read folder_name
if [ ! -d "$folder_name" ]; then
  echo "Thư mục không tồn tại."
  exit 1
fi
files=( "$folder_name"/* )
for file in "${files[@]}"; do
  new_file_name="draft_$(basename "$file")"
  mv "$file" "$new_file_name"
done
echo "Đổi tên file thành công!"
```

#### Giải thích code
Đưa mã nguồn cho mô hình và yêu cầu nó giải thích chi tiết từng dòng lệnh hoặc luồng xử lý của chương trình.

#### Dịch code
Mô hình có thể dịch mã nguồn từ ngôn ngữ này sang ngôn ngữ khác một cách dễ dàng, ví dụ dịch script Bash ở trên sang Python bằng thư viện `os` và `shutil`.

#### Sửa lỗi và đánh giá code
Đưa mã nguồn bị lỗi cùng thông báo lỗi (Traceback) cho mô hình để nó phân tích nguyên nhân và đề xuất phiên bản sửa lỗi tối ưu nhất.

---

### Gợi ý đa phương thức (Multimodal prompting)
Các mô hình thế hệ mới không chỉ hiểu văn bản mà còn chấp nhận đầu vào là sự kết hợp của hình ảnh, âm thanh, mã nguồn hoặc video để thực hiện các yêu cầu phức tạp.

---

## Thực tiễn tốt nhất (Best Practices)

1.  **Cung cấp ví dụ:** Luôn đưa các ví dụ (one-shot/few-shot) vào prompt để định hình định dạng và phong cách phản hồi mong muốn.
2.  **Thiết kế đơn giản:** Prompt nên ngắn gọn, rõ ràng, tránh sử dụng các cấu trúc câu quá phức tạp hoặc đưa thông tin không cần thiết.
3.  **Cụ thể về đầu ra:** Hãy mô tả chi tiết độ dài, định dạng, phong cách đầu ra mong muốn thay vì yêu cầu chung chung.
4.  **Ưu tiên hướng dẫn hơn ràng buộc:** Tập trung nói cho mô hình biết **nên làm gì** thay vì chỉ liệt kê danh sách những thứ **không được làm**.
5.  **Kiểm soát độ dài token:** Đặt cấu hình `max_output_tokens` phù hợp để tránh lãng phí chi phí.
6.  **Sử dụng biến trong prompt:** Sử dụng các thẻ giữ chỗ như `{variable}` để tái sử dụng prompt một cách linh hoạt trong mã nguồn ứng dụng.
7.  **Trộn lẫn các lớp phân loại:** Khi viết prompt few-shot cho nhiệm vụ phân loại, hãy đảm bảo thứ tự các lớp phân loại trong ví dụ được xáo trộn ngẫu nhiên để tránh mô hình bị thiên lệch (overfitting).
8.  **Tài liệu hóa các lần thử nghiệm:** Lưu trữ và theo dõi các phiên bản prompt, các tham số cấu hình (nhiệt độ, Top-K, Top-P) và kết quả tương ứng để liên tục tối ưu hóa.

---

## Tóm tắt
Tài liệu này đã bao quát các kỹ thuật viết prompt cốt lõi từ cơ bản đến nâng cao bao gồm Zero-shot, Few-shot, Prompt hệ thống/ngữ cảnh/vai trò, Step-back prompting, CoT, Self-consistency, ToT, ReAct, cùng các thực tiễn tốt nhất để tối ưu hóa hiệu năng và chi phí khi làm việc với các mô hình ngôn ngữ lớn (LLM).

---

## Ghi chú cuối trang (Endnotes)
1. Google, 2023, Gemini by Google. Available at: https://gemini.google.com.
2. Google, 2024, Gemini for Google Workspace Prompt Guide.
3. Google Cloud, 2023, Introduction to Prompting.
4. Google Cloud, 2023, Text Model Request Body: Top-P & top-K sampling methods.
5. Wei, J., et al., 2023, Zero Shot - Fine Tuned language models are zero shot learners.
6. Google Cloud, 2023, Google Cloud Model Garden.
7. Brown, T., et al., 2023, Few Shot - Language Models are Few Shot learners.
8. Zheng, L., et al., 2023, Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models.
9. Wei, J., et al., 2023, Chain of Thought Prompting.
10. Google Cloud Platform, 2023, Chain of Thought and React.
11. Wang, X., et al., 2023, Self Consistency Improves Chain of Thought reasoning in language models.
12. Yao, S., et al., 2023, Tree of Thoughts: Deliberate Problem Solving with Large Language Models.
13. Yao, S., et al., 2023, ReAct: Synergizing Reasoning and Acting in Language Models.
14. Google Cloud Platform, 2023, Advance Prompting: Chain of Thought and React.
15. Zhou, C., et al., 2023, Automatic Prompt Engineering - Large Language Models are Human-Level Prompt Engineers.
