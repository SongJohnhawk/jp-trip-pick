# JP TRIP PICK — 시즌 테마 제휴 허브

공개 주소: https://songjohnhawk.github.io/jp-trip-pick/

- `index.html` — 허브 페이지 (실시간 원/엔 환율 자동 표시, 도시 필터, 상품 카드)
- `data/products.json` — **시즌·월별로 여기만 교체하면 허브가 갱신됩니다.**
  - `season_badge` / `headline` / `sub` : 상단 시즌 문구
  - `fx.jpy100_krw` / `fx.date` : 환율 API 실패 시 폴백 기준값
  - `products[]` : `id, city(all|tokyo|osaka|kyoto|kobe|nagoya|shizuoka|kanazawa|hiroshima|takamatsu|matsuyama|fukuoka|yufuin|beppu|nagasaki|kumamoto|kagoshima|miyazaki|sendai|sapporo|okinawa|ishigaki), badge, title, desc, jpy(없으면 null), price_note, cta, img, url`
  - `cities[]` : 도시 필터 탭 (전체 + 일본 21개 도시)
  - 일본 21개 도시: 도쿄·오사카·교토·고베·나고야·시즈오카·가나자와·히로시마·다카마쓰·마쓰야마·후쿠오카·유후인·벳푸(오이타)·나가사키·구마모토·가고시마·미야자키·센다이·삿포로·오키나와·이시가키
  - 테마파크 티켓(Klook): 도쿄 디즈니랜드·디즈니씨 1데이 패스포트, 오사카 USJ 1일 스튜디오 패스
  - `jpy`가 있으면 실시간 환율로 원화 환산액이 자동 계산됩니다.
- `assets/*.svg` — 카드 썸네일 일러스트

## 제휴 링크 꼬리표
- Trip.com: `Allianceid=11735382&SID=338476755&trip_sub3=D22236272&trip_sub1=jpapp_hub_<id>`
- Travelpayouts(Klook·Airalo): `tp.media/r?...&marker=823165&trs=618114&sub_id=jpapp_hub_<id>`

## 환율
- 페이지를 열 때 `https://open.er-api.com/v6/latest/JPY` → 실패 시 `https://api.frankfurter.dev/v1/latest?from=JPY&to=KRW` → 둘 다 실패 시 `products.json` 기준값.
