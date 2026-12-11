# Homepage v3 – 채움표 (공개 전, 내부용)

`index.html` 맨 위 `window.SITE = {...}` 한 곳만 채우면 페이지 전체(머리글 버튼, CTA 띠, 연락처, 푸터, 모바일 바, 플로팅 Zalo 버튼)에 들어갑니다. 비워 두면 점선 칸 `[ ]`으로 보입니다.

| 키 | 내용 | 비었을 때 |
|---|---|---|
| hotline | 대표 전화 (Zalo 연동 휴대폰 권장) | [Hotline] 표시, 전화 버튼은 폼으로 이동 |
| zaloName / zaloUrl | Zalo OA 이름 / 링크 | [Zalo OA] 표시, Zalo 버튼은 폼으로 이동 |
| email | 연락 이메일 (도메인 결정 후) | [Email] |
| address | 주소 (2025-07 이후 phường/xã 표기) | [Address] |
| contactPerson | 담당자 이름·직함 | [Tên người phụ trách] |
| formEndpoint | 폼 수신 URL | 제출 시 "Vui lòng nhắn Zalo hoặc gọi Hotline…" 안내 |
| videoUrl | 실제 수업 영상 30–60초 (YouTube embed 또는 .mp4) | **영상 섹션 전체 숨김** (v2.1) |
| testimonial | {quote,name,role,school} 원장 추천사 (서면 동의 후) | **추천사 상자 숨김** (v2.1) |

HTML 안에 직접 고칠 점선 칸: privacy.html의 `[ngày/tháng/năm]`, `[12 tháng]`, `[tên nhà cung cấp]`, `[Họ tên, chức vụ]`, 그리고 ⚑pháp lý 초안 박스 (검토 후 삭제).

## v2.1에서 고객 화면에서 뺀 자리 (실물이 생기면 다시 넣음)

| 자리 | 다시 넣는 조건 | 넣는 곳 |
|---|---|---|
| 로봇 안전 인증 줄 (CR / QCVN 3:2019) | 적용 여부 확인 + CR 마크 실물 확인. "준비 중" 표기 금지 | 브로셔 p.3 "Robot và an toàn" 표, 홈페이지 로봇 표 |
| 원장 추천사 | 서면 동의를 받은 실제 문구 | 브로셔 p.6, 홈페이지 SITE.testimonial |
| 수업 영상 / 영상 QR | 학부모 서면 동의를 받은 30–60초 영상 | 홈페이지 SITE.videoUrl, 브로셔 p.6 (QR) |
| TT60 학습자료 위원회 문구 | 사전 서류(지도안·학습자료 설명·로봇 안전 정보) 실물 완비 + 법률 확인 | 상담 때 구두 설명만. 인쇄 금지 |
| 체험 전 서류 목록 확대 | 사업자등록증 업종 코드 확인, 강사 이력(1월 채용 후), 학부모 동의서 표준안(⚑pháp lý) | 브로셔 p.8, 홈페이지 FAQ |

## v2.2 실제 사진 (한국 수업) – 공개 전 확인

- 홈페이지 첫 화면과 "Ảnh thực tế từ lớp học" 구역, 브로셔 표지·p2·p8, 리플렛 표지·p2, 어학원 인서트에 한국 수업 실사진을 넣었습니다. 모두 "Lớp học tại Hàn Quốc"로 표기했고 하노이 사진으로 오해될 문구는 없습니다.
- 사용한 사진은 모두 아이 얼굴이 식별되지 않게 자르거나(뒷모습·손·바닥 구도) 얼굴이 없는 컷입니다. 그래도 공개 전에 협회(ATC)가 해당 행사 사진의 외부 게시 권한과 학교·학부모 동의 범위를 확인해야 합니다.
- 사진 출처·파일 링크·동의 확인표는 Drive v2.2 폴더의 "사진 출처·동의 확인표" 문서에 있습니다.
- 사진 속 카드 코딩 교구는 로비코가 아닌 다른 교구(큐브형)입니다. 홈페이지 문구와 브로셔 p3 주석에 "교구가 다를 수 있음"을 적어 두었습니다. 로비코로 찍은 동일 구도의 사진이 생기면 교체하세요.

## v3 바뀐 점 (2026-12-10, 공개 전)

- 핵심 문장(전 자료 공통): **"Thế giới khi con lớn lên sẽ khác hôm nay. Năng lực con cần cũng khác."** / "우리 아이들이 살아갈 세상은 지금과 다르고, 필요한 역량도 다릅니다." ⚑VN 원어민 교열 필요.
- 구성: 첫 화면(핵심 문장 + 한국 AI·STEM 포지셔닝) → #the-gioi-moi(왜 지금: WEF 39%, QĐ 2422, 한국 정보교육 2배, 6가지 역량, 5–6세 정직 박스) → #han-quoc(ATC 실적·로드맵) → #play-code-speak(대표 프로그램 훅) → 원장용 이점 → 문의.
- 출처 링크(홈페이지 why3 카드에 연결): WEF Future of Jobs 2025 §3 · QĐ 2422/QĐ-BGDĐT(18/8/2026) · 교육부 고시 2022-33 / korea.kr 2022-08-29. 숫자를 바꾸면 브로셔 p2·리플렛·인서트도 같이 바꿀 것.
- 로드맵 규칙: "Hiện có"는 Play Code Speak(5–6세)와 교사 연수만. 7세판·초등 코딩은 "Đang phát triển"(개강 전 판매·가격 표기 금지).
- 금지: "đối tác chính thức của Google"(→ "đơn vị tập huấn giáo viên Google for Education"), 5–6세가 AI 도구를 쓴다는 표현, 한국 사진을 하노이로 오인시키는 문구, 가격.
- Gemini 참고자료(OECD, 베트남 STEM 정책, 하노이 경쟁사, 벤치마크)가 오면 #the-gioi-moi 출처 줄에 추가할 자리가 있습니다.

