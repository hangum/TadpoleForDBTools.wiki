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
- Show system preferences.
- Close button.(If standalone, program shutdown, or run Tomcat, logout)

### Database List
Display DB list which do allow the connections. Use shared connection information to user in same groups. 
#### Add DB and Use
Only Manager permission user can add DB.

#### Add DB : Toolbar ![connection-toolbar-btn](https://sites.google.com/site/tadpole10image/_/rsrc/1375453372025/commons/toolbar-connection-button.png) click.

![connection dialog](https://sites.google.com/site/tadpole10image/_/rsrc/1375457280529/commons/dbConnectDialog.png?height=400&width=339)

1. DB List for connection
2. System preference to management Tadpole
 - Server type : Input DB of server type
 - Server type -> Production Server : If you have user p
You are able to add a new admin user directly to the database. Then generate user can SELECT in the SQL Editor, we are marked to edit frame red color.
 - Server type -> Developer Server : This is development DB and you can do all thing for except permission.
 - Server type -> Others Server : This is add other uses of a DB and you can do all thing for except permission.
<2013.8.28 START>>>>>>>>>>>
 - Group : DB group to add each other easier
 DB의 연결 정보를 사용 용도나 업무 연관성에 따라 그룹별로 등록하여 관리할 수 있습니다.
 - Name : DB name for Database List.
3. Input database information selected no.1.
4. Additional information connected no.2.
 - Readonly Connection : Can't remove, Modify and so on connected DB. Only SELECT statements is possible in SQL Editor.
 - Auto Commit : When the auto-commit mode is enabled, the operation commits the transaction immediately after an INSERT, UPDATE or DELETE operation. When auto-commit is disabled, the transaction must be committed (through the effective SQL session) as required.
 - Table Filters : The filter is hidden and shown in the 'Object Explore'. 
 - Profile : Query description, query execution time, monitor, result, and measure your application's SQL statements and stored procedures. 
 - Show Tables : Display all of the tables in 'Object Explore'. When single schema has large tables, hide  table and it prevent much slow for current status.
 - Execute after the confirmation message except SELECT : It must execute after the confirmation message except SELECT in SQL Editor.
5. Test, Save, Cancel to saved DB.
 - Test Connection : Display the information, when it is possible for a connection to input information of no.2.
 - Confirm : Add input DB connection information.
 - Cancel : Cancel add DB and close job..

Warning) SQLite database file to be worked on as an absolute path of your hdd executed Tadpole DB Hub. It is not local path connected user as "C:\TEMP\SQLite.DB".

#### Conncected DB
If you add DB in the 'Database List', display in the group. And open SQL Editor of DB.

