# Day 17 - Track 1 - Product Discovery: Finding and Validating Pain Points

# Chặng 1 — Problem Hypothesis Brief

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

- **Case đã chọn:** Case 3 — Ví điện tử: Chuyển tiền bằng một câu

- **Solution directive (nguyên văn):**  
  > Trên ví điện tử có ô “Nói hoặc gõ”. Người dùng gõ hoặc nói một câu, ví dụ “chuyển 200 nghìn cho Lan tiền cơm hôm qua”. AI dùng câu đó, danh bạ và lịch sử chuyển tiền để: 1. Nhận ra người nhận. 2. Điền số tiền và lời nhắn. 3. Hiện màn xác nhận đã điền sẵn. 4. Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.

- **Capability trung tính:**  
  > Giúp người cần chuyển tiền cho người quen đi từ ý định “cần trả khoản này” đến giao dịch đúng người, đúng số tiền, đúng nội dung với ít công sức hơn, và vẫn kiểm soát được trước khi tiền rời tài khoản.

---

## 2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

- **Chuỗi thay đổi kỳ vọng:**  
  `Solution` → `[Mắt xích 1: User diễn đạt ý định bằng một câu thay vì tự tìm người nhận và nhập từng trường]` → `[Mắt xích 2: User kiểm tra thông tin điền sẵn rồi xác nhận, ít thao tác và ít sai hơn]` → `Outcome: khoản cần trả được chuyển sớm, đúng, không phải nhắc hay làm lại`

- **Các thay đổi được kỳ vọng:**
  1. User tin ô nhập và dùng nó khi cần trả tiền, thay cho quét QR hoặc chọn người nhận gần đây.
  2. User vẫn đọc kỹ màn xác nhận (người nhận, số tiền), không bấm theo quán tính.
  3. Khoản phải trả được hoàn tất sớm hơn. Mắt xích này chỉ xảy ra nếu chỗ chậm nằm ở thao tác chuyển; nếu user chưa biết số tiền thì solution không tác động được. Output của team là lệnh điền sẵn; trả đúng và đúng hạn là outcome team chỉ ảnh hưởng được.

---

## 3. Actor — Xác định các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :--- | :--- | :--- | :--- |
| 1. Người chuyển lại tiền (được bạn trả hộ) | Chờ biết số tiền, mở app ngân hàng, quét QR hoặc chọn người nhận, chuyển | Quên khoản nợ, phải hỏi lại số tiền, chuyển nhầm, ngại vì trả chậm | Trả xong nhanh, ít sai, không bị nhắc |
| 2. Người trả hộ (người nhận tiền) | Thanh toán trước, giữ bill, chia tiền, gửi QR, nhắc cả nhóm | Bị chậm hoàn tiền, mất công tính và nhắc, ngại đòi | Nhận lại tiền sớm và đủ |
| 3. Nhà cung cấp ví điện tử / app ngân hàng | Cung cấp luồng chuyển tiền và xác thực | Khiếu nại do chuyển nhầm, rủi ro bảo mật | Nhiều giao dịch hơn, user quay lại |

- **Actor nhóm chọn để điều tra trước:** Người cần chuyển lại tiền ăn/đi chơi cho bạn đã trả hộ.
- **Vì sao chọn nhánh này thay vì actor khác:** Đây là người trực tiếp dùng solution và phải thay đổi hành vi. Tình huống xảy ra thường xuyên, dễ nhớ chi tiết và dễ tuyển trong 7 ngày gần đây. Nhánh người trả hộ được giữ lại để xem xét nếu chỗ vướng nằm phía họ.

---

## 4. Situation & Job — User đang cố làm gì trong tình huống nào?

- **Mô tả Situation & Job:**  
  Khi **[tình huống/trigger]**, **[actor]** đang cố **[việc cần hoàn thành]** bằng cách **[cách họ đang làm hiện tại]**.  
  > *Điền chi tiết của nhóm:* Khi **được bạn trả hộ trong một lần đi ăn/đi chơi chung**, **người được trả hộ** đang cố **hoàn lại đúng phần của mình** bằng cách **đợi người trả hoặc người tính hộ báo số tiền, rồi mở app ngân hàng/ví để chuyển (quét QR hoặc chọn người nhận)**.

