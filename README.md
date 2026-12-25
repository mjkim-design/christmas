# 소원 트리

소원을 적으면 빛이 되어 크리스마스트리에 걸리는 인터랙티브 웹페이지입니다.

- 첫 화면에서 소원을 적거나 "트리 보러 가기"를 누르면 흩어진 빛이 모여 트리가 됩니다.
- 박수를 치거나 두 손을 모으면 폭죽이 터집니다.
- 한 손을 들면 흰 빛이 눈처럼 내립니다.
- 카메라가 없으면 검은 배경으로 보이고, 폭죽과 눈은 버튼으로 볼 수 있습니다.

## GitHub Pages로 열기

1. 새 저장소를 만들고 이 폴더 안의 파일을 모두 올립니다. `index.html`이 저장소 맨 위에 있어야 합니다.
2. 저장소의 Settings > Pages에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 고르고 저장합니다.
3. 잠시 뒤 `https://아이디.github.io/저장소이름/` 으로 열립니다.

## 내 컴퓨터에서 열기

`index.html`을 더블클릭하면 손동작 인식이 동작하지 않습니다. 이 폴더에서 아래 명령을 실행한 뒤 http://localhost:8000 을 여세요.

    python3 -m http.server 8000

## 알아둘 점

- 카메라는 `https` 주소나 `localhost`에서만 켜집니다.
- 소원은 적은 사람의 브라우저에만 저장됩니다. 방문자끼리 소원을 함께 보려면 데이터베이스를 연결해야 합니다. 연결할 곳은 `index.html`의 `dbP`, `save`, `remove`입니다.
- 처음에는 비어 있는 빛 32개가 걸려 있고, 빛을 누르면 그 자리에 소원을 적을 수 있습니다. 개수는 `index.html`의 `EMPTY`에서 바꿀 수 있습니다.
- 카메라 영상은 기기 안에서만 처리하고 저장하거나 전송하지 않습니다.

## 폴더 구성

- `index.html`: 화면, 빛 효과, 손동작 판정
- `hand/`: 손 인식 라이브러리 [MediaPipe Hands](https://www.npmjs.com/package/@mediapipe/hands) 0.4.1675469240 (Google, Apache License 2.0)

글꼴은 [Pretendard](https://github.com/orioncactus/pretendard)를 CDN에서 불러옵니다.
