# Ảnh sinh bằng AI

- **Model / công cụ:** Stable Diffusion XL Base 1.0 (`stabilityai/stable-diffusion-xl-base-1.0`, `fp16`, `safetensors`) chạy trên Kaggle Notebook (GPU T4/P100), sinh ở độ phân giải `1024×576` (`num_inference_steps=28`, `guidance_scale=7.5`) và resize về `960×540` (cùng tỷ lệ 16:9 với ảnh CARLA). Tuân thủ giấy phép CreativeML OpenRAIL++-M của model.
- **Prompt (ghi các prompt đã dùng):**
  - *Negative prompt chung:* `cartoon, anime, 3d render, painting, watermark, text, logo, blurry, deformed, extra limbs, distorted car, crooked wheels`
  - **G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ (5 ảnh giữ lại: `g1_01`, `g1_03`, `g1_04`, `g1_05`, `g1_06`):**
    - `dashcam photo, Vietnamese residential street, daytime, a young child with backpack stepping out from behind a parked blue city bus, silver sedan in left lane, realistic`
    - `dashcam photo, tree-lined Hanoi street, overcast morning, two school children stepping onto crosswalk from behind a parked city bus, white car ahead`
    - `dashcam photo, Ho Chi Minh City suburban street, daylight, small child stepping out from behind rear corner of parked bus, pedestrian on sidewalk, SUV ahead`
    - `dashcam photo, Vietnamese urban street near apartments, afternoon sun, child stepping out from behind a red-yellow Hanoi bus at bus stop, two cars in left lane`
    - `dashcam photo, Vietnamese neighborhood road, daytime, child walking out into street partially hidden by a parked passenger bus, oncoming car`
  - **G2 — Đêm mưa, người băng qua đường (6 ảnh giữ lại: `g2_01`–`g2_06`):**
    - `dashcam photo, Hanoi street at night, heavy rain, visible rain streaks in headlights, pedestrian in raincoat crossing zebra crosswalk in front of city bus and car, wet road reflections`
    - `dashcam photo, Ho Chi Minh City avenue at night, pouring rain, glowing streetlamps reflecting on wet asphalt, two pedestrians with umbrellas crossing street, taxi and bus nearby`
    - `dashcam photo, Vietnamese intersection at night during rainstorm, pedestrian in dark jacket crossing wet crosswalk lit by headlights, parked bus on right, two cars ahead`
    - `dashcam photo, rainy night on Vietnamese boulevard, shimmering wet asphalt, pedestrian in yellow raincoat crossing near stopped green bus, oncoming car headlights`
    - `dashcam photo, Vietnamese city street at night in heavy rain, pedestrian with umbrella crossing road partially occluded by parked dark car, city bus turning ahead`
    - `dashcam photo, Hanoi street at night, heavy rain and puddles reflecting neon lights, a large red-and-yellow city bus parked diagonally ahead, a pedestrian in a raincoat hurrying across the wet road directly in front of the bus, realistic candid photo` *(đợt sinh bổ sung cho đúng pha người băng qua trước xe buýt đêm mưa)*
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ (5 ảnh giữ lại: `g3_01`, `g3_02`, `g3_04`, `g3_05`, `g3_06`):**
    - `dashcam photo, narrow Vietnamese alley ngo in Hanoi, daytime, two cars parked tightly on right side, three pedestrians walking along lane, tube houses`
    - `dashcam photo, tight Vietnamese residential alley, morning daylight, parked SUVs squeezing narrow lane, pedestrians walking with groceries, motorbike rider approaching`
    - `dashcam photo, sunlit narrow Vietnamese neighborhood street, parked cars on both sides, woman walking with child and two pedestrians ahead`
    - `dashcam photo, narrow Hanoi old quarter side street, daytime, compact cars parked along curb, three pedestrians walking and small minibus ahead`
    - `dashcam photo, tight Vietnamese urban side street, daytime, parked hatchback and van on left, pedestrians walking near curb, motorbike rider ahead`
  - **G4 — Sương mù hoặc ngược sáng (5 ảnh giữ lại: `g4_02`–`g4_06`):**
    - `dashcam photo, Vietnamese provincial road in thick misty fog, hazy silhouettes of passenger bus and sedan ahead, person standing on roadside curb`
    - `dashcam photo, Vietnamese urban avenue with harsh low-angle morning sun glare backlighting straight into camera, silhouette of pedestrian crossing in front of bus and two cars`
    - `dashcam photo, late afternoon strong sunset backlighting on Vietnamese tree-lined road, lens flare washing out contrast, city bus ahead, car on left, two pedestrians at crosswalk`
    - `dashcam photo, early morning heavy fog on Vietnamese bridge approach road, glowing headlights piercing mist, large bus, white car, pedestrian on right sidewalk`
    - `dashcam photo, Vietnamese highway in thick fog and glare, passenger bus and dark SUV ahead with brake lights, person walking on right shoulder`
  - **G5 — Giờ tan tầm đông đúc (5 ảnh giữ lại: `g5_01`, `g5_03`, `g5_04`, `g5_05`, `g5_06`):**
    - `dashcam photo, crowded Hanoi city street at late afternoon rush hour, large blue-yellow city bus, three cars and taxis in traffic, motorbike riders and pedestrians crossing`
    - `dashcam photo, congested Vietnamese urban intersection at rush hour, green city bus merging from right, cars packed ahead, motorbike riders and pedestrians crossing`
    - `dashcam photo, bustling Vietnamese commercial street at rush hour, overcast afternoon, bus stopped at crowded stop, three cars in adjacent lanes, pedestrians crossing`
    - `dashcam photo, heavy rush-hour traffic near Vietnamese overpass, glowing red brake lights, passenger bus, sedans and SUVs, motorbike riders, pedestrians crossing foreground`
    - `dashcam photo, packed Vietnamese city avenue at 5pm rush hour, red-yellow bus, several cars, people riding scooters and pedestrians crossing zebra stripes`