- **JTBD Hypothesis (có thể liệt kê nhiều nhánh JTBD nhóm đã tìm ra):**
  - **JTBD 1:** Khi **bạn đã trả hộ tiền ăn**, tôi muốn **biết chắc mình cần trả bao nhiêu**, để có thể **trả đúng phần, không thiếu không thừa**.
  - **JTBD 2:** Khi **đã biết số tiền và người nhận**, tôi muốn **chuyển xong nhanh mà không sai**, để có thể **không còn phải nhớ khoản này**.
  - **JTBD 3:** Khi **mình còn nợ một khoản chung**, tôi muốn **không bị quên hay để người ta phải nhắc**, để có thể **giữ sự thoải mái trong quan hệ**.

---

## 5. Pain — Viết các cách giải thích cạnh tranh

- **Pain Hypothesis A:**  
  Khi **[situation]**, **[actor]** gặp khó khăn trong việc **[job]** vì **[barrier]**, dẫn đến **[consequence]**.  
  > *Điền chi tiết A:* Khi **cần trả lại tiền cho bạn**, **người được trả hộ** gặp khó khăn trong việc **hoàn tất chuyển khoản** vì **phải thao tác nhiều bước (mở app, tìm người nhận, nhập số tiền, nội dung)**, dẫn đến **trì hoãn, quên trả hoặc nhập sai**.

- **Pain Hypothesis B — Cách giải thích cạnh tranh:**  
  Khi **[situation]**, **[actor]** gặp khó khăn trong việc **[job]** vì **[barrier]**, dẫn đến **[consequence]**.  
  > *Điền chi tiết B:* Khi **cần trả lại tiền cho bạn**, **người được trả hộ** gặp khó khăn trong việc **trả đúng và đúng lúc** vì **chưa có hoặc không nhớ thông tin (số tiền, khoản nào, người nhận) và ngại sai**, dẫn đến **phải chờ, phải hỏi lại, trả chậm**.

- **Giả thuyết nhóm chọn để điều tra trước:** `[x] A` / `[ ] B`
- **Lý do chọn:** A là giả định mà solution directive đang dựa vào. Nếu A sai thì ô “Nói hoặc gõ” khó tạo ra outcome, nên cần kiểm tra trước, đồng thời để B làm cách giải thích cạnh tranh.

---

## 6. Evidence — Xác định điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
| :--- | :--- | :--- |
| **Situation có thật** | Kể được lần chuyển trả gần nhất trong 7 ngày, có trình tự cụ thể | Không nhớ được lần nào, hoặc thường chia tiền ngay tại chỗ |
| **Pain có ý nghĩa** | Có lần chậm, sai hoặc bực vì khâu chuyển trả | “Quét QR là xong”, không có gì khó chịu |
| **Workaround tồn tại** | Xin QR, chụp màn hình, ghi chú, nhắn hỏi lại, nhờ người tính hộ | Làm thẳng trong app, không cần cách xoay xở nào |
| **Consequence tồn tại** | Bị nhắc, quên trả, chuyển nhầm/thiếu, phải chuyển lại | Chậm cũng không ai bận tâm, không có sai sót |
| **Pattern có lặp** | Nhiều người kể cùng một chỗ vướng, nhiều hơn một lần | Mỗi người một kiểu, hoặc chỉ xảy ra một lần |

---

## 7. Chốt Problem Hypothesis và Park Solution

- **Problem Hypothesis nhóm mang sang Chặng 2:**  
  > Khi được bạn trả hộ trong một lần đi ăn/đi chơi chung, người được trả hộ gặp khó khăn trong việc hoàn lại đúng phần của mình vì các bước chuyển khoản thủ công tốn công, dẫn đến trì hoãn, quên hoặc sai.

- **Điều gì phải đúng để giả thuyết đứng vững:**  
  > Việc trả hộ xảy ra thường xuyên; chỗ chậm hoặc sai nằm ở khâu thao tác chuyển (không phải khâu chờ thông tin); hậu quả đủ khiến user muốn đổi cách làm.

- **Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**  
  > User đã biết số tiền thì chuyển ngay bằng QR không khó khăn; thời gian chờ chủ yếu do chưa được báo số tiền; không ai kể được lần sai hay hậu quả đáng kể.

### Solution Parking Lot

