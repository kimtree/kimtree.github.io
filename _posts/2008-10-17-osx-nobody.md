---
title: "OSX Nobody 권한 해결하기"
date: 2008-10-17 09:26:36 +0900
---

OSX에서 PC끼리 공유시 파일이 Nobody 권한이라 이상할때는?

터미널에서

sudo chmod -R 777 디렉토리경로

sudo chown -R 자신의계정ID.staff 디렉토리경로   

를 입력하면 자신의 권한으로 수정이 되어 있을겁니다^^
