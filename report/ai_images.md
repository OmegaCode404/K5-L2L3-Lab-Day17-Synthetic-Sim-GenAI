# Ảnh sinh bằng AI

- **Model / công cụ:** `stabilityai/stable-diffusion-xl-base-1.0` (SDXL 1.0, giấy phép OpenRAIL++) chạy bằng `diffusers` (`StableDiffusionXLPipeline`, `torch.float16`) trên Google Colab (T4 GPU), kích thước `1024×576` (16:9), `num_inference_steps=30`, `guidance_scale=7.0`.
- **Prompt (các prompt đã dùng):**
  - **G1 (Trẻ em & xe buýt đỗ):** `realistic dashcam photo, Vietnamese residential street, daytime, a child stepping out from behind a parked city bus, cars on road, wide angle, natural lighting`
  - **G2 (Đêm mưa):** `realistic dashcam photo, Hanoi street at night, heavy rain, wet asphalt reflections, pedestrian crossing road in front of bus and cars, headlights, wide angle`
  - **G3 (Ngõ hẹp ban ngày):** `realistic dashcam photo, narrow Vietnamese alley, daytime, parked cars along roadside, people walking, natural street photography, wide angle`
  - **G4 (Sương mù):** `realistic dashcam photo, Vietnamese road in dense morning fog, city bus and cars ahead with headlights on, pedestrian walking on roadside, low visibility`
  - **G5 (Giờ tan tầm đông đúc):** `realistic dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians crossing, busy urban traffic, wide angle`
  - **Negative prompt chung:** `3d render, cgi, cartoon, anime, painting, blurry, low quality, deformed person, extra limbs, distorted car, distorted bus, watermark, text, hud, timestamp, split screen`
- **Số ảnh sinh ra:** 30 (6 ảnh/nhóm × 5 nhóm) · **Số ảnh giữ lại:** 25 (5 ảnh/nhóm × 5 nhóm; loại 5 ảnh `g1_03.png`, `g2_06.png`, `g3_03.png`, `g4_04.png`, `g5_02.png` do thiếu đối tượng chính của kịch bản, lỗi chữ biển báo hoặc góc camera quá cao/đám đông bệt chi tiết). Tổng số nhãn đã gán trong `ai_images/boxes.xml`: **155 box** (`car`: 98, `person`: 41, `bus`: 16).
- **Lỗi thường gặp ở ảnh AI:**
  1. Model đôi khi bỏ sót một phần yếu tố phụ trong prompt phức tạp (ví dụ một số ảnh `G1` có xe buýt và phố Việt Nam nhưng thiếu trẻ em bước ra từ sau xe; `G2` ít người đi bộ băng qua đường).
  2. Chữ trên biển số xe, bảng hiệu cửa hàng và biển báo giao thông bị biến dạng hoặc ra ký tự vô nghĩa.
  3. Ở cảnh đông đúc (`G5`) hoặc sương mù dày (`G4`), người đứng xa hoặc cụm người trên vỉa hè dễ bị bệt chi tiết, khó tách ranh giới khi gán box.
  4. Một vài ảnh `G5` có góc camera hơi cao so với góc dashcam thực tế trên xe con.
- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn CARLA:** Tái hiện rất chân thực bối cảnh Việt Nam (nhà ống, dây điện, ngõ hẹp, xe máy, mẫu xe buýt và ô tô đa dạng); thời tiết mưa đêm (`G2`) và sương mù (`G4`) rõ nét, tự nhiên hơn hẳn lô CARLA; không bị lỗi vật lý như xe đâm xuyên cây hay cột hầm chui.
  - **Kém CARLA:** Không có ground-truth tự động (bounding box, instance/semantic mask, visibility) nên phải gán nhãn thủ công; khó kiểm soát chính xác tuyệt đối vị trí/tư thế từng vật thể theo kịch bản (như ép người đi bộ đứng khuất 50% sau xe buýt); chi tiết nhỏ ở xa và chữ viết vẫn còn hiện tượng biến dạng nhẹ.
