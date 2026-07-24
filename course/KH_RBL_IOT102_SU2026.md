KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

**KẾ HOẠCH TRIỂN KHAI**

**RESEARCH-BASED LEARNING (RBL)**

**Môn IOT102 – Internet of Things**

*Summer 2026 | AI Reflection Edition*

| *Tài liệu này là kế hoạch triển khai RBL cho môn IOT102, bao gồm: Mô hình PBL+RBL, định hướng đề tài Drone/UAV, lộ trình 11 tuần, rubric cập nhật với AI Reflection 30%, AI Audit Log template và hướng dẫn thực hiện.* |
| --- |

https://aita-lab.github.io/ | Trang 1

KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

**1. Mục tiêu triển khai**

Môn học IOT102 được triển khai theo mô hình tích hợp Project-Based Learning (PBL) và Research-Based Learning (RBL), nhằm phát triển toàn diện năng lực kỹ thuật và nghiên cứu cho sinh viên.

• Giúp sinh viên thiết kế và triển khai hệ thống IoT end-to-end hoàn chỉnh • Phát triển tư duy giải quyết vấn đề kết hợp nghiên cứu khoa học

• Tăng cường năng lực: System Design, Embedded Programming, Data Analysis, Academic Writing

• Sử dụng AI có tư duy trong toàn bộ pipeline kỹ thuật (AI Reflection – 30% trọng số) • Hướng sinh viên tiệm cận với nghiên cứu thực tế, đặc biệt ở lĩnh vực Drone/UAV và AIoT

• Tạo nền tảng vững chắc cho Capstone Project và công bố khoa học **2. Mô hình học tập tích hợp PBL + RBL**

**2.1 Thành phần PBL – Xây dựng hệ thống IoT hoàn chỉnh**

• Sensor / Actuator → Data Acquisition

• MCU/SBC (ESP32, Raspberry Pi, PX4 Flight Controller) → Processing • Cloud / MQTT Broker / Database

• Dashboard / Mobile App / Ground Station

• Actuator Control (relay, motor, servo, ESC/UAV)

**2.2 Thành phần RBL – Nghiên cứu và viết báo**

• Literature Review (tìm kiếm và phân tích 6–10 bài báo IEEE/Scopus liên quan) • Xác định Research Questions (RQ) và Research Gap

• Thiết kế, thi công phần cứng và thu thập dữ liệu (nếu có)

• Đánh giá hệ thống theo metrics định lượng

• Viết Research Paper theo one-column IEEE format (5–8 trang) sử dụng LaTeX

**3. AI Reflection – Yêu cầu bắt buộc (30% trọng số)**

Bắt đầu Summer 2026, AI Reflection là thành phần CỐ ĐỊNH chiếm 30% trọng số trong toàn bộ rubric IOT102.

| *IOT102 FOCUS: AI Reflection đánh giá engineering decision, debugging, system trade-off và architecture reasoning.* |
| --- |

**3.1 AI Reflection đánh giá gì trong IOT102?**

**a) System Design Reflection**

• Giải thích AI đề xuất architecture/protocol/hardware gì

• Vì sao nhóm chọn / không chọn đề xuất của AI?

https://aita-lab.github.io/ | Trang 2

KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

• Ví dụ: AI đề xuất HTTP nhưng nhóm chuyển sang MQTT vì latency thấp hơn • Ví dụ: AI đề xuất Raspberry Pi nhưng nhóm dùng ESP32 vì power consumption

**b) Hardware / Protocol Trade-off (Human Delta đặc trưng IoT)**

• Đây là 'Human Delta' cực tốt cho IoT engineering

• Ví dụ so sánh: LoRa vs WiFi, MQTT vs HTTP, PX4 vs ArduPilot, Edge AI vs Cloud AI

• Sinh viên phải: giải thích decision + benchmark + contextual reasoning

**c) Code & Debug Reflection (rất quan trọng)**

• Chỉ ra AI sinh code gì, code lỗi gì, cách debug

• AI hallucinate API / library nào?

• Ví dụ: ChatGPT dùng sai GPIO API của ESP32-S3

• Ví dụ: AI viết MAVLink command không compatible firmware version

