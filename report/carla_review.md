# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- **Hiện trạng:** Xe buýt chắn ngang đường, một người đi bộ băng qua trước xe. Bầu trời tối nhưng mặt đường còn sáng, hiệu ứng mưa chưa rõ, mật độ giao thông thấp.
- **Nhận xét nhãn:** Đúng class bus và person. Box người và box xe buýt khá sát. Mask tương đối chính xác, chưa phát hiện thiếu nhãn.
- **Cần cải thiện kịch bản:** Tăng cường độ mưa, giảm ánh sáng, điều chỉnh vị trí xe buýt và bổ sung tình huống người đi bộ bị che khuất một phần.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- **Hiện trạng:** Cảnh ban đêm, mặt đường ướt có phản chiếu ánh đèn. Xe buýt chắn ngang đường, bánh sau nằm trên vỉa hè, một phần thân xe bị tán cây che khuất. Người đi bộ xuất hiện gần đầu xe buýt. Mật độ giao thông thấp.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Bounding box khá sát vật thể, mask xe buýt xử lý tương đối tốt vùng bị tán cây che khuất. Chưa phát hiện thiếu nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Điều chỉnh vị trí xe buýt để tránh lấn vỉa hè, tăng cường độ mưa, bổ sung phương tiện và thay đổi vị trí người đi bộ để tạo nhiều mức độ che khuất.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- **Hiện trạng:** Xe buýt chắn ngang đường tại khu vực đô thị, người đi bộ xuất hiện gần vạch phân làn giữa đường. Ánh sáng khá rõ dù trời tối, hiệu ứng mưa chưa nổi bật.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Box và mask người khá sát cơ thể, box xe buýt bao phủ cả gương chiếu hậu. Chưa phát hiện thiếu nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Tăng lượng mưa, giảm ánh sáng môi trường, bổ sung phương tiện tại giao lộ và thay đổi hướng di chuyển của người đi bộ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- **Hiện trạng:** Xe buýt nằm chắn ngang đường, một phần đuôi xe bị thân cây che khuất. Người đi bộ đứng gần vỉa hè, phía xa bên phải có một ô tô. Mặt đường có phản chiếu ánh sáng.
- **Nhận xét nhãn:** Nhận diện đúng ba đối tượng thuộc class `bus`, `person` và `car`. Mask xe buýt xử lý khá tốt vùng bị cây che khuất. Box ô tô ở xa tương đối sát.
- **Cần cải thiện kịch bản:** Điều chỉnh vị trí xe buýt tránh lấn vỉa hè, bổ sung người đi bộ xuất hiện từ vùng khuất sau cây hoặc xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- **Hiện trạng:** Xe buýt chiếm phần lớn khung hình, chắn ngang đường và có dấu hiệu lấn vỉa hè. Người đi bộ xuất hiện giữa đường. Có phương tiện khác bị che khuất phía sau xe buýt.
- **Nhận xét nhãn:** Box và mask `bus`, `person` tương đối chính xác. Có vùng nhãn `car` rất mỏng dưới gầm xe buýt, khó xác minh bằng mắt do mức độ che khuất lớn.
- **Cần cải thiện kịch bản:** Kiểm soát vị trí đặt xe buýt, đa dạng khoảng cách camera và bổ sung các mức độ che khuất khác nhau cho phương tiện phía sau.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- **Hiện trạng:** Xe buýt chắn ngang đường tại khu dân cư, người đi bộ xuất hiện gần bánh trước của xe. Ánh sáng tương đối yếu, mặt đường ít phản chiếu, không có nhiều phương tiện khác.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Box người bám sát cơ thể, mask xe buýt phù hợp với hình dạng quan sát được. Chưa phát hiện lỗi nhãn đáng kể.
- **Cần cải thiện kịch bản:** Tăng hiệu ứng mưa và độ ướt mặt đường, bổ sung xe lưu thông và đa dạng vị trí người đi bộ so với xe buýt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- **Hiện trạng:** Xe buýt chắn ngang đường, bánh sau nằm sát vỉa hè. Có một ô tô bên trái và một người đi bộ giữa đường. Mặt đường có phản chiếu ánh đèn đỏ.
- **Nhận xét nhãn:** Các nhãn `bus`, `person` và ô tô bên trái khá chính xác. Có thêm nhãn `car` rất nhỏ dưới gầm xe buýt, khó xác minh do bị che khuất gần như hoàn toàn.
- **Cần cải thiện kịch bản:** Bổ sung các phương tiện bị che khuất một phần với nhiều mức visibility, tăng mật độ giao thông và điều chỉnh vị trí xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- **Hiện trạng:** Bối cảnh trong đường hầm, xe buýt chắn ngang các làn đường. Mặt đường ướt phản chiếu ánh sáng mạnh, người đi bộ xuất hiện gần đuôi xe.
- **Nhận xét nhãn:** Box và mask `bus`, `person` tương đối chính xác. Có vùng nhãn `car` rất nhỏ gần gầm xe buýt, cần kiểm tra thêm do khó nhận diện trên ảnh gốc.
- **Cần cải thiện kịch bản:** Đa dạng cường độ chiếu sáng trong đường hầm, bổ sung tình huống chói đèn, thay đổi vị trí người đi bộ và phương tiện.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- **Hiện trạng:** Xe buýt chắn ngang đường gần khu nhà cao tầng, đầu xe hướng về vỉa hè. Người đi bộ xuất hiện gần bánh trước. Ánh sáng khá mạnh, hiệu ứng mưa chưa rõ.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Box người khá sát, box xe buýt bao phủ cả gương chiếu hậu. Không phát hiện thiếu nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Giảm ánh sáng môi trường, tăng hiệu ứng mưa, bổ sung phương tiện và thay đổi góc đặt xe buýt để tăng tính thực tế.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- **Hiện trạng:** Xe buýt chắn ngang đoạn đường cong, đầu xe nằm sát khu vực thảm cỏ. Người đi bộ xuất hiện gần bánh sau xe buýt. Cảnh tối, mật độ giao thông thấp.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Box và mask tương đối sát vật thể, chưa phát hiện lỗi phân lớp hoặc thiếu nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Đặt xe buýt phù hợp với hướng cong của đường, bổ sung người đi bộ xuất hiện tại điểm khuất và phương tiện di chuyển ngược chiều.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- **Hiện trạng:** Xe buýt chắn ngang đường tại khu dân cư có tường gạch và cây xanh. Người đi bộ xuất hiện gần giữa đường. Mặt đường có phản chiếu ánh sáng nhưng chưa thấy rõ mưa.
- **Nhận xét nhãn:** Nhãn `bus` và `person` chính xác về class. Box và mask bám tương đối sát vật thể. Người đi bộ gần như nhìn thấy toàn bộ cơ thể.
- **Cần cải thiện kịch bản:** Tăng cường độ mưa, bổ sung người đi bộ ở xa và tạo tình huống người bị xe buýt che khuất một phần.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- **Hiện trạng:** Xe buýt chắn ngang đường tại khu vực có nhiều tòa nhà cao tầng. Người đi bộ xuất hiện gần bánh sau xe buýt. Mặt đường khá sáng và ít phương tiện lưu thông.
- **Nhận xét nhãn:** Box và mask `bus`, `person` tương đối chính xác. Hai đối tượng chồng lấn trong ảnh nhưng vẫn được phân biệt rõ bằng mask.
- **Cần cải thiện kịch bản:** Tăng mật độ phương tiện đô thị, thay đổi khoảng cách camera, bổ sung người đi bộ có kích thước và ngoại hình khác nhau.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- **Hiện trạng:** Xe buýt chắn ngang đường, đầu xe nằm rất gần tường. Ánh đèn tạo vùng sáng mạnh trên tường và mặt đường. Người đi bộ có độ tương phản thấp, có phương tiện bị che khuất phía sau xe buýt.
- **Nhận xét nhãn:** Nhãn `bus` và `person` tương đối chính xác. Nhãn `car` phía sau xe buýt chỉ thể hiện qua một số vùng nhỏ, khó xác minh hình dạng đầy đủ do che khuất lớn.
- **Cần cải thiện kịch bản:** Điều chỉnh vị trí xe buýt tránh sát tường, đa dạng hướng chiếu sáng và bổ sung các mức độ che khuất của phương tiện.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- **Hiện trạng:** Xe buýt chắn ngang đường, người đi bộ xuất hiện phía trước thân xe. Có một ô tô màu đỏ phía bên phải bị cắt bởi biên ảnh. Bối cảnh ban đêm có ánh sáng đèn đường.
- **Nhận xét nhãn:** Đúng class `bus`, `person` và `car`. Box ô tô được giới hạn tại biên ảnh, box người và xe buýt tương đối sát. Chưa phát hiện thiếu nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Bổ sung nhiều phương tiện đi qua giao lộ, đa dạng trường hợp vật thể bị cắt bởi biên ảnh và tăng hiệu ứng mưa ban đêm.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- **Hiện trạng:** Xe buýt chắn ngang đường, bánh sau nằm trên khu vực vỉa hè, đầu xe gần tường. Người đi bộ xuất hiện gần bánh trước. Mặt đường ướt và có phản chiếu ánh sáng.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Box và mask tương đối sát vật thể, chưa phát hiện thiếu nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Điều chỉnh vị trí xe buýt tránh lấn vỉa hè và sát tường, bổ sung phương tiện và người đi bộ bị che khuất.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- **Hiện trạng:** Xe buýt chắn ngang đường tại khu dân cư. Có hai người đi bộ, một người gần bánh trước xe buýt và một người trên vỉa hè. Mặt đường có phản chiếu ánh sáng.
- **Nhận xét nhãn:** Gán đúng một `bus` và hai `person`. Box và mask phân biệt rõ từng người, không phát hiện nhãn bị gộp hoặc bỏ sót rõ ràng.
- **Cần cải thiện kịch bản:** Bổ sung nhóm người đi bộ có vị trí chồng lấn, đa dạng hướng di chuyển, ngoại hình và kích thước đối tượng.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- **Hiện trạng:** Xe buýt chiếm phần lớn khung hình và chắn ngang nhiều làn đường. Người đi bộ xuất hiện gần bánh sau. Mặt đường khá sáng dù bầu trời tối.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Box và mask bám tương đối sát vật thể. Người đi bộ gần như nhìn thấy toàn bộ cơ thể.
- **Cần cải thiện kịch bản:** Tăng cường độ mưa, giảm ánh sáng môi trường, thay đổi khoảng cách xe buýt và tạo tình huống người đi bộ bị che khuất.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- **Hiện trạng:** Xe buýt chắn ngang đường tại khu dân cư có cây xanh và hàng rào. Bánh sau nằm gần vỉa hè, người đi bộ xuất hiện giữa đường. Mặt đường phản chiếu ánh đèn khá rõ.
- **Nhận xét nhãn:** Box và mask `bus`, `person` tương đối chính xác. Hai đối tượng chồng lấn trong ảnh nhưng mask vẫn phân biệt được từng vật thể.
- **Cần cải thiện kịch bản:** Điều chỉnh vị trí xe buýt theo làn đường, tăng mật độ giao thông và bổ sung người đi bộ xuất hiện từ phía sau xe. 

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- **Hiện trạng:** Xe buýt chắn ngang giao lộ có đèn tín hiệu giao thông. Một người đi bộ xuất hiện giữa đường. Mặt đường ướt nhưng giao lộ gần như không có phương tiện khác.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Box người khá sát cơ thể, mask xe buýt phù hợp với hình dạng quan sát được. Chưa phát hiện lỗi nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Bổ sung phương tiện di chuyển qua giao lộ, mô phỏng hành vi tuân thủ đèn tín hiệu và người đi bộ qua vạch sang đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- **Hiện trạng:** Xe buýt chắn ngang đường bên dưới cầu vượt, đầu xe nằm gần cột bê tông. Người đi bộ xuất hiện gần bánh trước. Ánh sáng từ công trình phía trên phản chiếu xuống mặt đường.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Box và mask tương đối sát vật thể, chưa phát hiện thiếu nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Kiểm soát khoảng cách giữa xe buýt và cột bê tông, đa dạng điều kiện ánh sáng dưới cầu vượt và bổ sung tình huống che khuất.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- **Hiện trạng:** Xe buýt chắn ngang đường tại giao lộ. Một người đi bộ xuất hiện gần bánh sau, có ô tô phía bên trái bị xe buýt che khuất một phần. Đèn xe phản chiếu trên mặt đường ướt.
- **Nhận xét nhãn:** Nhãn `bus`, `person` và ô tô bên trái tương đối chính xác. Có vùng mask màu xanh gần bánh sau xe buýt, cần kiểm tra thêm để xác định có lỗi mask hoặc chồng lấn hay không.
- **Cần cải thiện kịch bản:** Đa dạng mức độ che khuất giữa các phương tiện, kiểm tra mask tại vùng chồng lấn và bổ sung giao thông đông đúc hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- **Hiện trạng:** Bối cảnh trong đường hầm, phần đuôi xe buýt bị cột bê tông che khuất. Người đi bộ xuất hiện gần bánh trước. Ánh sáng phân bố không đồng đều.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Mask xe buýt loại trừ vùng bị cột bê tông che khuất. Box bao quanh phần xe còn nhìn thấy, nhãn người tương đối chính xác.
- **Cần cải thiện kịch bản:** Bổ sung nhiều mức độ che khuất bởi cột bê tông, thay đổi cường độ đèn trong đường hầm và vị trí người đi bộ. 

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- **Hiện trạng:** Xe buýt chắn ngang đường bên dưới cầu vượt, bánh trước có dấu hiệu nằm trên vỉa hè. Người đi bộ xuất hiện giữa đường. Ánh sáng khá mạnh và mặt đường có phản chiếu.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Box và mask bám tương đối sát vật thể, chưa phát hiện thiếu nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Điều chỉnh vị trí xe buýt tránh lấn vỉa hè, giảm ánh sáng môi trường và bổ sung phương tiện lưu thông dưới cầu vượt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- **Hiện trạng:** Xe buýt bị cột bê tông lớn che khuất phần giữa thân xe trong đường hầm. Người đi bộ nằm trong vùng bóng tối, rất khó nhận diện bằng mắt thường. Đây là tình huống có độ khó cao.
- **Nhận xét nhãn:** Mask `bus` tách thành hai vùng nhìn thấy và loại trừ phần bị cột che khuất. Box xe buýt bao quanh cả hai vùng là hợp lý. Nhãn `person` giúp xác định người trong vùng thiếu sáng, chưa phát hiện sai lớp rõ ràng.
- **Cần cải thiện kịch bản:** Bổ sung nhiều trường hợp che khuất lớn, người đi bộ trong vùng thiếu sáng và thay đổi vị trí camera so với cột bê tông.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- **Hiện trạng:** Xe buýt chắn ngang khu vực vạch sang đường, người đi bộ xuất hiện gần bánh trước. Bối cảnh rất tối, mặt đường ướt và có phương tiện bị che khuất phía sau xe buýt.
- **Nhận xét nhãn:** Nhãn `bus` và `person` tương đối chính xác. Nhãn `car` phía bên phải chỉ bao phủ phần nhỏ còn nhìn thấy. Vùng nhãn xanh gần bánh sau cần kiểm tra thêm do khó xác minh trên ảnh gốc.
- **Cần cải thiện kịch bản:** Bổ sung người đi bộ qua vạch sang đường trong nhiều điều kiện ánh sáng, tăng mức độ đa dạng phương tiện và kiểm tra các nhãn có visibility thấp.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- **Hiện trạng:** Xe buýt chắn ngang đường dưới cầu vượt. Người đi bộ xuất hiện giữa đường, có phương tiện kích thước rất nhỏ ở phía xa bên trái. Mặt đường phản chiếu ánh sáng khá mạnh.
- **Nhận xét nhãn:** Box và mask `bus`, `person` tương đối chính xác. Có nhãn `car` rất nhỏ ở phía xa, khó xác minh bằng mắt thường trên ảnh hiện tại.
- **Cần cải thiện kịch bản:** Bổ sung phương tiện và người đi bộ ở nhiều khoảng cách, kiểm tra ngưỡng kích thước vật thể tối thiểu và đa dạng ánh sáng dưới cầu vượt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- **Hiện trạng:** Cảnh thiếu sáng nghiêm trọng, phần đuôi xe buýt bị tường hoặc cột lớn bên trái che khuất. Người đi bộ có độ tương phản rất thấp. Mặt đường ướt và xuất hiện một số vùng phản chiếu ánh đèn.
- **Nhận xét nhãn:** Mask xe buýt loại trừ phần bị che khuất. Box người xác định được vị trí đối tượng trong vùng tối, tuy nhiên khó đánh giá chính xác đường biên mask bằng mắt thường.
- **Cần cải thiện kịch bản:** Đa dạng mức độ thiếu sáng, bổ sung người mặc trang phục tối màu và kiểm thử khả năng nhận diện trong điều kiện vừa che khuất vừa thiếu sáng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- **Hiện trạng:** Xe buýt chắn ngang đường tại khu vực đô thị. Có hai người đi bộ ở hai khoảng cách khác nhau, một người gần đầu xe buýt và một người trên vỉa hè phía xa bên phải.
- **Nhận xét nhãn:** Gán đúng một `bus` và hai `person`. Box và mask phân biệt rõ hai người có kích thước khác nhau. Chưa phát hiện thiếu nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Tăng số lượng người đi bộ ở nhiều khoảng cách, bổ sung nhóm người chồng lấn và đa dạng mật độ giao thông đô thị. 

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- **Hiện trạng:** Xe buýt chắn ngang đường gần giao lộ, đầu xe nằm sát cột đèn và vỉa hè. Người đi bộ xuất hiện gần bánh sau. Mặt đường có phản chiếu ánh sáng nhưng hiệu ứng mưa chưa rõ.
- **Nhận xét nhãn:** Đúng class `bus` và `person`. Box và mask tương đối sát vật thể. Chưa phát hiện lỗi phân lớp hoặc thiếu nhãn rõ ràng.
- **Cần cải thiện kịch bản:** Kiểm soát vị trí xe buýt tránh sát cột đèn, tăng cường độ mưa và bổ sung phương tiện di chuyển qua giao lộ.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- **Hiện trạng:** Xe buýt chắn ngang đường, đầu xe nằm sát tường. Người đi bộ xuất hiện gần bánh trước. Ánh đèn tạo vùng sáng mạnh trên tường, có phương tiện bị che khuất phía sau xe buýt.
- **Nhận xét nhãn:** Box và mask `bus`, `person` tương đối chính xác. Nhãn `car` dưới gầm xe buýt chỉ là một vùng rất nhỏ, khó xác minh do mức độ che khuất lớn.
- **Cần cải thiện kịch bản:** Điều chỉnh vị trí xe buýt tránh sát tường, đa dạng hướng chiếu sáng và kiểm tra các nhãn có diện tích mask hoặc visibility quá thấp.

