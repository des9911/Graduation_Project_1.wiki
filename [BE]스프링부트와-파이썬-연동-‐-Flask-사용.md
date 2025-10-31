# 파이썬 - 스프링 데이터 전달

현재 백엔드에서 해야할 작업

웹에서 날짜와 이미지 입력
-> 파이썬으로 input값 넘겨서 파이썬에서 동작 후 output값 반환
->파이썬 return값을 받아서 웹에 출력

따라서, 스프링부트와 파이썬이 서로 데이터를 전송할수있는 환경을 구축해야한다.

실제로 Spring Boot 서버에서 Flask 서버로 데이터 전송을 해보도록 하겠습니다.

## 데이터 전송
데이터 전송을 할 때 진행되는 순서
- Spring Boot에서 전달할 데이터를 사용자로부터 받기
- 받은 데이터를 JSON 객체로 변환하기
- Flask 서버로 데이터를 전달하기
- 정확하게 값이 전달했는지 확인하기

[파이썬 예시 코드]
```
from flask import Flask, request, render_template
import json
from werkzeug.utils import secure_filename
from socket import *

app = Flask(__name__)

# !! 주의 route 뒤에 경로는 위에 Spring에서 적은 경로와 같아야함 !!
@app.route('/receive_string', methods=['POST'])
def receive_string():
	#Spring으로부터 JSON 객체를 전달받음
    dto_json = request.get_json()
    
    #dto_json을 dumps 메서드를 사용하여 response에 저장
    response = json.dumps(dto_json, ensure_ascii=False)
	
   	#Spring에서 받은 데이터를 출력해서 확인
    print(dto_json)
    
    #Spring으로 response 전달
    return response

# 0.0.0.0 으로 모든 IP에 대한 연결을 허용해놓고 포트는 8082로 설정
if __name__ == '__main__':
    app.run('0.0.0.0', port=8082, debug=True)
```


[포스트맨으로 입력, 출력값 확인]


<img width="611" height="445" alt="스크린샷 2025-10-30 오후 2 24 28" src="https://github.com/user-attachments/assets/e14d5920-6ef1-4360-b951-ca4890d55888" />


### [참고자료] Spring Boot에서 Flask로 데이터 전송하기
### https://velog.io/@gutanbug/%EC%8A%A4%ED%94%84%EB%A7%81-Spring-Boot%EC%97%90%EC%84%9C-Flask%EB%A1%9C-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A0%84%EC%86%A1%ED%95%98%EA%B8%B0


