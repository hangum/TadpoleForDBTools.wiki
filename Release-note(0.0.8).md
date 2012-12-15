## SR9
0. 시스템 버전관리 기능이 추가 되었습니다.  Application, DB 양쪽 다 추가되었구요.  다음버전 부터는 이전 버전 사용자 정보를 읽어 자동업그레이드 기능이 가능하겠습니다.
1. 코드 정렬시 column명을 자동으로 소문자로 맞추어 검색이 안되는 오류 수정되었습니다.
2. 속도 향상 및 UI를 좀더 편하게 수정했고, 기타 잘잘한 버그가 수정되었습니다.
3. 이전 디비 사용자는 현재 디비에 사용을 할 수가 없습니다.

## SR8
0. MySQL 캐릭터 셋 설정시 연결 오류 수정.
1. MSSQL 인스턴스로 접근오류 수정
2. RDB to MongoDB 데이터 임포트 오류.
3. Target Platform 1.5.1로 수정되었습니다.
4. 기타 잘잘한 오류 수정되었어요.
ps) SR6~ 이상은 올챙이 시스템 디비를 재사용 가능합니다. 
![mssql instance](https://sites.google.com/site/tadpoleimage/_/rsrc/1353908710715/others/mssql%20instance%20connect.png?
height=321&width=400)


## SR7
0. 올챙이가 지원하는 디비(CUBRID, MySQL, Oracle, SQLite, PostgreSQL, MSSQL)를 MongoDB로 Import 가능합니다.
 테이블, 쿼리를 이용하여 작업하도록 반영되었습니다.
1. MongoDB Driver를 기존 mongo-2.8.0.jar에서  mongo-2.9.3.jar 로 수정하였습니다.
2. MySQL JDBC Driver를 기존 5.1.19.jar에서 5.1.22-bin.jar로 수정하였습니다.
3. Oracle 디비 사용시 기존 sid로 만사용가능 한 부분을 service name으로도 사용가능하게 수정되었습니다.
4. 기타 잡다한 버그가 수정되었으며 기능이 향상 되었습니다.

_기존 SR6 쓰시는 분들은 사용자 디비를 그대로 가져다 쓰시면 됩니다._
_가져오는 법은 Tomcat인 경우(work/Catalina/localhost/tadpole/eclipse/configuration/tadpole/db/tadpole-system.db) 독립모드인경우 (Tadpole-SR6/configuration/tadpole/db/tadpole-system.db) 를 SR7에 덮으시면 됩니다._

![shortcut](https://sites.google.com/site/tadpoleimage/_/rsrc/1353245858595/others/import-table.png?
height=321&width=400)

![shortcut](https://sites.google.com/site/tadpoleimage/_/rsrc/1353245838614/others/import-query.png?height=321&width=400)

## SR6
1. Connection Manager는 기존 DB별로 그룹핑하였던 것을 Group 별로 정렬합니다.  기존 디비를 사용하시는 분들은 시스템 디비 user_db테이블에 group_name 컬럼이 추가되었습니다. (DB위치는 /Tadpole-SR6/configuration/tadpole/db/tadpole-system.db 에 존재합니다.)
2. 쿼리 에디터의 단축키를 사용 할 수 있습니다. 단축키가 궁금하시면 에디터에서 (Ctrl + Shift + l)을 누르세요.
3. 기타 소소하고 잉여 스러운 버그들이 상당히 수정되었습니다.

![shortcut](https://sites.google.com/site/tadpoleimage/_/rsrc/1351765380091/others/today%20working.png?height=312&width=388)