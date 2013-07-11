### **Q.** 이클립스에서 올챙이 개발 환경 설정시 다음 오류가 나타났을 때는 어떻게 하나요?
> An API baseline has not been set for the current workspace.

**A.** 위 문제는 소스 저장소(Repository)에서 이클립스 소스 코드를 처음 체크아웃 할때 주로 발생하는 문제 입니다. 위 에러는 개발하는데 문제를 일으키지 않지만, 위 에러때문에 프로젝트 컴파일이 자동으로 진행되지 않는 문제가 발생합니다. 이 문제를 해결하기 위해 해당 에러를 무시하도록 이클립스 설정을 다음과 같이 변경합니다.

1. 이클립스 메뉴 indows > Preference > Plugin development > API Baselines > Options > Missing API Baseline
1. 해당 창에 Option 값을 warning 이나 ignore 로 설정


***
