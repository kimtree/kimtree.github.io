---
title: "알고 있으면 유용할 MacOSX의 터미널 명령어들"
date: 2011-04-04 05:51:59 +0900
---

응용프로그램 - 유틸리티 - 터미널을 켜시고 아래와 같은 명령어를 입력하신 후 재부팅이나 로그아웃 후 로그인을 하시면 적용이 완료 됩니다.  

> **아래의 내용들은 사용상의 주의를 요합니다.**

1. dmg나 iso파일 유효화 검사 안하기   
defaults write com.apple.frameworks.diskimages skip-verify -bool YES  

2. 파인더에서 숨겨진 파일도 보기(별로 볼 것은 없지만..)  
defaults write com.apple.finder AppleShowAllFiles -bool YES

3. 사파리 브라우저에서 디버그 메뉴 켜기  
defaults write com.apple.safari IncludeDebugMenu -bool YES

4. 파인더를 무조건 한 창에서만 이용하기  
defaults write com.apple.Dictionary ProhibitNewWindowForRequest -bool TRUE  

5.Stack 보기에서 마우스 올렸을때 하이라이팅 보여주기  
defaults write com.apple.dock mouse-over-hilite-stack -boolean yes  

6.파인더 제목창에 현재 폴더의 실제 자세한 경로 표시하기  
defaults write com.apple.finder \_FXShowPosixPathInTitle -bool YES

7.스팟라이트 프로그램 완전히 끄기  
sudo chmod 0 /System/Library/CoreServices/Spotlight.app

8.타임머신 앱 백업 인터벌 조정하기  
sudo defaults write /System/Library/LaunchDaemons/com.apple.backupd-auto StartInterval -int 7200

(7200 을 원하는 초 단위로 설정)  

9.Dashboard 앱 완전히 끄기  
`defaults write com.apple.dashboard mcx-disabled -boolean YES`  

10.비정상 종료시 오류 리포팅 하는 창 없애기  
`defaults write``com.apple.CrashReporter DialogType none  

11.스크린세이버를 바탕화면으로 설정하기  

System/Library/Frameworks/ScreenSaver.framework/Resources/ScreenSaverEngine.app/Contents/MacOS/ScreenSaverEngine -background

12.Cmd+Shift+숫자로 캡쳐하는 스크린샷 확장자 바꾸기  

defaults write com.apple.screencapture type jpg

13.Dashboard 위젯을 바탕화면에서 쓰기  
defaults write com.apple.dashboard devmode YES  

14. 최근 실행한 애플리케이션 Dock에 바로가기 놓기  
defaults write com.apple.dock persistent-others -array-add '{ "tile-data" = { "list-type" = 1; }; "tile-type" = "recents-tile"; }'  

15.아이튠즈 보관함에서 아이튠즈 스토어로 가는 링크 삭제하기defaults write com.apple.iTunes invertStoreLinks -bool YES`