**d) Experiment Reflection**

• Không chỉ dùng AI để phân tích dữ liệu

• Phải: kiểm chứng metrics, phát hiện bias/noise, giải thích anomaly • Ví dụ: AI kết luận packet loss do WiFi yếu, nhóm xác định nguyên nhân do power instability

**3.2 AI Audit Log theo DTC – IOT102**

Trong IOT102, AI Audit Log nên được tổ chức theo 4 thành phần DTC:

| **DTC Component** | **AI Usage chính** | **Reflection cần thể hiện** |
| --- | --- | --- |
| Decomposition | AI gợi ý các modules hệ thống | Tại sao chia module thế này? AI chia sai ở đâu? Nhóm gộp/tách gì? |
| Pattern  Recognition | AI đề xuất architecture / protocol | Tại sao chọn MQTT thay HTTP? Tại sao ESP32 thay Raspberry Pi? Benchmark cụ thể |
| Abstraction | AI tạo block diagram /  system design | AI thiếu component gì? Nhóm thêm gì? Mức độ trừu tượng có phù hợp với yêu cầu không? |
| Process/Algorithm | AI generate firmware / code | Code AI sai ở đâu? Nhóm debug như thế nào? AI hallucinate API gì? |

**3.3 Oral Viva bắt buộc – IOT102**

| *Oral Viva rất quan trọng để chống AI bypass: GV hỏi: Vì sao chọn MQTT? Vì sao AI solution sai? Tại sao PID tuning như vậy? Nếu đổi sang LoRaWAN thì sao? Nếu SV chỉ copy AI → không trả lời được → trừ mạnh Reflection.* |
| --- |

**4. Định hướng đề tài**

**4.1 Smart IoT Systems**

https://aita-lab.github.io/ | Trang 3

KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

• Smart Parking, Smart Farm, Smart City

• Environmental monitoring (air quality, water level, noise)

• Smart Home Automation với MQTT + Node-RED

**4.2 Autonomous Systems**

• Robot tự hành (obstacle avoidance, line following, navigation)

• AGV (Automated Guided Vehicle) trong nhà máy

**4.3 AIoT (AI + IoT)**

• Computer Vision on Edge (object detection, face recognition)

• Edge AI với Jetson Orin Nano, ESP32-S3, Raspberry Pi

• Predictive Maintenance sử dụng ML trên dữ liệu cảm biến

**4.4 Distributed IoT & LoRa**

• LoRa / LoRaWAN multi-node monitoring

• Mesh network giám sát môi trường diện rộng

**4.5 Drone / UAV (Hướng trọng điểm Summer 2026)**

| **Hướng đề tài Drone** | **Ví dụ đề tài cụ thể** | **Stack công nghệ gợi ý** |
| --- | --- | --- |
| Autonomous  Waypoint Navigation | Drone tự hành theo tuyến đường định sẵn sử dụng GPS + PX4 | PX4 / ArduPilot, QGroundControl, MAVLink, GPS Neo-M8N |
| Obstacle Avoidance | Drone tránh vật cản động sử dụng LiDAR / ultrasonic /  stereo camera | PX4, ROS2, RPLIDAR, HC-SR04, OpenCV |
| Drone-based  Environmental  Monitoring | Thu thập dữ liệu nhiệt độ, độ ẩm, khí CO2 trên không theo lộ trình | ArduPilot, ESP32 payload, DHT22/MH-Z19, MQTT, Grafana |
| Visual Inspection & Image Capture | Drone chụp ảnh tự động và phân tích ảnh (crack detection, crop health) | Raspberry Pi Camera, OpenCV, YOLOv8 Edge AI, MAVLink |
| Drone Swarm  Coordination | Giao tiếp và điều phối giữa 2–3 drone mini qua LoRa / WiFi mesh | ESP32-S3, LoRa SX1276, PX4 Offboard, ROS2 multi-agent |
| Search & Rescue  Simulation | Drone quét khu vực, phát hiện mục tiêu, truyền về ground station | ArduPilot, OpenCV, MAVROS, Raspberry Pi, thermal sensor |
| Precision Agriculture Drone | Phun tưới / khảo sát cây trồng dựa trên dữ liệu NDVI từ  camera NIR | Multispectral camera, ArduPilot, NDVI analysis, cloud storage |
| Drone Indoor  Navigation (no GPS) | Bay indoor dùng optical flow + range sensor thay GPS | PX4, PMW3901 optical flow, VL53L1X ToF, MAVROS |

