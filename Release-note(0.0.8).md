## SR7

1. MongoDB Driver를 기존 mongo-2.8.0.jar에서  mongo-2.9.3.jar 로 수정하였습니다.
2. MySQL JDBC Driver를 기존 5.1.19.jar에서 5.1.22-bin.jar로 수정하였습니다.
3. Oracle 디비 사용시 기존 sid로 만사용가능 한 부분을 service name으로도 사용가능하게 수정되었습니다.
4. 기타 잡다한 버그가 수정되었습니다.

_기존 SR6 쓰시는 분들은 사용자 디비를 그대로 가져다 쓰시면 됩니다._
_가져오는 법은 Tomcat인 경우(work/Catalina/localhost/tadpole/eclipse/configuration/tadpole/db/tadpole-system.db) 독립모드인경우 (Tadpole-SR6/configuration/tadpole/db/tadpole-system.db) 를 SR7에 덮으시면 됩니다._

## SR6
1. Connection Manager는 기존 DB별로 그룹핑하였던 것을 Group 별로 정렬합니다.  기존 디비를 사용하시는 분들은 시스템 디비 user_db테이블에 group_name 컬럼이 추가되었습니다. (DB위치는 /Tadpole-SR6/configuration/tadpole/db/tadpole-system.db 에 존재합니다.)
2. 쿼리 에디터의 단축키를 사용 할 수 있습니다. 단축키가 궁금하시면 에디터에서 (Ctrl + Shift + l)을 누르세요.
3. 기타 소소하고 잉여 스러운 버그들이 상당히 수정되었습니다.

![shortcut](https://sites.google.com/site/tadpoleimage/_/rsrc/1351765380091/others/today%20working.png?height=312&width=388)