## CI/CD 파이프라인의 진화 과정
### 이전 CI/CD
<img width="1131" alt="이전cicd" src="https://github.com/user-attachments/assets/26ed33a1-2c52-4d76-b21b-d6b1af91fabd">
<img width="787" alt="이전cicd2" src="https://github.com/user-attachments/assets/1508dcbd-b1c1-4465-8282-e23148a8d0d5">


### 초기 파이프라인의 문제점
초기 CI/CD 파이프라인은 비효율적인 구조로 구성되어 있었습니다. 
GitHub Actions에서 Container Registry에 접근한 후, 다시 서버로 접근하여 이미지를 pull하는과정을 거쳤습니다. 
이는 불필요한 네트워크 트래픽과 시간 지연을 발생시켰습니다.

<img width="840" alt="현재cicd" src="https://github.com/user-attachments/assets/94dd4db4-17aa-45fb-9b4a-b100d79b89ae">

<img width="1133" alt="개선된 cicd" src="https://github.com/user-attachments/assets/1d24695e-9fcd-4ed2-83ed-9d320963e283">


### 개선된 CI/CD 파이프라인
파이프라인을 개선하여 Docker-compose를 활용하고 서버에 직접 SSH로 접속하는 방식으로 변경했습니다. GitHub에서 직접 코드를 clone하고 배포용 docker-compose를 실행하는 더 효율적인 방식을 채택했습니다. 
특히 GitHub Actions 스크립트를 수정하여 최근 3개의 release 변경 사항을 보관할 수 있도록 하여 롤백이 필요한 상황에 대비했습니다.

### 실제 활용 사례
5주차에 발생한 hotfix 상황에서 이 시스템의 유용성이 입증되었습니다. hotfix 브랜치를 merge한 후 문제가 발생했을 때, 이전 버전으로 신속하게 롤백할 수 있었습니다. 


<img width="340" alt="cicd" src="https://github.com/user-attachments/assets/b5166e00-201e-4a86-bf6a-0e552a6572ff">

<img width="530" alt="slack" src="https://github.com/user-attachments/assets/df6f907f-6c69-40fc-9c4e-40bff8033b1a">


## Docker-compose를 활용한 개발 환경 최적화
### 환경별 설정 분리
협업 과정에서 프론트엔드 개발자들의 API 서버 필요성을 인식하게 되었고, 이에 따라 개발 환경과 배포 환경의 요구사항이 다르다는 것을 파악했습니다. 
특히 배포 환경에서는 별도의 환경변수 주입이 필요했고, 개발 환경에서는 private server의 DB container가 필요하지 않았습니다.
따라서 Docker-compose를 분리할 필요가 있었습니다.

### Docker-compose 파일 구조화
이러한 요구사항을 효율적으로 관리하기 위해 Docker-compose 파일을 세 가지로 분리했습니다:
docker-compose.yml: 공통 설정 관리
docker-compose.override.yml: 개발 환경 특화 설정
docker-compose.prod.yml: 배포 환경 특화 설정

이 처럼 작성을 하면

docker-compose.yml에서 공통 사항을 관리하고 개발에 필요한 내용은 docker-compose.override.yml으로 override될 수 있게 하고 배포할 때는 docker-compose.prod.yml으로 사용될 수 있게 github action 스크립트를 작성하였습니다.

```
services:
  backend:
    build:
      context: .
      dockerfile: ./packages/backend/Dockerfile
    restart: unless-stopped
    environment:
      - NODE_ENV=development
    networks:
      - app-network

  frontend:
    build:
      context: .
      dockerfile: ./packages/frontend/Dockerfile
    restart: unless-stopped
    environment:
      - NODE_ENV=development
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

```


`docker-compose up -d --build`만 작성해도 개발에 필요한 모든 부분을 실행할 수 있게 즉 개발하기 편한 환경으로 개선하였습니다.

<img width="747" alt="swagger" src="https://github.com/user-attachments/assets/90f9095c-0c93-4b80-b9bd-27f478577396">


### 개발 편의성 향상
특히 Swagger를 도입하여 API 서버를 로컬에서 쉽게 테스트할 수 있게 되었고, 이는 개발 생산성을 크게 향상시켰습니다.
이러한 일련의 개선 작업들을 통해 개발 환경의 설정과 관리가 훨씬 더 체계적이고 효율적으로 변화했으며, 이는 전체 팀의 개발 생산성 향상으로 이어졌습니다.