https://aita-lab.github.io/ | Trang 4

KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

**5. Lộ trình triển khai (11 tuần)**

| **Tuần** | **Nội dung**  **chính** | **Hoạt động PBL & RBL** | **Kết quả / Minh chứng** | **AI Reflection** |
| --- | --- | --- | --- | --- |
| 1 | Course  Introduction | Giới thiệu môn học, mục tiêu PBL & RBL, tổng quan IoT và định hướng đề tài | — | Giới thiệu AI Reflection framework và AI Audit Log |
| 2 | Topic  Proposal | Workshop NCKH, đề xuất đề tài, Problem Statement, pool Drone | Chủ đề project, Problem  Statement | Ghi lại AI gợi ý đề tài gì, nhóm chọn gì và tại sao |
| 3 | Literature  Review & RQ | Tìm tài liệu IEEE/Scopus, viết Mini-LR 2–3 trang, xác định RQ và Research Gap | Mini-LR, RQ, Novelty statement | Kiểm chứng paper AI đề xuất: fabrication? tóm tắt sai? |
| 4 | System  Design | Vẽ Block Diagram, thiết kế kiến trúc HW + SW, Drone: sơ đồ FC + sensor + comms | Block Diagram, Hardware Plan, System  Architecture | AI đề xuất architecture gì? Nhóm chọn gì? Tại sao (benchmark cụ thể)? |
| 5 | Hardware  Integration | Kết nối cảm biến, calibration, kiểm tra tín hiệu. Drone: lắp ráp, calibrate IMU/compass/ESC | Prototype HW cơ bản, Log data ban đầu | AI gợi ý wiring/config gì? Code AI sinh lỗi gì? Nhóm debug như thế nào? |
| 6 | Programming & Firmware | Vẽ Flowchart, lập trình firmware, kết nối cloud. Drone: config PX4/ArduPilot, mission planning | Flowchart, Code firmware cơ bản, Kết nối telemetry | AI generate firmware có hallucinate API không? Nhóm test và sửa gì? |
| 7  (OPA1) | Ongoing  Assessment 1 | Demo hardware + cảm biến, trình bày tiến độ 10–15 phút + Q&A. Drone: demo hover test | Block Diagram, Circuit Schematic, Flowchart cơ bản | Oral Viva: giải thích bất kỳ decision trong Audit Log đến hiện tại |
| 8 | Prototype  Completion | Hoàn thiện prototype, thu thập data 3–7 ngày, viết Methodology & Result sơ bộ | Prototype hoàn chỉnh, Dataset thô, Biểu đồ kết quả | AI phân tích data như thế nào? Nhóm kiểm chứng conclusions của AI không? |
| 9  (OPA2) | Ongoing  Assessment 2 | Demo end-to-end, nộp Draft Paper, peer review chéo giữa các nhóm | Demo end-to-end, Draft Paper v1, Báo cáo tiến độ | Oral Viva: tại sao protocol này? AI sai ở đâu? Nhật ký debug cụ thể |
| 10 | Refinement | Hoàn thiện HW, sửa prototype theo feedback, Mentor review paper IEEE | Paper Draft v2, Hệ thống ổn định, IEEE-format draft | AI gợi ý optimization gì? Nhóm áp dụng / không áp dụng gì? |
| 11  (Final) | Final  Evaluation | Final Demo live, trình bày 20 phút + Q&A, nộp Final Report, AI Audit Log hoàn chỉnh | Final Report, Research Paper IEEE, Dataset, GitHub, Video, Poster | Nộp AI Audit Log hoàn chỉnh + tổng kết Human Delta của cả dự án |

**6. Sản phẩm đầu ra**

• IoT / Drone prototype hoàn chỉnh (hoạt động ổn định, demo được live) • Research Paper IEEE format (5–8 trang) – nộp (PDF + LaTeX source code) • Dataset thu thập thực tế (3–7 ngày log dữ liệu)

