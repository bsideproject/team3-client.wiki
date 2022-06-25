## 워크플로우 링크

https://github.com/bsideproject/team3-client/actions/workflows/continuous-integration.yml

## 워크플로우 구조

- test: 단위테스트 & 통합테스트 수행
- deploy: 클라우드 서버에 배포

## Protection rule

- test: 지속적인 테스트를 위하여 별도의 Protection rule이 없음
- deploy: 빈번한 push에 의한 배포를 방지하고자 reviewer의 승인을 받도록 설정

## 순서

1. staging 브랜치에 push 되는 순간 무조건 테스트를 수행.
2. 테스트가 실패하면 빨간색 아이콘이 표시됨. 빨간색이 아니고 주황색이라면 배포승인을 기다리는 상태로, 이는 정상적인 테스트 통과를 의미함.
3. 배포를 하려면 review 버튼을 누르고 승인.