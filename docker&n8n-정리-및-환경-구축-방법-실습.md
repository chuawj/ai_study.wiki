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
      "model": "llama3-70b-8192",
      "messages": [
       {
         "role": "user",
          "content": "{{ $json.message }}"
        }
        ],
      "temperature": 0.7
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

##  5단계: 워크플로우 실행 및 테스트

### 5-1. 워크플로우 저장 후 **활성화 (Activate)**

### 5-2. CURL 또는 Postman으로 테스트 요청

```bash
curl -X POST http://localhost:5678/webhook-test/webhook/chat_llama3.1 -H "Content-Type: application/json" -d "{\"message\": \"안녕, 너는 누구야?\"}"
```
### 5-3. 출력 결과확인

```cmd
[{"id":"chatcmpl-bbc84fdd-e7e9-4cf6-a4cd-83a4e977324d","object":"chat.completion","created":1747916165,"model":"llama3-70b-8192","choices":[{"index":0,"message":{"role":"assistant","content":"It seems like you haven't typed anything. Please feel free to ask a question, share your thoughts, or start a conversation. I'm here to listen and assist you!"},"logprobs":null,"finish_reason":"stop"}],"usage":{"queue_time":0.2201826,"prompt_tokens":10,"prompt_time":0.000141518,"completion_tokens":36,"completion_time":0.164918964,"total_tokens":46,"total_time":0.165060482},"usage_breakdown":{"models":null},"system_fingerprint":"fp_dd4ae1c591","x_groq":{"id":"req_01jvvyr4dpem988e3y6n69m7sj"}}]
```
### 1,주요필드 설명
```json
{
  "id": "chatcmpl-bbc84fdd-e7e9-4cf6-a4cd-83a4e977324d",
  "object": "chat.completion",
  "created": 1747916165,
  "model": "llama3-70b-8192",
  "choices": [...],
  "usage": {...},
  "system_fingerprint": "fp_dd4ae1c591",
  "x_groq": {"id": "req_01jvvyr4dpem988e3y6n69m7sj"}
}
```
- id: 이번 요청에 대한 고유 ID

- object: API 객체 종류 (chat.completion = 채팅 완성)

- created: 응답 생성 시점(타임스탬프)

- model: 사용한 모델 이름 (llama3-70b-8192)

- choices: 모델이 생성한 답변 목록 (통상 1개)

- usage: 토큰 사용량 및 처리 시간

- system_fingerprint: 내부 식별용 데이터

- x_groq: Groq API 요청 ID
### 2,choices 배열 (모델 답변)
```json
"choices": [
  {
    "index": 0,
    "message": {
      "role": "assistant",
      "content": "It seems like you haven't typed anything. Please feel free to ask a question, share your thoughts, or start a conversation. I'm here to listen and assist you!"
    },
    "logprobs": null,
    "finish_reason": "stop"
  }
]
```
- index: 응답 번호 (첫 번째 답변)

- message.role: 답변 주체 ("assistant" 즉 AI)

- message.content: 실제 AI가 생성한 텍스트 응답

- logprobs: 확률 로그 (여기선 null)

- finish_reason: 답변 완료 이유 ("stop" = 정상 종료)
### 3,usage(사용량 정보)
```json
"usage": {
  "queue_time": 0.2201826,
  "prompt_tokens": 10,
  "prompt_time": 0.000141518,
  "completion_tokens": 36,
  "completion_time": 0.164918964,
  "total_tokens": 46,
  "total_time": 0.165060482
}
```
-queue_time: 요청 대기 시간 (초)

-prompt_tokens: 입력 토큰 수

-completion_tokens: 생성된 토큰 수

-total_tokens: 총 토큰 수 (입력+출력)

- 각종 처리 시간: 초 단위 처리 시간

***

## 6. 나를 무진장 괴롭혔던 에러들
### 1,Webhook 노드 설정 오류

**에러 메시지:**

`Webhook node not correctly configured`
`Set the “Respond” parameter to “Using Respond to Webhook Node” or remove the Respond to Webhook node`
### 원인 
* Webhook 노드의 **Resond 옵션**이 다른 노드와 충돌하거나 제대로 설정되어 있지 않음
* Webhook 노드의 `responesNode`모드로 설정했으면,반드시 **Respond to Webhook 노드**를 붙여줘야 함.

### 해결방법
* Webhook 노드에서 Respond 옵션을 `"Using Respond to Webhook Node"`로 설정하거나
* Respond to Webhook 노드를 삭제하고 Webhook 노드 Respond 옵션을 `"On Received"` 같은 다른 옵션으로 변경

***
### 2. HTTP Request 노드 - 인증 실패 (401 에러)
**에러 메시지:**
`Authorization failed - please check your credentials`
`Invalid API Key`
### 원인
* API Key가 틀리거나, 환경변수/헤더에 올바르게 설정되어 있지 않음.

### 해결법

* Groq API 키를 정확히 확인하고,
* HTTP Request 노드의 Headers에

  ```json
  {
    "Authorization": "Bearer YOUR_GROQ_API_KEY",
    "Content-Type": "application/json"
  }
  ```
와 같이 정확하게 입력하기(*공백이나 오타 확인하기)

***

## 3. Edit Fields (Set 노드) 에러

**에러 메시지:**
`The 'JSON Output' in item 0 does not contain a valid JSON object`
### 해결법

* Edit Fields 노드에서 설정하는 값이 반드시 **유효한 JSON 객체** 또는 기본 타입(문자열, 숫자)인지 확인
* 만약 파이썬 코드에서 데이터를 받아서 Set 노드로 넘긴다면,
  출력 포맷이 아래처럼 꼭 JSON 형식으로 넘겨야함:

  ```json
  [
    {
      "json": {
        "response": "응답 텍스트"
      }
    }
  ]
  ```
* 필요하면 Code 노드에서 출력 형식부터 맞춰주고, Set 노드는 가공 용도로만 사용

***
## 4. n8n 내부 코드에서 `$json` 혹은 `items` 인식 불가

**에러 메시지:**
`Cannot find name '$json'`
`$json is only available in 'Run Once for Each Item' mode.`

### 원인

* 코드 노드에서 `$json` 변수를 바로 쓸 수 없거나, 노드 실행 모드가 잘못됨.

### 해결법

* JavaScript 코드에서는 `items` 배열을 사용해야 하고, 각 아이템의 JSON 데이터는 `items[i].json` 형태로 접근
* Python Function 노드 사용 시, `items`가 입력값 리스트임을 가정하고 적절히 코드 작성

***
## 에러 요약

| 문제                       | 주요 원인                  | 고치는 방법                                   |
| ------------------------ | ---------------------- | ---------------------------------------- |
| Webhook 노드 설정 오류         | Respond 옵션 설정 불일치      | Respond 옵션 재설정, Respond to Webhook 노드 확인 |
| HTTP Request 인증 실패 (401) | API 키 오류               | API 키 재확인, 헤더 재설정                        |
| Set 노드 JSON Output 에러    | 잘못된 JSON 형식 입력         | JSON 출력 형식 확인 및 코드 노드 출력 포맷 맞춤           |
| `$json` 또는 `items` 인식 문제 | 잘못된 변수 사용, 실행 모드 문제    | 올바른 변수 접근법 사용, 실행 모드 확인                  |