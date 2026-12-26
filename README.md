# WATCH LOG

GitHub Pages 시계 컬렉션: [사이트 열기](https://developer-bogum.github.io/watch-collection/)

## 화면 구성

탭 순서는 **추천 리스트 → 위시 리스트 → 구매 리스트**입니다. 상단 배너에는 롤렉스 Oyster Perpetual 36 블랙 다이얼(126000-0014)을 표시하며, 같은 모델을 위시 리스트에도 담았습니다.

- `data/recommendations.json`: 매일 한국 시간 오전 9시에 조사·갱신하는 추천 후보
- `data/recommendations.example.json`: 추천 카드 입력용 JSON 예시. 자동 갱신은 이 형식을 읽고 `data/recommendations.json`만 수정
- `data/wishlist.json`: 사용자가 요청해서 담아둔 관심 시계
- `data/purchases.json`: 구매한 시계의 구매 기록
- `assets/`: 사이트에 표시되는 이미지

구매 리스트와 위시 리스트는 사용자가 요청할 때만 변경합니다. 롤렉스 OP 36은 사용자의 요청으로 위시 리스트에 추가했습니다.

## 추천 기준

- 2,000만 원 미만
- 오토매틱은 파워리저브 50시간 이상
- 수동 와인딩 및 일반 배터리 쿼츠 제외
- 솔라는 중앙 초침이 없거나 메카솔라·스몰 세컨즈 방식만 허용
- 지름·두께·러그투러그·무게는 정보로만 표시하고 수치로 추천을 제외하지 않음
- 블랙·베이지·살몬·순백 다이얼 선호. 블루 다이얼·초침은 추천 시 명시
- 한국 구매 가능 여부와 원화 가격, 구매방법 확인. 무료 반품은 확인된 경우에만 표시
- 직구는 한국 배송, 관부가세, 반품 배송 부담 확인
- 시·분·초침 색상이 다르면 `hands`와 `specialNotes`에 표시

인스타그램과 MONOCHROME Watches 등은 후보 탐색에 참고하고, 사양·가격·배송·반품은 제조사 또는 판매처 자료로 재확인합니다. 확인되지 않은 치수와 무게는 임의로 쓰지 않고 `알수없음`으로 표시합니다. 규격에는 지름(mm)·두께(mm)·러그투러그(mm)·무게(g)를 순서대로 묶어 표시하고, 다이얼·핸즈·밴드를 별도로 기록합니다. 공식 가격은 `리테일가`로 표시하고 해외 가격에는 괄호로 원화 환산액을 함께 적습니다. 다이얼 색상은 쉼표로 나열한 일반 텍스트로 저장합니다. 추천 갱신 시각은 `updatedAt`에 `YYYY-MM-DD HH:mm KST` 형식으로 기록합니다.

새로 추가하는 추천·위시·구매 항목은 `band` 문장 맨 앞에 러그 사이 밴드 결합 폭을 `20mm · 스틸 브레이슬릿 ...`, `19mm · 가죽 스트랩 ...`처럼 적습니다. 러그투러그 길이와 구분하고, 제조사나 판매처에서 폭을 확인하지 못했다면 `밴드 폭 알수없음 · ...`으로 적습니다. 기존 항목은 그대로 둡니다.

감시할 브랜드와 무브먼트는 `watchTargets`에 기록하고, 추천 카드는 `items`에 추가합니다. 추천 자동화는 현재 중지되어 있습니다. 다시 실행할 때는 `data/recommendations.json`만 수정합니다.

추천 항목은 `firstSeenAt`과 `visible`(`Y`/`N`)로 관리합니다. 최초 등록 후 30일이 지나면 관심 표시(`pinned: true`)가 없는 항목을 매일 오전 9시 갱신 때 `N`으로 바꾸어 화면에서 숨깁니다. 사용자가 삭제를 요청한 모델도 `N`으로 바꾸고 같은 파일에 보존하여 다시 추천하지 않습니다. `N` 항목의 이미지는 필요에 따라 정리할 수 있습니다.

## 무게 확인 출처

규격의 마지막 값은 제품과 표시된 밴드 구성의 무게입니다. 판매처 실측치는 브레이슬릿 길이에 따라 달라질 수 있어 `약`으로 표시했습니다. 확인되지 않은 모델은 `알수없음`으로 남겼습니다.

- Longines Conquest Heritage 38mm 125g: https://www.fabioferro.eu/en/longines-conquest-heritage-38mm-4.html
- Longines Conquest 38mm 122.7g: https://russelljewellers.com/products/longines-conquest-38mm-l3-720-4-02-6
- Hamilton Jazzmaster Auto 40mm 140g: https://www.houseofwatches.co.uk/hamilton-mens-jazzmaster-black-dial-bracelet-watch-h32435130
- Tudor Royal 36mm 살몬 약 125g: https://everywatch.com/tudor/royal/watch-34150842
- Tudor Royal 36mm 실버 약 125g: https://everywatch.com/tudor/royal/watch-35045978
- Citizen CA4764-57A 137g: https://citizen.jp/shop/collection/g/gCA4764-57A/
- Longines Legend Diver 39mm 140.4g: https://bijouterie-sonderegger.ch/products/l3-764-4-90-7
- Seiko HBC005 174g: https://store.seikowatches.com/collections/limited-edition/products/hbc005j
- Hamilton Murph 38mm 브레이슬릿 약 146g: https://nanaple.com/en/collections/series-khaki-field/products/hamilton-khaki-field-murph-auto-38mm-automatic-watch-brand-mens-womens-hamilton-h70405130-analog-black-swiss-made-h70405130
- Longines Elegant Collection 39mm 110.7g: https://www.jacques-tissot.ch/products/l4-812-4-11-6

## 제품 사진 출처

현재 제품 사진은 표시용 WebP로 줄여 저장했습니다. 새 추천의 사진은 기존 `assets/` 파일이나 공식 사이트의 HTTPS 이미지 URL을 `image`에 넣을 수 있습니다. 카드 이미지 옆의 `사진: 브랜드`를 누르면 원본 출처로 이동합니다.

- Rolex Oyster Perpetual 36: https://www.rolex.com/ko-kr/watches/oyster-perpetual/m126000-0014
- Hamilton Khaki Field Auto H70455533: https://www.hamiltonwatch.com/ko-kr/h70455533-khaki-field-auto.html
- Longines Conquest L3.720.4.02.6: https://www.longines.com/kr/p/watch-conquest-l3-720-4-02-6
- Longines Conquest Heritage L1.649.4.52.6: https://www.longines.com/kr/p/watch-conquest-heritage-l1-649-4-52-6
- Longines Conquest Heritage L1.649.4.92.6: https://www.longines.com/kr/p/watch-conquest-heritage-l1-649-4-92-6
- Rolex 위시 카드의 투명 배경 사진: https://www.robertgatwardjewellers.co.uk/products/oyster-perpetual-36-m126000-0014

브랜드 사진의 권리는 각 권리자에게 있습니다.

## 배포

`main`에 파일을 커밋하면 `.github/workflows/pages.yml`이 GitHub Pages에 배포합니다. 저장소의 Pages Source는 GitHub Actions로 설정되어 있습니다.
