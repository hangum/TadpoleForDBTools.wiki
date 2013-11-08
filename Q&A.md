### **Q.** 이클립스에서 올챙이 개발 환경 설정시 다음 오류가 나타났을 때는 어떻게 하나요?
> An API baseline has not been set for the current workspace.

**A.** 위 문제는 소스 저장소(Repository)에서 이클립스 소스 코드를 처음 체크아웃 할때 주로 발생하는 문제 입니다. 위 에러는 개발하는데 문제를 일으키지 않지만, 위 에러때문에 프로젝트 컴파일이 자동으로 진행되지 않는 문제가 발생합니다. 이 문제를 해결하기 위해 해당 에러를 무시하도록 이클립스 설정을 다음과 같이 변경합니다.

1. 이클립스 메뉴 indows > Preference > Plugin development > API Baselines > Options > Missing API Baseline
1. 해당 창에 Option 값을 warning 이나 ignore 로 설정


***
### **Q.** 개발할 때 [라인엔딩(Line-ending)](http://en.wikipedia.org/wiki/Newline)은 어떻게 설정해야 하나요?
**A.** 올챙이 소스는 Unix 스타일의 라인엔딩(LF)을 사용합니다. 리눅스 계열의 개발 툴을 사용하신다면 Unix 스타일로 나두시고, 윈도우 개발자시라면, 개발툴에서 윈도우 스타일의 라인엔딩(CRLF)을 Unix 스타일의 라인엔딩(LF)을 사용하도록 변경하시면 됩니다. 
만약 Git 프로그램 설치시([Window용](http://git-scm.com/download/win)) 설치 옵션에서 'Checkout 윈도우 스타일의 라인엔딩(CRLF), Commit Unix 스타일의 라인엔딩(LF)'을 사용하시면 됩니다. 이 프로그램을 사용할 때는 윈도우에서 기본 라인엔딩(CRLF)을 사용하시고 개발하시면 됩니다. 

***
### **Q.** 관리자 (adi.tadpole@gmail.com)의 비밀번호는 어떻게 변경하나요?
**A.** 기본 비밀 번호인 admin으로 로그인 후 환경설정 화면에서 변경하실 수 있습니다.
