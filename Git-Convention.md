**fork 협업 (PR관리 : 배근아)**  

## 📌git branch 진행 순서 
1. local / 작업용 branch를 만들고 해당 branch에서 작업 진행
2. local / 작업 종료되면 `git add, commit, push origin [작업용 브랜치]`  
➡️본인 github repository의 작업용 branch에 업데이트 된 상태     
3. github / **내 작업용 branch에서 팀장의 dev branch로 `pull request` 보내기**  
4. github / 문제 없으면 팀장이 `pull request` merge  
➡️팀장의 dev branch가 업데이트 된 상태 (가장 최신 상태)     
5. local / dev branch로 이동해서 `pull pmorigin dev`  
➡️내 local dev branch까지 최신 상태로 업데이트 된 상태   
6. local / 기존 작업하던 branch 삭제  
7. local / 작업용 branch를 만들고 해당 branch에서 작업 진행  

<br />

## 📌 branch 구분
✅**dev** : **개발용 branch**  
✅**main** : **정식 배포용 branch**. dev에 이상 없으면 main으로 업데이트  
☑️feat/detailpage : 게시글 상세 페이지  
☑️feat/editpage : 게시글 수정 페이지  
☑️feat/etc : 기타  
☑️feat/formpage : 게시글 작성 페이지  
☑️feat/loginpage : 로그인 관련  
☑️feat/mainpage : 메인 페이지  
☑️feat/mypage : 마이 페이지  

<br />

## 📌Commit Convention
EX. `[feat] 제품 목록 아코디언 UI 구현`

- feat : 새 기능 추가
- fix : 버그, 코드 수정
- refactor : 리팩토링
- style : 코드 수정 없이 포맷(;,  “” or ‘’ 등)만 변경하는 경우
- design : CSS 등 UI 디자인 변경하는 경우
- docs : 문서 수정 (README)
- rename : 코드 수정 없이 파일, 폴더 명을 수정하거나 옮기기만 할 때
- remove : 코드 수정 없이 파일 혹은 폴더를 제거할 때

<br />

## ⚠️주의사항
**pull request 보낼 때 conflict 발생 시 로컬에서 해결하고 다시 PR 보낼 것**  

