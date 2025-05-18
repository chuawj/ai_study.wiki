## MCP (Model Context Protocol)란?
- Model Context Protocol(MCP)은 LLM(Large Language Model) 애플리케이션과 외부 데이터 소스 및 도구들 간의 원활한 통합을 가능하게 하는 개방형 프로토콜입니다. AI 기반 IDE를 구축하든, 채팅 인터페이스를 개선하든, 혹은 커스텀 AI 워크플로우를 만들든 관계없이, MCP는 LLM이 필요로 하는 컨텍스트와 연결하기 위한 표준화된 방법을 제공합니다

***

# 코드로 보는 mcp인데 아직 이해 덜되서 gpt에게 도움을 청함

***

# 1. MCP-API 연결 방식 코드 (Groq API 사용)
## **1,MCP 구조 간단 복습**
- MCP (Master Control Program) 는 컴퓨터에서 여러 작업(Job)을 동시에 관리하는 운영체제 핵심이다
- MCP는 여러 작업을 실행하기 위해 작업 단위(MTask) 를 만들고, 작업 스케줄링과 자원 관리를 담당
- 작업이 차례대로,또는 병렬로 실행되도록 CPU 시간과 메모리를 나눈다
## **2,코드에서 MCP와 비슷한 역할 찾기**
```python
messages = [
    {"role": "system", "content": "당신은 친절한 인공지능 비서입니다."},
    {"role": "user", "content": "MCP 구조에 대해 설명해줘."}
]
```
- 이 코드는 사용자가 mcp구조에 대해 설명해줘 라는 작업을 입려한것과 같습니다
```python
payload = {
    "model": "llama3-70b-8192",  
    "messages": messages,
    "temperature": 0.7
}
```
- 이 부분은 작업을 처리할 실제 실행 단위(모델)와 작업 세부내용(메세지)를 지정하는 부분이며 MCP의 Mtask가 각각 Job을 처리하는 것처럼,이곳에서는 라마3.1모델이 요청을 처리하는 역활을 한다
```python
response = requests.post(API_URL, headers=HEADERS, json=payload)
```
- 이 부분은 MCP의 스케줄러가 작업을 실행시키는 과정과 비슷하며 api서버(=모델 실행 시스템)에게 작업 요청을 했을떄 모델이 작업을 처리하도록 맡기게 됩니다

## **3. 전체 흐름을 MCP에 비유해 설명**
<html>
<body>
<!--StartFragment-->
MCP 구성 요소 | 코드 내 역할 | 설명
-- | -- | --
사용자(Job) | messages에 담긴 사용자 질문 | 사용자가 컴퓨터에 작업을 요청함
MCP Executive | 이 코드 전체 (API 호출 전/후 관리) | 작업 요청을 API(모델)에게 전달하고 응답을 기다림
MTask (작업 단위) | llama3-70b-8192 모델 | 실제로 작업을 수행하는 인공지능 모델
CPU 스케줄러 | requests.post() 호출 부분 | 작업을 모델에게 스케줄링하여 처리 요청

<!--EndFragment-->
</body>
</html>

## **4. 요약**
- 코드에서 MCP Executive 역활은 작업(코드에서는 질문)을 API서버에 전달하고 응답을 받는 부분입니다
- API서버는 MTask 같은 역활을 하는 인공지능 모델을 실행시켜 요청을 처리합니다
- MCP가 여러 작업을 체계적으로 관리하는것 처럼, 이 코드는 한작업(JOB)을 API모델에게 전달해 처리하게 되고 결과를 받는 구조를 보여줍니다

***
# 2. 멀티 스레딩하는 MCP 구조 탐색 코드

## **1,MCP 구조 복습**
- MCP는 여러 작업(Job)을 동시에 실행하고 관리하는 ‘총괄 관리자’야.
- 각 작업을 수행하는 작은 실행 단위를 MTask (여기선 MCT) 라고 불러.
- MCP는 작업들을 받고, 실행시키고, 모두 끝날 때까지 기다려.

## **2,코드 구성과 MCP 대응 관계**
<html>
<body>
<!--StartFragment-->
코드 클래스/기능 | MCP 구조에서 역할 | 설명
-- | -- | --
MCT (threading.Thread) | MTask (작업 단위) | 실제 작업을 수행하는 작은 실행 단위, 각 작업을 스레드로 실행함
MCPExecutive 클래스 | MCP Executive (총괄 관리자) | 작업을 받아서 MCT(작업)를 만들고 실행, 모든 작업을 관리함
submit_job() 함수 | 작업 제출 | 사용자가 MCP에게 작업(Job)을 제출하는 것과 같음
wait_for_all() 함수 | 작업 완료 대기 | MCP가 모든 작업이 끝날 때까지 기다림

<!--EndFragment-->
</body>
</html>

## **3. 간단 한 줄 정리**
- MCPExecutive는 MCP, MCT는 각 작업 단위 MTask를 나타내서 여러가지 작업을 동시에 실행+관리하는 MCP 구조를 아주 아주 단순 간단하게 코드롤 표현한 예제이다