Download source
1. You can use a Eclipse RCP and RAP Developers (http://eclipse.org/downloads/) 4.2 JUNO
2. There is the source https://github.com/hangum/TadpoleForDBTools/ of github.
3. Download source in your computer.

Target Platform setting 
1. Git home is on the variable of eclipse sign up.
 Window -> Preference -> Run/Debug -> String Substitution 에 git-tadpole 변수를 설정하고 git-home을 설정합니다. 
My setting is 저는 C:\dev\eclipse-SDK-4.2RC1-Xtext-2.3.0RC1-win32\eclipse\workspace-tadpole\TadpoleForDBTools 로 설정 되어 있습니다.
2. The Tadpole target file is ${workspace}/targetProject/tadpole-rap-1.5.0-emf-standalone.target. 
You double click the file.해당 파일을 더블 클릭하십시오. 
오른쪽 상당 Set as Target Platform을 클릭합니다.
3. API Baselines을 설정합니다. Window -> Preference -> Plug-in Development -> API Baselines를 클릭합니다.
Add Baseline..을 클릭한 후 적당한 이름을 입력하고 Reset을 누르고 Finish을 누릅니다.
4. Project -> Clean.. 을 눌러 전체 컴파일 합니다. 여기 까지하면 올챙이 프로젝트에 에러가 없어야 맞습니다.

Plug-in
com.hangum.db.browser.rap : Start and end points of a project
com.hangum.db.browser.rap.core : Database List and Table, Column List Monitor and RDB main editor window
com.hangum.db.browser.start : Perspective setting and Login view
com.hangum.db.commons.libs : Common library definitions
com.hangum.db.commons.sql : Common code definitions about sql(common engine and work)
com.hangum.db.commons.sql.test : Test plug-in about com.hangum.db.commons.sql
com.hangum.db.rap.commons : Common code util
com.hangum.sql.parser2 : Parser for sql formatter
com.hangum.tadpole.build.war : Plugin for WAR deployment
com.hangum.tadpole.erd.core : ERD 
com.hangum.tadpole.feature : Tadpole feature
com.hangum.tadpole.feature.site : Include code about buckminster feature. //buckminster관련 코드 포함된 feature
com.hangum.tadpole.manager.core : User management code
com.hangum.tadpole.model : Tadpole model definitions(It only use in the ERD project)
com.hangum.tadpole.mongodb.core : Main about MongoDB(디비 및 콜렉션 리스트는 rap.core에서 사용)
com.hangum.tadpole.mongodb.core.ext : MongoDB extension(Monitoring and Process list and so on)
com.hangum.tadpole.mongodb.core.test : Test code of MongoDB 
com.hangum.tadpole.preference : preference codes
com.hangum.tadpole.rdb.core.ext : RDB extension codes
com.hangum.tadpole.secret.util : Code for Tadpole extension
targetProject : Code and document for target platform

UI 시작
com.hangum.db.browser.rap.Application#createUI() : Sesseion 설정 합니다.
com.hangum.db.browser.rap.ApplicationWorkbenchAdvisor : 올챙이 홈 페이지 오픈 합니다.
com.hangum.db.browser.rap.ApplicationWorkbenchWindowAdvisor : 초기 UI정의, 디비에 테이블이 없다면 테이블 및 기초 유저 생성 후에 로그인 다이얼로그 오픈 합니다.
3.정상이라면 com.hangum.db.browser.rap.Perspective 에 정의된 Database View와 Object Explorer view 오픈합니다.
Database view(com.hangum.db.browser.rap.core.viewers.connections.ManagerViewer)가 오픈될 때 #init()에서 사용자에게 초기 할당된 디비 리스트를 등록하고 초기 작업을 마무리합니다.
시작시 아규먼트 설명은 다음을 참고합니다. https://github.com/hangum/TadpoleForDBTools/blob/master/targetProject/docs/engine%20argument%20options.txt

엔진 디비
user_group : 유저 그룹
users : 유저 목록
user_db : 유저의 디비
ext_account : 외부 어카운트 디비
user_db_resource : 디비의 리소스(sql, erd 저장)
user_db_resource_data : 디비 리소스의 디테일 데이터
user_info_data : 유저의 프러퍼런스 데이터(쿼리한도 값등)
디비의 스크립트는 https://github.com/hangum/TadpoleForDBTools/blob/master/com.hangum.db.commons.sql/src/com/hangum/db/commons/sql/query/internal/system/Tadpole-System-SQLiteSQL.xml 를 참고합니다.



엔진에서 사용하는 Database 별 쿼리는 다음과 같습니다.
Database의 기본 기능은 iBatis Framework(http://ibatis.apache.org/)을 사용했습니다. iBatis 에 매핑하는 DAO의 기준은 MySQL입니다.

Cubrid : 8.4.1.2032 기준으로 작업 (http://goo.gl/2awgq)
MsSQL : 2008 R2 기준으로 작업 (http://goo.gl/937si)
MySQL : 5.x로 기준으로 작업 (http://goo.gl/D4WIE)
Oracle : 10g - 11g로 기준으로 작업 (http://goo.gl/yJwDn)
Postgre: 9.1 기준으로 작업 (http://goo.gl/oZUCV)
SQLite : 3.7.2 기준으로 작업 (http://goo.gl/5S3lf)
MongoDB : 2.0.5 기준으로 작업
배포
배포는 크게 Desktop Application 타입과 WAR타입 두가지 모드가 존재합니다. Buckminster(com.hangum.tadpole.feature.site)로 자동화 하는 작업이 있겠으나 수동으로 하는 방법을 설명합니다.

Desktop Application : com.hangum.db.browser.rap 프로젝트 안에 tadpole-standalone.product 을 선택합니다. Eclipse Product export wizard를 클릭하여 배포 합니다.
WAR : com.hangum.tadpole.build.war 안에 tadpole.war.product.warproduct 를 선택합니다. Eclipse WAR Product export wizard를 선택하여 배포 합니다.
