# 성경 읽기 체크

성경 66권 1,189장을 장 단위로 체크하며, 읽은 만큼 진행률이 쌓이는 독서 기록장입니다.

- 주소: https://iwbaggd.github.io/bible-reading/
- 파일: `index.html` 한 파일에 모든 것을 담았습니다(외부 라이브러리·폰트·이미지 없음).
- 8명이 각자 이름을 골라 읽은 장을 체크합니다. 1독을 다 읽으면 2독·3독을 새로 시작할 수 있습니다.
- 기기 간 공유: Firebase Realtime Database `rooms/bible-reading-2026`에 사람별 읽음 비트셋과 독수를 동기화합니다. 이 기기의 `localStorage`는 캐시이자 오프라인 폴백입니다.
- 검사용 옵션: `?nosync=1`(이 기기 저장만), `?room=이름`(다른 방).