| STT | Hướng giải quyết có thể có | AI / Không sử dụng AI |
| :--- | :--- | :--- |
| 1 | **Ghi khoản chi ngay khi một người trả hộ.** Ngay sau khi thanh toán, người trả hộ hoặc một người đi cùng ghi ba thông tin: khoản gì, ai trả trước, tổng bao nhiêu. Tiền ăn và karaoke được ghi riêng. Phần mỗi người có thể tính sau, nhưng cả nhóm đã có số tiền để làm căn cứ. | Không sử dụng AI |
| 2 | **Cho người trả hộ chuyển việc chia tiền cho bạn khác.** Người trả tiền ăn gửi ảnh hóa đơn hoặc tổng tiền vào nhóm, một người khác nhận tính và báo phần từng người. Phù hợp khi người trả hộ đang bận hoặc nhóm vốn có một người hay đứng ra chia tiền. | Không sử dụng AI |
| 3 | **Chia đều trước, sửa riêng phần ngoại lệ.** Với khoản ăn chung, người chia chọn những ai có mặt và công cụ tính phần đều. Với khoản chỉ vài người tham gia (ví dụ có người về trước khi đi karaoke), người chia bỏ tên họ khỏi khoản đó rồi kiểm tra trước khi gửi. | Không sử dụng AI |
| 4 | **Gộp các khoản và bù trừ trước khi chuyển.** Nếu bạn nợ Lan 100.000đ tiền ăn và Lan nợ bạn 60.000đ tiền karaoke, sau khi cả hai đồng ý, bạn chỉ cần chuyển Lan 40.000đ. Hữu ích khi nhiều người trong nhóm thay nhau trả hộ. | Không sử dụng AI |
| 5 | **Ghim một bảng có trạng thái cho từng khoản.** Trong chat nhóm có một bảng ngắn: “Tiền ăn — đã chia”, “Karaoke — đang chờ tổng tiền”. Ai mở bảng cũng biết khoản nào đã có thể trả và khoản nào còn thiếu gì. | Không sử dụng AI |
| 6 | **Biến tin nhắn rời rạc thành bảng chi phí nháp.** Người chia dán vài tin nhắn như “Lan trả tiền ăn 750k, 5 người” và “Minh trả karaoke 360k, 4 người”. AI đưa thông tin vào bảng nháp, đánh dấu chỗ còn thiếu (ví dụ *bốn người hát là ai*), rồi để người chia kiểm tra và chốt. | AI |

# Chặng 2 — Conversation Guide

## 1. Chốt Big 3 (10 phút)

| Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
| :--- | :--- | :--- |
| **1.** Chỗ chậm/vướng nằm ở đâu: chờ biết số tiền hay thao tác chuyển? | Trình tự và mốc thời gian của lần gần nhất; lúc nào biết số tiền | Phần lớn thời gian trôi qua trước khi user mở app |
| **2.** User làm gì để chắc mình gửi đúng? | Việc kiểm tra thực tế trước khi bấm chuyển, bước làm thêm | Chỉ nhìn qua rồi chuyển, không lo sai |
| **3.** *(Câu hỏi “đáng sợ”)* Cách hiện tại (QR, người nhận gần đây) đã đủ suôn sẻ chưa? | Bước phải làm thêm để có thông tin chuyển, lặp lại ở lần trước | Đã có sẵn mọi thứ, quét QR là xong |

---

## 2. Viết Conversation Guide (15 phút)

### Tiêu chí tuyển người
Chúng tôi cần nói chuyện với người đã **chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử / app ngân hàng (ưu tiên: trả lại tiền ăn được trả hộ)** trong vòng **7** ngày gần đây.

### Recruitment check
> **Câu hỏi sàng lọc:** “Trong 7 ngày qua bạn có dùng ví điện tử hoặc app ngân hàng để chuyển lại tiền ăn cho một người bạn đã trả hộ không?”

### Lời mở đầu
> **Script mở đầu:** “Mình muốn nghe bạn kể lại lần đó. Bạn có đồng ý cho mình ghi âm để nhóm nghe lại và làm bài lab không? Bản ghi chỉ dùng cho bài lab.”

### Story opener
> “Bạn kể mình nghe về lần gần nhất **bạn chuyển lại tiền ăn cho bạn đã trả hộ** được không?”

