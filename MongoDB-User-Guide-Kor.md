# Tadpole DB HUB 사용자 가이드

- 작성일 : 2013.08.04
- 작성자 : Cho HyunJong(hangum@gmail.com)

올챙이는 웹브라우저를 이용하여 DB에 접속하여 사용하는 쿼리 툴입니다. 다양한 DB를 웹브라우저에서 접속하여 사용하고 정보를 공유하거나 제한하여 사용하도록 합니다.  올챙이의 최종 목표는 DB의 HUB 입니다. 
 - 홈페이지 : https://github.com/hangum/TadpoleForDBTools/wiki
 - 올챙이는 LGPL라인선스로 사용이 허락되어 있습니다. 
 - 기부는 Paypal로 받고 있습니다. 기부방법 및 기부자는 [다음](https://github.com/hangum/TadpoleForDBTools/wiki/Donor-List)을 참조 하세요. 
 - 올챙이에 관련문의 : TADPOLE(adi.tadpole@gmail.com)

현재 Amazon RDS, CUBRID, MarisDB, MySQL, MSSQL, Oracle, PostgreSQL, SQLite, MongoDB를 지원합니다. 
각 Database는 다음버전으로 테스트 되었습니다.
 - Amazon RDS : aws-java-sdk-1.4.7
 - CUBRID : 8.4.x ~
 - Oracle : 10g ~
 - MySQL : 5.4.x ~ 
 - MariaDB : 5.5.x ~
 - MSSQL : 2000 ~
 - PostgreSQL : 9.1.x ~
 - SQLite : 3.7.2 ~
 - MongoDB : 2.0.5 ~

올챙이는 몇가지 사용자 메뉴얼을 준비 되어 있습니다.
- [RDB 사용자 가이드](https://github.com/hangum/TadpoleForDBTools/wiki/RDB-User-Guide-Kor)
- [개발자 가이드](https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Kor)

본 문서는 MongoDB 위주로 설명합니다.

## 설치
1. JAVA 1.6.x(Mac은 1.7.x) 이상이 설치 되어 있어야 합니다.
2. 지원시스템 : 데스크톱(Linux, Mac, Windows), Tomcat 6.x
 - 사용하려는 시스템이 보이지 않는다면 문의(adi.tadpole@gmail.com)하여 주십시오.
3. [다운로드](https://code.google.com/p/tadpole-for-db-tools/downloads/list) 받아서 적당한 디렉토리에 압축을 풉니다.
4. 사용하시다가 문제나 궁금하신 부분은 [이슈](https://github.com/hangum/TadpoleForDBTools/issues?direction=desc&sort=created&state=open)시스템을 이용하여 주십시오.

## 시작

### 독립 실행
1. tadpole-for-db-tools\tadpole-standalone.exe 파일을 더블 클릭하여 실행합니다.
2. 실행 후에 브라우저가 자동으로 실행됩니다.(혹은, TadpoleForDBToolsStartup 파일을 더블클릭 하여 실행 하실 수 있습니다) 제일 처음 시작 할 때, 엔진이 구동 중이라 웹브라우저에서 페이지를 찾을 수 없다고 나올수도 있습니다. 리프레쉬 하세요.
3. 브라우저를 열고  http://127.0.0.1:10081/db?startup=tadpole 시작 하세요.

### Tomcat 실행
1. WAR파일을 webapp 디렉토리에 두고, 톰켓을 시작하십시오. 
2. context root가 tadpole일 경우에 브라우저에서 http://127.0.0.1:8080/tadpole/db?startup=tadpole 시작하세요.

## 로그인
![Login](https://lh3.googleusercontent.com/-I4pauM8f-Fg/UFQL_AAiRaI/AAAAAAAAGa0/R0fbVV7g-rI/w494-h329-n-k/login.png)

1. 올챙이는 크게 Admin, Manager, User 타입이 있습니다. 처음 디폴트 유저를 만들어 놓았습니다.
- Admin(adi.tadpole@gmail.com/admin), Manager(manager.tadpole@gmail.com/manager), User(guest.tadpole@gmail.com/guest)로 로그인 하십시오.

### 권한
1. Admin은 시스템에 등록된 모든 디비(패스워드 제외)와 사용자를 볼수 있으면 관리 합니다.
2. Manager로 사용자 그룹을 관리 합니다. Manager는 사용자 그룹 1;1로 그룹핑되며, 처음등록시 Admin의 허락이 필요합니다.
3. User는 실제 사용자 입니다. User는 특정 그룹에 소속 되어야 하며 등록시 Manager의 허락이 필요합니다.
4. 로그인을 하면 Toolbar에 버튼으로 사용자를 정보 및 디비 정보를 조절 할 수 있습니다.(**그룹 혹은 신규 사용자가 등록되면 Manager는 user의 권한을 허용해 주어야 사용가능합니다. **)

![toolbar-1](https://sites.google.com/site/tadpoleimage/home/toolbar-authority.png?attredirects=0)

![authority-1](https://sites.google.com/site/tadpoleimage/_/rsrc/1347823433345/home/user-authority.png?height=207&width=320)

### 신규 유저 등록
1. 로그인 화면에서 New 버튼을 클릭하여 주십시오.

![new user](https://sites.google.com/site/tadpoleimage/_/rsrc/1347689207067/home/newuser.png?height=117&width=200) 

사용자는 특정 그룹에 속해 있어야 합니다.  그룹은 그룹 구성원들과 디비 및 사용자 쿼리, ERD 등을 공유 하여 사용합니다.
신규 사용자를 정상 등록하면, 그룹 메니저가 허락해 주어야 사용가능합니다.(바로 위 권한 부분을 살펴 보세요)

### 올챙이 전체 화면은 다음과 같습니다.

![Tadpole part](https://sites.google.com/site/tadpoleimage/_/rsrc/1348040599312/home/tadpole%20all%20part.png?height=327&width=400)

1. Toolbar : 프로그램 실행시 디비연결, 저장, 권한설정(메니저, 어드민 권한일 경우), 환경 설정등을 합니다.
2. Connection Manager : 신규 디비의 등록, 삭제, 사용자 쿼리, erd등을 관리 합니다.
3. Object Explorer :  Connection Manager에서 선택된 디비의 Object를 리스트를 보여 줍니다. 
4. 메인화면 : 디비의 쿼리 에디터, 몽고디비의 프로파일 화면등  주용 작업화면이 표시 됩니다.

# Connection Manager
Connection Manager는 디비의 등록 삭제 등 모든 작업의 시작이 됩니다.  Connection Manager의 등록된 디비는 모든 그룹원이 공유하여 사용가능 합니다.  

## 디비 등록 및 활용
툴바의 제일 첫번째 버튼을 누르세요. 또는, 데이터베이스를 더블 클릭하세요.
혹은 디비 선택 -> 마우스 오른쪽 버튼으로도 디비 연결화면이 나옵니다.

![mongodb connection](https://sites.google.com/site/tadpoleimage/_/rsrc/1359428460629/mongodb/mongodb-connection.png?height=400&width=335)

1. Group Name : 연결 될 디비의 그룹 정보를 입력합니다. 예를 들어 테스트디비 그룹, 운영디비 그룹등으로 나눌수있습니다.
2. Display Name : 화면에 표시될 디비 이름을 입력합니다.
3. Host : 몽고디비 IP를 입력합니다.
4. Port : 몽고디비 Port 정보를 입력합니다.
4. Replica Set으로 등록할 경우 ip:port,ip:port형식으로 디비정보를 입력하여 주십시오.
5. Database : 몽고디비 데이터 베이스 이름을 입력합니다.
5. Replica Set: Replica Set이 설정되어 있을 경우 ip:port,ip:port 형식의 데이터를 입력합니다. 설정되어 있지 않다면 공백으로 놔둡니다.
6. User : 몽고디비 유저 ID를 입력합니다.
7. Password : 몽고디비 유저 Password를 입력합니다.
8. Ping Test : 몽고디비의 Host, Port 정보를 ping 테스트 합니다.
9. Database List : 기존 연결되디비 정보를 관리합니다.
10. Delete Database : Database List에 선택된 디비를 삭제합니다.
11. Ok : 입력된 정보로 디비를 연결합니다.
12. Cancel : 디비 연결 화면을 닫습니다.

디비가 연결되면 Connection Manager에 등록 한 디비가 표시 됩니다.

![mongodb connection detail](https://sites.google.com/site/tadpoleimage/_/rsrc/1356156466298/mongodb/mongodb-connection-manager.png?height=320&width=268)

0. 디비를 더블 클릭하면 몽고디비 전체 컬렉션 정보등의 요약 정보 화면이 오픈됩니다.
1. 디비를 선택하면 Object Explorer에 디비의 Collection list정보가 출력됩니다.
2. 디비를 선택 후 마우스 오른쪽 버튼을 클릭하면 해당 디비로 작업을 할 수 있는 엑션이 표시 됩니다.
 - Refresh : Connection Manager 정보를 리프레쉬 합니다.
 - Connection Database : Connection Dialog 창을 엽니다.
 - User Manager : 사용자 디비 관리 창을 엽니다.
 - GridFS : GridFS 관리 창을 엽니다.
 - Server Status : Server Status 관리 창을 엽니다.
 - Top : Top 관리 창을 엽니다.
 - Web Console : MongoDB Web Console 창을 엽니다.
 - Current Operation : Current operation 창을 엽니다.
 - Profilling : Profilling 창을 엽니다.
 - Import : 기존에 연결되어 있는 RDB의 데이터를 몽고디비로 가져옵니다.
 - ERD : 몽고디비 ERD를 엽니다.

## Object Explorer
Connection Manager에서 디비가 선택되면, Object Explorer에는 DB의 Collection, Index, Server Side JavaScript 정보가 표시됩니다.

![mongo object ](https://sites.google.com/site/tadpoleimage/_/rsrc/1356156504860/mongodb/mongodb-object%20explorer.png?height=400&width=209)

Filter : Collection 을 검색합니다

1. Collection이 선택되면 Collection의 field정보가 표시됩니다.
2. Collection을 더블클릭하면 Collection 조회 창이 나타납니다.
3. Collection을 선택하고 마우스 오른쪽 버튼을 누르면 팝업 메뉴가 나타납니다(Create Table, Drop Table, Refresh Table, Generate SQL Statement : Insert, Rename Collection, ReIndex Collection )

## Dataabase Information 에디터
연결된 몽고디비의 모든 Collection 정보를 보여 줍니다. 이 화면은 Connectection Manager에서 디비를 더블클릭하여 볼 수 있습니다.

![mongodb all connection](https://sites.google.com/site/tadpoleimage/_/rsrc/1356157682896/mongodb/mongodb%20-%20all%20collection.png?height=387&width=400)

 - Name Filter : Collection 이름을 기준으로 필터링 합니다.
 - Collection을 선택하면 해당 Collection의 field정보가 출력됩니다.
 - Collection을 더블 클릭하면 해당 Collection을 검색하는 창으로 이동합니다.
 - 하단에는 DB의 summary정보가 출력됩니다.

## Find Collection
Collection 정보를 검색합니다. 기본적으로 JSON 으로 검색 할 수 있는 창이 존재합니다. 기본적인 검색 결과를 Tree, Table, Text 형태로 보여줍니다.

  ![mongodb find collection](https://sites.google.com/site/tadpoleimage/_/rsrc/1356160307378/mongodb/mongodb-find.png?height=387&width=400)

1. Collection 검색 창
 - Find : 검색 정보를 입력 합니다  예를 들어 위의 캡쳐화면에서는 item_id가 7인 정보를 검색하는 예제입니다.
 - Field : 위의 캡쳐화면에서 검색 결과 필드를 quantity를 보여줍니다. 만약에 모든 Field를 보여주려면 입력하지 않습니다.
 - Sort : 위의 캡쳐화면에서 필드 quantity를 내림차순으로 검색합니다. 
 - Skip : 검색 결과 중에 Skip합니다.
 - Limit : 검색 결과 중의 조건을 100건 만 표시합니다.
2. Show Console 버튼 : 검색 조건과 query explain 정보를 다이얼로그 화면으로 오픈합니다.
 - Search 버튼 : 검색을 시작합니다.
3. 검색 결과를 출력합니다.
 - Tree View : 검색 결과를 Tree 형태로 출력합니다.  Value클릭하여 값을 수정 할수 있습니다.
 - Table View : 검색 결과를 Table 형태로 출력합니다. row를 선택하면 디테일 정보 다이얼로그를 오픈합니다.
 - Text View : 검색 결과를 Text 형태로 출력합니다.
 - Tadpole Message : 검색 실패시 정보를 출력합니다.
4. 검색 결과에 따른 명령을 수행합니다.

## GridFS 기능
GridFS은 몽고디비에서 파일을 올리거나 내릴 수 있습니다.

![mongodb  gridfs](https://sites.google.com/site/tadpoleimage/_/rsrc/1356161549357/mongodb/mongodb-gridfs.png?height=283&width=400)

1. bucket : 검색 할 bucket 이름
2. File Name : 검색 할 파일 이름
3. Skip : 검색 결과 skip 수
4. Limit : 검색 결과 Limit 수
5. Search Button : 검색 결과
6. Insert Button : 입력 다이얼로그
7. Delete Button : file 선택 후 삭제 버튼
8. Download Button : file download

Insert 버튼을 클릭하면 다음과 같은 화면이 오픈 됩니다.

![gridfa insert](https://sites.google.com/site/tadpoleimage/_/rsrc/1359428857594/mongodb/mongodb-gridfs-insert.png?height=246&width=400)

1. Bucket Name : 저장 할 bucket 이름을 입력합니다.
2. Select File 버튼 : 업로드 할 파일을 선택합니다.
3. Upload 버튼 : Select File에서 선택한 파일을 업로드 합니다.
4. OK 버튼 : 저장 합니다.

## Profiling
몽고디비는 실행한 질의를 프로파일 하는 기능이 있습니다.

![profiling](https://sites.google.com/site/tadpoleimage/_/rsrc/1359428819850/mongodb/mongodb-profiling.png?height=377&width=400)

1. Start Profiling 버튼 : 몽고디비의 프로파일을 한번도 수행하지 않았다면 클릭하여 쿼리의 프로파일을 시작합니다. 
2. Stop Profiling 버튼 : 몽고디비의 프로파일을 중지합니다.
3. Remove Profile Data 버튼 : 프로파일 데이터를 삭제합니다.
4. Display 텍스트 : 화면 갱신 주기
5. Great then(millis) 텍스트 : 쿼리 수행 속도
6. Limit 텍스트 : 쿼리 검색 결과 한도
7. Start Refresh : Great then, limit 조건으로 검색을 시작합니다.
8. Stop Refresh : 검색을 중지합니다.

Query가 있는 검색 조건의 경우 쿼리를 튜닝 할 수 있습니다. 튜닝이 필요한 행을 더블 클릭하거나, Show Detail 버튼을 클릭하면 튜닝 화면이 오픈 됩니다.

![query tuning](https://sites.google.com/site/tadpoleimage/_/rsrc/1359429032294/mongodb/mongodb-tune.png?height=319&width=400)

## ERD
몽고디비의 컬랙션 정보를 읽어서 다이어그램 형태로 보여집니다.
Connection Manager에서 All Table ERD를 클릭하면, 디비의 모든 Collection 를 diagram으로 표현 합니다.  Create ERD Diagram을 클릭하면 Object Explorer에서 사용자가 원하는 Collection만 출력 할 수 있습니다.

![mongodb erd](https://sites.google.com/site/tadpoleimage/_/rsrc/1359428891894/mongodb/mongodb-erd.png?height=252&width=400)

## Import
올챙이에 연결된 디비의 데이터를 몽고디비로 Import하는 기능입니다.
테이블의 전체 혹은 쿼리를 입력하여 몽고디비에 데이터를 import합니다.

테이블 데이터는 가져올 때는 RDB의 테이블 명을 몽고디비 에서는 Collection 명으로 가져옵니다.

![import-table](https://sites.google.com/site/tadpoleimage/_/rsrc/1359428921111/mongodb/mongodb-import.png?height=377&width=400)

쿼리 정보를 이용하여 데이터를 임포트 합니다

![import-query](https://sites.google.com/site/tadpoleimage/_/rsrc/1359428952603/mongodb/mongodb-import-2.png?height=377&width=400)