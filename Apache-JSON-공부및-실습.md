# Apache란?
- Apache HTTP는 웹사이트에 접속을 하려고 할때 필요한 정보를 보내주는 택배 기사와 같은 역활을 하는 프로그램입니다. 웹사이트의 파일들(텍스트,이미지,동영상등)을 사용자의 컴퓨터나 스마트폰으로 안전하도록 하는 프로그램이다

# 아파치 HTTP 서버의 장단점
***
| 장점                                 | 단점                                   | 유용한 점                                   |
| :----------------------------------- | :------------------------------------- | :------------------------------------------ |
| 무료로 사용 가능                     | 설정이 복잡할 수 있음                  | 웹사이트 운영의 기반                        |
| 오랜 역사와 안정성                   | 특정 환경 (동시 접속 많을 때) 성능 이슈 | 웹 개발 학습에 활용                         |
| 다양한 운영체제 지원 (윈도우, 리눅스, 맥 등) | 유지보수 필요 (업데이트, 설정 변경 등) | PHP 등 다른 기술과 연동 용이                |
| 기능 확장 용이 (모듈 방식)           |                                        | 데이터베이스(DB) 연동 지원                  |


***
# Apache HTTP 실습
## 1, 환경 설정을 위한 파일 다운로드 [Apache 다운로드 링크](https://www.apachelounge.com/download/)
- 웹을 열고 VS17을 다운로드 해야합니다.
- 다운로드를 완료하면 압축파일을 C:나 C:\Program Files (x86)에 풀어놓는 것이 좋습니다.
***

## 2,아파치 설정 파일 수정 (httpd.conf)
- httpd.conf파일을 찾아 메모장이나 vs code를 이용하여 수정을 합니다.
```
Define SRVROOT "c:/Apache24"#여기에 압축푼 경로로 수정
```
- 이 줄이 없다면 ServerRoot 줄을 ServerRoot "c:/Apache24" 로 수정해도 좋습니다 .
```
Listen 80
```
- Listen: 아파치가 웹 요청을 기다릴 포트 번호입니다. 기본값은 80번 포트입니다. 다른 프로그램이 80번 포트를 사용 중이라면 다른 번호(예: 8000)로 변경해야 합니다.
```
#ServerName www.example.com:80   # 이 줄을 찾아서
ServerName localhost:80          # 이렇게 주석을 제거하고 수정합니다.
```
- ServerName: 서버의 도메인 이름이나 IP 주소를 지정합니다. 일반적으로 주석(#) 처리되어 있습니다. 주석을 해제하고 localhost 또는 서버 IP와 포트 번호를 입력합니다.
```
DocumentRoot "${SRVROOT}/htdocs"
<Directory "${SRVROOT}/htdocs">   # 이 부분의 경로도 위 DocumentRoot와 일치해야 합니다.

```
-DocumentRoot: 웹사이트 파일들(HTML, CSS, 이미지 등)이 저장된 경로입니다. 사용자가 웹 브라우저로 접속했을 때 아파치가 이 경로에서 요청받은 파일을 찾아 전송합니다. 기본값은 ${SRVROOT}/htdocs 입니다.
```
<IfModule dir_module>
    DirectoryIndex index.html index.htm index.php  # 자주 사용하는 기본 파일명을 추가할 수 있습니다.
</IfModule>
```
- DirectoryIndex: 사용자가 디렉토리 이름만 입력했을 때(예: http://localhost/) 자동으로 보여줄 기본 파일 이름을 지정합니다.

- 위의 과정을 전부 맞췄다면 httpd.conf 파일을 저장합니다.
***
## 3,아파치 설정 파일 문법확인
- 서비스로 설치하기전에 설정파일에 오류가 없는지 확인해 보십다
### 1,명령프롬프트를 관리자 권한으로 실행합니다.
- 윈도우 검색창에 cmd를 입력->명령프롬프트 우클릭->관리자 권한으로 실행
### 2,아파치 설치 폴더 안의 bin 디렉토리로 이동합니다
``` 
cd C:\Apache24\bin
```
- Apache24 폴더안의 bin파일 경로 복사
### 3,설정 파일 문법 검사 명령 실행
```
httpd -t
```
- 결과 메세지가 Syntax OK 출력도면 문법 오류가 없습니다.
- 만약 오류 메세지가 출력되면 에러 메세지를 확인하고 수정해야 합니다
### 4,아파치를 윈도우 서비스로 설치
- 방금 켜놓았던 cmd(관리자 권한)을 열어서 
```
httpd -k install
```
- 명령어 실행시에 The 'Apache2.4' service is starting이 명령어가 나와야함
###  5, 웹브라우저 접속 테스트
- 웹브라우저를 열고 주소창에 정했던 포트번호를 http://localhost/(포트번호)에 넣으면 기본적으로 있던 index.html 파일 내용이 보일것입니다
### 6, 다음번에 아파치 실행/중지/재시작 방법
- 시작:net start Apache2.4 또는 httpd -k start
- 중지:net stop Apache2.4 또는 httpd -k stop
- 재시작(설정변경 후):httpd -k restart
- 설정 파일만 다시 로드 (서비스 중단 없이): httpd -k graceful 또는 httpd -k reload

***
# docker 아파치 실습
