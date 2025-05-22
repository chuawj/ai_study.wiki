---

##  Docker란?

**Docker**는

> "애플리케이션을 실행하기 위한 **가상 컨테이너 환경**을 만들어주는 도구"입니다.

###  쉽게 말하자면

* 소프트웨어를 설치하고 실행할 때,
  복잡한 설치 과정 없이 **한 줄 명령어로 실행**할 수 있게 해줘요.
* "컨테이너(container)" 안에 모든 실행 환경을 넣고 돌리는 것이라,
  내 컴퓨터든 서버든 **어디서나 동일하게 실행**할 수 있어요.

---

## n8n이란?

**n8n**은

> "노코드 / 로우코드 자동화 워크플로우 도구"입니다.

### 할 수 있는 것들:

* Webhook → GPT(다른 api도 가능)호출 → 슬랙에 알림 보내기
* 트리거 → 이메일 자동 전송
* REST API 연결 → 데이터 처리

**마치 프로그래밍처럼 다양한 서비스를 연결하지만, UI로 조립**하는 방식이라
개발자가 아니더라도 충분히 사용 가능해요.

---

## Docker로 n8n 실행하기 (환경설정)

아래 명령어만 따라하면 바로 실행됩니다.

### 1. Docker 설치

* Docker Desktop (Windows/Mac): [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
* Linux: 패키지 매니저로 설치 (예: `apt install docker.io`)

### 2. 터미널에서 n8n 컨테이너 실행

```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=password \
  n8nio/n8n
```

### 3. 브라우저에서 접속

```url
http://localhost:5678
```

* 사용자명: `admin`
* 비밀번호: `password`

---

## 서버 중지 & 재시작 명령어

### ▪ 서버 중지

```bash
docker stop n8n
```

### ▪ 서버 시작

```bash
docker start n8n
```

### ▪ 서버 삭제

```bash
docker rm -f n8n
```

---

## 참고: 컨테이너 실행 상태 확인

```bash
docker ps -a
```

* 여기서 `n8n` 컨테이너가 실행 중인지 확인 가능 (`STATUS`가 Up이면 실행 중)

---

좋습니다! 지금부터 n8n과 Groq API를 연동한 MCP 실습 과정을 단계별로 차례대로 정리해드리겠습니다. 실습은 다음과 같은 흐름으로 구성됩니다:

---

## 1단계: Docker로 n8n 실행 환경 구성

### 1-1. Docker 설치

* Windows/Mac/Linux에 따라 Docker Desktop 또는 CLI 설치
* [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)

### 1-2. n8n 컨테이너 실행 명령어 (CMD 또는 터미널에서 실행)

```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=password \
  n8nio/n8n
```

> `admin`과 `password`는 로그인 계정 정보로 자유롭게 바꿀 수 있습니다.

---

## 2단계: n8n Webhook 워크플로우 구성
### 2-1. Webhook 노드 추가

![스크린샷 2025-05-22 133914](https://github.com/user-attachments/assets/62ab3748-07ec-4642-b50e-20169d1e24d5)

* 노드명: `Webhook`
* 설정:

  * **HTTP Method**: `POST`
  * **Path**: `webhook/chat` (또는 원하는 경로)
  * **Respo

nd**: `Using Respond to Webhook Node`

### 2-2. JSON 메시지를 가공할 Edit Fields 노드

* 노드명: `Edit Fields`
* 필드 추가:

  ```json
  [
    {
      "name": "messages",
      "value": [
        {
          "role": "user",
          "content": "={{$json.body.message}}"
        }
      ]
    }
  ]
  ```
* **주의**: `={{...}}` 형식은 n8n에서 표현식 사용 방식입니다.

---

## 3단계: HTTP Request 노드로 Groq API 호출

* 노드명: `Groq API`
* 설정:

  * **Method**: POST
  * **URL**: `https://api.groq.com/openai/v1/chat/completions`
  * **Headers**:

    * `Authorization`: `Bearer <YOUR_GROQ_API_KEY>`
    * `Content-Type`: `application/json`
  * **Body**:

    ```json
    {
      "model": "mixtral-8x7b-32768",
      "messages": "={{$json.messages}}"
    }
    ```
  * **Response Format**: JSON

---

##  4단계: Respond to Webhook 노드로 응답 반환

* 노드명: `Respond to Webhook`
* 설정:

  * **Response Mode**: JSON
  * **JSON to Return**: `={{$json.choices[0].message}}`

---

##  5단계: 워크플로우 실행 및 테스트-오류 고치는중

### 5-1. 워크플로우 저장 후 **활성화 (Activate)**

### 5-2. CURL 또는 Postman으로 테스트 요청

```bash
curl -X POST http://localhost:5678/webhook-test/webhook/chat \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"안녕, 너는 누구야?\"}"
```



