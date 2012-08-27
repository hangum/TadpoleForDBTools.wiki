## Developer Guide
1. 개발 툴은 Eclipse RCP and RAP Developers (http://eclipse.org/downloads/) 4.2 JUNO를 사용합니다.
2. 소스는 github의 다음(https://github.com/hangum/TadpoleForDBTools/) 위치에 존재 합니다.

소스를 로컬에 다 내려 받은 후에 
##  Target Platform 설정합니다.  
1. Git 홈을 변수로 등록합니다. 
   Window -> Preference -> Run/Debug -> String Substitution 에 git-tadpole 변수를 설정하고 git-home을 설정합니다.
2. 올챙이 타겟 파일은 ${workspace}/targetProject/tadpole-rap-1.5.0-emf-standalone.target을 입니다. 
<< 타겟 플렛폼 이미지 >>
해당 파일을 더블 클릭하십시오. 오른쪽 상당 Set as Target Platform을 클릭합니다. 
3. API Baselines을 설정합니다.
   Window -> Preference -> Plug-in Development -> API Baselines를 클릭합니다.  Add Baseline..을 클릭한 후 적당한  이름을 입력하고 Reset을 누르고 Finish을 누릅니다.
4. Project -> Clean.. 을 눌러 전체 컴파일 합니다.

여기 까지하면 올챙이 프로젝트에 에러가 없어야 맞습니다.

## 플러그인 설명
* com.hangum.db.browser.rap
***

***

***