![connection-2](https://sites.google.com/site/tadpole10image/_/rsrc/1375460036358/commons/DatabaseManagement.png)

1. Display 'DB icon [D] create name (account information)'.  ![DB name tag](https://sites.google.com/site/tadpole10image/_/rsrc/1375460505246/commons/DBNameTag.png)
 - First : DB list
 - [D] : acronym of Developer Server. Production Server is [P], Others Server is [O].
 - Input name to create window.
 - Added account DB information. (Normal user can't see).
2. If you select DB, display Object(For example, Managing selected Tables of DB, Views, Indexes, Procedures, Functions, Trigger) to 'Object exeplore'.
3. If you double-click DB, open SQL Editor.
4. If you select DB, and right-click display 

<2013.08.25.23:24 시작.>

DB를 선택 후 마우스 오른쪽 버튼을 클릭하면 사용자 권한에 따라 실행 가능한 액션이 표시 됩니다. 
 - Refresh : '데이터베이스 목록'창을 최신정보로 다시 조회합니다.
 - SQL query window : open SQL Editor - Administer -> Session List : DB의 Session List를 보여줍니다. 
 - Administer -> Delete Database : Remove DB. Notice! DROP database drops all tables in the database and deletes the database and connectd DB information.
 - ERD -> All Table ERD : Display relationship by referential integrity. 
 - ERD -> Create ERD : Display window to draw ERD, drag and drop tables to 'Object Explore'.
 - Create DML : Display CREATE TABLE, VIEW, Index, Procedure, Function, Trigger template in the SQL Editor.

## Object Explorer
If database selected in the Database List, display Table, View, Indexes, Procedures, Functions, Triggers information of Object Explorer'.(Display current running objects)

![objectExplorer](https://sites.google.com/site/tadpole10image/_/rsrc/1375544684382/commons/ObjectExplorer.png?height=400&width=195)

Explain table based and same the other object(Views, Indexes, Procedures..).

1. Search table name. 
 - Input Object name and command enter. 
 - Don't care upper case and lower case.
2. Display table name, description. Display column list of ③, when you click the table name.
 - Double click Table name -> display select query in SQL Editor.
 - Display comments on table name Table to mouseover event.
 - You can modify comment in grid windows for Oracle, MSSQL DB.
3. Display column of table information selected ②. 
 - You can modify comment in grid windows for Oracle, MSSQL DB.
4. There is Procedure run button in Procedure. [Next] 

Select Table > Right-click and select Create > Here is the functions.
(It is different as permission.)

![Object Explorer popup](https://sites.google.com/site/tadpole10image/_/rsrc/1375546666057/commons/object-explorer-popup.png)

- Create Table : Create to SQL Editor what create table query in template.
- Drop Table : Drop the table.
- Refresh Table : Refresh Table List.
- Generate Sample Data : Display dialog generate sample data selected table to Oracle.
- Generate Statement : Select : Display selected select query of table in SQL Editor.
- Generate Statement : Insert : Display selected insert query of table in SQL Editor. 
- Generate Statement : Update : Display selected update query of table in SQL Editor.
- Generate Statement : Delete : Display selected delete query of table in SQL Editor..
- View DDL : Display selected DDL table in SQL Editor.
- Table Data Editor : Display data to grid for modify data of table.

## SQL Editor
SQL Editor is a database query editor window. Double click the database in the 'Database List' Manager or double click the table in the 'Object explore', or execute template, then you can use SQL Editor.
The semicolon(;) as a separator of all query in the SQL Editor.
If you create Procedure, input multi line semicolon(;). Then it is not a valid rules. 
Ok I will solve the problem. You can execute drag block. 
If you click 'Ctrl + Space(Mac : Command + Space)'in the SQL Editor, display table list. Then you can write sql statement at all.

![sqleditor](https://sites.google.com/site/tadpole10image/_/rsrc/1375548583021/commons/SQLEditor-main.png?height=400&width=309)

1. SQL Toolbar : Quick collection shortcuts of number 2.
![SQLEditorToolbar](https://sites.google.com/site/tadpole10image/_/rsrc/1375548703667/commons/SQLEditor-Toolbar.png)

1. Toolbar
 - Display DB information connected to SQL Editor .
 - Execute : The shell command execute in the query editor. If there is select the block with mouse in the query editor, execute the block query statement and display the result in the query editor.
 - Execute ALL : Displaying about executes all SQL statements in the query editor.
 - Execute Plan : Displaying about describes the SQL statements EXPLAIN PLAN, and explains how to interpret its output.
 - Format SQL : Sorting SQL statements formatter/beautifier.
 - SQL to Application : Converting SQL statements to Java or PHP.
 - Download SQL : Downloding SQL statements to local file.
 - Auto Commit : Execute to Auto-Commit mode for DDL. 
 - Commit : Disabled AutoCommit. And if you used to disabled auto-commit mode, commit executed query in DB.
 - Rollback : Disabled AutoCommit. And if you used to disabled auto-commit mode, rollback executed query in DB. 
 - Display help in the editor.
2. Query editor : Executing DML, DDL statements.
 - Input executed sql statements and append such a semicolon at the end. 
There is no each SQL command with a semicolon, it will consider the execution of a SQL statement.
 - Execute drag and drop the blocks you need from the sql statements, it will consider the execution of a SQL statement. And create Procedure too. You can use the middle query you executed for test.
![SQLEditor blockquery](https://sites.google.com/site/tadpole10image/_/rsrc/1375587994577/commons/SQLEditor-Block-query.png)
3. Supported shortcut to SQL Editor
 - **Windows, Linux : Ctrl key, Mac : Command key.(Explain about windows)**
 - Which displays a list of all the keyboard shortcut like eclipse -> Ctrl + Shift + l
 - Save: Ctrl + S
 - Execute SQL statements: Ctrl + enter, F5
 - Optimizer: Ctrl + E
 - Sort query : Ctrl + Shift + F
 - Move current selection: Ctrl + H
 - Convert lowercase to blocking : Ctrl + Shift + Y
 - Convert uppercase to blocking : Ctrl + Shift + X
 - Displays a list of all the keyboard shortcut combinations : Ctrl + Shift + L
 - Delete all : F7
 - Selects all : Ctrl + A
 - Move to selected line in the editor : Ctrl + L
 - Copy to user blocking : Ctrl + C
 - Press Ctrl-C to paste : Ctrl + V
 - View table list : Ctrl + Space
 - Delete from cursor to end of line : Ctrl + D
4. Result SQL 
 - Result SQL : Display result SQL. If you double-click column of result table, display the data to pop-up. If you click Export CSV Data button, downloading data to user's computer. 
Here the picture. If you are in an input to 'city=r', searching include 'r' in city column. If you are not in an input anything, searching all columns.
 ![QueryResult](https://sites.google.com/site/tadpole10image/_/rsrc/1375600696861/commons/QueryResult.png?height=105&width=400)
 - Executed sql statements : Display current executing query and query information. If you click import SQL or double-click query, insert sql statements to SQL Editor. 'View detail' is viewing query in dialog. 'Export' is save SQL statements to local file. 'Delete' is deleted sql statements. 'Refresh' button search and get executed all query statements. 
![ResultQueryHistory](https://sites.google.com/site/tadpole10image/_/rsrc/1375600924073/commons/ResultQueryHistory.png?height=105&width=400)
- Message : Display error message when you run a query. Export data or double-click, you can see more detail. 
![result-message](https://sites.google.com/site/tadpole10image/_/rsrc/1375601268370/commons/ResultMessage.png?height=104&width=400)

## ERD
ERD select a database in the 'Database List' and select the ERD of toolbar ![erd button](https://sites.google.com/site/tadpoleimage/_/rsrc/1348150779366/dg/erd-button.png), after select database, click the right-button and you can ![erd-popup](https://sites.google.com/site/tadpole10image/_/rsrc/1375555360165/commons/ConnectionManager-ERD.png?height=242&width=400) execute.

1. All Table ERD : Arrange all tables of the database in the ERD editor
2. Create ERD Diagram : To open a ERD editor for ERD arrange user only wants tables Drag & drop SQL editer after select mouse on Tables of 'Object Explorer' what users wants tables.

![erd](https://sites.google.com/site/tadpole10image/_/rsrc/1375555608111/commons/ERD-MAIN.png?height=367&width=400)

Table auto sort option : Open a popup window after a button right-click in the editor and click 'Tree Auto Layout'. So sorting user of user lists in a visually readable format.

# Configuration
![preference](https://sites.google.com/site/tadpoleimage/_/rsrc/1348126851235/preference/preference.png?height=344&width=400)

1. General tab : Input separator when you try to Session and Export.
2. MongoDB tab : Setting the default limit count and max count information.
3. RDB tab : Setting the select limit value and page count value.
4. User tab : Change user password.

### Create a new user
1. Click the New button in the login page.

![new user](https://sites.google.com/site/tadpole10image/_/rsrc/1375445819128/commons/NewUser-1.png?height=152&width=400) 

![AddUser](https://sites.google.com/site/tadpole10image/_/rsrc/1375616450033/commons/AddUser.png?height=267&width=400)

Users must register as a group member. 

 - User type : Manager : Create user groups. Get a manager of the permissions.
Manager can Create / Remove DB and User. Share what's new member in groups, db and user sql statements, ERD and so on. You don't have permission to access to system before confirm administrator.(If test mode in the system, you have created an automatic approval.)
 - User type : DBA : DBA User in groups. DBA can create, remove and at all.
 - User type : User : Create a user. Limit part functions. 

If all user can use and connect, you need your parent permission to access.

### Table Data Editor 
 - If you have primary key, you can edit.
 - where : select table again to db.
 - filter : filtering only current window.
 - Data edit : click column and after change to edit mode from view mode.
 - Data save : finished edit data, click save button.

![direct editor](https://sites.google.com/site/tadpoleimage/_/rsrc/1348124517246/direct-editor/DataDirectEditor.png?height=400&width=378)

### Procedure 
- **Oracle, MariaDB, MySQL, MSSQL** can execute Procedure.

![procedure-info-view](https://sites.google.com/site/tadpole10image/_/rsrc/1375599325487/commons/Procedure_info.png?height=400&width=313)

- Blue icon is successed, yellow icon is failed or syntax error or dependent errors in the Procedure. 
Then you can debug object error and after compile to user View DDL function.
- Display execte window double click or click pop-up 'Execute Procedure'.
![procedure-execute-dialog](https://sites.google.com/site/tadpole10image/_/rsrc/1375599349237/commons/Procedure-execute-dialog.png?height=266&width=400)

### Session List
- **MariaDB, MySQL** can see Session List

![session-list](https://sites.google.com/site/tadpole10image/_/rsrc/1375599995606/commons/SessionList.png?height=306&width=400)

Session List is displayed Session list executed in the DB. And you can close Long time to execute or shutdown query.

1. Collection shortcuts of Session List.
2. Display current sql statements. 
3. If you select query of number ②, display SQL statements executed query.

### User Management
 User list of group, manage db list and add a user, change stop use. Or select executed query list of user, but only administrator and DBA can be use.

![UserManagement](https://sites.google.com/site/tadpole10image/_/rsrc/1375620010695/commons/userManagement.png?height=297&width=400)

Display all user list, if you click user, display 'Executed SQL Management'.
This is executed previously is executed again on the viewer.

### Executed SQL Management
 You will search job history, and if you double click to the history, copy to SQL Editor. Then you can test the job.

![ExecutedSQLManagement](https://sites.google.com/site/tadpole10image/_/rsrc/1375621676333/commons/ExecutedSQLManagement.png?height=297&width=400)