## Tổng kết cả lô

### Ba vấn đề thường gặp nhất

1. **Vị trí xe buýt thiếu tự nhiên:** Xe buýt thường chắn ngang toàn bộ đường, một số trường hợp lấn vỉa hè hoặc nằm quá sát tường, cột bê tông và công trình.
2. **Thiếu đa dạng dữ liệu:** Phần lớn ảnh sử dụng cùng mẫu xe buýt, ngoại hình người đi bộ tương tự nhau và bố cục lặp lại. Trong 30 ảnh, chỉ ảnh 16 và 28 có hai người đi bộ được gán nhãn. Hiệu ứng mưa chưa rõ trong nhiều trường hợp.
3. **Nhãn khó xác minh:** Một số nhãn `car` có diện tích rất nhỏ do bị che khuất hoặc nằm ở xa, điển hình tại ảnh 05, 07, 08, 13, 21, 25, 26 và 30. Cần kiểm tra thêm instance mask và visibility trước khi kết luận là lỗi nhãn.

### Những tình huống còn thiếu

- Trẻ em bất ngờ xuất hiện từ phía sau xe buýt.
- Người đi bộ bị xe buýt che khuất ở nhiều mức độ khác nhau.
- Giao thông đông đúc, nhiều người và phương tiện chồng lấn.
- Mưa lớn, sương mù dày và hiện tượng chói đèn.
- Đa dạng kích thước, ngoại hình người đi bộ và loại xe buýt.
- Các góc nhìn và khoảng cách camera khác nhau.

