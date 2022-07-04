NCP 서버의 세팅이 필요함. (AGC, 포트포워딩은 서버오픈 강제사항이므로 논외)

- 서버에서 Docker를 깔아야 한다.
- 서버에서 ufw 를 통해 서비스하는 방화벽 포트를 열어야 한다. (22, 3000, 80)
- 서버에서 NCP Docker Registry 에 로그인을 해야 한다.
- github actions의 원격 shell 기능을 사용하기 위해, 서버에서 ssh key를 생성하여 public key를 서버에 저장해야 한다. (see: https://github.com/appleboy/ssh-action#setting-up-a-ssh-key)