## v3.5 추가 (2026-12-10)

- `SITE.homepageUrl`: 홈페이지 주소가 정해지면 입력. 브로셔 p8의 "Nguồn & văn bản" QR은 `homepageUrl + "#nguon"` 으로 만드세요. 브로셔 `CONTACT.homepageUrl` / `CONTACT.qrsrc`(QR 이미지 경로)도 같이 채웁니다. 지금은 점선 자리표시자입니다.
- 새 섹션 `#nguon`(Nguồn & văn bản): QĐ 2422, QĐ 2371, TT 50/2020, BritCham × Decision Lab 2025, WEF 2025 + 보조 3건. 링크는 2026-12-10에 확인했습니다.
- `files/` 폴더: 학부모 보고서 양식(PDF, 빈 양식)과 1회차 수업안(PDF). 지원서·결과 수치는 넣지 않았습니다.
- 3단계 줄: AI 이미지를 한국 수업 실사진 3장으로 교체("Ảnh thực tế"). 사진 속 로봇은 큐브형(RoBico 아님)이라고 사진 아래에 적었습니다. RoBico 제품 사진(`img/robico-product.jpg`)은 학교 납품 검수 서류에서 가져온 것이므로 공개 전 사용 허락 확인이 필요합니다.

## v3.6: liên hệ và QR (một nơi duy nhất: CONFIG)
- Khi CONFIG để trống, không còn chữ "sắp cập nhật" hay ô QR trống ở bất kỳ đâu: các khối liên hệ/QR tự ẩn.
- Trang web: `SITE.zaloName / zaloUrl / hotline / email / address` để trống = ẩn chip liên hệ; điền giá trị nào thì mục đó hiện (danh sách liên hệ, dòng Liên hệ ở form, chân trang, nút gọi trên thanh dưới điện thoại, nút "Nhắn Zalo"). Nút cố định luôn là "Đăng ký demo" → mục form `#dang-ky`.
- `SITE.formEndpoint`: bắt buộc điền trước khi đăng; khi trống, form chỉ báo "bản xem trước" và không gửi đi.
- Brochure (trang 8), tờ gấp (cuối tờ, tấm navy) và insert (chân trang): `CONTACT.homepageUrl` để trống = không hiện gì; điền thì hiện "Đăng ký demo miễn phí: [url]" (+ `CONTACT.lienhe` nếu có) và QR nếu có `CONTACT.qr`.
- Tạo QR: `python3 src/make_qr.py https://ten-mien.vn` → `assets/qr-register.png` và `assets/qr-nguon.png`; rồi điền `CONTACT.qr="../assets/qr-register.png"`, `CONTACT.qrsrc="../assets/qr-nguon.png"` (QR "Nguồn & văn bản" ở chân trang 8 của brochure).
- Ảnh Zalo: không có ô QR; dùng "hỏi cô chủ nhiệm lớp".

## v3.8: một địa chỉ cho mọi lời kêu gọi (CONFIG)
- Tài liệu in (brochure, tờ gấp, insert) và ảnh Zalo dùng chung `src/cta.js`. Trong mỗi file HTML chỉ sửa dòng `/*CONTACT*/var CONTACT={homepageUrl:"",formUrl:"",lienhe:"",qr:""};/*END*/`.
  - `homepageUrl`: địa chỉ trang web (chờ đại diện duyệt). `formUrl`: địa chỉ mẫu đăng ký; trống = dùng homepageUrl.
  - `qr`: ảnh QR mẫu đăng ký, tạo bằng `python3 src/make_qr.py <formUrl hoặc homepageUrl#dang-ky>`.
  - Trống = không hiện URL/QR; câu chữ vẫn trọn nghĩa (ví dụ p8 bước 1: "Đăng ký demo với người đã trao tài liệu này").
- Khi đã điền: chân trang brochure p1–7 "Đăng ký demo miễn phí: [url]", p6 "… tại [url]", p8 và chân insert có một QR mẫu đăng ký, insert có dòng "Liên hệ", ảnh Zalo giới thiệu có "· [url]".
- Dựng lại: `python3 src/build38.py <file.html> <ten-pdf> [landscape]` (ra bản trống và bản `-preview-url` với example.com) và `python3 src/zalo-shots-v38.py`.
- Sau khi có địa chỉ thật: chép ảnh `zalo-leaflet-cover-gioi-thieu-1080x1350.png` mới vào `homepage-v3.8/img/`.