### Đề xuất cho lần mô phỏng tiếp theo

- Điều chỉnh vị trí spawn và góc xoay của xe buýt phù hợp với hình học làn đường, tránh giao cắt với vỉa hè và công trình.
- Thử nhiều mức rain, sun altitude, fog, wetness và puddles để tăng đa dạng điều kiện thời tiết.
- Tăng hoặc thay đổi mật độ phương tiện và người đi bộ; sử dụng nhiều blueprint, bản đồ và random seed.
- Đa dạng khoảng cách xe buýt từ 5–40 m, bổ sung các mức độ che khuất khác nhau cho người đi bộ.
- Kiểm tra tự động diện tích mask, kích thước bounding box và visibility để phát hiện các nhãn khó xác minh.

### Kết luận

Bộ dữ liệu CARLA có ưu điểm là sinh nhãn tự động, cung cấp bounding box, instance mask và thông tin visibility. Phần lớn nhãn quan sát được có class và vị trí tương đối chính xác. Các ảnh 24 và 27 thể hiện tốt tình huống che khuất và thiếu sáng.

Tuy nhiên, dữ liệu còn hạn chế về tính chân thực, mật độ giao thông và sự đa dạng kịch bản. Cần cải thiện cấu hình mô phỏng kết hợp sử dụng Generative AI để bổ sung các tình huống còn thiếu, sau đó thực hiện QC và gán nhãn thủ công trước khi sử dụng cho huấn luyện mô hình ADAS.
