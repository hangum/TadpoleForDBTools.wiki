## Agenda
- [Descargar código](https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Eng#download-source)
- [Configuración de la plataforma de destino](https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Eng#setup-the-target-platform)
- [Instalar](https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Eng#install)
- [Plugin](https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Eng#plugin)
- [Start UI](https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Eng#start-ui)
- [Engine DB](https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Eng#engine-db)
- [https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Eng#the-sql-for-each-database-in-engines-is-below](https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Eng#the-sql-for-each-database-in-engines-is-below)
- [Implementar](https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Eng#deploy)

##  Descargar código
1. Puedes usar el "Eclipse RCP and RAP Developers" (http://eclipse.org/downloads/) 4.2 JUNO
2. El codigo está en https://github.com/hangum/TadpoleForDBTools/ de github.
3. Cambiar el formato de codificación del Eclipse a UTF-8.(Window -> Preference -> General -> Workspace -> UTF-8)
4. Descargar el código.

_EGit, Log4E, WindowBuilder, Jeeeyul's Themes, Subclipse Plugins We are using._

##  Configuración de la plataforma de destino
1. Añadir $GIT_HOME en las variables del Eclipse.
Configurar la variable $GIT_HOME, y las del git-tadpole, en Window -> Preference -> Run/Debug -> String Substitution.
En mi caso, lo he configurado en **C:\dev\eclipse-SDK-4.2RC1-Xtext-2.3.0RC1-win32\eclipse\workspace-tadpole\TadpoleForDBTools**.

2. El archivo de destino de Tadpole es ${workspace}/targetProject/tadpole-rap-1.5.0-emf-standalone.target. 
Haz doble click en el archivo. Haz click en "Set as Target Platform" en la esquina superior-derecha.
3. Configurar "API Baselines". Haz click en Window -> Preference -> Plug-in Development -> API Baselines.
Click en "Add Baseline". Introducir un nombre apropiado, y haz click en "Reset" y a continuación click en "Finish".
4. Haz click en Project -> Clean.. y después de que se compile todo..
_Hasta que no has configurado la plataforma de destino, es cierto que no hay errores en el proyecto de tadpole._

![plataforma de destino](https://lh6.googleusercontent.com/-0395RG3chOE/UDuEh3J7WrI/AAAAAAAAGYw/5mRPm8WkNH0/w324-h161-n-k/targetplatform.png)

## Install
1. Double click plugin.xml in com.hangum.tadpole.application project. And click 'Launch a RAP Application' button then start. Don't freak out. Almost guys failed at first. 
2. You should setup configuration in eclipse. Select Menu -> Run -> Debug Configuration. 
3. Then open the dialog window, it will run by 'RAP Application' name. And then input db name inMain tab -> Servlet path. Input 'tadpole' in 'Servlet parameter'.
4. Click Deselect All in Bundle tab. And  click on a checkbox with com.hangum.tadpole.application.start, org.eclipse.equinox.http.jetty, org.eclipse.equinox.console, org.apache.felix.gogo.shell. And after click 'Add Required Bundle' button.
5. Open the browser, and you will look at '404 not found' page. That's OK. You can use the refresh button in the page. Then you can check not error page.
6. If it is convenient for you, you can add '-test -debuglog' in Debug Configuration -> RAP Application -> Argument tab -> behind Program Argument option.

Look at the video. http://www.youtube.com/watch?v=qTL24cQ6ISc

## Plugin
* com.hangum.tadpole.application.start : Start and end points of a project
* com.hangum.tadpole.rdb.core : Database List and Table, Column List Monitor and RDB main editor window
* com.hangum.tadpole.application : Perspective setting and Login view
* com.hangum.tadpole.commons.libs : Common library definitions
* com.hangum.tadpole.commons.sql : Common code definitions about sql(common engine and work) 
* com.hangum.tadpole.commons.sql.test : Test plug-in about com.hangum.db.commons.sql
* com.hangum.tadpole.rap.commons : Common code util 
* com.hangum.tadpole.sql.parser2 : Parser for sql formatter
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
4. If the step 3 is OK, open the Database View and Object Explorer view defined by com.hangum.db.browser.rap.Perspective 
5. When the Database view(com.hangum.db.browser.rap.core.viewers.connections.ManagerViewer) is open,
from #init(), it allows the user to register database list that initially allocated. And the, it will end its begging task.
 

_When you are start it, see under the argument explanation. https://github.com/hangum/TadpoleForDBTools/blob/master/targetProject/docs/engine%20argument%20options.txt_

## Engine DB
1. user_group : User group
2. users : User list
3. user_db : User's database
4. ext_account : External account database 
5. user_db_resource : Database resource(Save sql, erd)
6. user_db_resource_data : Database resource's detail data
7. user_info_data : User preference data(limit query values and so on)

See under database script.  https://github.com/hangum/TadpoleForDBTools/blob/sr6/com.hangum.db.commons.sql/src/com/hangum/tadpole/commons/sql/query/internal/system/Tadpole-System-SQLiteSQL.xml 

![EngineERD](https://lh4.googleusercontent.com/-fb8JEwue9ps/UDw9o0CcaFI/AAAAAAAAGaQ/xCF2bd-85WU/w423-h319-n-k/Tadpole-erd.png)

## The SQL for each database in engines is below:
The default option database used iBatis Framework(http://ibatis.apache.org/).
The MySQL is the criteria that is mapped to the iBatis.

Worked to criterion is below:

1. CUBRID : 8.4.1.2032 (http://goo.gl/NAAXL)
2. MSSQL  : 2008 R2 (http://goo.gl/IIlzJ)
3. MySQL  : 5.x (http://goo.gl/iMjyx)
4. Oracle : 10g - 11g (http://goo.gl/rLUan)
5. PostgreSQL: 9.1  (http://goo.gl/sw6Gp)
6. SQLite : 3.7.2 (http://goo.gl/ai6G7)
7. MongoDB : 2.0.5

## Deploy
You should know that there are two modes in deploy - the Desktop Application type and the WAR type.
Of course, there is an automation to Buckminster(com.hangum.tadpole.feature.site) for work BUT we explain the manual way.

1. Desktop Application : Select the tadpole-standalone.product in com.hangum.db.browser.rap.
And after, click the Eclipse Product export wizard and deploy.
2. WAR : Select the tadpole.war.product.warproduct in com.hangum.tadpole.build.war. And after, click the Eclipse WAR Product export wizard and deploy.