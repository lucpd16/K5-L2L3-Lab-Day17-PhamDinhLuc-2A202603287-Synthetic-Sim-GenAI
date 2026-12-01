# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời chập tối (mặt trời −8°) có sương nhẹ, mặt đường ẩm bóng phản chiếu đèn nhưng gần như không thấy hạt mưa rơi dù S-01 đặt Mưa 42. Đường rộng Town03 có vạch vàng đôi bên trái; xe buýt Mitsubishi Fuso Rosa nằm gần vuông góc (~90°) cách ~10–12 m, bóng tiếp đất dưới bánh trước hơi nhạt tạo cảm giác nhẹ như lơ lửng. Người đi bộ mặc đồ nâu be bước sang trái ngay trước thân xe buýt; khung hình rất vắng (chỉ 1 xe buýt + 1 người, 0 xe con, 14 đối tượng ẩn ngoài tầm nhìn/sau xe).
- Nhận xét nhãn: `bus #1` (`[224, 73, 579, 242]`, `vis=0.986`) và `person #3` (`[528, 208, 42, 128]`, `vis=1.0`) có mask và box ôm sát, chính xác (box xe buýt kéo rộng sang phải do bao cả cần gương chiếu hậu dài). Không sót đối tượng nào trên ảnh.
- Cần cải thiện kịch bản: Tăng `precipitation` lên 60–75 và `precipitation_deposits`/`wetness` lên 60–80 để thấy rõ mưa và vũng nước; đổi góc yaw xe buýt lệch 15°–35° thay vì vuông góc cứng; bổ sung xe con và người đi bộ nền trong tầm nhìn camera; ngẫu nhiên hóa ngoại hình người đi bộ.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường hẹp chập tối có dải phân cách bên trái và tường bê tông cao bên phải; mặt đường bóng ướt nhưng không thấy hạt mưa. **Lỗi vật lý nghiêm trọng (clipping)**: đuôi xe buýt đâm xuyên thẳng qua thân và tán cây xanh trên dải phân cách bên trái, bánh sau cấn mép vỉa hè, còn mũi xe áp sát tường phải. Người đi bộ lặp lại đúng nhân vật đồ nâu be ở ảnh 01, bước sang phải trước bánh trước; hoàn toàn không thấy xe con hay người phụ dù có 39 đối tượng ẩn.
- Nhận xét nhãn: `bus #1` (`[96, 52, 659, 271]`, `vis=0.938`) có mask tự khoét đúng phần thân/tán cây xuyên qua và phần người che, `person #3` (`[620, 207, 48, 145]`, `vis=1.0`) bám sát viền. Tuy nhãn đúng theo pixel nhưng ảnh lỗi vật lý nặng nên cần loại khỏi tập huấn luyện sạch.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm 3D (collision/clearance check) giữa bounding box xe buýt với cây, tường và vỉa hè trước khi chụp; chỉ spawn xe buýt chắn ngang ở đoạn đường đủ rộng (4 góc xe nằm gọn trên `LaneType.Driving`).

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng lúc chập tối có đèn đường, đèn tín hiệu đỏ phía xa và sương mù nhẹ; mặt đường ẩm nhưng gần như không thấy hạt mưa. Xe buýt nằm ngang ~90° ở khoảng cách hợp lý (~10–12 m), không đâm xuyên vật cản, chỉ hơi thiếu bóng đổ tiếp đất dưới gầm. Người đi bộ vẫn lặp mẫu đồ nâu be đi sang trái ngay giữa thân xe trên vạch vàng đôi; ngã tư quá trống so với S-01 (chỉ 1 xe buýt + 1 người, 0 xe con, 5 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[133, 75, 569, 240]`, `vis=0.987`) và `person #3` (`[394, 210, 40, 120]`, `vis=0.999`) có mask và bbox chính xác, sạch sẽ, không bỏ sót đối tượng.
- Cần cải thiện kịch bản: Cưỡng bức sinh thêm 2–4 xe con và 2–3 người đi bộ nền nằm trong FOV 90° tại các ngã tư; đa dạng hóa blueprint người đi bộ và góc yaw của xe buýt (45°–80°); tăng `precipitation` lên 60+.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường gần vòng xuyến lúc chập tối, ánh đèn đường và tường sáng tạo tương phản tốt, mặt đường ẩm nhẹ nhưng thiếu hạt mưa. Cây lớn trên dải phân cách bên trái che tự nhiên một phần đuôi xe buýt, song đuôi xe vẫn hơi chồm qua mép vỉa hè trái. Người đi bộ vẫn là mẫu đồ nâu be đứng gần lề trái trước bánh sau xe buýt; điểm cộng là có 1 xe con đỏ sẫm bật đèn (`car #16`) chạy ở làn nhánh bên phải đúng tinh thần S-01, nhưng vẫn chỉ có 1 người đi bộ (34 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[175, 86, 533, 230]`, `vis=0.926`) trừ đúng phần bị tán cây tiền cảnh và người che; `person #3` (`[264, 200, 44, 123]`, `vis=1.0`) và `car #16` (`[774, 227, 129, 39]`, `vis=1.0`) đều có mask/box cực sát, chuẩn xác, không sót nhãn.
- Cần cải thiện kịch bản: Dịch xe buýt lệch sang phải/kiểm tra ranh giới làn để đuôi xe không chồm lên dải phân cách; đổi mẫu người đi bộ chính và bổ sung người đi bộ phụ (ví dụ người khuất một phần sau xe buýt đúng như S-01).

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường phố sát quảng trường lát gạch bên phải có nhiều chậu hoa lớn, trời chập tối có sương nhẹ, không thấy hạt mưa. **Xe buýt nằm quá gần camera** (chiếm 713×316 px, sát mép trái/trên ảnh, gần hơn mức 10–12 m), đầu xe áp sát chậu hoa và bánh trước cấn mép vỉa hè. Người đi bộ vẫn mẫu đồ nâu be bước sang phải trên vạch vàng đôi; phía sau xe buýt có xe con (`car #4`) bị che gần như hoàn toàn, chỉ hắt ánh đèn đỏ xuống đường và lộ khe mảnh dưới gầm (9 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[20, 25, 713, 316]`, `vis=0.987`) và `person #3` (`[409, 205, 46, 156]`, `vis=0.999`) rất chuẩn. Riêng `car #4` (`[444, 295, 77, 5]`, `vis=0.012`) là **nhãn nhiễu nặng**: box chỉ cao 5 px nằm dưới gầm xe buýt, mắt thường không nhận ra là ô tô — cần lọc bỏ hoặc đánh dấu `ignore` để không làm nhiễu detector 2D.
- Cần cải thiện kịch bản: Áp ngưỡng lọc hậu xử lý nhãn `visibility >= 0.10` và chiều cao/diện tích tối thiểu (`min_h >= 12–15 px`); giữ khoảng cách ego–bus đúng dải 10–12 m và kiểm tra va chạm với vỉa hè/chậu hoa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Giao lộ cong có tường bê tông cao bên trái và nhà trắng mái đỏ bên phải, trời chập tối có sương nhẹ; góc trái mặt đường có vũng nước phản chiếu nhưng phần giữa/phải khá khô, không thấy hạt mưa. Xe buýt nằm ngang ~90° ở khoảng cách hợp lý (~10–12 m), mũi xe sát vỉa hè phải, bóng tiếp đất dưới bánh còn nhạt. Người đi bộ tiếp tục lặp đúng mẫu đồ nâu be bước sang phải trước nửa đầu xe buýt; khung hình vắng xe con và người đi bộ phụ (10 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[180, 69, 628, 255]`, `vis=0.985`) và `person #3` (`[560, 208, 44, 138]`, `vis=1.0`) đều có mask và bbox chính xác, khớp sát viền, không có nhãn rác hay sót nhãn.
- Cần cải thiện kịch bản: Ngẫu nhiên hóa blueprint/trang phục người đi bộ; tăng mật độ xe chạy tự do và người đi bộ trong tầm nhìn camera; tăng `precipitation` lên 60–75 và `wetness` lên 75+ để bề mặt đường ướt đều và thấy mưa rõ hơn.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường phố Town03 chập tối, mặt đường ẩm có phản chiếu nhưng không thấy hạt mưa rõ. Xe buýt nằm chắn gần vuông góc ngang 2 làn đường, đuôi vắt lên dải phân cách bên trái và mũi sát vỉa hè nhà gạch đỏ bên phải. Người đi bộ (mẫu đồ nâu be) băng từ trái sang phải trước thân xe buýt; điểm tốt là làn bên trái có 1 xe sedan xanh đậm (`car #12`) cắt nhẹ ở mép trái ảnh. Dưới gầm xe buýt có khe hở hẹp lộ phần gầm và ánh đèn đỏ của `car #7` (10 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[265, 88, 554, 228]`, `vis=0.986`), `person #3` (`[500, 211, 38, 119]`, `vis=1.0`) và `car #12` (`[0, 233, 207, 71]`, `vis=0.935`) đều chuẩn xác. Riêng `car #7` (`[428, 283, 82, 18]`, `vis=0.183`) chỉ lộ dải gầm dẹt 82×18 px dưới bụng xe buýt, rất khó nhận diện là ô tô trên ảnh RGB — nên đánh dấu `occluded`/`ignore` hoặc lọc theo tỷ lệ khung/visibility.
- Cần cải thiện kịch bản: Kiểm tra biên làn đường để đuôi xe buýt không vắt lên dải phân cách; bổ sung quy tắc lọc các nhãn "lộ gầm" dẹt dưới xe buýt (`car #7`) khi xuất dataset 2D detection.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Sai bối cảnh nghiêm trọng** — ảnh được chụp **bên trong hầm chui** (trần bê tông có đèn hầm sáng gắt, trụ bê tông bên trái, tường gạch trắng bên phải), làm mất hoàn toàn điều kiện chập tối mặt trời −8°, mưa 42, mây 66, sương 12 của S-01. Xe buýt bị đặt chắn ngang toàn bộ lòng hầm hẹp, đuôi sát trụ bê tông trái và đầu/gương áp sát tường phải — tình huống phi thực tế. Người đi bộ (vẫn mẫu đồ be) đi ngang trước đuôi xe buýt; 18 đối tượng khác bị khuất hoàn toàn phía sau.
- Nhận xét nhãn: `bus #1` (`[190, 68, 606, 260]`, `vis=0.986`) và `person #3` (`[272, 208, 49, 138]`, `vis=1.0`) khớp pixel. Tuy nhiên `car #2` (`[240, 286, 38, 9]`, `vis=0.031`) là **nhãn nhiễu rất nặng**: chỉ là vệt 38×9 px lọt khe dưới cản sau xe buýt, hoàn toàn không thể nhận dạng bằng mắt thường — bắt buộc phải lọc bỏ (và cả frame hầm chui này cũng nên loại khỏi lô S-01).
- Cần cải thiện kịch bản: Lọc bỏ toàn bộ waypoint trong hầm chui (tunnel) của Town03 khỏi tập điểm spawn của S-01; áp ngưỡng lọc `visibility >= 0.10–0.15` và kích thước tối thiểu để loại các nhãn rác như `car #2`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đoạn đường đô thị Town03 chập tối, mặt đường ướt bóng, bên phải là tòa nhà trắng có dàn nóng điều hòa; không thấy hạt mưa. Xe buýt nằm chắn ngang đường nhưng **bánh trước và mũi xe leo hẳn lên mép vỉa hè bên phải**, chĩa thẳng vào tường tòa nhà. Người đi bộ (lặp mẫu đồ be) bước từ trái sang phải trước thân xe buýt; khung hình hoàn toàn vắng xe con và người đi bộ phụ (6 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[107, 52, 614, 275]`, `vis=0.988`) và `person #3` (`[506, 209, 43, 133]`, `vis=1.0`) có mask và bbox sạch, bám sát viền, không có nhãn nhiễu.
- Cần cải thiện kịch bản: Kiểm tra ranh giới vỉa hè và khoảng trống hai bên khi xoay ngang xe buýt để bánh trước không leo vỉa hè đâm vào nhà; tăng mật độ xe con lưu thông thấy được trong tầm nhìn camera đúng S-01.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư/ngoại ô Town03 lúc chập tối, hai bên có nhà thấp tầng, bãi cỏ và tường gạch. **Lỗi xuyên/lún địa hình rõ rệt**: xe buýt chắn ngang ngay khúc cua khiến bánh trước bên phải bị lún/cắt phẳng vào mép vỉa hè và bãi cỏ, mũi xe chĩa thẳng vào ngôi nhà gỗ bên phải. Người đi bộ (vẫn mẫu đồ be) bước sang trái trước bánh sau xe buýt; góc dưới trái mặt đường có bóng đổ dạng đa giác hơi thô; không có xe con nào (chỉ 3 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[122, 67, 604, 255]`, `vis=0.98`) và `person #3` (`[318, 210, 45, 129]`, `vis=1.0`) khớp sát pixel hiển thị (mép dưới bánh trước xe buýt bị cắt phẳng đúng theo phần lún vào cỏ/vỉa hè). Không có nhãn nhiễu.
- Cần cải thiện kịch bản: Loại bỏ các đoạn đường cong hẹp sát nhà dân khỏi vị trí spawn kịch bản xe buýt chắn ngang; kiểm tra va chạm/cao độ địa hình để bánh xe không lún vào cỏ; bổ sung xe con và người đi bộ trong tầm nhìn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường có tường gạch và đèn đường hai bên lúc chập tối; mặt đường bóng ướt nhưng lộ rõ lỗi lặp ô vuông phản chiếu (tiling artifact), không thấy hạt mưa. Xe buýt nằm ngang chắn mặt đường, mũi xe chồm ra mép vỉa hè phải hướng vào bãi cỏ/tường gạch. Người đi bộ (mẫu đồ be) đi sang trái trước giữa thân xe buýt; bối cảnh cực kỳ trống trải (0 xe con hiển thị, tổng cả cảnh chỉ có 1 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[157, 78, 544, 239]`, `vis=0.989`) và `person #3` (`[479, 212, 38, 115]`, `vis=1.0`) có mask và bbox chuẩn xác, sạch sẽ.
- Cần cải thiện kịch bản: Tăng mật độ spawn xe/người quanh vị trí camera (hiện tổng cảnh chỉ 1 đối tượng ẩn, lệch xa mục tiêu 40 xe / 20 người của S-01); điều chỉnh góc và vị trí xe buýt để mũi xe không chồm vỉa hè; đổi đa dạng mẫu người đi bộ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường đô thị nhiều làn lúc chập tối, chung cư bên phải, vạch vàng đôi bên trái. **Xe buýt đứng quá gần camera** (bbox rộng 680/960 px, chiếm >70% bề rộng ảnh), chắn kín như bức tường khiến toàn bộ 34 đối tượng phía sau bị che khuất hoàn toàn (0 xe con, 0 người phụ nhìn thấy); đáy bánh trước hơi lún nhẹ xuống mặt đường. Người đi bộ (vẫn mẫu đồ be) bước sang trái ngay trước bánh sau xe buýt.
- Nhận xét nhãn: `bus #1` (`[46, 32, 680, 302]`, `vis=0.978`) và `person #3` (`[242, 204, 52, 146]`, `vis=1.0`) có mask và box bám sát, chính xác, không có nhãn rác.
- Cần cải thiện kịch bản: Kiểm soát chặt khoảng cách ego–bus trong đúng dải 10–12 m (không để quá gần) và xoay nhẹ góc yaw của xe buýt để không chắn kín toàn bộ 34 actor phía sau; bố trí thêm xe/người ở làn lân cận.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bối cảnh chập tối, mặt đường ướt có phản chiếu và sương nhẹ nhưng thiếu hạt mưa. **Lỗi va chạm**: xe buýt nằm ngang đường nhưng đầu xe đâm trực tiếp vào tường đá bên phải (đèn pha tạo quầng sáng tròn ngay trên tường, gương sát tường), đuôi xe nhô ra mép lề trái. Người chính (mẫu đồ be) băng ngang giữa thân xe buýt; phía sau đuôi buýt bên trái ló ra một góc xe con (`car #17`), còn dưới gầm đuôi chỉ lọt khe siêu mảnh của `car #2` (24 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[242, 94, 533, 216]`, `vis=0.989`), `person #3` (`[513, 221, 36, 113]`, `vis=1.0`) và `car #17` (`[222, 235, 23, 29]`, `vis=0.265` — giữ được làm ca che khuất một phần) đều khớp tốt. Riêng `car #2` (`[256, 284, 80, 6]`, `vis=0.028`) là **nhãn nhiễu cao 6 px** dưới gầm đuôi xe buýt, gần như vô hình — cần lọc bỏ.
- Cần cải thiện kịch bản: Kiểm tra khoảng trống hai bên lòng đường trước khi đặt xe buýt ngang đường để mũi xe không cắm vào tường đá; thêm bộ lọc hậu xử lý loại bỏ nhãn `visibility < 0.10` hoặc `min_h < 12 px`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh chập tối, mặt đường ướt bóng nhưng không thấy hạt mưa. Xe buýt nằm ngang đường với phần đuôi trồi hẳn lên vỉa hè bên trái (sát cột đèn). Người đi bộ (vẫn mẫu đồ be) đi ngang trước thân sau xe buýt, bóng tiếp xúc dưới chân mờ nên hơi có cảm giác nổi nhẹ. Điểm tốt là bên phải khung hình có 1 xe con thể thao màu đỏ (`car #14`) chạy trên làn nhánh (bị cắt nhẹ mép phải ảnh), nhưng vẫn không có thêm người đi bộ nào khác (30 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[130, 66, 615, 263]`, `vis=0.987`), `person #3` (`[354, 208, 48, 140]`, `vis=1.0`) và `car #14` (`[779, 227, 181, 59]`, `vis=0.968`) đều có mask và bbox chính xác, sạch sẽ (lưu ý `car #14` chạm biên phải ảnh nên thực tế bị cắt một phần ngoài khung hình).
- Cần cải thiện kịch bản: Chọn đoạn đường/ngã tư đủ rộng để đuôi xe buýt không trồi lên vỉa hè trái; đa dạng hóa ngoại hình người đi bộ chính và phân bố lại lưu lượng xe/người để giảm tỷ lệ bị che khuất hoàn toàn (30 ẩn).

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Bối cảnh chập tối, đường ướt phản chiếu rõ, có tường đá bên phải và dải phân cách nâng cao bên trái. **Lỗi hình học nghiêm trọng**: bánh sau xe buýt bị cắt lún/xuyên thẳng vào dải phân cách bên trái, còn mũi xe áp rất sát tường đá bên phải. Người đi bộ (mẫu đồ be) đi ngay sát trước bánh trước xe buýt. Dù có tới 41 đối tượng ẩn trong scene, khung hình hoàn toàn không thấy thêm xe con hay người đi bộ nào.
- Nhận xét nhãn: `bus #1` (`[175, 86, 564, 230]`, `vis=0.981`) và `person #3` (`[650, 211, 38, 122]`, `vis=0.999`) có mask/box bám sát pixel hiển thị, tách rạch ròi giữa người và bánh xe ngay phía sau (đáy bánh sau bị cắt phẳng theo phần lún vào dải phân cách). Không có nhãn nhiễu.
- Cần cải thiện kịch bản: Kiểm tra độ rộng làn và cao độ dải phân cách khi đặt xe buýt để tránh clipping; bố trí lại các phương tiện nền nằm trong FOV thay vì bị xe buýt che kín cả 41 đối tượng.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu phố/công viên Town03 chập tối, bên phải là vỉa hè có hàng rào cây, ghế đá và thùng rác. Xe buýt nằm ngang đường, đuôi trồi lên vỉa hè trái và bánh trước chạm sát bó vỉa phải. Người đi bộ chính (`person #3`, mẫu đồ be) bước ngang sát trước bánh trước hướng về vỉa hè phải; điểm cộng lớn là có thêm người đi bộ thứ hai (`person #7`, nữ áo xanh không tay) đứng rõ trên vỉa hè bên phải. Tuy nhiên khung hình không có bất kỳ xe con nào (chỉ 4 đối tượng ẩn).
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`[142, 61, 629, 271]`, `vis=0.978`), `person #3` (`[604, 207, 48, 145]`, `vis=0.999`) và `person #7` (`[759, 187, 53, 187]`, `vis=1.0`) đều có mask và bbox chuẩn xác, tách biệt rõ, không có nhãn rác.
- Cần cải thiện kịch bản: Giữ khoảng hở hai đầu xe buýt không chạm vỉa hè; tăng mật độ xe con xuất hiện trong khung hình (hiện 0 xe con, tổng chỉ 4 đối tượng ẩn); đa dạng hóa mẫu người băng ngang chính và thêm trường hợp người phụ bị xe buýt che một phần.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường rộng nhiều làn (vạch vàng đôi ở giữa, tường gạch bên phải, cầu vượt phía xa bên trái), mặt đường ướt có nhẹ lỗi ô vuông phản chiếu (tiling). Nhờ lòng đường rộng nên xe buýt nằm gọn trên mặt nhựa, không đâm tường hay lún vỉa hè (bố cục vật lý thuộc nhóm tốt nhất lô), dù khoảng cách tới camera hơi gần. Người đi bộ (vẫn mẫu đồ be) đi ngang gần bánh sau trên vạch vàng đôi; cảnh quá vắng bóng giao thông (0 xe con, chỉ 1 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[139, 39, 656, 298]`, `vis=0.984`) và `person #3` (`[278, 206, 53, 148]`, `vis=1.0`) có mask và bbox cực kỳ chính xác, sạch sẽ.
- Cần cải thiện kịch bản: Bổ sung xe con và người đi bộ nền để đúng mật độ S-01 (hiện quá trống với chỉ 1 đối tượng ẩn); kiểm soát chặt khoảng cách 10–12 m của xe buýt và đổi ngoại hình người đi bộ chính.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố chập tối, mặt đường ướt, hàng rào trắng và cây bên phải. **Xe buýt đứng quá gần camera** (bbox rộng 726/960 px, chiếm >75% chiều ngang khung hình), chắn kín gần như toàn bộ hậu cảnh (26 đối tượng ẩn, 0 xe con và 0 người phụ nhìn thấy). Đuôi xe buýt trồi sâu lên vỉa hè bên trái và đầu xe áp sát hàng rào trắng bên phải; người đi bộ (mẫu đồ be) đi ngang trước nửa phải thân xe.
- Nhận xét nhãn: `bus #1` (`[102, 46, 726, 292]`, `vis=0.986`) và `person #3` (`[530, 205, 52, 163]`, `vis=1.0`) có mask và bbox chính xác, ôm sát đối tượng.
- Cần cải thiện kịch bản: Siết chặt khoảng cách spawn xe buýt đúng 10–12 m và kiểm tra bề rộng đường để xe không trồi vỉa hè hay choán >75% khung hình; bố trí xe con ở làn bên cạnh để không bị che kín hoàn toàn; đổi đa dạng mẫu người đi bộ.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng lúc chập tối, có đèn tín hiệu đỏ hai bên, mặt đường ướt phản chiếu ánh đèn nhưng không thấy rõ hạt mưa hay sương mù. Xe buýt nằm gần vuông góc giữa ngã tư ở khoảng cách 10–12 m, không bị lỗi va chạm hạ tầng. Người đi bộ (vẫn mẫu đồ nâu be) đi sang trái ngay trước giữa thân xe buýt; hoàn toàn không thấy xe con hay người đi bộ nào khác trong ngã tư (chỉ 4 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[215, 80, 582, 237]`, `vis=0.988`) có mask ôm sát thân xe và gương chiếu hậu nhô ra bên phải, tách sạch phần bị người che; `person #3` (`[501, 210, 27, 126]`, `vis=1.0`) khớp sát, không sót nhãn.
- Cần cải thiện kịch bản: Bổ sung xe con phía trước và tăng mật độ xe/người lưu thông trong tầm nhìn tại ngã tư; đa dạng hóa góc yaw của xe buýt để bớt cảm giác đặt vuông góc cứng nhắc; đổi mẫu người đi bộ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường 2 làn hẹp ngay dưới gầm cầu vượt lúc chập tối. **Lỗi vật lý nghiêm trọng**: xe buýt chắn ngang đường hẹp khiến toàn bộ phần đầu xe (cản trước, kính lái) **đâm xuyên (clipping) vào trụ bê tông cầu vượt** bên lề phải, còn đuôi xe chồm sát mép trái. Người đi bộ (mẫu đồ be) đi sang trái trước bánh trước xe buýt; không có xe con hay người nào khác hiển thị (14 đối tượng ẩn).
- Nhận xét nhãn: `person #3` (`[583, 209, 41, 128]`, `vis=1.0`) chính xác. Mask của `bus #1` (`[150, 63, 594, 258]`, `vis=0.986`) bám đúng phần thân nhìn thấy, nhưng do đầu xe xuyên qua trụ cầu vượt và gương nhô ra phía bên kia trụ nên 2D bbox bị kéo trùm qua cả trụ bê tông (và `vis=0.986` không phản ánh lỗi xuyên vật cản) — cần loại bỏ frame này.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm 3D với trụ cầu/cột và bề rộng lòng đường trước khi spawn xe buýt; cấm spawn kịch bản chắn ngang ngay sát trụ cầu vượt.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư rộng gần cầu vượt trên cao, trời tối và mặt đường ẩm ướt. Xe buýt nằm ngang chắn đường, không đâm vật cản; người đi bộ (vẫn mẫu đồ be) băng sang phải trước nửa sau xe buýt gần vạch vàng đôi. Điểm tốt là có 1 xe con màu xanh đen bật đèn pha (`car #4`) ở phía trái bị đuôi xe buýt che một phần. Tuy nhiên phía sau xe buýt còn 1 xe con (`car #2`) bị che gần như hoàn toàn, chỉ lộ một chấm cực nhỏ dưới gầm (1 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[161, 60, 687, 271]`, `vis=0.985`), `person #3` (`[255, 206, 54, 154]`, `vis=1.0`) và `car #4` (`[49, 234, 129, 77]`, `vis=0.58`) đều rất chuẩn. **Lỗi nhãn nhiễu micro-bbox**: `car #2` (`[307, 294, 6, 2]`, `vis=0.001`) chỉ là vệt 6×2 px dưới gầm xe buýt, mắt thường không thể nhận ra — bắt buộc lọc bỏ trước khi huấn luyện.
- Cần cải thiện kịch bản: Thêm bộ lọc hậu xử lý loại bỏ nhãn `visibility < 0.10` hoặc kích thước bbox `< 15×15 px` (loại `car #2`); bổ sung người đi bộ phụ (có che khuất một phần) và đa dạng hóa ngoại hình `person #3`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Sai bối cảnh môi trường và lỗi vật lý**: cảnh chụp **bên trong hầm chui** (tường gạch trắng bên phải, đèn huỳnh quang trên trần, cột bê tông lớn bên trái), mất hoàn toàn điều kiện chập tối–mưa–mây–sương của S-01. Xe buýt chắn ngang lòng hầm hẹp khiến phần đuôi trái bị **cắt xuyên vào trụ bê tông hầm**, đầu xe sát tường phải; người đi bộ (mẫu đồ be) đi ngang trước bánh trước trong hầm rất phi thực tế. Không có xe con hiển thị (19 đối tượng ẩn).
- Nhận xét nhãn: Về mặt pixel, mask và bbox của `bus #1` (`[230, 74, 552, 249]`, `vis=0.862`, bị cột che phần đuôi trái) và `person #3` (`[574, 208, 44, 137]`, `vis=1.0`) khớp tốt, nhưng do sai hoàn toàn bối cảnh và có lỗi xuyên cột nên frame này không đạt chuẩn QC và phải loại.
- Cần cải thiện kịch bản: Loại bỏ toàn bộ waypoint trong hầm chui (tunnel) khỏi kịch bản S-01; bổ sung kiểm tra va chạm 3D với cột và tường hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường 2 làn hẹp dưới gầm cầu vượt, bên trái có ghế công viên/bụi cây, bên phải là tòa nhà gạch có cửa kính. **Lỗi vật lý (curb clipping)**: lòng đường quá hẹp so với chiều dài xe buýt nên đầu xe leo lên vỉa hè phải, **bánh trước lún/cắt phẳng trực tiếp vào mặt vỉa hè** và cản trước sát tường nhà, còn đuôi xe chồm qua vỉa hè trái. Người đi bộ (mẫu đồ be) đi ngang trước giữa thân xe; đường hoàn toàn trống xe khác (chỉ 1 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[159, 51, 683, 282]`, `vis=0.984`) và `person #3` (`[485, 206, 49, 153]`, `vis=1.0`) có mask và bbox khớp chính xác với pixel hiển thị (mask bánh trước bị cắt phẳng đúng theo phần lún vỉa hè). Không có nhãn rác hay sót nhãn.
- Cần cải thiện kịch bản: Chỉ spawn kịch bản trên đoạn đường có bề rộng lớn hơn chiều dài xe buýt cộng khoảng an toàn; thêm kiểm tra va chạm với bó vỉa/vỉa hè và tăng mật độ xe/người lưu thông xung quanh.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi nghiêm trọng nhất cả lô**: ảnh lại chụp **bên trong hầm chui tối** (mất sạch điều kiện thời tiết ngoài trời S-01), và **một cột bê tông lớn đâm xuyên thẳng qua giữa thân xe buýt**, cắt đôi xe thành 2 mảnh tách rời hai bên cột. Người đi bộ (mẫu đồ be) đứng áp sát ngay trong vùng bóng tối đen của cột bê tông, tương phản cực thấp nên gần như chìm hẳn vào nền tối trên ảnh RGB. Không có xe con nào khác (1 đối tượng ẩn).
- Nhận xét nhãn: Instance mask của `bus #1` (`[109, 59, 628, 274]`, `vis=0.66`) tách đúng 2 mảnh xe lộ ra hai bên cột, nhưng 2D bbox đơn phải trùm qua toàn bộ cột bê tông ở giữa (~34% diện tích bbox là cột hầm). `person #3` (`[304, 207, 53, 150]`, `vis=1.0`) đúng vị trí hình học nhưng gần như hòa vào nền tối trên RGB. Bắt buộc loại bỏ mẫu này.
- Cần cải thiện kịch bản: Cấm spawn trong hầm chui; bắt buộc kiểm tra giao cắt 3D giữa xe buýt với toàn bộ cột/tường tĩnh trước khi lưu frame; tránh đặt người đi bộ vào vùng bóng tối đặc sát vật cản (hoặc bật đèn pha xe ego chiếu rõ hơn).

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ có vạch qua đường lúc chập tối, mặt đường ướt bóng nhưng thiếu hạt mưa. Xe buýt nằm ngang trên vạch qua đường ở khoảng cách ~10–12 m, tiếp xúc mặt đường khá ổn. Người đi bộ (mẫu đồ be) băng ngang trước thân xe nhưng phần thân dưới khá tối, tương phản thấp. Điểm cộng là bên phải mũi xe buýt có xe con đỏ (`car #6`) bật đèn pha sáng đang chạy tới (bị mũi buýt che một phần đuôi); dưới gầm gần bánh sau thấy ánh đèn đỏ từ `car #2` (13 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[145, 69, 547, 248]`, `vis=0.987`), `person #3` (`[538, 211, 33, 117]`, `vis=1.0`) và `car #6` (`[664, 235, 57, 36]`, `vis=0.457`) ôm sát và chính xác. Riêng `car #2` (`[294, 283, 3, 3]`, `vis=0.002`) là **nhãn nhiễu micro-bbox 3×3 px** lọt khe sát bánh sau xe buýt, vô hình trên RGB — cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ nhãn có `visibility < 0.10` hoặc kích thước `< 15×15 px` (loại `car #2`); tăng chiếu sáng đèn pha xe ego để người đi bộ nổi hơn trước nền tối; đa dạng hóa trang phục người đi bộ.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới cầu vượt khung thép vàng, trời tối, mặt đường ướt bóng. Xe buýt nằm ngang chiếm trọn lòng đường với **mũi xe leo sát lên vỉa hè bên phải** trước tường gạch, gương chiếu hậu gần chạm tường/cột. Người đi bộ (mẫu đồ be) băng ngang giữa thân xe buýt; phía rất xa bên trái dưới gầm cầu có một chấm cực nhỏ của xe con (`car #4`), còn lại đường rất trống (4 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[211, 52, 654, 279]`, `vis=0.987`) và `person #3` (`[482, 209, 48, 146]`, `vis=1.0`) chính xác. Riêng `car #4` (`[113, 230, 9, 4]`, `vis=1.0`) tuy không bị che nhưng **quá xa và quá nhỏ (9×4 px)**, mắt thường không thể nhận diện là ô tô trên ảnh RGB — nên lọc bỏ theo ngưỡng kích thước tối thiểu.
- Cần cải thiện kịch bản: Kiểm tra ranh giới vỉa hè khi đặt xe buýt để mũi xe không leo lề; áp ngưỡng kích thước bbox tối thiểu (ví dụ `>= 15×15 px` hoặc diện tích `>= 200 px²`) để loại đối tượng quá xa như `car #4`; bổ sung xe/người ở cự ly trung bình.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đường hẹp/lối xuống hầm kẹp giữa hai bức tường cao lúc chập tối. **Lỗi spawn/va chạm nghiêm trọng**: xe buýt nằm ngang chắn kín đường với **phần đuôi xuyên thẳng (clip) sâu vào bức tường tối bên trái**, còn đầu xe và gương ép sát tường bên phải. Người đi bộ (mẫu đồ be) đứng sát mảng tường tối bên trái trước bánh sau xe buýt, cực kỳ tối và rất khó nhận diện trên ảnh RGB. Không thấy xe con nào (12 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[342, 78, 492, 243]`, `vis=0.797`) bị cắt thẳng mask theo mép tường trái do đuôi xe chìm hẳn vào tường (`vis` tụt xuống 0.797). `person #3` (`[383, 209, 29, 131]`, `vis=1.0`) đúng vị trí hình học nhưng chìm hẳn vào bóng tối. Cần loại bỏ frame lỗi này.
- Cần cải thiện kịch bản: Cấm spawn kịch bản xe buýt nằm ngang tại đoạn đường hẹp/lối hầm có tường sát hai bên (kiểm tra bề rộng mặt đường và collision box 3D trước khi đặt xe); tránh đặt người đi bộ vào góc tối khuất sáng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố đô thị có nhà cao tầng bên phải, mặt đường ướt có vạch vàng đôi ở giữa, không thấy hạt mưa. Xe buýt nằm ngang chắn qua 2 làn đường (bóng tiếp đất dưới bánh sau hơi yếu), bánh trước gần mép phải. Người đi bộ chính (`person #3`, mẫu đồ be) đi ngang gần đầu xe buýt; điểm cộng là có thêm người đi bộ thứ hai (`person #29`, mặc sơ mi caro) đứng trên vỉa hè bên phải. Tuy nhiên không có xe con nào hiển thị dù có tới 35 đối tượng ẩn.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`[97, 61, 670, 274]`, `vis=0.98`), `person #3` (`[665, 206, 53, 152]`, `vis=1.0`) và `person #29` (`[904, 207, 40, 92]`, `vis=0.999`) đều có mask và bbox ôm sát, sạch sẽ, không có nhãn nhiễu.
- Cần cải thiện kịch bản: Đảm bảo vật lý tiếp đất tự nhiên cho xe buýt trước khi chụp; bố trí lại xe con phía trước và xe tự do để có xe con lộ diện trong khung hình thay vì bị che kín toàn bộ 35 đối tượng; đa dạng hóa mẫu `person #3`.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu giao thông và dải phân cách/vỉa hè lúc chập tối, mặt đường ướt nhưng không thấy hạt mưa. Xe buýt nằm ngang chắn ngã tư với **bánh trước đè lên mép vỉa hè bên phải và gương chiếu hậu phải chạm/vướng vào cột đèn giao thông màu trắng**. Người đi bộ (vẫn mẫu đồ be) đi ngang trước bánh sau xe buýt, ánh sáng và bóng đổ khá rõ. Không thấy xe con hay người đi bộ phụ nào (10 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[227, 75, 598, 245]`, `vis=0.982`, có vết cắt nhỏ ở cần gương do cột đèn che) và `person #3` (`[404, 209, 40, 131]`, `vis=1.0`) có mask và bbox chính xác, sạch sẽ.
- Cần cải thiện kịch bản: Kiểm tra va chạm với cột đèn tín hiệu và mép vỉa hè khi đặt xe buýt nằm ngang; tăng mật độ xe con và người đi bộ nền xuất hiện trong tầm nhìn camera theo S-01; đa dạng hóa mẫu người đi bộ chính.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường có vỉa hè/cột đèn bên trái và tường bê tông cao dựng sát lề phải lúc chập tối. **Lỗi spawn/va chạm**: xe buýt nằm ngang đường với **mũi xe đâm sát vào bức tường bê tông bên phải** (đèn pha chiếu chói gắt lên tường, gương chạm tường). Người đi bộ (mẫu đồ be) đi ngang gần bánh trước xe buýt; dưới gầm đuôi xe buýt bên trái lấp ló 2 lốp/gầm của `car #2` kèm ánh đèn đỏ hắt xuống đường (34 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`[275, 89, 539, 226]`, `vis=0.985`) và `person #3` (`[599, 211, 38, 117]`, `vis=1.0`) có mask và bbox chuẩn xác. Riêng `car #2` (`[295, 278, 81, 11]`, `vis=0.094`) tạo thành **bbox dẹt bất thường (81×11 px)** chỉ gồm mép gầm/lốp dưới đuôi xe buýt do bị che >90% — nên lọc bỏ hoặc đánh dấu `ignore` để tránh gây nhiễu cho bài toán 2D detection.
- Cần cải thiện kịch bản: Kiểm tra khoảng trống hai bên lề đường trước khi đặt xe buýt chắn ngang để tránh đâm vào tường; dịch xe con phía trước lệch sang một bên hoặc nâng ngưỡng lọc `visibility >= 0.15` khi xuất nhãn; đa dạng hóa mẫu người đi bộ.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Lỗi spawn xe buýt xuyên/va chạm hạ tầng và sai bối cảnh hầm chui (~2/3 số ảnh):** Xe buýt luôn bị đặt gần như vuông góc (~90°) mà không kiểm tra bề rộng làn đường hay va chạm 3D, gây ra nhiều lỗi vật lý nghiêm trọng: 3 ảnh chụp hẳn trong hầm chui (`08`, `22`, `24` — mất hoàn toàn thời tiết ngoài trời của S-01, riêng ảnh `24` bị cột bê tông đâm xuyên đôi thân xe), xuyên thân cây (`02`), xuyên trụ cầu vượt (`20`), xuyên tường lối hầm (`27`), mũi xe đâm sát tường (`13`, `30`), bánh xe lún vào dải phân cách/vỉa hè (`10`, `15`, `23`) và nhiều ảnh leo lề/chạm cột đèn (`04`, `05`, `07`, `09`, `11`, `14`, `16`, `18`, `26`, `29`). Ngoài ra một số ảnh (`05`, `12`, `18`) đặt xe buýt quá gần camera (>70% bề rộng ảnh).
  2. **Đơn điệu tài sản và sai lệch mật độ/thời tiết so với kịch bản S-01:** Cả 30/30 ảnh đều lặp lại **duy nhất 1 mẫu xe buýt** ở cùng góc ngang và **duy nhất 1 mẫu người đi bộ chính mặc đồ nâu be (`person #3`)** luôn lộ diện 100% (`vis ≈ 1.0`). Mật độ hiển thị quá thưa so với thiết lập tối đa 40 xe / 20 người: chỉ 6/30 ảnh thấy xe con rõ ràng (`04`, `07`, `13`, `14`, `21`, `25`), chỉ 2/30 ảnh có người đi bộ thứ hai (`16`, `28`, đều đứng trên vỉa hè), trong khi có tới 10–41 đối tượng bị che khuất hoàn toàn (`HID`). Hiệu ứng Mưa 42 gần như không tạo ra hạt mưa rơi trên RGB, chủ yếu chỉ thấy mặt đường bóng ẩm (đôi chỗ lộ ô vuông tiling như ảnh `11`, `17`).
  3. **Nhãn auto-label có mask/box chuẩn cho vật rõ nhưng lọt nhiều nhãn nhiễu siêu nhỏ/lộ gầm (micro-bbox):** Các nhãn `bus` và `person` nhìn chung ôm rất sát pixel, nhưng do chưa có bộ lọc ngưỡng `visibility` và kích thước tối thiểu nên vẫn giữ lại nhiều nhãn `car` gần như vô hình dưới gầm xe buýt hoặc quá xa — điển hình `car #2` 6×2 px (`vis=0.001`, ảnh `21`), 3×3 px (`vis=0.002`, ảnh `25`), 77×5 px (`vis=0.012`, ảnh `05`), 80×6 px (`vis=0.028`, ảnh `13`), 38×9 px (`vis=0.031`, ảnh `08`), 81×11 px (`vis=0.094`, ảnh `30`), 82×18 px (`vis=0.183`, ảnh `07`) và chấm xa 9×4 px (`vis=1.0`, ảnh `26`).
- Tình huống còn thiếu:
  - **Người đi bộ bị xe buýt che khuất một phần (partial occlusion):** Đúng mục tiêu nguy hiểm nhất của S-01 là người đột ngột ló ra từ sau đầu/đuôi xe buýt (chỉ thấy nửa người hoặc đầu/chân, `vis` 0.25–0.7), nhưng cả 30 ảnh đều chỉ có `person #3` đứng lộ thiên hoàn toàn phía trước xe buýt (`vis ≈ 1.0`).
  - **Đa dạng đối tượng người đi bộ & góc tiếp cận:** Thiếu trẻ em, người mang ô/áo mưa, người đi xe hai bánh, nhóm nhiều người băng qua đường cùng lúc, và thiếu các góc xe buýt đỗ song song/chéo làn (không chỉ nằm vuông góc 90°).
  - **Điều kiện thời tiết & tầm nhìn khắc nghiệt thực sự:** Thiếu hạt mưa rơi dày, vũng nước bắn/lóa đèn pha ngược chiều, sương mù dày hơn, và bối cảnh đường phố hẹp/đông đúc kiểu Việt Nam (ngõ hẹp, giờ tan tầm, nhiều xe xen kẽ).
- Đề xuất kịch bản cho lần chạy sau:
  - **Ràng buộc vị trí & kiểm tra va chạm 3D (Spawn Validation):** Loại bỏ toàn bộ waypoint trong hầm chui và đường hẹp 1–2 làn có tường/trụ sát lề; chỉ chấp nhận điểm spawn khi 4 góc xe buýt nằm gọn trên `LaneType.Driving`, không giao cắt với cây/cột/tường/vỉa hè và khoảng cách ego–bus nằm đúng dải `10–12 m`. Xoay đa dạng góc yaw xe buýt (`0°–35°` đỗ sát lề hoặc chéo làn thay vì chỉ `~90°`).
  - **Đa dạng hóa nhân vật & tạo ca che khuất thật:** Ngẫu nhiên hóa blueprint người đi bộ (độ tuổi, trang phục tối/sáng, kích thước trẻ em/người lớn); bổ sung ít nhất 30–50% số frame có người đi bộ đang bước ra từ phía sau đầu/đuôi xe buýt (`visibility` trong khoảng `0.25–0.75`); sinh thêm 3–6 xe con và 2–5 người đi bộ nền nằm trong vùng FOV 90° phía trước camera thay vì rải ngẫu nhiên để bị che kín.
  - **Chỉnh thời tiết & hậu xử lý lọc nhãn:** Tăng `precipitation` lên `60–80`, `precipitation_deposits` lên `50–70`, `wetness` lên `75–90`, `fog_density` lên `20–35`, bật đèn pha xe ego để tăng tương phản ở cảnh tối; khi xuất nhãn 2D, áp bộ lọc loại bỏ (hoặc gắn cờ `ignore`) các đối tượng có `visibility < 0.10` hoặc kích thước bbox `< 15×15 px` (diện tích `< 225 px²`), đồng thời tự động loại các frame lỗi clipping nặng.
