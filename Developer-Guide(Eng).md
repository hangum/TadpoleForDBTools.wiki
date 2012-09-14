##Download source
1. You can use a Eclipse RCP and RAP Developers (http://eclipse.org/downloads/) 4.2 JUNO
2. There is the source https://github.com/hangum/TadpoleForDBTools/ of github.
3. Download the source.

_ EGit, Log4E, WindowBuilder, Jeeeyul's Themes, Subclipse Plugins We are using._

##  Setup the Target Platform  
1. Add the $GIT_HOME to your eclipse variables.
Setting the $GIT_HOME environment and git-tadpole variable to the Window -> Preference -> Run/Debug -> String Substitution.
In my case, I setting up **C:\dev\eclipse-SDK-4.2RC1-Xtext-2.3.0RC1-win32\eclipse\workspace-tadpole\TadpoleForDBTools**.

2. The Tadpole target file is ${workspace}/targetProject/tadpole-rap-1.5.0-emf-standalone.target. 
Double click the file. Click Set as Target Platform at upper right-side.
3. Set up the API Baselines. And click Window -> Preference -> Plug-in Development -> API Baselines.
Click the Add Baseline.. and after, enter a suitable name and click the Reset and finally click the Finish. 
4. Click Project -> Clean.. and after compiling it all.
_Until you have done Setup the Target Platform, it is right that there is no error in the tadpole project._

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
5. When the Database view(com.hangum.db.browser.rap.core.viewers.connections.ManagerViewer) is open,

register database list that was allocated to user and  
 오픈될 때 #init()에서 사용자에게 초기 할당된 디비 리스트를 등록하고 초기 작업을 마무리합니다.

_When you are start it, see under the argument explanation. https://github.com/hangum/TadpoleForDBTools/blob/master/targetProject/docs/engine%20argument%20options.txt_

## Engine DB
1. user_group : User group
2. users : User list
3. user_db : User's database
4. ext_account : External account database 
5. user_db_resource : Database resource(Save sql, erd)
6. user_db_resource_data : Database resource's detail data
7. user_info_data : User preference data(limit query values and so on)

See under database script.  https://github.com/hangum/TadpoleForDBTools/blob/master/com.hangum.db.commons.sql/src/com/hangum/db/commons/sql/query/internal/system/Tadpole-System-SQLiteSQL.xml

![EngineERD](https://lh4.googleusercontent.com/-fb8JEwue9ps/UDw9o0CcaFI/AAAAAAAAGaQ/xCF2bd-85WU/w423-h319-n-k/Tadpole-erd.png)

## The SQL for each database in engines is below:
The default option database used iBatis Framework(http://ibatis.apache.org/).
The MySQL is the criteria that is mapped to the iBatis.

Worked to criterion is below:
1. CUBRID : 8.4.1.2032 (http://goo.gl/2awgq)
2. MSSQL  : 2008 R2 (http://goo.gl/937si)
3. MySQL  : 5.x (http://goo.gl/D4WIE)
4. Oracle : 10g - 11g (http://goo.gl/yJwDn)
5. PostgreSQL: 9.1  (http://goo.gl/oZUCV)
6. SQLite : 3.7.2 (http://goo.gl/5S3lf)
7. MongoDB : 2.0.5

## Deploy
You should know that there are two modes in deploy - the Desktop Application type and the WAR type.
Of course, there is an automation to Buckminster(com.hangum.tadpole.feature.site) for work BUT we explain the other way on manual.
We have the Buckminster(com.hangum.tadpole.feature.site) for automatic job BUT we explain the manual way.
1. Desktop Application : Select the tadpole-standalone.product in com.hangum.db.browser.rap.
And after, click the Eclipse Product export wizard and deploy.
2. WAR : Select the tadpole.war.product.warproduct in com.hangum.tadpole.build.war. And after, click the Eclipse WAR Product export wizard and deploy.