### Big 3 Questions

| Điều cần học | Câu hỏi sẽ dùng |
| :--- | :--- |
| **1.** | Câu 2 và câu 4 |
| **2.** | Câu 5 |
| **3.** | Câu 3, câu 4 và câu 6 |

### Bộ 6 câu hỏi phỏng vấn

| # | Câu hỏi đọc nguyên văn | Evidence cần ghi |
| :--- | :--- | :--- |
| 1 | “Bạn kể mình nghe về lần gần nhất bạn chuyển lại tiền ăn cho bạn đã trả hộ được không?” | Bữa ăn nào, ai trả hộ và chuyện gì xảy ra sau khi thanh toán. |
| 2 | “Lần đó, bạn biết mình cần gửi lại bao nhiêu bằng cách nào?” | Họ biết số tiền lúc nào. Có người báo ngay, hay họ phải tự tính, hỏi lại hoặc chờ. Nếu chưa rõ, hỏi tiếp: “Bạn biết số tiền ngay lúc đó hay một lúc sau?” |
| 3 | “Khi đã biết số tiền rồi, bạn làm gì tiếp?” | Các bước họ thực sự làm để chuyển. Nếu họ chỉ nói “mình mở app rồi chuyển”, hỏi tiếp: “Lần đó bạn lấy thông tin người nhận ở đâu?” |
| 4 | “Từ lúc bạn ấy trả tiền ăn đến lúc bạn chuyển xong, có đoạn nào bạn phải chờ hoặc làm thêm một bước không?” | Nếu có: hỏi “Lúc đó bạn làm gì tiếp?” rồi “Sau đó chuyện gì xảy ra?”. Ghi rõ họ chờ biết số tiền hay đã biết số tiền nhưng phải tìm thêm thông tin để chuyển. Nếu mọi thứ suôn sẻ: hỏi “Lúc bắt đầu chuyển, bạn đã có sẵn những gì?” |
| 5 | “Ngay trước khi bấm chuyển, bạn đã làm gì?” | Nếu họ nói có kiểm tra, hỏi “Lúc đó bạn xem lại gì?”. Ghi xem họ nhìn qua rồi chuyển hay phải làm thêm gì để chắc mình gửi đúng. |
| 6 | “Bạn có nhớ lần hoàn tiền ăn ngay trước lần này không? Lần đó có gì khác?” | Một ví dụ để đối chiếu. Nếu lần vừa kể có vướng, hỏi thêm “Chuyện đó có xảy ra ở lần trước không?” |

### Probe bank — chỉ dùng khi cần đào sâu câu chuyện
- “Lúc đó chuyện gì xảy ra tiếp theo?”
- “Bạn đã làm gì?”
- “Vì sao bạn chọn cách đó?”
- “Phần nào khó nhất?”
- “Bạn đã thử cách nào khác chưa?”
- “Việc đó kéo theo hậu quả gì?”
- “Lần gần nhất trước đó là khi nào?”

### Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
| :--- | :--- | :--- |
| **Lời khen** | *Deflect* | Cảm ơn ngắn rồi quay lại việc họ đang làm hiện tại |
| **Câu chung chung hoặc lời hứa tương lai** | *Anchor* | “Lần gần nhất chuyện đó xảy ra là khi nào?” |
| **Ý tưởng hoặc feature request** | *Dig* | “Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?” |

---

## 3. Tự rà soát và phân công (5 phút)

### Checklist tự rà soát
- [x] Có câu nào làm lộ solution không?
- [x] Có câu nào hỏi ý kiến hoặc dự đoán tương lai không?
- [x] Story opener đã neo vào “lần gần nhất” chưa?
- [x] Ba câu hỏi chính có nối với ba điều cần học không?
- [x] Có ít nhất một câu hỏi có thể làm giả thuyết yếu đi không?
- [x] Interviewee đã đáp ứng tiêu chí tuyển chưa?
- [x] Mỗi thành viên đã biết mình sẽ phỏng vấn ai chưa?

### Bảng phân công phỏng vấn

