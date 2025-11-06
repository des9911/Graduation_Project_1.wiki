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

[참고자료]
https://growth-coder.tistory.com/179


---

## 파이썬 예제코드
```
from flask import Flask, request, jsonify
import base64
import json
import io
from PIL import Image

app = Flask(__name__)

# ⭐ 스프링 부트 서비스 코드의 URL과 일치해야 합니다.
@app.route('/analyze_image', methods=['POST'])
def analyze_image():
    try:
        # 1. 스프링 부트로부터 JSON 데이터 받기
        data = request.get_json()
        base64_img = data.get('base64Image')
        year = data.get('year')
        file_name = data.get('fileName')

        if not base64_img or not year:
            return jsonify({'message': 'Base64 이미지 및 연도가 누락되었습니다.'}), 400

        # 2. Base64 문자열을 이미지 데이터로 디코딩
        img_bytes = base64.b64decode(base64_img)
        
        # 3. PIL (Pillow)을 사용하여 이미지 객체로 변환 (이미지 처리 준비)
        image = Image.open(io.BytesIO(img_bytes))

        # 4. ⭐ 여기에 실제 이미지 분석 및 K-Culture 연관 로직 구현 ⭐
        #ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ
        #ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ


        # 예시: 연도와 파일 크기를 이용한 더미 분석 결과 생성
        width, height = image.size
        
        analysis_result = f"요청 연도 {year}년. 파일 '{file_name}' 분석 완료. (크기: {width}x{height} 픽셀)"
        
        if int(year) < 1600:
            analysis_result += " - 조선 초기~중기 이미지로 추정됩니다."
        else:
            analysis_result += " - 조선 후기 이후 또는 현대 이미지로 추정됩니다."

        # 5. 결과를 스프링 부트로 다시 JSON 형태로 반환
        return jsonify({
            'status': 'success',
            'year_received': year,
            # ⭐ 프론트엔드가 기대하는 'description' 키를 여기에 담아 반환
            'description': analysis_result 
        })

    except Exception as e:
        print(f"오류 발생: {e}")
        return jsonify({'message': f'파이썬 서버 처리 오류: {str(e)}'}), 500

if __name__ == '__main__':
    # ⭐ 스프링 서비스에 설정된 포트 8082와 일치해야 합니다.
    app.run('0.0.0.0', port=8082, debug=True)
```
<img width="708" height="603" alt="스크린샷 2025-11-06 오전 11 08 57" src="https://github.com/user-attachments/assets/6f9091fa-6783-4e3e-9df9-ad6ef3bf6616" />

이미지와 연도의 input값을 잘 전달받아서 output을 프론트까지 잘 전달됨을 확인할 수 있음.

=> **이 코드를 변형하여 우리가 사용할 객체인식 모듈 코드로 수정해야함.**