https://aita-lab.github.io/ | Trang 5

KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

• GitHub repository (code, circuit schematic, README)

• Video demo hệ thống (bắt buộc – tối đa 5 phút)

• Slides trình bày (PowerPoint / PDF, 15–20 slides)

• FILE BẮT BUỘC MỚI: AI\_Audit\_Log.pdf / .md / .docx (xem Mục 7) • Poster nghiên cứu (tuỳ chọn – khuyến khích)

**Cấu trúc thư mục nộp bài:**

Tên folder: 26SU\_[ClassName]\_[GroupCode]\_IOT102\_FinalReport

Ví dụ: 26SU\_SE1830\_G1\_IOT102\_FinalReport

• Documents/ (Final Report .pdf + Slides .ppt/.pdf + AI\_Audit\_Log)

• VideoDemo/ (file video hoặc link .txt)

• SourceCode/ (firmware, scripts, config files)

**7. AI Audit Log Template – IOT102**

AI Audit Log trong IOT102 tập trung vào engineering decisions. Mỗi entry phải thể hiện rõ ràng Human Delta trong quá trình thiết kế và triển khai hệ thống.

**7.1 Cấu trúc AI Audit Log IOT102**

| **STT** | **Giai đoạn / DTC** | **Nội dung**  **Prompt** | **Phản hồi của AI** | **Quyết định & Reflection của nhóm** |
| --- | --- | --- | --- | --- |
| 1 | System Design  (Pattern  Recognition) | Generate  ESP32  MQTT  architecture for IoT  sensor  monitoring  system | AI đề xuất kiến trúc polling-based:  ESP32 → HTTP  REST → server  every 5s | DECISION: Nhóm đổi sang interrupt-driven + MQTT vì: (1) HTTP REST overhead cao, (2) polling làm giảm pin. Benchmark: MQTT giảm 40% power consumption theo paper [2023]. Human Delta: coi trọng power budget vì đề tài là battery-powered sensor node |
| 2 | Hardware Selection (Pattern  Recognition) | Compare  ESP32 vs  Raspberry  Pi for edge  AI drone  payload | AI đề xuất  Raspberry Pi với mô tả 'mạnh hơn, phù hợp AI hơn' | DECISION: Chọn ESP32-S3 vì: (1) power consumption 3.7V/500mA vs RPi 5V/2.5A, (2) ESP32-S3 có Neural Network Accelerator đủ để  run TFLite Micro, (3) drone payload weight limit. AI không xét đến power budget của drone – đây là Human Delta quan trọng |
| 3 | Firmware  (Process/Algorithm) | Write PX4  MAVLink  takeoff and waypoint  mission  code in  Python | AI viết code dùng mavutil.mavlink\_co nnection() và  send\_mav\_cmd() | DEBUG: Chạy thử → lỗi 'MAVLink connection timeout'. Phát hiện: AI dùng API của phiên bản MAVLink 1.0 nhưng firmware PX4 v1.14 dùng MAVLink 2.0. Sửa: đổi sang DroneKit và send\_waypoints(). Ghi nhận: AI không check firmware version – hallucinate API. |
| 4 | Protocol Selection (Pattern  Recognition) | LoRa vs  WiFi for  multi-drone | AI trả lời 'WiFi tốt hơn vì thông lượng | ANALYSIS: AI đưa ra kết luận quá đơn giản. Nhóm benchmark: WiFi 150Mbps nhưng range chỉ 50m; |

https://aita-lab.github.io/ | Trang 6

KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

