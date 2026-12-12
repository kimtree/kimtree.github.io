---
title: "SSL설치용 인증서 만들기"
date: 2013-08-14 15:59:38 +0900
---

명령어는 root 계정에서 실행.
- 서버용 key 파일을 생성한다. (참고: key 파일은 2048 bit로 생성)
openssl genrsa -des3 -out server.key 2048
- 서버 key 파일을 이용하여 csr을 생성한다.
openssl req -new -key server.key -out server.csr
- 생성한 csr 파일을 이용하여 SSL 인증서를 발급한다.
- 발급 받은 인증서(.crt) 파일을 웹 서버에서 설정.
