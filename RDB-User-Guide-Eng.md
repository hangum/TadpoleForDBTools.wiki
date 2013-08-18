Date : 17 Aug 2013
Written : HyunJong Cho(hangum@gmail.com)

# Tadpole for DB Tool User Guide
Welcome to Tadpole! 
This is a web-based DB Query tool. You can connect variety DB in web browser and can control function for each users(user or admin or dba and so on).
**The goal is a DB HUB for all DB.**

 - Homepage : https://github.com/hangum/TadpoleForDBTools/wiki
 - License : Lesser General Public License(LGPL) 
 - Donate with paypal 
   it’s easy to give with PayPal for Tadpole. 
   Detail see - https://github.com/hangum/TadpoleForDBTools/wiki/Donor-List
 - Contact : TADPOLE(adi.tadpole@gmail.com)

Now we are supporting - Amazon RDS, CUBRID, MarisDB, Oracle, MySQL, MSSQL, PostgreSQL, SQLite, MongoDB. 
Tadpole lets you creatively focus on your project by simply the amount of work needed for a given task.

**List of tested** 
 - Amazon RDS : aws-java-sdk-1.4.7
 - CUBRID : 8.4.x ~
 - Oracle : 10g ~
 - MySQL : 5.4.x ~ 
 - MariaDB : 5.5.x ~
 - MSSQL : 2000 ~
 - PostgreSQL : 9.1.x ~
 - SQLite : 3.7.2 ~
 - MongoDB : 2.0.5 ~