| STT | Thành viên phụ trách | Tên người được phỏng vấn (ngoài nhóm) | Thông tin liên lạc (lưu để test ngày 19) | Thời gian dự kiến | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Nguyễn Văn Ngọc Sơn | Nguyễn Xuân Khánh Linh | | | `[ ] Chưa` / `[x] Xong` |
| 2 | Đặng Việt Anh | Hiếu | | | `[ ] Chưa` / `[x] Xong` |
| 3 | Vũ Đức Anh | Đoàn | | | `[ ] Chưa` / `[x] Xong` |
| 4 | | | | | `[ ] Chưa` / `[ ] Xong` |
| 5 | | | | | `[ ] Chưa` / `[ ] Xong` |

### Probe bank


# Chặng 3 - Practice Reflection

## 1. Ghi chép phỏng vấn (Interview Raw Notes)

### Phỏng vấn #1
- **Người phỏng vấn (thành viên nhóm):** Nguyễn Văn Ngọc Sơn (2A202603600)
- **Người được phỏng vấn (tên + liên hệ):** P01 — Nguyễn Xuân Khánh Linh (liên hệ: chưa ghi)
- **Điều kiện sàng lọc (đã chuyển tiền cho bạn bè/người thân trong 7 ngày qua):** `[x] Đạt` / `[ ] Không đạt`
- **Bối cảnh lần chuyển tiền gần nhất (ai, bao nhiêu, dịp gì, dùng app nào):**  
  > Nhóm 5 người đi ăn và hát karaoke, mỗi khoản do một bạn khác trong nhóm trả. Chuyển bằng app ngân hàng. Chưa hỏi số tiền.
- **Trình tự thao tác thực tế họ đã làm (từng bước):**  
  > Chờ người trong nhóm tính và báo số tiền (ước tính 2–3 hôm sau) → mở app ngân hàng → chuyển qua QR do bạn gửi.
- **Điểm khựng / khó khăn / bất tiện thực tế (nếu có):**  
  > Người trả tiền chậm gửi bill lên nhóm nên chưa chia được tiền. Không nêu khó khăn nào ở thao tác chuyển.
- **Workaround (cách họ xoay xở hiện tại):**  
  > Nhóm phải giục người trả gửi bill; không tự tính mà dựa vào người tính hộ.
- **Hậu quả thực tế (chậm, nhầm, phải nhắn lại, quên...):**  
  > Chuyển lại chậm khoảng 2–3 hôm.
- **Trích dẫn nguyên văn đáng chú ý (Verbatim quotes):**  
  > *"Chắc phải sau đấy phải hai ba hôm đấy."* · *"Thì mình sẽ chuyển qua QR luôn."* · *"Chứ không phải là do bọn tớ kiểu nhây tiền bạn ý"*

---

### Phỏng vấn #2
- **Người phỏng vấn (thành viên nhóm):** Đặng Việt Anh (2A202603685)
- **Người được phỏng vấn (tên + liên hệ):** P02 — Hiếu (liên hệ: chưa ghi)
- **Điều kiện sàng lọc (đã chuyển tiền cho bạn bè/người thân trong 7 ngày qua):** `[x] Đạt` / `[ ] Không đạt`
- **Bối cảnh lần chuyển tiền gần nhất:**  
  > Đi ăn, có người trả hộ rồi chia tiền, cách buổi phỏng vấn 2–3 ngày. Chuyển khoản ngân hàng. Chưa hỏi số người và số tiền thật.
- **Trình tự thao tác thực tế họ đã làm:**  
  > Chờ người trả hộ báo số tiền → xin mã QR của người đó → quét QR chuyển khoản → đôi khi báo lại hoặc đưa màn hình cho bạn xem.
- **Điểm khựng / khó khăn / bất tiện thực tế:**  
  > Không nêu khó khăn. Chỉ chờ được báo tiền và chờ mã QR.
- **Workaround:**  
  > Xin QR từ người trả hộ; đưa màn hình chuyển khoản cho bạn xem để xác nhận đã trả. Không kiểm tra lại trước khi chuyển vì khoản nhỏ và tin người quen.
- **Hậu quả thực tế:**  
  > Không nhớ lần nào chuyển nhầm hay thừa thiếu. Chưa hỏi phải chờ bao lâu mới được báo tiền.
- **Trích dẫn nguyên văn đáng chú ý:**  
  > *"Anh chỉ chờ mã QR thôi là chuyển."* · *"Có người trả hộ rồi cứ việc đợi rồi nó báo tiền cho mình chuyển thôi."* · *"Ờ, không cần, tin tưởng luôn."*

