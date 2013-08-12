Working now. Coming soon. 

Written : 04. Aug 2013
Author : Cho HyunJong(hangum@gmail.com)
올챙이는 웹 기반 DB 관리 도구입니다. 웹 브라우저에서 올챙이를 통해 다양한 DB로 접속할 수 있고, 정보의 개방성을 조절할 수 있습니다. 올챙이의 최종 지향은 DB HUB 입니다.
Welcome to Tadpole! 
This is a web-based DB Query tool. 
You can connection multiple DB from Tadpole DB Hub, you can control information (?).
The goal is DB Hub for any DB. What a wonderful tool! 

Homepage : https://github.com/hangum/TadpoleForDBTools/wiki
License : LGPL 

기부는 Paypal로 받고 있습니다. 기부방법 및 기부자는 다음을 참조 하세요.
올챙이에 관련문의 : TADPOLE(adi.tadpole@gmail.com)
현재 Amazon RDS, CUBRID, MarisDB, MySQL, MSSQL, Oracle, PostgreSQL, SQLite, MongoDB를 지원합니다. 각 Database는 다음버전으로 테스트 되었습니다.

Amazon RDS : aws-java-sdk-1.4.7
CUBRID : 8.4.x ~
Oracle : 10g ~
MySQL : 5.4.x ~
MariaDB : 5.5.x ~
MSSQL : 2000 ~
PostgreSQL : 9.1.x ~
SQLite : 3.7.2 ~
MongoDB : 2.0.5 ~
올챙이는 몇가지 사용자 메뉴얼을 준비 되어 있습니다.

RDB 사용자 가이드
개발자 가이드
본 문서는 MongoDB 위주로 설명합니다.

설치

JAVA 1.6.x(Mac은 1.7.x) 이상이 설치 되어 있어야 합니다.
지원시스템 : 데스크톱(Linux, Mac, Windows), Tomcat 6.x
사용하려는 시스템이 보이지 않는다면 문의(adi.tadpole@gmail.com)하여 주십시오.
다운로드 받아서 적당한 디렉토리에 압축을 풉니다.
사용하시다가 문제나 궁금하신 부분은 다음을 이용하여 주십시오.
시작

독립 실행

TadpoleDBHub-1.x.x\tadpole-standalone.exe 파일을 더블 클릭하여 실행합니다.
실행 후에 브라우저가 자동으로 실행됩니다.(혹은, TadpoleForDBToolsStartup 파일을 더블 클릭 하여 실행 하실 수 있습니다) 제일 처음 시작 할 때, 엔진이 구동 중이라 웹브라우저에서 페이지를 찾을 수 없다고 나올수도 있습니다. 새로고침 하십시오.
브라우저를 열고 http://127.0.0.1:10081/tadpole 를 입력하여 시작 하십시오.
ps) 올챙이의 DB는 TadpoleDBHub-1.x.x/configuration/tadpole/db/tadpole-system.db 입니다. 새로운 버전을 설치하고 백업하십시오.

Tomcat 실행

기존에 올챙이를 실행했던 적이 있다면 apache-tomcat-6.x.x/work/Catalina/localhost/tadpole/eclipse/configuration/tadpole/db/tadpole-system.db 파일을 백업받으세요. apache-tomcat-6.x.x/work의 디렉토리를 삭제하세요.
TadpoleDBHub1.x.x-tadpole.war의 이름을 tadpole.war로 바꾸세요.
WAR파일을 webapp 디렉토리에 두고, 톰켓을 시작하십시오.
브라우저에서 http://127.0.0.1:8080/tadpole/tadpole 시작하세요.
기존 디비의 데이터를 업그레이드 하려면 1.에서 백업받은 위치에 백업받은 tadpole-system.db 파일을 놓아두세요.
로그인
