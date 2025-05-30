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
## 아파치 이미지 다운로드
- docker가 설치된 환경이나 터미널이나 명령 프롬프트를 열어 아파치 컨테이너를 다운로드 합니다
```
docker run -d -p 80:80 --name my-apache-container httpd
```
- 만약 httpd 이미지가 로컬에 없다고 해도 자동으로 다운로드 됩니다.
-docker run 명령어를 사용하여 아파치 컨테이너를 실행합니다.이때 컴퓨터의 특정 포트와 컨테이너 내부의 아파치 포트(기본80)을 연결해야 외부에서 접속이 가능하다 
- -d:컨테이너를 백그라운드로 실해
- -p 80:80:사용자 컴퓨터의 80번 포트를 컨테이너릐 80번 포트와 연결합니다.이렇게 한다면 호스트의 http://localhost:80로 접속했을 때 컨테이너의 아파치 서버가 연결이 됩니다.혹시 80번 포트가 이미 연결되어 있다면 다른 포트 번호를 지정하는 것이 가능하다
- --name my-apache-container:컨테이너에 이름을 지정합니다
- httd:실행할 Docker 이미지 이름입니다.
## docker 아파치에 html적용
```
docker run -d --name my-apache-container -p 80:80 -v "<html이 들어있는 폴더의 경로>":/usr/local/apache2/htdocs httpd
```
- -d: 컨테이너를 백그라운드로 실행합니다.
- --name my-apache-container: 컨테이너 이름을 my-apache-container로 지정합니다. 원하시는 다른 이름으로 변경하셔도 됩니다.
- -p 80:80: 호스트 컴퓨터의 80번 포트를 컨테이너의 80번 포트와 연결합니다. 이렇게 하면 웹 브라우저에서 localhost 또는 호스트 컴퓨터의 IP 주소로 접속했을 때 컨테이너의 웹 서버에 접근할 수 있습니다.
- -v "<html이 들어있는 폴더 경로>":/usr/local/apache2/htdocs: 이 부분이 바로 Volume 마운트 설정입니다.

- "<html이 들어있는 폴더 경로>": 콜론(:) 좌측에는 호스트 컴퓨터에 있는 폴더 경로를 입력합니다. 경로에 공백이 포함되어 있으므로 큰따옴표(")로 감싸주는 것이 좋습니다.
- /usr/local/apache2/htdocs: 콜론(:) 우측에는 컨테이너 내부에서 해당 호스트 폴더를 연결할 경로를 입력합니다. Apache HTTPD 이미지의 기본 웹 루트 경로입니다
***
# JSON이란?
- JSON (JavaScript Object Notation)은 이름에서 알 수 있듯이 자바스크립트 객체 표현 방식에서 영감을 받아 만들어졌지만, 현재는 자바스크립트뿐만 아니라 대부분의 프로그래밍 언어에서 독립적으로 데이터를 교환하고 저장하는 표준 형식으로 널리 사용되고 있습니다.
## json 문법
```
{
  "employees": [
    {
      "name": "Surim",
      "lastName": "Son"
    },
    {
      "name": "Someone",
      "lastName": "Huh"
    },
    {
      "name": "Someone else",
      "lastName": "Kim"
    } 
  ]
}
```
- JSON 형식은 자바스크립트 객체와 마찬가지로 key / value가 존재할 수 있으며 key값이나 문자열은 항상 쌍따옴표를 이용하여 표기해야한다.
- 객체, 배열 등의 표기를 사용할 수 있다.
- 일반 자바스크립트의 객체처럼 원하는 만큼 중첩시켜서 사용할 수도 있다.
- JSON형식에서는 null, number, string, array, object, boolean을 사용할 수 있다.

***
- **apache** -[참고 자료](https://httpd.apache.org/docs/2.4/ko/sitemap.html)
- **apache_docker**-[참고자료](https://conservative-vector.tistory.com/entry/%EB%8F%84%EC%BB%A4%EC%97%90%EC%84%9C-%EC%95%84%ED%8C%8C%EC%B9%98-%EC%9B%B9-%EC%84%9C%EB%B2%84-%EC%8B%A4%ED%96%89%ED%95%98%EA%B8%B0)
- **json** -[참고 자료](https://velog.io/@surim014/JSON%EC%9D%B4%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80)

***
