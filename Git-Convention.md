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
✅`dev branch` : 개발용 branch  
✅`main branch` : 정식 배포용 branch. dev에 이상 없으면 main으로 업데이트 할 예정  
