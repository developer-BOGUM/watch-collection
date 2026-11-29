# WATCH LOG

GitHub Pages 시계 컬렉션: [사이트 열기](https://developer-bogum.github.io/watch-collection/)

## 화면 구성

탭 순서는 **추천 리스트 → 위시 리스트 → 구매 리시트**입니다. 상단 배너에는 롤렉스 Oyster Perpetual 36 블랙 다이얼(126000-0014)을 표시합니다. 배너의 세 버튼으로 각 탭을 바로 열 수 있습니다.

- `data/recommendations.json`: 매일 한국 시간 오전 9시에 조사·갱신하는 추천 후보
- `data/wishlist.json`: 사용자가 요청해서 담아둔 관심 시계
- `data/purchases.json`: 구매한 시계의 리시트 기록
- `assets/`: 사이트에 표시되는 이미지

롤렉스는 상단 배너에만 표시하며 위시 리스트에는 자동으로 추가하지 않습니다. 구매 리시트와 위시 리스트는 사용자가 요청할 때만 변경합니다.

## 추천 기준

- 2,000만 원 미만
- 오토매틱은 파워리저브 50시간 이상
- 수동 와인딩 및 일반 배터리 쿼츠 제외
- 솔라는 중앙 초침이 없거나 메카솔라·스몰 세컨즈 방식만 허용
- 36~38mm 우선, 두께 10mm 미만 선호, 13mm 초과 제외
- 한국 구매 가능 여부와 원화 예상가격, 구매 경로, 반품 조건 확인
- 직구는 한국 배송, 관부가세, 반품 배송 부담 확인

인스타그램과 MONOCHROME Watches 등은 후보 탐색에 참고하고, 사양·가격·배송·반품은 제조사 또는 판매처 자료로 재확인합니다. 확인되지 않은 러그투러그 치수는 임의로 쓰지 않습니다.

## 제품 사진 출처

제품 사진을 표시용 WebP로 줄여 저장했습니다. 원본과 제품 정보는 각 제조사 공식 페이지에서 확인할 수 있습니다.

- Rolex Oyster Perpetual 36: https://www.rolex.com/ko-kr/watches/oyster-perpetual/m126000-0014
- Hamilton Khaki Field Auto H70455533: https://www.hamiltonwatch.com/ko-kr/h70455533-khaki-field-auto.html
- Longines Conquest L3.720.4.02.6: https://www.longines.com/kr/p/watch-conquest-l3-720-4-02-6

브랜드 사진의 권리는 각 권리자에게 있습니다.

## 배포

`main`에 파일을 커밋하면 `.github/workflows/pages.yml`이 GitHub Pages에 배포합니다. 저장소의 Pages Source는 GitHub Actions로 설정되어 있습니다.