|  |  | coordination: which is  better? | cao và setup đơn giản' | LoRa 250bps nhưng range 3km. Decision: dùng LoRa vì drone operation area lớn (campus). Human Delta: kết hợp cả hai –  LoRa cho long-range telemetry, WiFi cho close-range video stream. |
| --- | --- | --- | --- | --- |
| 5 | Data Analysis  (Process/Algorithm) | Analyze this packet loss data from  our drone  test: [data] | AI kết luận: 'packet loss cao (23%) do WiFi interference từ buildings' | VERIFICATION: Nhóm test thêm → phát hiện: packet loss chỉ cao khi drone bay qua điểm X (hàng cây). Nguyên nhân thật: RF absorption từ tán lá cây, không phải building interference. AI suy luận quá vội không có on-site context. Human Delta: contextual knowledge từ test thực tế. |
| 6 | Code Optimization (Process/Algorithm) | Optimize  this PID  controller for stable hover: [code] | AI đề xuất: tăng Kp = 0.8, giảm Kd =  0.1 để 'reduce  oscillation' | TEST RESULT: Áp dụng AI params → drone oscillate mạnh hơn, không ổn định. Nhóm thử manual tuning: Kp = 0.4, Ki = 0.05, Kd = 0.3. AI không có dữ liệu về trọng lượng payload cụ thể của drone này. PID parameters phụ thuộc nhiều vào hardware characteristics mà AI không có. Human Delta: empirical tuning trên hardware thực tế. |

| *YÊU CẦU TỐI THIỂU IOT102: ≥8 entries, phải có ít nhất: 1 entry về hardware selection trade-off, 1 entry về code debugging (AI hallucinate API), 1 entry về experiment verification. Đây là 3 loại Human Delta đặc trưng cho IoT engineering.* |
| --- |

**7.2 Ví dụ log mạnh cho đề tài Drone**

| **Prompt (tóm tắt)** | **Lỗi AI hoặc điểm cần ghi nhận** | **Human Delta** |
| --- | --- | --- |
| Generate ESP32 MQTT architecture | AI dùng polling → nhóm đổi sang interrupt-driven | Power consumption optimization, hardware constraints |
| PX4 obstacle avoidance algorithm | AI thiếu failsafe handling khi sensor fail | Safety-critical design, real-world testing |
| LoRa packet retry  mechanism | AI chưa xét packet collision trong multi-drone scenario | Network protocol understanding, system-level thinking |
| MAVLink command to change altitude | AI dùng deprecated API từ MAVLink 1.0 | Firmware version compatibility, field debugging |
| Analyze sensor data  noise pattern | AI kết luận sai nguyên nhân noise | On-site testing, physical  understanding của environment |

**8. Đánh giá và Rubric**

| *CẬP NHẬT SUMMER 2026: Rubric đã được nâng cấp với AI Reflection + AI Audit Log CỐ ĐỊNH 30% trọng số. Cấu trúc mới: Reflection (30%) + Block Diagram (10%) + Flowchart (10%) + Prototype/Demo (20%) + Final Report (15%) +*  *Presentation+Q&A+Oral Viva (15%).* |
| --- |

https://aita-lab.github.io/ | Trang 7

KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

**8.1 Rubric chấm Final Project (100 điểm)**

| **#** | **Tiêu chí đánh giá** | **Mô tả** | **Điểm tối đa** |
| --- | --- | --- | --- |
| 1 | AI Reflection + Audit Log (BẮT BUỘC) | Đánh giá chất lượng AI Audit Log: số lượng entries, độ sâu phân tích, Human Delta rõ ràng, Oral Viva trả lời tốt. KHÔNG CÓ Audit Log = KHÔNG TÍNH ĐIỂM TOÀN BỘ. | 30 |
| 2 | Block Diagram | Phân tích sơ đồ khối: nguyên lý hoạt động, đầy đủ thành phần, thể hiện AI Reflection trong design choice | 10 |
| 3 | Flowchart / Algorithm | Đánh giá lưu đồ lập trình: logic điều khiển, xử lý ngoại lệ, thể hiện debugging AI-generated code | 10 |
| 4 | Prototype /  Demonstration | Demo hệ thống hoạt động đúng thiết kế (live demo). Drone: demo flight mission đầy đủ. | 20 |
| 5 | Final Report Document | Báo cáo cuối kỳ: cấu trúc, nội dung, format IEEE, kèm AI Audit Log trong Report | 15 |
| 6 | Presentation + Q&A + Oral Viva | Trình bày rõ ràng (10%), Q&A (5%) + Oral Viva AI: GV hỏi về bất kỳ decision trong Audit Log | 15 |
|  | **Tổng cộng** |  | **100** |

**8.2 Rubric chi tiết AI Reflection + Audit Log (30 điểm)**