---

### Phỏng vấn #3
- **Người phỏng vấn (thành viên nhóm):** Vũ Đức Anh (2A202603714)
- **Người được phỏng vấn (tên + liên hệ):** P03 — Đoàn (liên hệ: chưa ghi)
- **Điều kiện sàng lọc (đã chuyển tiền cho bạn bè/người thân trong 7 ngày qua):** `[x] Đạt` / `[ ] Không đạt`
- **Bối cảnh lần chuyển tiền gần nhất:**  
  > Trưa thứ Sáu tuần trước, đi ăn bún chả cùng 3 người bạn (4 người). Một bạn trả hết cho nhanh, mỗi người chuyển lại 65.000đ. Chuyển bằng app ngân hàng, vào buổi chiều.
- **Trình tự thao tác thực tế họ đã làm:**  
  > Chờ khoảng 2 tiếng thì bạn gửi ảnh hóa đơn vào nhóm Zalo và nhắn “mỗi người 65.000” → chờ thêm khoảng 15 phút để bạn gửi số tài khoản (trong lúc đó làm việc khác) → mở app ngân hàng, tìm bạn trong danh sách người nhận nhưng không có → sang Zalo lấy số tài khoản → nhập số tài khoản, số tiền, nội dung “chuyen tien bun cha” → xem lại tên người nhận và đối chiếu số tiền với tin nhắn trong nhóm → chuyển.
- **Điểm khựng / khó khăn / bất tiện thực tế:**  
  > Chờ hóa đơn (~2 tiếng) và chờ số tài khoản (~15 phút). Người nhận chưa được lưu nên phải chuyển qua Zalo lấy số tài khoản rồi nhập tay. Không nói là thấy bực hay khó chịu.
- **Workaround:**  
  > Lấy số tài khoản từ tin nhắn Zalo; đối chiếu tên người nhận và số tiền với tin nhắn trong nhóm trước khi chuyển.
- **Hậu quả thực tế:**  
  > Chuyển lại sau vài tiếng (cùng buổi chiều). Không kể lần nào chuyển nhầm hay thừa thiếu.
- **Trích dẫn nguyên văn đáng chú ý:**  
  > *"Tầm 2 tiếng sau thì bạn ấy gửi hóa đơn vào nhóm Zalo."* · *"Mình tìm bạn ấy trong danh sách người nhận không thấy nên mình nhấn xem số tài khoản."* · *"Mình xem lại tên người nhận có đúng không, rồi sau đó mới so số tiền lại [với tin nhắn] trong nhóm."* · *"Gửi luôn mã QR [có] số tiền, mình quét, sau đó mình chuyển ngay tại quán và mình không có phải chờ hay là hỏi gì thêm."* (lần trà sữa trước đó 2 ngày)

---

## 2. Tổng hợp & Phân tích bằng chứng (Evidence Synthesis)

### Bảng ma trận đối chiếu qua các cuộc phỏng vấn

| Tiêu chí | PV #1 | PV #2 | PV #3 | PV #4 | PV #5 | Mẫu hình chung (Pattern) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Situation & tần suất** | Đi ăn, karaoke 5 người; tần suất chưa rõ | Đi ăn, có người trả hộ, 2–3 ngày trước; tần suất chưa rõ | Ăn bún chả 4 người (thứ Sáu tuần trước) và trà sữa 2 ngày trước đó | | | Cả 3 có lần trả hộ gần đây; P03 có 2 lần trong một tuần |
| **Nỗi đau chính gặp phải** | Chờ bill để biết số tiền | Không nêu; chỉ chờ báo tiền và QR | Chờ hóa đơn ~2 tiếng, chờ số tài khoản ~15 phút; phải nhập tay vì không có QR | | | 3/3 chờ người trả hộ báo số tiền / gửi thông tin chuyển; chỉ P03 có thêm bước thủ công, và chỉ khi không có QR |
| **Workaround đang dùng** | Giục gửi bill; người khác tính hộ; QR | Xin QR; đưa màn hình cho bạn xem | Lấy số tài khoản từ Zalo, nhập tay; lần trước quét QR có sẵn số tiền | | | QR do người trả hộ gửi là cách chính (3/3 từng dùng); khi thiếu QR thì nhập tay |
| **Hậu quả thực tế** | Trả chậm 2–3 hôm | Không nhớ lần nào nhầm | Trả sau vài tiếng; không có sai sót | | | Chỉ có trả chậm, độ dài tùy người trả hộ; 0/3 kể sai sót |
| **Thái độ với tốc độ vs. độ chính xác** | Chưa hỏi | Không kiểm tra lại, tin người quen, khoản nhỏ | Kiểm tra tên người nhận và đối chiếu số tiền khi nhập tay | | | Trái chiều: có người không kiểm tra (P02), có người kiểm tra khi nhập tay (P03) |