- **Số ảnh sinh ra:** 36 (30 ảnh đợt 1 cho 5 nhóm + 6 ảnh đợt 2 bổ sung cho ca người băng trước xe buýt đêm mưa) · **Số ảnh giữ lại:** 26 (`G1: 5`, `G2: 6`, `G3: 5`, `G4: 5`, `G5: 5`; tổng 244 bounding box trong `ai_images/boxes.xml`: 112 `person`, 85 `car`, 47 `bus`).
  - *10 ảnh đã loại bỏ do lỗi nặng hoặc lệch kịch bản:*
    - Đợt 1 (5 ảnh): `g1_02.png` (sai góc nhìn chụp ngang vào cửa nhà), `g2_06.png` cũ (xe buýt biến dạng chồng tầng, đèn đỏ lơ lửng không cột), `g3_03.png` (vật thể nhòe nát giữa đường, thùng bán tải dính liền đầu xe van), `g4_01.png` (sương mù che kín hoàn toàn thân xe), `g5_02.png` (bầu trời chiếm ~80% khung hình, nhiều ô tô dính liền biến dạng).
    - Đợt 2 bổ sung G2 (5 ảnh): 2 ảnh bị thiếu hoàn toàn xe buýt, 2 ảnh có xe buýt nhưng lòng đường phía trước không có người băng qua, và 1 ảnh chụp ngang hông có thanh đèn neon lơ lửng phi lý trên nóc xe — chỉ giữ lại 1 ảnh đạt chuẩn nhất làm `g2_06.png`.
- **Lỗi thường gặp ở ảnh AI:**
  1. **Chữ và biển số vô nghĩa (gibberish text):** Bảng đèn LED tuyến xe buýt, biển hiệu cửa hàng và biển số xe hầu như luôn bị méo chữ.
  2. **Biến dạng hình học & vật thể dính liền:** Khi cảnh đông hoặc ở xa, thân xe dễ bị gộp dính vào nhau (`g2_06`, `g3_03`, `g5_02`), khuôn mặt/tay chân người đi bộ bị mờ hoặc mảnh bất thường (`g1_04`, `g4_03`), thỉnh thoảng xuất hiện vật thể lơ lửng (ô không rõ người cầm ở `g2_02`, đèn giao thông không cột ở `g2_06`).
  3. **Bố cục hạ tầng và góc camera thiếu ổn định:** Một số ảnh bị lệch khỏi góc nhìn dashcam chuẩn (hơi cao như góc nhìn từ cầu vượt ở `g5_03`, `g5_06`, hoặc cột điện mọc giữa đường ở `g1_04`, vạch kẻ đường cong/dày bất thường ở `g1_06`, `g5_06`).
  4. **Khó kiểm soát chính xác vị trí tương đối:** Prompt yêu cầu trẻ em bước ra ngay từ sau xe buýt nhưng model thường đặt người đi bộ cạnh/trước xe buýt hoặc rải rác trên vỉa hè thay vì đúng pha che khuất mong muốn.
- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn CARLA:**
    - *Độ chân thực thị giác & ánh sáng tự nhiên cao hơn hẳn:* Hiệu ứng mưa đêm phản chiếu đèn, ánh nắng ngược sáng (lens flare), sương mù dày và chất liệu mặt đường trông gần ảnh thực tế hơn nhiều so với render 3D có tiling/bóng yếu của CARLA.
    - *Đa dạng bối cảnh Việt Nam và đối tượng:* Dễ dàng tạo ra nhà ống, ngõ hẹp, xe máy chen chúc giờ tan tầm, nhiều kiểu xe buýt/ô tô/trang phục/độ tuổi người đi bộ khác nhau — khắc phục triệt để tình trạng lặp 1 mẫu xe buýt và 1 mẫu người áo be ở cả 30 ảnh CARLA.
  - **Kém CARLA:**
    - *Không có nhãn tự động (ground truth):* CARLA sinh sẵn bbox, instance/semantic mask và chỉ số `visibility` chính xác theo pixel; ảnh AI buộc phải lọc thủ công và tự gán nhãn từng box (dễ tốn công và có sai số con người ở vùng mờ/đông).
    - *Thiếu kiểm soát tham số chính xác & nhất quán vật lý:* Không thể đặt chính xác khoảng cách 10–12 m, góc camera pitch −5°/FOV 90° hay tái lập chuỗi frame liên tiếp theo thời gian như CARLA; đồng thời hay phát sinh lỗi ảo giác (biến dạng vật thể, chữ méo, sai góc nhìn) buộc phải có bước QC loại bỏ ảnh hỏng.
