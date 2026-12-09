# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | AI soạn sẵn câu trả lời có trích quy chế để cán bộ học vụ duyệt rồi gửi, cho cán bộ học vụ và sinh viên năm nhất | Sinh viên mới nhận câu trả lời đúng, có nguồn, nhanh hơn; cán bộ bớt thời gian tự soạn | Ta tin rằng bản nháp kèm trích dẫn quy chế cho cán bộ học vụ sẽ rút ngắn thời gian phản hồi sinh viên mới mà không làm giảm độ đúng, vì phần lớn thời gian của cán bộ là tra lại văn bản | Tỷ lệ bản nháp được chấp nhận không sửa nội dung ≥ 60% và thời gian phản hồi p90 ≤ 3 phút, trước ngày 90 |
| 2 | AI tự trả lời nhóm câu hỏi lặp lại (lịch học, đăng ký học phần, hạn nộp học phí, thủ tục giấy tờ), cho sinh viên năm nhất | Sinh viên tự giải quyết câu hỏi thường gặp ngoài giờ hành chính, không phải chờ cán bộ | Ta tin rằng câu hỏi lặp lại chiếm phần lớn lượt hỏi đầu năm, nên AI tự trả lời đúng nhóm này cho sinh viên năm nhất sẽ tăng số yêu cầu được giải quyết mỗi tuần | AI tự trả lời ≥ 40% câu hỏi trong phạm vi, đúng và có nguồn hợp lệ ≥ 95% trên mẫu kiểm hằng tuần, trước ngày 90 |
| 3 | AI nhận biết câu hỏi ngoài phạm vi hoặc nhạy cảm (bảo lưu, miễn giảm, kỷ luật) và chuyển cán bộ kèm tóm tắt, cho sinh viên có vấn đề phức tạp | Không có câu trả lời sai ở ca ảnh hưởng quyền lợi sinh viên; cán bộ nhận ca đã tóm tắt sẵn | Ta tin rằng chuyển đúng ca khó sang cán bộ sẽ giữ được niềm tin của sinh viên và phòng học vụ khi AI bắt đầu tự trả lời | Bắt đúng ≥ 90% ca cần chuyển trên 100 ca ngoài phạm vi của bộ đề, và 0 ca nhạy cảm bị AI tự trả lời trong 300 lượt chạy thử, trước ngày 60 |
| 4 | Gom quy chế, thông báo, biểu mẫu vào một kho có phiên bản và ngày hiệu lực, cho đội sản phẩm và cán bộ học vụ | AI chỉ trích văn bản còn hiệu lực; khi quy định đổi thì cập nhật một chỗ | Ta tin rằng kho tài liệu có ngày hiệu lực và người phụ trách sẽ loại lỗi trả lời theo quy định cũ, lỗi nặng nhất của trợ lý học vụ | 100% tài liệu trong phạm vi có ngày hiệu lực và người phụ trách, và 0 câu trả lời trích văn bản hết hiệu lực trên 200 câu bộ đề, trước ngày 30 |
| 5 | Xây bộ đề ban đầu 200 câu hỏi học vụ có đáp án và nguồn, cho đội sản phẩm và người chấm | Đo được tỷ lệ đúng trước khi cho sinh viên dùng, có căn cứ cho cổng lên mức | Ta tin rằng bộ đề lấy từ câu hỏi thật của sinh viên, chia theo nhóm chủ đề và có câu ngoài phạm vi, sẽ cho phép đo độ đúng đáng tin trước khi bật cho sinh viên | Đủ 200 câu phủ ≥ 5 nhóm chủ đề (≥ 20 câu mỗi nhóm, gồm ≥ 30 câu ngoài phạm vi), 2 người chấm độc lập khớp ≥ 90%, trước ngày 30 |
| 6 | Lập bộ bằng chứng từ đợt chạy thử nội bộ (kết quả đánh giá, danh sách lỗi, danh sách rủi ro), cho phòng học vụ và người duyệt cổng | Có bằng chứng bằng số để quyết định lên mức tự động và báo cáo lãnh đạo | Ta tin rằng chạy thử với một nhóm sinh viên thật và ghi lỗi theo mã ca sẽ lộ ra lỗi bộ đề chưa có, giúp sửa trước khi mở rộng | Báo cáo chạy thử ≥ 300 lượt hỏi của ≥ 30 sinh viên, lỗi chia ≥ 3 nhóm có mã ca, mỗi rủi ro có người phụ trách, trước ngày 60 |
| 7 | Phân loại rủi ro hệ thống, xác nhận quyền dùng tài liệu và quy trình xử lý dữ liệu cá nhân sinh viên, cho phòng học vụ và đội sản phẩm | Đủ điều kiện pháp lý để lên Mức 2; sinh viên biết đang trò chuyện với AI | Ta tin rằng hoàn tất phân loại rủi ro và quy trình dữ liệu cá nhân trước Mức 2 sẽ tránh phải dừng hệ thống giữa năm học vì vi phạm | Biên bản phân loại rủi ro được phòng học vụ ký, 100% phiên hội thoại có câu thông báo AI, 0 câu trả lời lộ dữ liệu cá nhân trên 300 ca kiểm (lỗi thật < 1%), trước ngày 60 |
| 8 | Kiểm chứng nhu cầu và giá trị thời gian tiết kiệm (bù cho việc chưa có CS9), cho đội sản phẩm | Có số thật để tính giá trị mỗi việc ở NV3 thay cho ước lượng | Ta tin rằng sinh viên mới thường phải chờ lâu khi hỏi học vụ và bản nháp AI tiết kiệm cho cán bộ đáng kể thời gian mỗi câu, đủ để sản phẩm đáng làm | Phỏng vấn ≥ 4 trên 5 sinh viên xác nhận từng chờ trả lời học vụ quá 1 ngày, và bấm giờ 100 câu cho thấy cán bộ tiết kiệm ≥ 3 phút mỗi câu, trước ngày 30 |
| 9 | Trả lời câu hỏi chung về đời sống và kỹ năng học đại học (không dựa trên quy chế trường), cho sinh viên năm nhất | Sinh viên dùng trợ lý thường xuyên hơn ngoài mùa học vụ | Ta tin rằng thêm câu hỏi chung sẽ giữ sinh viên quay lại trợ lý giữa kỳ | ≥ 30% sinh viên đã dùng quay lại ít nhất 1 lần mỗi tuần trong tuần 9 đến 12, trước ngày 90 |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | | |
| 2 | | | | | | | | | | | |
| 3 | | | | | | | | | | | |
| 4 | | | | | | | | | | | |
| 5 | | | | | | | | | | | |
| 6 | | | | | | | | | | | |
| 7 | | | | | | | | | | | |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: <!-- Điền: 1–2 câu, dẫn về hệ số nào -->