## Documentation
- [RDB User guide](https://github.com/hangum/TadpoleForDBTools/wiki/RDB-User-Guide-Kor)
- [Development guide](https://github.com/hangum/TadpoleForDBTools/wiki/Developer-Guide-Kor)

This is explain for RDBMS.

## Agenda
- [Install](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%EC%84%A4%EC%B9%98)
- [Getting started](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%EC%8B%9C%EC%9E%91)
- [Standalone](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%EB%8F%85%EB%A6%BD-%EC%8B%A4%ED%96%89)
- [Tomcat](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#tomcat-%EC%8B%A4%ED%96%89)
- [Login](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%EB%A1%9C%EA%B7%B8%EC%9D%B8)
- [Authorization](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%EA%B6%8C%ED%95%9C)
- [The whole view of Tadpole](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%EC%98%AC%EC%B1%99%EC%9D%B4-%EC%A0%84%EC%B2%B4-%ED%99%94%EB%A9%B4%EC%9D%80-%EB%8B%A4%EC%9D%8C%EA%B3%BC-%EA%B0%99%EC%8A%B5%EB%8B%88%EB%8B%A4)
- [Toolbar](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%ED%88%B4%EB%B0%94)
- [Database list](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%AA%A9%EB%A1%9D)
- [Object Explorer ](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%EC%98%A4%EB%B8%8C%EC%A0%9D%ED%8A%B8-%ED%83%90%EC%83%89%EA%B8%B0)
- [SQL Editor](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#sql-editor)
- [ERD](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#erd)
- [Environment](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95)
- [Add new user](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#%EC%8B%A0%EA%B7%9C-%EC%9C%A0%EC%A0%80-%EB%93%B1%EB%A1%9D)
- [Table Data Editor](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#table-data-editor%EB%8A%94-%EB%8B%A4%EC%9D%8C%EA%B3%BC-%EA%B0%99%EC%9D%80-%EA%B8%B0%EB%8A%A5%EC%9D%84-%EA%B0%80%EC%A7%80%EA%B3%A0-%EC%9E%88%EC%8A%B5%EB%8B%88%EB%8B%A4)
- [Procedure command window](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#procedure-%EC%8B%A4%ED%96%89-%EC%B0%BD)
- [Session List](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#session-list)
- [User Management](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#user-management)
- [Executed SQL Management](https://github.com/hangum/TadpoleForDBTools/wiki/_preview#executed-sql-management)


## Install
1. JAVA 1.6.x(Mac 1.7.x) 
2. Linux, Mac, Windows, Tomcat 6.x (If you want to user the other O.S, connect me : **adi.tadpole@gmail.com**)
3. Download - https://code.google.com/p/tadpole-for-db-tools/downloads/list
4. Reference more : https://github.com/hangum/TadpoleForDBTools/issues?direction=desc&sort=created&state=open


### Standalone installation
1. Execute TadpoleDBHub-1.x.x\tadpole-standalone.exe
2. After install, automatically run a web-browser(OR you can install the TadpoleForDBToolsStartup by double click).
It will happen to you when you first start that you can't find the page to the web-browser cause engine is starting. Don't freak out. Let's click F5(Refresh).
3. Open the web-browser and start 'http://127.0.0.1:10081/tadpole'
ps) Tadpole DB is TadpoleDBHub-1.x.x/configuration/tadpole/db/tadpole-system.db. Please install new version and backup.

### Install Tomcat
1. Did you have installed Tadpole before? OK. Please backup a apache-tomcat-6.x.x/work/Catalina/localhost/tadpole/eclipse/configuration/tadpole/db/tadpole-system.db file.
And delete apache-tomcat-6.x.x/work directory.
2. Change war name to tadpole.war from TadpoleDBHub1.x.x-tadpole.war.
3. The WAR file should be in the webapp directory path. And Tomcat should be installed and running. 
4. If the context root is tadpole, start http://127.0.0.1:8080/tadpole/tadpole in the web-browser.
5. If you upgrade to datas of old data, copy to tadpole-system.db from a backup file(number1. apache-tomcat-6.x.x/work/Catalina/localhost/tadpole/eclipse/configuration/tadpole/db/tadpole-system.db) in same directory.

## Login
![Login](https://sites.google.com/site/tadpole10image/_/rsrc/1375445413727/commons/Login.png?height=152&width=400)

1. Test mode window. 
2. Tadpole has Admin, Manager, User(Developer). First DEFAULT USER made.
- Let's login as a Admin(adi.tadpole@gmail.com/admin), Manager(manager.tadpole@gmail.com/manager), User(guest.tadpole@gmail.com/guest).
3. If you want to try test mode, you don't need to EMAIL ADDRESS, PASSWORD. We supported 'admin login/user login' for test mode.
4. Add new user : (https://github.com/hangum/TadpoleForDBTools/wiki/RDB-User-Guide-Kor#%EC%8B%A0%EA%B7%9C-%EC%9C%A0%EC%A0%80-%EB%93%B1%EB%A1%9D)

### The whole view of Tadpole

![Tadpole part](https://sites.google.com/site/tadpole10image/_/rsrc/1375451755331/commons/all%20position.png?height=406&width=500)

1. Toolbar(https://github.com/hangum/TadpoleForDBTools/wiki/RDB-User-Guide-Kor#%ED%88%B4%EB%B0%94) : Connection DB, save, authority(if it is a 'manager' or an 'admin' user), environment and so on.
2. Database List(https://github.com/hangum/TadpoleForDBTools/wiki/RDB-User-Guide-Kor#%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%AA%A9%EB%A1%9D) : New create DB, delete, shared user's data.
3. Object Explorer(https://github.com/hangum/TadpoleForDBTools/wiki/RDB-User-Guide-Kor#%EC%98%A4%EB%B8%8C%EC%A0%9D%ED%8A%B8-%ED%83%90%EC%83%89%EA%B8%B0) : Show the Object(Table, View)' list of select to the Database List.
4. Main UI(https://github.com/hangum/TadpoleForDBTools/wiki/RDB-User-Guide-Kor#sql-editor) : Show the DB Query editor, MongoDB profile viewer and main job viewer. 


### Toolbar
A toolbar is a GUI widget on which on-screen buttons, icons, menus, or other input or output elements are placed. And limited permission. 'Manager' can user all function, 'User' can't create DB, delete, profile functions.

![toolbar](https://sites.google.com/site/tadpole10image/_/rsrc/1375543100420/commons/toolbar.png)

- Show connection DB window.
- Save data in current SQL Editor.
- Show SQL Editor selected 'Database List' window. 
- Show ERD Editor selected 'Database List' window.
- Delete shared resources selected 'Database List' window.
- Show user, db information.
- Show history information all DB.
- Show environment information.
- Show bug, request issues.(need to Github account)
- Show system prefernces.
- Close button.(If standalone, program shotdown, or run Tomcat, logout)

### Database List
등록된 연결 가능한 DB목록이 표시되며 동일한 그룹에 속하는 사용자와 연결정보를 공유하여 사용 합니다.  

#### 디비 등록 및 활용
DB의 등록은 관리자 권한을 가진 사용자만 할 수 있습니다. 

#### 디비등록 : 툴바의 ![connection-toolbar-btn](https://sites.google.com/site/tadpole10image/_/rsrc/1375453372025/commons/toolbar-connection-button.png) 버튼을 누르세요. 

![connection dialog](https://sites.google.com/site/tadpole10image/_/rsrc/1375457280529/commons/dbConnectDialog.png?height=400&width=339)


1. SQL Toolbar : Execute the SQL statement in the query editor. 
Print SQL results by standard rules in the configuration window.
For example, only once in query result, setting the row numbers and row numbers of page.
 - Execute : The shell command execute in the query editor. 
If there is select the block with mouse in the query editor, execute the block query statement and display the result in the query editor.
 - Execute ALL : Displaying about executes all SQL statements in the query editor.
 - Execute Plan : Displaying about describes the SQL statements EXPLAIN PLAN, and explains how to interpret its output.
 - Format SQL : Sorting SQL statements formatter/beautifier.
 - SQL to Application : Converting SQL statements to Java or PHP.
 - Download SQL : Downloding SQL statements to local file.
2. Query editor : Executing DML, DDL statements.
 - Query statements is ; or , or mouse drag or mouse blocks -> setting a SQL query.
3. SQL Results 
 - Result Set : Displaying SQL execute result. If you double-click column of result, display the pop-up for data. And if you click the "Export CSV Data", export data.

 - Query History : Saving all SQL statements and scripts executed. If you click "SQL Load", it is possible to re-execute. And if you click "Export Recall Data", you can save history datas to local file.
- Tadpole Message : An error occurred while executing a query.
4. List of shortcuts
 - Help shortcuts : Ctrl + Shift + l. Press "Esc" to close.
 - Save, Ctrl + S
 - Execute Query, Ctrl + enter
 - Execute Query, F5
 - Execute Plan, Ctrl + E
 - Query Format, Ctrl + Shift + F
 - Query History, Ctrl + H
 - To Lower case, Ctrl + Shift + Y
 - To Upper case, Ctrl + Shift + X
 - Shortcut Help, Ctrl + Shift + L
 - Clear page, F7
 - Select All, Ctrl + A
 - Go to Line, Ctrl + L
 - Copy text, Ctrl + C
 - Past text, Ctrl + V

------


### Authorization
1. Admin - management all DB(except password) and users.
2. Manager - management user groups. Shared DB and resource with users. Need to Admin accept for the first time and can create, delete DB. User can't create DB.
3. DBA - can see all of DB(except password) and USER LIST and management execute query of users.
4. User is real user. User must register as a group member. When you register as a new user, need to Manager accept. Shared users's query with the other users.

![toolbar-1](https://sites.google.com/site/tadpoleimage/home/toolbar-authority.png?attredirects=0)

![authority-1](https://sites.google.com/site/tadpoleimage/_/rsrc/1347823433345/home/user-authority.png?height=207&width=320)

### Create a new user
1. Click the New button in the login page.

![new user](https://sites.google.com/site/tadpoleimage/_/rsrc/1347689207067/home/newuser.png?height=117&width=200) 
Users must register as a group member. The group using share "group member" and "db", "user SQL statement", "ERD". If you register as a New User, using a possible to accept as a one of a group member. (Look at the grant page)

### The whole view of Tadpole

![Tadpole part](https://sites.google.com/site/tadpoleimage/_/rsrc/1348040599312/home/tadpole%20all%20part.png?height=327&width=400)

1. Toolbar : Connection DB, save, authority(if it is a 'manager' or an 'admin' user), environment and so on.
2. Connection Manager : Create new DB, delete, user query, ERD management. 
3. Object Explorer :  Show the Object' list of select to the Connection Manager.
4. Main UI : Show the DB QUREY EDITOR, MongoDB profile viewer and main job viewer. 

# Connection Manager
Connection Manager : It begin database' create and delete and of all the jobs.
The database registered of Connection Manager : It is possible to share and using the group members.

## Add DB and Use
Click the first button of toolbar or double click database.
And or database select -> See open database connections page to right-click on a mouse.

![connection manager](https://sites.google.com/site/tadpoleimage/_/rsrc/1348041948069/connection-manager/connectijonManager-1.png)


**Database connection veiw -**
![connection dialog](https://sites.google.com/site/tadpoleimage/_/rsrc/1348041987073/connection-manager/connection%20dialog.png?height=400&width=336)

1. Connections to a database
2. Real database information
3. Database lists of connected
4. Delete, save button
Notice) When you use the SQLite, this Tadpole For DB Tools is a absolute path of local directory by  installation area. Carefully! It is not USER's COMPUTER.  

When connected to database, displays the database by added Connection Manager.

![connection-2](https://sites.google.com/site/tadpoleimage/_/rsrc/1348041971437/connection-manager/connectijonManager-2.png)

1. If you select Database, show the database table information at the Object Explorer.
2. After you select the Database and if you right click on a mouse, displays the action that you can do the database.
 - Open the edit window, when you click the Edit SQL.
 - Close the database, when you click the Disconnect Database. Delete is possible on the Connection Dialog.
 - If you click a ERD, you can see ERD for all databases and you can see ERD for unit tables. 
 - Create DML is on display in a edit window templet of CREATE TABLE, VIEW, Index, Procedure, Function, Trigger.
3. When you double-click the database, a edit window is open and that(SQL and so on) can be executed.


## Object Explorer
If database selected in the Connection Manager, display Table, View, Indexes information of Object Explorer'  DB.

![objectExplorer](https://sites.google.com/site/tadpoleimage/_/rsrc/1348116981527/object/ObjectExplorer.png?height=400&width=273)

1. Display columns information from table when you select a table.
2. Select Table > Right-click and select Create >  You can for instance create automatically scripts to create the table
3. Select Table > Right-click and select Drop table
4. Select Table > Right-click  and Automatically scripts to SELECT, INSERT, UPDATE, DELETE the table in the SQL Editor.

5. To change the data of a table, double click the table.
 - But if you change a data, they need to primary key of a table.
 - WHERE : select table again in the table.
 - FILTER : filtering the page.
 - UPDATE :  To change edit mode, double click the column of a table.
 - If you finish the update, click the save button and save of datas.

![direct editor](https://sites.google.com/site/tadpoleimage/_/rsrc/1348124517246/direct-editor/DataDirectEditor.png?height=400&width=378)

## SQL Editor
SQL Editor is a database query editor window. Double click the database in the Connection Manager or executing SQL Queries using templet.

![sqleditor](https://sites.google.com/site/tadpoleimage/_/rsrc/1348118271804/sql-editor/sql%20editor.png?height=450&width=410)

1. SQL Toolbar : Execute the SQL statement in the query editor. 
Print SQL results by standard rules in the configuration window.
For example, only once in query result, setting the row numbers and row numbers of page.
 - Execute : The shell command execute in the query editor. 
If there is select the block with mouse in the query editor, execute the block query statement and display the result in the query editor.
 - Execute ALL : Displaying about executes all SQL statements in the query editor.
 - Execute Plan : Displaying about describes the SQL statements EXPLAIN PLAN, and explains how to interpret its output.
 - Format SQL : Sorting SQL statements formatter/beautifier.
 - SQL to Application : Converting SQL statements to Java or PHP.
 - Download SQL : Downloding SQL statements to local file.
2. Query editor : Executing DML, DDL statements.
 - Query statements is ; or , or mouse drag or mouse blocks -> setting a SQL query.
3. SQL Results 
 - Result Set : Displaying SQL execute result. If you double-click column of result, display the pop-up for data. And if you click the "Export CSV Data", export data.

 - Query History : Saving all SQL statements and scripts executed. If you click "SQL Load", it is possible to re-execute. And if you click "Export Recall Data", you can save history datas to local file.
- Tadpole Message : An error occurred while executing a query.
4. List of shortcuts
 - Help shortcuts : Ctrl + Shift + l. Press "Esc" to close.
 - Save, Ctrl + S
 - Execute Query, Ctrl + enter
 - Execute Query, F5
 - Execute Plan, Ctrl + E
 - Query Format, Ctrl + Shift + F
 - Query History, Ctrl + H
 - To Lower case, Ctrl + Shift + Y
 - To Upper case, Ctrl + Shift + X
 - Shortcut Help, Ctrl + Shift + L
 - Clear page, F7
 - Select All, Ctrl + A
 - Go to Line, Ctrl + L
 - Copy text, Ctrl + C
 - Past text, Ctrl + V

## ERD
ERD select a database in the Connection Manager and select the ERD of toolbar ![erd button](https://sites.google.com/site/tadpoleimage/_/rsrc/1348150779366/dg/erd-button.png), after select database,
click the right-button and you can execute ![erd-popup](https://sites.google.com/site/tadpoleimage/_/rsrc/1348150869437/dg/erd-popupmenu.png?height=88&width=400).

1. All Table ERD : Arrange all tables of the database in the ERD editor. 
2. Create ERD Diagram : To open a ERD editor for ERD arrange user only wants tables
Drag & drop SQL editer after select mouse on Tables of Object Explorer what users wants tables.

![erd](https://sites.google.com/site/tadpoleimage/_/rsrc/1348150584512/dg/erd.png?height=367&width=400)

Table auto sort option : Open a popup window after a button right-click in the editor and click 'Tree Auto Layout'. So sorting user of user lists in a visually readable format.

# Configuration
![preference](https://sites.google.com/site/tadpoleimage/_/rsrc/1348126851235/preference/preference.png?height=344&width=400)

Right-click and click 'Tree Auto Layout'  button > Sorting texts by readability
1. General tab :  input separator when you try to Session and Export.
2. MongoDB tab : Setting the default limit count and max count information.
3. RDB tab : Setting the select limit value and page count value.
4. User tab : Change user password.