| **Mức độ** | **Điểm** | **Mô tả chi tiết** |
| --- | --- | --- |
| Xuất sắc | 27–30 | Audit Log có ≥8 entries chất lượng cao. Mỗi entry có Prompt + AI output + Reflection sâu. Phát hiện nhiều lỗi AI (hallucinate API, incorrect recommendation, missing constraints). Human Delta rõ ràng. Oral Viva: trả lời bất kỳ câu hỏi về bất kỳ entry, có giải thích sâu sắc, có cơ sở. |
| Tốt | 21–26 | Audit Log có ≥6 entries. Phát hiện ít nhất 2 loại lỗi AI. Human Delta hiện diện nhưng chưa rõ ràng. Oral Viva: trả lời được nhưng đôi khi thiếu depth hoặc cụ thể. |
| Đạt | 15–20 | Audit Log có ≥4 entries. Phát hiện được ít nhất 1 lỗi AI. Reflection còn nông (chỉ ghi 'AI sai' mà không giải thích cụ thể). Oral Viva: trả lời được các câu cơ bản. |
| Cần cải  thiện | 8–14 | Audit Log có <4 entries hoặc chỉ liệt kê prompt mà không có Reflection. Không phát hiện lỗi AI nào. Oral Viva: khó trả lời hoặc trả lời không chính xác. |
| Chưa đạt | 0–7 | Không có Audit Log hoặc Audit Log trống (chỉ có prompt, không có phân tích). Oral Viva: không trả lời được. HOẶC: Audit Log rõ ràng là AI tự viết (không phù hợp với process thực tế của dự án). |

**8.3 Quy trình đánh giá Final Project**

• GV phụ trách chuẩn bị Phiếu chấm điểm theo mẫu

• Gửi toàn bộ tài liệu cho Hội đồng trước ít nhất 1 ngày: Phiếu chấm + Documents nhóm + AI Audit Log

• Hội đồng gồm 2 GV đọc tài liệu, đánh giá sơ bộ theo Rubric trước buổi chấm • Chấm điểm chính thức trong buổi demo: điểm 2 GV không lệch quá 20/100 • GV phụ trách tính điểm trung bình, gửi xác nhận, nhập điểm vào FUGE

https://aita-lab.github.io/ | Trang 8

KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

| *ORAL VIVA PROCEDURE: GV chọn ngẫu nhiên 1–2 entries từ AI Audit Log, hỏi: (1) Tại sao viết prompt này? (2) AI sai ở đâu? (3) Nhóm xử lý như thế nào? (4) Nếu có hướng khác thì sao? Điểm Oral Viva tích hợp vào phần Q&A (15 điểm tổng).* |
| --- |

**9. Hướng dẫn thực hiện – Cập nhật AI Reflection 9.1 Checklist Tuần 1–3 (Setup & Research)**

| **Check** | **Hạng mục kiểm tra** |
| --- | --- |
| ☐ | Chọn đề tài và Problem Statement đã được GV phê duyệt |
| ☐ | Bắt đầu AI Audit Log ngay từ Tuần 2 (ghi lại AI gợi ý đề tài gì) |
| ☐ | Mini Literature Review 2–3 trang (có kiểm chứng paper AI đề xuất) |
| ☐ | Research Question và Novelty Statement rõ ràng |
| ☐ | Có ít nhất 2 entries trong AI Audit Log từ Literature Review |

**9.2 Checklist OPA1 – Tuần 7**

| **Check** | **Hạng mục kiểm tra** |
| --- | --- |
| ☐ | Block Diagram đầy đủ, thể hiện AI Reflection trong design choice |
| ☐ | Circuit Schematic chính xác |
| ☐ | Flowchart logic điều khiển hoàn chỉnh |
| ☐ | Prototype phần cứng cơ bản hoạt động |
| ☐ | AI Audit Log có ít nhất 4 entries từ giai đoạn Design và Hardware |
| ☐ | Mỗi thành viên có thể giải thích bất kỳ entry trong Audit Log (chuẩn bị Oral Viva) |

**9.3 Checklist OPA2 – Tuần 9**