### Đối chiếu lại với Big 3 ở Chặng 2

| Big 3 (Điều cần học) | Bằng chứng ủng hộ (Supporting Evidence) | Bằng chứng phản bác / bất ngờ (Contradicting Evidence) | Kết luận cho từng câu hỏi |
| :--- | :--- | :--- | :--- |
| **1.** Chỗ vướng nằm đâu | P01 chờ 2–3 hôm vì chưa có bill; P02 “chỉ chờ mã QR thôi là chuyển”; P03 chờ ~2 tiếng có hóa đơn, thêm ~15 phút có số tài khoản | P03 có thêm bước thao tác (tìm người nhận, sang Zalo, nhập tay), nhưng chỉ tốn vài phút so với hàng giờ chờ | Phần lớn thời gian trôi qua trước khi mở app, ở khâu chờ người trả hộ (3/3 PV) |
| **2.** Kiểm tra để gửi đúng | P03 xem lại tên người nhận và đối chiếu số tiền với tin nhắn nhóm | P02 không kiểm tra lại: “không cần, tin tưởng luôn”, vì khoản nhỏ và người quen | Trái chiều; có vẻ người ta kiểm tra khi nhập tay, còn khi quét QR thì không. P01 chưa được hỏi |
| **3.** *(Câu hỏi “đáng sợ”)* Cách hiện tại đủ suôn sẻ? | P03 phải nhập tay khi người trả hộ chỉ gửi số tài khoản | P01, P02 chuyển qua QR không phàn nàn; P03 kể lần trà sữa có QR kèm số tiền là “không phải chờ hay hỏi gì thêm” | Khi có QR kèm số tiền thì cách hiện tại đã suôn sẻ (3/3). Tín hiệu bất lợi cho solution |

### Đối chiếu với Evidence Map từ Chặng 1

| Tiêu chí kiểm chứng | Trạng thái sau phỏng vấn | Giải thích ngắn gọn dựa trên bằng chứng |
| :--- | :--- | :--- |
| **Situation có thật** | `[x] Xác nhận` / `[ ] Yếu` / `[ ] Bác bỏ` | Cả 3 người đều có lần trả lại tiền ăn trong vài ngày gần đây; P03 có 2 lần trong một tuần |
| **Pain có ý nghĩa** | `[ ] Xác nhận` / `[x] Yếu` / `[ ] Bác bỏ` | Không ai nói khó chịu với thao tác chuyển. P03 có thêm bước nhập tay nhưng không phàn nàn |
| **Workaround tồn tại** | `[ ] Xác nhận` / `[x] Yếu` / `[ ] Bác bỏ` | P01 giục gửi bill; P03 sang Zalo lấy số tài khoản rồi nhập tay; P02 chỉ xin QR (cách làm bình thường) |
| **Consequence tồn tại** | `[ ] Xác nhận` / `[x] Yếu` / `[ ] Bác bỏ` | Chỉ có trả chậm (P01 2–3 hôm, P03 vài tiếng), do chờ người trả hộ; 0/3 kể sai sót |
| **Pattern có lặp** | `[ ] Xác nhận` / `[x] Yếu` / `[ ] Bác bỏ` | Có lặp (3/3) nhưng là chờ người trả hộ, không phải chỗ vướng ở thao tác như giả thuyết A. P03 lặp lại ở cả 2 lần kể |

---

## 3. Quyết định (Decision)

