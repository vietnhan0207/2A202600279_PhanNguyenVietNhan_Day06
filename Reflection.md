# Individual reflection — Phan Nguyễn Việt Nhân (2A202600279)

## 1. Role
Demo happy path + retrieval experience + value demonstration. Phụ trách cho thấy lúc người dùng hỏi thì hệ thống xử lý ra sao và vì sao câu trả lời đáng tin.

## 2. Đóng góp cụ thể
- Chuẩn bị và trình bày phần demo happy path với tình huống sinh viên hỏi “Làm sao để đăng ký học vượt?”.
- Giải thích pipeline xử lý từ câu hỏi đầu vào đến bước mã hóa vector, truy xuất dữ liệu trong `chroma_db`, lấy ra các đoạn luật phù hợp nhất.
- Nhấn mạnh điểm mạnh của output là câu trả lời có thể mở phần “Nguồn tham khảo” để xem rõ trang, điều khoản, và chứng minh AI không bịa.
- Hỗ trợ nhóm làm rõ trải nghiệm end-user: không chỉ có câu trả lời nhanh mà còn có khả năng tự kiểm chứng.

## 3. SPEC mạnh/yếu
- Mạnh nhất: retrieval + citation giúp sản phẩm khác biệt với chatbot FAQ thông thường vì có căn cứ tham chiếu rõ ràng.
- Yếu nhất: phần demo hiện mới tập trung một số happy path tiêu biểu, chưa phủ rộng nhiều kiểu câu hỏi phức tạp hoặc câu hỏi mơ hồ.

## 4. Đóng góp khác
- Hỗ trợ nhóm diễn đạt phần kỹ thuật của RAG theo ngôn ngữ dễ hiểu để người nghe không chuyên vẫn nắm được.
- Góp phần kết nối giữa trải nghiệm demo và business value: người dùng hỏi nhanh hơn, bộ phận đào tạo đỡ phải trả lời lặp lại.

## 5. Điều học được
Trước đây tôi nghĩ retrieval chỉ là phần kỹ thuật ở backend. Sau project này tôi hiểu retrieval thực ra ảnh hưởng trực tiếp đến UX. Nếu truy xuất đúng, câu trả lời vừa nhanh vừa đáng tin. Nếu truy xuất sai, trải nghiệm người dùng sụp đổ ngay cả khi mô hình viết rất trôi chảy.

## 6. Nếu làm lại
Tôi sẽ chuẩn bị nhiều demo path hơn, gồm cả câu hỏi mơ hồ, câu hỏi đa ý và câu hỏi ngoài phạm vi. Làm vậy sẽ cho thấy hệ thống không chỉ chạy đẹp ở 1 case mẫu mà còn đứng vững ở nhiều tình huống thực tế hơn.

## 7. AI giúp gì / AI sai gì
- **Giúp:** AI hỗ trợ viết nháp demo script, gợi ý cách giải thích retrieval/citation theo kiểu dễ hiểu hơn cho ban giám khảo.
- **Sai/mislead:** AI đôi lúc mô tả retrieval quá “mượt”, che đi thực tế rằng chất lượng còn phụ thuộc dữ liệu chunking và cách chọn top-k. Nếu tin hoàn toàn vào mô tả đó thì dễ chủ quan.