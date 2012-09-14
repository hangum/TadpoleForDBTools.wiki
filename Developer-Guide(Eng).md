##Download source
1. You can use a Eclipse RCP and RAP Developers (http://eclipse.org/downloads/) 4.2 JUNO
2. There is the source https://github.com/hangum/TadpoleForDBTools/ of github.
3. Please download the source.

_ EGit, Log4E, WindowBuilder, Jeeeyul's Themes, Subclipse Plugins We are using._

##  Setup the Target Platform  
1. Add the Git HOME to your eclipse variables.
Window -> Preference -> Run/Debug -> String Substitution 에 git-tadpole 변수를 설정하고 git-home을 설정합니다. 
In my case, I setting up **C:\dev\eclipse-SDK-4.2RC1-Xtext-2.3.0RC1-win32\eclipse\workspace-tadpole\TadpoleForDBTools**.

2. The Tadpole target file is ${workspace}/targetProject/tadpole-rap-1.5.0-emf-standalone.target. 
Double click the file. Click Set as Target Platform at upper right-side.
3. Set up the API Baselines. And click Window -> Preference -> Plug-in Development -> API Baselines.
Add Baseline..을 클릭한 후 적당한  이름을 입력하고 Reset을 누르고 Finish을 누릅니다.
4. Project -> Clean.. 을 눌러 전체 컴파일 합니다.
_여기 까지하면 올챙이 프로젝트에 에러가 없어야 맞습니다._

![target platform](https://lh6.googleusercontent.com/-0395RG3chOE/UDuEh3J7WrI/AAAAAAAAGYw/5mRPm8WkNH0/w324-h161-n-k/targetplatform.png)

## Plugin
* com.hangum.db.browser.rap : Start and end points of a project
* com.hangum.db.browser.rap.core : Database List and Table, Column List Monitor and RDB main editor window
* com.hangum.db.browser.start : Perspective setting and Login view
* com.hangum.db.commons.libs : Common library definitions
* com.hangum.db.commons.sql : Common code definitions about sql(common engine and work) 
* com.hangum.db.commons.sql.test : Test plug-in about com.hangum.db.commons.sql
* com.hangum.db.rap.commons : Common code util 
* com.hangum.sql.parser2 : Parser for sql formatter
* com.hangum.tadpole.build.war : Plugin for WAR deployment
* com.hangum.tadpole.erd.core  : ERD
* com.hangum.tadpole.feature   : Tadpole feature
* com.hangum.tadpole.feature.site : include code feature buckminster
* com.hangum.tadpole.manager.core : User management code
* com.hangum.tadpole.model : Tadpole model definitions(only use ERD project)
* com.hangum.tadpole.mongodb.core : main core about MongoDB(DB and Collection list is used to rap.core)
* com.hangum.tadpole.mongodb.core.ext : MongoDB extends(monitoring, process list and so on)
* com.hangum.tadpole.mongodb.core.test : MongoDB test code
* com.hangum.tadpole.preference : Preference code
* com.hangum.tadpole.rdb.core.ext : RDB extends code
* com.hangum.tadpole.secret.util : code for Tadpole extends
* targetProject : Code and document about target platform

![dependience](https://lh5.googleusercontent.com/-RmjVRSIXH3c/UDuxzyjOxXI/AAAAAAAAGaA/y6UikTrj488/w986-h291-n-k/Plug-in%2Bdependience2.png)

## Start UI
1. com.hangum.db.browser.rap.Application#createUI() : Setup a session.
2. com.hangum.db.browser.rap.ApplicationWorkbenchAdvisor : Open the Tadpole homepage.
3. com.hangum.db.browser.rap.ApplicationWorkbenchWindowAdvisor : If there is no table in database and the initial UI definition, you need to create database table and a new user account. And after, open the login dialog.
4. If the step 3 is OK, open the Database View and Object Explorer view to defined the com.hangum.db.browser.rap.Perspective 에 정의된 Database View와 Object Explorer view 오픈합니다.
5. Database view(com.hangum.db.browser.rap.core.viewers.connections.ManagerViewer)가 오픈될 때 #init()에서 사용자에게 초기 할당된 디비 리스트를 등록하고 초기 작업을 마무리합니다.

_시작시 아규먼트 설명은 다음을 참고합니다. https://github.com/hangum/TadpoleForDBTools/blob/master/targetProject/docs/engine%20argument%20options.txt_

## 엔진 디비
1. user_group : 유저 그룹
2. users : 유저 목록
3. user_db : 유저의 디비
4. ext_account : 외부 어카운트 디비 
5. user_db_resource : 디비의 리소스(sql, erd 저장)
6. user_db_resource_data : 디비 리소스의 디테일 데이터
7. user_info_data : 유저의 프러퍼런스 데이터(쿼리한도 값등)

디비의 스크립트는 https://github.com/hangum/TadpoleForDBTools/blob/master/com.hangum.db.commons.sql/src/com/hangum/db/commons/sql/query/internal/system/Tadpole-System-SQLiteSQL.xml 를 참고합니다.

![EngineERD](https://lh4.googleusercontent.com/-fb8JEwue9ps/UDw9o0CcaFI/AAAAAAAAGaQ/xCF2bd-85WU/w423-h319-n-k/Tadpole-erd.png)

## 엔진에서 사용하는 Database 별 쿼리는 다음과 같습니다.
Database의 기본 기능은 iBatis Framework(http://ibatis.apache.org/)을 사용했습니다. iBatis 에 매핑하는 DAO의 기준은 MySQL입니다.

1. Cubrid : 8.4.1.2032 기준으로 작업 (http://goo.gl/2awgq)
2. MsSQL  : 2008 R2 기준으로 작업 (http://goo.gl/937si)
3. MySQL  : 5.x로 기준으로 작업 (http://goo.gl/D4WIE)
4. Oracle : 10g - 11g로 기준으로 작업 (http://goo.gl/yJwDn)
5. Postgre: 9.1 기준으로 작업 (http://goo.gl/oZUCV)
6. SQLite : 3.7.2 기준으로 작업 (http://goo.gl/5S3lf)
7. MongoDB : 2.0.5 기준으로 작업

## 배포
배포는 크게 Desktop Application 타입과 WAR타입 두가지 모드가 존재합니다.
Buckminster(com.hangum.tadpole.feature.site)로 자동화 하는 작업이 있겠으나 수동으로 하는 방법을 설명합니다.

1. Desktop Application : com.hangum.db.browser.rap 프로젝트 안에 tadpole-standalone.product 을 선택합니다.  Eclipse Product export wizard를 클릭하여 배포 합니다.
2. WAR : com.hangum.tadpole.build.war 안에 tadpole.war.product.warproduct 를 선택합니다. Eclipse WAR Product export wizard를 선택하여 배포 합니다.