# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời chập tối, mặt đường ướt phản chiếu đèn nhưng không thấy hạt mưa rơi hay sương mù rõ rệt. Xe buýt trắng xanh nằm chắn ngang giữa đường (bánh trước hơi hở khỏi mặt đường), `person #3` mặc đồ vàng nâu đi ngang phía trước thân xe; không có xe con nào khác như mô tả mật độ của S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và bounding box rất sát vật, không thiếu nhãn vật thể nào.
- Cần cải thiện kịch bản: Tăng `precipitation` lên 70–80 để thấy rõ hạt mưa; hạ chuẩn vị trí Z của xe buýt để bánh xe tiếp xúc mặt đường tự nhiên hơn và bổ sung thêm `car` xung quanh.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi xuyên vật thể nghiêm trọng: đuôi xe buýt nằm trên vỉa hè trái và đâm xuyên thẳng qua thân/tán cây, đầu xe sát tường bê tông bên phải. `person #3` đi ngang trước đầu xe buýt; mặt đường ướt nhưng không thấy mưa rơi và không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.94`) bị tán cây che một phần, mask tách khá chuẩn phần lộ ra; `person #3` (`vis=1.00`) sát. Tuy nhiên do lỗi xuyên cây nên ảnh không đạt tính chân thực vật lý.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) với cây cối, vỉa hè và tường trước khi spawn xe buýt; không đặt xe buýt chắn ngang sát tường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư có đèn đường và đèn tín hiệu ở xa, mặt đường ẩm ướt nhưng không thấy hạt mưa. Xe buýt nằm ngang giữa giao lộ, `person #3` đi ngang trước thân xe; thiếu xe con phía trước và các xe chạy tự do khác theo kịch bản S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask bám sát đối tượng, không có nhãn thừa hay thiếu.
- Cần cải thiện kịch bản: Bổ sung người đi bộ khuất một phần sau đầu/đuôi xe buýt (thay vì đứng hoàn toàn phía trước) và tăng mật độ `car` di chuyển ở các nhánh ngã tư.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đuôi xe buýt lấn lên vỉa hè trái phía sau thân cây, đầu xe hướng ra đường. `person #3` đi sát mép vỉa hè trước thân xe buýt; có 1 xe con tối màu (`car #16`) ở làn bên phải phía xa. Mặt đường ướt nhưng không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.93` do tán cây che góc trên trái), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) đều có mask và box sát, đầy đủ.
- Cần cải thiện kịch bản: Điều chỉnh vị trí spawn xe buýt ra hẳn lòng đường thay vì đè lên vỉa hè; thay đổi trang phục/model người đi bộ để tránh lặp lại đúng một nhân vật.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt chắn ngang đường, bánh trước chạm/lấn nhẹ lên mép vỉa hè lát gạch bên phải gần chậu hoa; `person #3` đi ngang giữa đường trước thân xe. Đường ướt phản chiếu đèn nhưng không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn; nhưng `car #4` (`[444, 295, 77, 5]`, `vis=0.01`) chỉ là một dải pixel rất mảnh lộ dưới gầm xe buýt, mắt thường gần như không thể nhận ra là ô tô — nên lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các nhãn có `visibility < 0.15` hoặc chiều cao/rộng quá mảnh; giữ xe buýt nằm gọn trong lòng đường.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Chập tối, mặt đường hơi ướt nhưng không thấy mưa rơi hay sương mù. Xe buýt nằm ngang sát mép hàng rào bên phải, `person #3` đi ngang trước đầu xe buýt; không thấy xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box sát, chính xác, không sót đối tượng.
- Cần cải thiện kịch bản: Thêm ít nhất 1–2 `car` ở làn đối diện hoặc phía trước và tạo ca người đi bộ bước ra từ sau xe buýt để tăng độ khó che khuất.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn ngang từ dải phân cách trái sang sát tòa nhà bên phải, `person #3` đi ngang trước xe buýt. Bên trái có `car #12` (xe sedan xanh đậm) đang chạy và phía sau gầm xe buýt có lộ phần gầm/đèn của `car #7`. Đường ướt nhưng không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`) đều sát; riêng `car #7` (`[428, 283, 82, 18]`, `vis=0.18`) bị xe buýt che hơn 80%, chỉ thấy dải gầm xe nên cân nhắc lọc nếu train detector 2D chuẩn.
- Cần cải thiện kịch bản: Đặt xe buýt đỗ chéo hoặc lệch làn thay vì chắn vuông góc từ lề trái sang lề phải; tăng hiệu ứng mưa rơi rõ hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh trong hầm chui với ánh đèn mạnh trên tường gạch trắng, mặt đường ướt bóng (không có mưa vì trong hầm). Xe buýt chắn ngang gần kín chiều rộng hầm, đuôi sát cột bê tông trái; `person #3` đi ngang trước đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát; nhưng `car #2` (`[240, 286, 38, 9]`, `vis=0.03`) chỉ là vệt nhỏ dưới gầm sau xe buýt, bị che 97% nên cần lọc bỏ.
- Cần cải thiện kịch bản: Hạn chế sinh kịch bản "đêm mưa" bên trong hầm kín (vì mất yếu tố thời tiết mưa/chập tối của S-01) và không để xe buýt chắn ngang hết đường hầm.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường ướt phản chiếu đèn, không thấy hạt mưa rơi. Đầu xe buýt trèo nhẹ lên mép vỉa hè bên phải trước tòa nhà trắng, `person #3` đi ngang trước thân xe buýt; không thấy xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask bám sát vật thể.
- Cần cải thiện kịch bản: Kiểm tra giới hạn lề đường khi đặt xe buýt; thay đổi góc hướng xe buýt và thêm xe con chạy tự do để đạt mật độ giao thông của S-01.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong, đầu xe buýt lấn lên thảm cỏ/vỉa hè bên phải; `person #3` đi ngang trước bánh sau xe buýt. Mặt đường ẩm nhưng họa tiết ghép nối hơi giả, không thấy mưa rơi và không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát, chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Tránh đặt xe buýt đâm lên vỉa hè cỏ; bổ sung thêm người đi bộ khác (nhiều lứa tuổi/trang phục) và xe con xung quanh.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Chập tối, mặt đường ướt nhưng lộ rõ các mảng texture ô vuông lặp lại thiếu tự nhiên, không thấy hạt mưa rơi. Xe buýt nằm ngang sát mép cỏ bên phải, `person #3` đi ngang trước thân xe; không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box rất sát vật.
- Cần cải thiện kịch bản: Giảm độ lặp texture mặt đường (hoặc tăng hạt mưa/sương nhẹ để che bớt bề mặt nhân tạo); bổ sung xe con và người đi bộ bị che khuất một phần.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt ở cự ly gần, chiếm phần lớn khung hình, chắn ngang đường gần tòa nhà có cửa gara bên phải; `person #3` đi ngang ngay phía trước bánh sau xe buýt. Đường ướt, không thấy mưa rơi và không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát, đầy đủ.
- Cần cải thiện kịch bản: Giữ khoảng cách 10–12 m ổn định hơn và thay đổi góc xoay xe buýt; thêm tình huống người đi bộ ló ra từ phía trước/sau xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường ướt có chút sương nhẹ phía xa nhưng không thấy hạt mưa. Đầu xe buýt quay sát vào bức tường bê tông bên phải (đèn pha chiếu thẳng vào tường), `person #3` đi ngang trước thân xe. Bên trái phía sau xe buýt có 1 xe con (`car #17`) ló phần đầu.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) chuẩn; `car #17` (`[222, 235, 23, 29]`, `vis=0.27`) tuy nhỏ nhưng nhìn rõ đầu xe có đèn nên nên giữ làm ca che khuất; riêng `car #2` (`[256, 284, 80, 6]`, `vis=0.03`) chỉ là dải mảnh 6 px dưới gầm xe buýt nên lọc bỏ.
- Cần cải thiện kịch bản: Không đặt xe buýt đỗ vuông góc sát tường chắn như bị kẹt; lọc tự động các box có `visibility < 0.15`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt chắn ngang đường, đuôi xe chạm dải phân cách trái, đầu xe gần tường bê tông phải; `person #3` đi ngang trước xe buýt. Có `car #14` (xe con màu đỏ) đang chạy ở làn bên phải trước bức tường. Mặt đường ướt nhưng không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`) đều có box và mask sát, không sót vật thể nào.
- Cần cải thiện kịch bản: Đưa `car #14` hoặc thêm xe con khác vào làn gần camera hơn để đúng với mô tả "một xe con phía trước" của S-01, đồng thời tăng hiệu ứng mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt chắn ngang đường, bánh sau chạm/lún nhẹ vào mép dải phân cách trái, đầu xe sát tường bê tông bên phải. `person #3` đi ngang trước đầu xe buýt; đường ướt bóng, không thấy mưa rơi và không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát, đầy đủ.
- Cần cải thiện kịch bản: Tránh đặt bánh xe đè mép dải phân cách; đổi hướng người đi bộ và bổ sung thêm phương tiện giao thông xung quanh.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường ướt phản chiếu đèn, không thấy hạt mưa. Xe buýt chắn ngang đường, đầu xe sát mép vỉa hè phải. Ngoài `person #3` đi trước đầu xe buýt còn có `person #7` (phụ nữ áo xanh, quần tối) đứng trên vỉa hè bên phải trước hàng rào cây. Không thấy xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều bám sát người và xe, đầy đủ.
- Cần cải thiện kịch bản: Ảnh này có thêm người đi bộ thứ 2 giúp đa dạng hơn, nhưng nên cho `person #7` di chuyển hoặc có thêm người bước ra từ phía sau xe buýt, đồng thời thêm xe con.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Trời chập tối, mặt đường lộ vân ô vuông hơi giả, không thấy hạt mưa rơi. Xe buýt nằm ngang đường (đầu xe sát hàng rào gạch), `person #3` đi ngang phía trước bánh sau xe buýt; không thấy xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chuẩn xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `precipitation` và `fog_density` để thời tiết đêm mưa rõ nét; thay đổi mẫu xe buýt/người đi bộ để tránh lặp lại khuôn mẫu.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt ở cự ly gần, đuôi xe nằm hẳn trên vỉa hè trái, đầu xe sát hàng rào trắng bên phải; `person #3` đi ngang trước xe buýt. Đường ướt nhưng không thấy mưa rơi và không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box sát vật.
- Cần cải thiện kịch bản: Không spawn xe buýt chèn lên vỉa hè; giữ khoảng cách 10–12 m và bổ sung thêm người khuất sau xe buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn giao thông đỏ ở hai bên, mặt đường ướt nhưng không thấy hạt mưa rơi. Xe buýt nằm ngang giữa ngã tư, `person #3` đi ngang trước thân xe; không thấy xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát, chính xác.
- Cần cải thiện kịch bản: Bổ sung xe con dừng chờ đèn đỏ ở các làn xung quanh để khung cảnh ngã tư hợp lý và đạt mật độ S-01.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu vượt/đường sắt trên cao, mặt đường ướt nhưng không thấy mưa rơi. Đầu xe buýt (phần kính trước và gương) chạm/lấn sát vào trụ cầu bê tông bên phải; `person #3` đi ngang trước đầu xe buýt. Không thấy xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát, đầy đủ.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách an toàn với trụ cầu để tránh va chạm; thêm xe cộ di chuyển phía dưới gầm cầu. 

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Chập tối, phía sau có cầu vượt, mặt đường ướt nhưng không thấy hạt mưa rơi. Xe buýt nằm ngang đường, `person #3` đi ngang trước đuôi xe buýt; phía sau đuôi xe buýt bên trái có `car #4` (xe con xanh đen bật đèn pha) bị che một phần.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`) đều sát và hợp lý; riêng `car #2` (`[307, 294, 6, 2]`, `vis=0.001`) chỉ là một chấm nhiễu vài pixel sát bánh sau xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ nhãn có `visibility < 0.15` hoặc kích thước dưới `20×20 px`; tăng hiệu ứng mưa rơi rõ hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm chui cong có đèn tường sáng, mặt đường ướt phản chiếu nhẹ (không có mưa). Đuôi xe buýt bị cột trụ bê tông lớn bên trái che khuất một phần, `person #3` đi ngang trước đầu xe buýt; không thấy xe khác.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.86`) tách chính xác phần lộ ra khỏi cột bê tông, `person #3` (`vis=1.00`) sát. Box của `bus #1` vẫn bao sát phần nhìn thấy nhưng không có lỗi lẹm.
- Cần cải thiện kịch bản: Tránh sinh bối cảnh trong hầm kín cho kịch bản đêm mưa S-01, và bổ sung thêm xe cộ phía sau.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới cầu vượt thép, mặt đường ướt nhưng không thấy hạt mưa rơi. Xe buýt chắn ngang đường, đầu xe sát vỉa hè/cửa kính tòa nhà bên phải, `person #3` đi ngang trước thân xe; không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask sát vật thể.
- Cần cải thiện kịch bản: Đặt xe buýt cách lề đường phải hợp lý hơn, thêm xe con phía trước và người đi bộ bị che khuất một phần sau xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi xuyên vật thể cực nặng trong hầm chui: cột trụ bê tông lớn đâm xuyên thẳng qua giữa thân xe buýt, cắt xe buýt làm hai nửa. `person #3` đứng sát góc tối ngay trước cột trụ nên rất khó nhìn bằng mắt thường.
- Nhận xét nhãn: `bus #1` (`vis=0.66`) có mask bị tách đôi nhưng dùng chung một bounding box lớn bao trùm cả phần cột trụ ở giữa (gây nhiễu nặng cho object detection); `person #3` (`vis=1.00`) sát nhưng quá tối. Nên loại bỏ ảnh này khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Bắt buộc bật collision check với cột hầm/kiến trúc trước khi spawn xe buýt và loại trừ các đoạn hầm có cột giữa khỏi danh sách điểm spawn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Trời tối rõ hơn, có vạch qua đường (crosswalk) ở tiền cảnh đúng với ngữ cảnh người băng qua đường, mặt đường ướt nhưng không thấy hạt mưa. Xe buýt nằm ngang ngay sau vạch qua đường, `person #3` bước trên vạch; phía đầu xe buýt có `car #6` (xe đỏ bật đèn) lộ phần đầu.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`) đều chuẩn và sát; riêng `car #2` (`[294, 283, 3, 3]`, `vis=0.002`) chỉ là 1 chấm 3×3 px dưới bánh sau xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Giữ cấu trúc giao lộ có vạch qua đường như ảnh này (rất sát S-01), chỉ cần tăng mưa và lọc bỏ box nhiễu `car #2`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới gầm cầu vượt thép, mặt đường ướt có vệt lát ô vuông hơi giả, không thấy hạt mưa. Xe buýt nằm ngang đường (đầu xe sát vỉa hè phải), `person #3` đi ngang trước thân xe; phía xa tít dưới gầm cầu bên trái có một chấm xe nhỏ (`car #4`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát; riêng `car #4` (`[113, 230, 9, 4]`, `vis=1.00`) kích thước chỉ 9×4 px (dưới ngưỡng 20×20 px, mắt thường chỉ thấy điểm mờ), nên lọc bỏ khi train.
- Cần cải thiện kịch bản: Lọc bỏ đối tượng quá nhỏ (`width < 20` hoặc `height < 20` px) ở hậu cảnh và bổ sung xe con ở cự ly gần hơn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn đường dốc giữa hai bức tường, đuôi xe buýt đâm xuyên/bị che khuất bởi khối tường lớn bên trái; `person #3` đứng sát góc tối trước tường trái nên gần như chìm vào bóng tối. Mặt đường ướt nhưng không thấy mưa rơi và không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) và `person #3` (`vis=1.00`) bám sát phần nhìn thấy, nhưng do lỗi đặt xe xuyên tường và người quá tối nên ảnh nên được loại bỏ.
- Cần cải thiện kịch bản: Tránh spawn xe tại đoạn đường hẹp có tường chắn nhô ra, kiểm tra va chạm với geometry của map.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Giao lộ rộng có tòa nhà nhiều tầng bên phải, mặt đường ướt nhưng không thấy hạt mưa. Xe buýt chắn ngang đường, `person #3` đi ngang trước đầu xe buýt; ngoài ra có thêm `person #29` (nam áo sơ mi kẻ, quần tối) đứng trên vỉa hè bên phải. Không thấy xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) đều có box và mask sát, đầy đủ.
- Cần cải thiện kịch bản: Cho thêm người đi bộ bị che một phần phía sau xe buýt và bổ sung xe con đang lưu thông trên giao lộ.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có cột đèn tín hiệu (đèn đỏ và đèn vàng/xanh ở xa), mặt đường ẩm ướt nhưng không thấy hạt mưa rơi. Đầu xe buýt sát cột đèn tín hiệu bên phải, `person #3` đi ngang trước thân xe; không thấy xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám sát đối tượng, không sót nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách an toàn với cột đèn giao thông, tăng hiệu ứng mưa và thêm xe con chờ đèn ở các làn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường có tường bê tông cao bên phải, đèn pha xe buýt chiếu thẳng vào tường, mặt đường ướt nhưng không thấy mưa rơi. Xe buýt nằm ngang sát tường phải, `person #3` đi ngang trước đầu xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát; nhưng `car #2` (`[295, 278, 81, 11]`, `vis=0.09`) chỉ lộ phần gầm/bánh rất mảnh dưới đuôi xe buýt, mắt thường gần như chỉ thấy bóng tối nên cần lọc bỏ.
- Cần cải thiện kịch bản: Không đặt xe buýt đỗ vuông góc sát tường; lọc bỏ nhãn `visibility < 0.15` và bổ sung thêm xe con dễ nhận diện.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Lặp khuôn mẫu & sai lệch mật độ:** Toàn bộ 30/30 ảnh đều dùng đúng 1 mẫu xe buýt (Mitsubishi Fuso Rosa trắng-xanh) đặt chắn ngang gần như vuông góc 90° giữa đường và lặp lại đúng 1 nhân vật người đi bộ chính (`person #3` mặc đồ vàng nâu, dáng đi giống nhau). Mật độ giao thông thực tế quá thưa (đa số ảnh chỉ có 1 xe buýt + 1 người, rất ít `car` tự do dù yêu cầu tối đa 40 xe, 20 người).
  2. **Lỗi va chạm / xuyên vật thể:** Nhiều ảnh xe buýt đâm xuyên cây (ảnh 02), xuyên cột trụ hầm chui (ảnh 24), xuyên tường (ảnh 27), chạm trụ cầu/cột đèn (ảnh 20, 29), hoặc leo vỉa hè, chiếu đèn thẳng vào tường (ảnh 05, 09, 10, 13, 15, 30).
  3. **Thời tiết mưa/sương mờ nhạt & nhiễu nhãn visibility thấp:** Dù S-01 đặt Mưa 42, Sương 12, ảnh chỉ thấy đường ướt bóng (đôi chỗ texture ô vuông giả) chứ không thấy hạt mưa rơi hay sương mù rõ rệt. Nhãn `objects.json` vẫn giữ nhiều box `car` bị che >90% (`vis=0.001–0.09`, chỉ là dải vài pixel dưới gầm xe buýt ở ảnh 05, 08, 13, 21, 25, 30) hoặc quá nhỏ (`9×4 px` ở ảnh 26).
