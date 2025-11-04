# 이미지 분석 시스템 구현 3단계

단계 | 역할 | 기술
-- | -- | --
1단계: 스프링 부트 (Controller/Service) | 파일 및 연도를 받아서 Flask로 전달하고, Flask 응답을 처리 | Java, Spring Boot, RestTemplate
2단계: Flask 서버 (Python API) | 이미지 파일과 연도 데이터를 받아 파이썬 로직 실행 후 결과 반환 | Python, Flask, base64 인코딩
3단계: 데이터 전송 방식 | 이미지를 직접 보내지 않고, Base64 인코딩하여 JSON 데이터 안에 텍스트로 삽입하여 전송 | Base64 (Java/Python)

# 단계별 통신 검증 (테스트 전략)
시스템은 A → B → C → B → A의 흐름으로 데이터를 주고받습니다. 각 화살표 구간에서 데이터의 입력과 출력을 확인해야 합니다.

단계 | 테스트 구간 | 확인할 사항 | 도구
-- | -- | -- | --
1단계 | 프론트엔드 ➡️ 스프링 부트 | 이미지가 Base64로 제대로 변환되어 Controller에 도달했는지. | 브라우저 개발자 도구 (Console/Network 탭)
2단계 | 스프링 부트 ➡️ Flask | Base64 문자열과 연도가 Flask 서버 로그에 정확히 찍히는지. | 스프링/Flask 서버 콘솔 로그
3단계 | Flask ➡️ 스프링 부트 | Flask가 반환한 JSON 응답을 스프링이 제대로 받았는지. | 스프링 콘솔 로그
4단계 | 스프링 부트 ➡️ 프론트엔드 | 최종 결과가 프론트엔드의 **descriptionOutput**에 표시되는지. | 웹 페이지 및 Network 탭

[추가개념]
## base64 인코딩

이미지를 서버에 저장하는데 이미지의 바이너리 데이터를 base64 인코딩을 적용하여 저장

https://growth-coder.tistory.com/179