### So sánh hai cách giải thích cạnh tranh từ Chặng 1
- **Pain Hypothesis A (vướng ở thao tác/tốc độ):** `[ ] Được ủng hộ` / `[ ] Bị bác bỏ` / `[x] Cần điều chỉnh`  
  *Chỉ đúng một phần: thao tác thủ công xuất hiện khi người trả hộ không gửi QR kèm số tiền (P03), nhưng tốn vài phút, không phải nguyên nhân chính của việc trả chậm.*
- **Pain Hypothesis B (vướng ở trí nhớ thông tin / ngại rủi ro sai sót):** `[ ] Được ủng hộ` / `[ ] Bị bác bỏ` / `[x] Cần điều chỉnh`  
  *Thiếu thông tin là có thật (3/3), nhưng không do người chuyển quên; họ chờ người trả hộ gửi. Ngại sai chỉ thấy ở P03 khi nhập tay.*
- **Insight mới phát hiện ngoài dự đoán ban đầu (nếu có):**  
  > (3 PV) Chỗ chậm phụ thuộc vào người trả hộ (gửi bill, chia tiền, gửi QR hoặc số tài khoản), không phải trí nhớ hay thao tác của người chuyển. Khi người trả hộ gửi QR kèm sẵn số tiền, việc chuyển gần như tức thì (P03 lần trà sữa, P01, P02). Khi chỉ có số tài khoản, người chuyển phải nhập tay và tự đối chiếu (P03).

### Quyết định hướng đi tiếp theo
Chọn một trong ba hướng:
- `[ ]` **Validate (Giữ nguyên giả thuyết):** Bằng chứng đủ mạnh và lặp lại; tiếp tục đi thiết kế giải pháp cho đúng pain này.
- `[x]` **Pivot / Refine (Điều chỉnh giả thuyết):** Situation có thật nhưng pain thực sự nằm ở điểm khác (ghi rõ bên dưới). *Dựa trên 3 phỏng vấn: chuyển trọng tâm sang khâu người trả hộ gửi bill, chia tiền và gửi thông tin chuyển (QR kèm số tiền). Nên phỏng vấn thêm actor người trả hộ.*
- `[ ]` **Drop / Re-scope (Bác bỏ):** User không thấy pain đủ lớn hoặc đã hài lòng với cách làm hiện tại.

### Problem Statement đã cập nhật (sau phỏng vấn)
> Khi **đi ăn/đi chơi nhóm và có một người trả trước**, **người được trả hộ** gặp khó khăn trong việc **trả lại sớm phần của mình** vì **phải chờ người trả hộ gửi bill, báo số tiền và gửi QR hoặc số tài khoản; nếu không có QR kèm số tiền thì phải tự tìm số tài khoản, nhập tay và đối chiếu**, dẫn đến **trả chậm từ vài tiếng đến 2–3 hôm và phải giục**.

### Gợi ý cho bước tạo giải pháp / Prototype (Ngày 19)
- **Điều giải pháp bắt buộc phải đảm bảo (từ pain & lo ngại của user):**  
  > Giúp có số tiền cần trả sớm, rõ cho từng người, kèm thông tin chuyển đủ để chuyển ngay (như QR có sẵn số tiền); giữ được cách chuyển bằng QR đang dùng.
- **Điều giải pháp cần tránh (nếu làm sẽ khiến user không tin/không dùng):**  
  > Chỉ tối ưu bước nhập lệnh chuyển mà giả định user đã biết số tiền. Dựa vào màn xác nhận để chống sai: với khoản nhỏ, user có thể không đọc kỹ (P02 không kiểm tra lại trước khi chuyển).
- **Danh sách người phỏng vấn đồng ý quay lại test prototype ngày 19:**  
  1. Chưa hỏi cả 3 người (P01, P02, P03); cần hỏi và lưu liên hệ trước ngày 19
  2. 
  3. 

---


# AI Support Log cá nhân

**Họ và tên:** Đặng Việt Anh
**Mã học viên:** 2A202603685

| STT | Công cụ AI | Mục đích sử dụng | Kết quả AI hỗ trợ | Cách kiểm tra, chỉnh sửa |
|---|---|---|---|---|
| 1 | Claude Code | Điền README theo Case 3 và transcript phỏng vấn của nhóm | Bản nháp Chặng 1, 2, tổng hợp 1 phỏng vấn ở Chặng 3 | đã review nhưng chưa thấy chỗ cần sửa, sẽ xem lại sau |