- Tình huống còn thiếu:
  - Người đi bộ **bị xe buýt che khuất một phần** (`visibility` 0.2–0.7, mới ló đầu/nửa người từ phía sau hoặc đầu xe buýt) — trong 30 ảnh, `person #3` hầu như luôn có `vis=1.00` và đứng phía trước xe buýt.
  - Đa dạng đối tượng (trẻ em, người mặc áo mưa, nhiều trang phục/tư thế) và góc độ xe buýt (đỗ chéo, đỗ sát lề thay vì chắn ngang 90° giữa đường hoặc trong hầm chui).
  - Điều kiện tầm nhìn khắc nghiệt thực sự (mưa nặng hạt, sương mù dày, ngược sáng đèn pha).
- Đề xuất kịch bản cho lần chạy sau:
  - Bật kiểm tra va chạm (collision/clearance check) với cây, cột hầm, tường, vỉa hè; loại bỏ hầm chui có cột giữa khỏi kịch bản đêm mưa và đặt xe buýt theo góc 0–45° dọc làn/lề đường.
  - Tăng `precipitation` lên 70–85 (kèm hiệu ứng hạt mưa/vệt nước) và `fog_density` lên 30–50 để thời tiết thể hiện rõ trên RGB.
  - Ngẫu nhiên hóa blueprint người đi bộ (bao gồm trẻ em, nhiều trang phục), đặt thêm người ở phía sau/góc khuất đầu-đuôi xe buýt để tạo ca che khuất thực sự, đồng thời tăng số lượng `car` di chuyển gần camera.
  - Hậu xử lý nhãn: tự động lọc bỏ các box có `visibility < 0.15` hoặc kích thước nhỏ hơn `20×20 px` (hoặc chiều rộng/cao `< 10 px`).
