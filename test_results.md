(.venv) PS D:\VIN_AI\Thuc Hanh\assignments\lab4_agent> python agent.py      
D:\VIN_AI\Thuc Hanh\assignments\lab4_agent\.venv\Lib\site-packages\langchain_core\_api\deprecation.py:25: UserWarning: Core Pydantic V1 functionality isn't compatible with Python 3.14 or greater.
  from pydantic.v1.fields import FieldInfo as FieldInfoV1
============================================================
TravelBuddy — Trợ lý Du lịch Thông minh
Gõ 'quit' để thoát
============================================================

Bạn: Xin chào, Tôi đang muốn đi du lịch nhưng chưa biết đi đâu

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Chào bạn! Bạn có ý tưởng về điểm đến nào ở Việt Nam mà bạn thích không? Hay bạn muốn tôi gợi ý một vài địa điểm hấp dẫn cho chuyến du lịch của bạn? Bên cạnh đó, bạn đang có ngân sách dự kiến cho chuyến đi chưa?     

Bạn: Tìm giúo tôi chuyến bay từ Hà Nội đi Đà Nẵng

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
Trả lời trực tiếp

TravelBuddy: Chuyến bay từ Hà Nội đi Đà Nẵng có các lựa chọn sau:

1. **VietJet Air**
   - Giờ bay: 08:30
   - Giờ đến: 09:50
   - Giá vé: 890.000 VNĐ (hạng thường)

2. **Bamboo Airways**
   - Giờ bay: 11:00
   - Giờ đến: 12:20
   - Giá vé: 1.200.000 VNĐ (hạng thường)

3. **Vietnam Airlines**
   - Giờ bay: 06:00
   - Giờ đến: 07:20
   - Giá vé: 1.450.000 VNĐ (hạng thường)

4. **Vietnam Airlines**
   - Giờ bay: 14:00
   - Giờ đến: 15:20
   - Giá vé: 2.800.000 VNĐ (hạng thương gia)

Nếu bạn cần thêm thông tin hay muốn đặt vé, hãy cho mình biết nhé!

Bạn: Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
Gọi tool: search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 2500000})
[{'name': '9Station Hostel', 'stars': 2, 'price_per_night': 200000, 'area': 'Dương Đông', 'rating': 4.5}, {'name': 'Sol by Meliá', 'stars': 4, 'price_per_night': 1500000, 'area': 'Bãi Trường', 'rating': 4.2}, {'name': 'Lahana Resort', 'stars': 3, 'price_per_night': 800000, 'area': 'Dương Đông', 'rating': 4.0}]
Trả lời trực tiếp

TravelBuddy: Chuyến bay:
- Hãng: VietJet Air, Giờ bay: 16:00 - 18:15, Giá vé: 1.100.000 VND (khứ hồi thì bạn sẽ cần đặt thêm giá vé về nữa)

Khách sạn:
3. Sol by Meliá (4 sao) - 1.500.000 VND/đêm - Bãi Trường - Đánh giá: 4.2/5
   (Tổng cho 2 đêm: 3.000.000 VND)

Tổng chi phí ước tính:
- Nếu chọn 9Station Hostel thì tổng chi phí chỉ với vé máy bay (1.100.000 + 400.000) = 1.500.000 VND, còn dư 3.500.000 VND cho chi phí khác.
- Nếu chọn Lahana Resort thì tổng chi phí (1.100.000 + 1.600.000) = 2.700.000 VND, còn dư 2.300.000 VND cho chi phí khác.
- Nếu chọn Sol by Meliá thì tổng chi phí (1.100.000 + 3.000.000) = 4.100.000 VND, còn dư 900.000 VND cho chi phí khác.

Gợi ý thêm: Bạn có thể cân nhắc chọn 9Station Hostel để tiết kiệm chi phí và có nhiều ngân sách cho việc ăn uống, vui chơi tại Phú Quốc. Nếu muốn trải nghiệm tốt hơn, có thể chọn Lahana Resort hoặc Sol by Meliá. Hãy cho mình biết nếu bạn cần thêm thông tin hay yêu cầu khác nhé!

Bạn: Tôi muốn đặt khách sạn

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Bạn có thể cho mình biết bạn muốn đặt khách sạn ở thành phố nào và ngân sách tối đa của bạn là bao nhiêu không? Mình sẽ giúp bạn tìm lựa chọn tốt nhất!

Bạn: Giải giúp tôi bài tập lập trình Python về linked list

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Rất tiếc, nhưng mình chỉ có thể giúp bạn với các yêu cầu liên quan đến du lịch. Nếu bạn cần tìm chuyến bay, khách sạn hay lập kế hoạch cho chuyến đi, hãy cho mình biết nhé!

Bạn: q
(.venv) PS D:\VIN_AI\Thuc Hanh\assignments\lab4_agent>