| **Check** | **Hạng mục kiểm tra** |
| --- | --- |
| ☐ | Demo end-to-end (sensor → process → visualize → control) |
| ☐ | Draft Paper v1: Intro, LR, Methodology, Result cơ bản |
| ☐ | AI Audit Log cập nhật với các entries từ giai đoạn Programming và Data Collection |
| ☐ | Có ít nhất 1 entry về debugging AI-generated code (hallucinate API hoặc incorrect logic) |
| ☐ | Có ít nhất 1 entry về hardware/protocol trade-off decision |
| ☐ | Peer review chéo theo checklist |

**9.4 Checklist Final Submission – Tuần 11**

| **Check** | **Hạng mục kiểm tra** |
| --- | --- |

https://aita-lab.github.io/ | Trang 9

KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

| ☐ | IoT / Drone prototype hoàn chỉnh và demo được live |
| --- | --- |
| ☐ | Research Paper IEEE format (5–8 trang) – PDF + LaTeX source |
| ☐ | Dataset thu thập thực tế (3–7 ngày) |
| ☐ | GitHub repository (code, schematic, README) |
| ☐ | Video demo (tối đa 5 phút) |
| ☐ | Slides trình bày (15–20 slides) |
| ☐ | AI Audit Log hoàn chỉnh (≥8 entries, PDF/MD/DOCX) |
| ☐ | Tất cả thành viên có thể giải thích bất kỳ entry trong Audit Log cho Oral Viva |

**10. Hạ tầng và thiết bị**

**10.1 Thiết bị IoT chung**

• ESP32 / ESP32-CAM / ESP32-S3

• Sensors: DHT22, MQ-series, PIR, ultrasonic, LiDAR RPLIDAR • Actuators: relay, servo, DC motor, stepper

• LoRa modules: SX1276, RAK811

• Raspberry Pi 4/5 (server, AI inference)

• Jetson Orin Nano (Edge AI)

**10.2 Phần mềm và nền tảng (gợi ý)**

• Overleaf (LaTeX, IEEE template)

• MQTT Broker (HiveMQ / Mosquitto), Node-RED, Grafana • GitHub / GitLab (version control)

• QGroundControl / Mission Planner (drone ground station)

**11. Kỳ vọng đạt được – Summer 2026**

**11.1 Đầu ra học thuật**

• 100% nhóm hoàn thành hệ thống IoT / Drone prototype hoạt động • 80%+ nhóm nộp Research Paper đạt chuẩn IEEE format • 90%+ nhóm nộp AI Audit Log đầy đủ và chất lượng

• Ít nhất 3 nhóm/lớp có paper đủ chất lượng nộp hội nghị quốc tế

**11.2 Phát triển năng lực sinh viên**

• Kỹ năng kỹ thuật: embedded systems, IoT protocols, UAV/flight control • Kỹ năng nghiên cứu: literature review, research design, academic writing • Năng lực AI: sử dụng AI có tư duy, phát hiện lỗi AI, Human Delta rõ ràng • Kỹ năng mềm: teamwork, presentation, peer review, time management

https://aita-lab.github.io/ | Trang 10

KẾ HOẠCH TRIỂN KHAI RBL – MÔN IOT102 | Summer 2026 | AI Reflection Edition

**11.3 Định hướng dài hạn**

• Pipeline kế thừa RBL: IOT102 → Capstone → Publication → AiTA Lab Research • Mở rộng đề tài Drone sang IoT nâng cao và nghiên cứu AIoT trong các HK tiếp theo

• Xây dựng Research Topic Pool Drone cho các khoá sau

• AI Audit Log portfolio → OJT-AI Ready: sinh viên mang AI vào doanh nghiệp

| *TÀI LIỆU HỖ TRỢ:*  *– Bảng đề tài tham khảo: https://docs.google.com/spreadsheets/d/1- OdbZyYwjYNr6gR3bPPp4q27OhVLH\_qtTLJ0q2757GY*  *– Thư viện bài báo IoT: https://drive.google.com/drive/folders/1mwmUb\_\_tBkNbtxqIV q667lODGBprtlF*  *– AITA Lab: https://aita-lab.github.io/* |
| --- |

https://aita-lab.github.io/ | Trang 11