github actions을 기반으로 구축하였다!

# 브랜치 사용 전략

![image](https://github.com/boostcampwm2023/web05-AlgoITNi/assets/99241871/c4ad69f0-e159-42ea-add6-08750486e43a)

### feature -> dev
기본적으로 git flow를 사용하고 있기에 feature에서 기능을 구현하고 완료된 개발 내용을 dev에 머지시킨다.
dev에 풀리퀘스트가 들어가면 CI로직이 돌아가 테스트와 빌드를 진행한다.

CI로직이 완료되면 문제가 없다는 것이므로 dev브랜치에 merge가 가능하다!

### dev -> PART/release
파트별 배포가 필요한 경우 PART/release브랜치를 사용해서 dev->PART/release로 풀리퀘스트를 작성하고 merge시킨다.
이를 통해 각 파트별 배포가 가능하다!

### dev->main
각 파트별 기능 구현이 어느정도 완료되면 dev->main으로 merge하여 두 파트 모두 배포한다.