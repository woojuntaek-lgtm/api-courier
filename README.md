# API 배달부

같은 인증키인데 파이썬만 거절? — requests와 JSON으로 끊기지 않는 데이터 수집을 손으로 체험하는 앱입니다. 인코딩 키를 params에 넣으면 %2B가 %252B로 두 번 바뀌는 첫 장면(requests 2.34 결과 그대로), 직접 입력해 보는 퍼센트 인코딩, 상태 코드·Content-Type·본문 확인(200 + XML 오류의 JSONDecodeError 포함), 줄을 눌러 보는 JSON↔파이썬 변환과 ensure_ascii, 퀴즈 ①(KeyError), timeout 유무 비교, 상태 코드별 지수 백오프(1+2+4+8 = 15초), 페이지 올림 계산과 퀴즈 ②(13쪽), 디자인이 바뀌면 깨지는 BeautifulSoup select_one과 None 확인, 크롤링과 API 비교, 호출 한도에 맞춘 모니터링 간격(1분 간격 → 16시 40분 소진, 87초 이상), 기준을 넘을 때만 울리는 알림까지 담았습니다. 파이썬 12 부록이며, 파일 하나(`index.html`)로 인터넷 없이 동작합니다.

## 구성
- ① 요청·응답: 첫 장면, 퍼센트 인코딩, 응답 확인
- ② JSON: 변환표와 ensure_ascii, 퀴즈 ①, 키 자료형 되돌리기
- ③ 끊기지 않게: timeout, 지수 백오프, 페이지, 퀴즈 ②
- ④ 수프·감시: BeautifulSoup, 크롤링과 API, 모니터링 간격, 알림 규칙, 코드, 세 줄 정리, 생각해 볼 질문

앱은 실제 네트워크 요청을 보내지 않습니다. 인증키(abc+def/12==)는 원고 메모의 예시 키이고, 서버 응답·뉴스 HTML·미세먼지 값은 가상이며, 인코딩 결과와 오류 문구는 requests 2.34·json·BeautifulSoup으로 직접 실행해 확인한 것입니다.

## 라이선스
- 코드: [MIT](LICENSE)
- 해설·문항·문구: [CC BY-NC 4.0](LICENSE-CONTENT.md)

© 2026 정필 수심명
