이전 CI/CD
<img width="1131" alt="이전cicd" src="https://github.com/user-attachments/assets/26ed33a1-2c52-4d76-b21b-d6b1af91fabd">

<img width="787" alt="이전cicd2" src="https://github.com/user-attachments/assets/1508dcbd-b1c1-4465-8282-e23148a8d0d5">


이전 CICD는 이러한 흐름으로 되어있었고 중간에 Container Registry에 접근해서 다시 서버로 접근해서 이미지를 pull하는 비효율적인 방식으로 진행되었습니다.

<img width="840" alt="현재cicd" src="https://github.com/user-attachments/assets/94dd4db4-17aa-45fb-9b4a-b100d79b89ae">

<img width="1133" alt="개선된 cicd" src="https://github.com/user-attachments/assets/1d24695e-9fcd-4ed2-83ed-9d320963e283">

이후에 Docker-compose를 활용하고 직접 서버에 ssh로 접속해서 github에서 clone하고 

docker compose (배포용)을 실행 시킵니다. 

추가로 github action 스크립트를 수정해서 최근에 realease된 변경 사항 3개를 저장할 수 있도록 수정하였습니다. 
<img width="340" alt="cicd" src="https://github.com/user-attachments/assets/b5166e00-201e-4a86-bf6a-0e552a6572ff">

<img width="530" alt="slack" src="https://github.com/user-attachments/assets/df6f907f-6c69-40fc-9c4e-40bff8033b1a">


5 주차때 hotfix를 할 일이 있었는데 

hotfix branch를 일단 merge해서 최신 버전을 실행해보고 오류가 발생하면 이전 버전으로 돌아가려고 했었던 적이 있습니다. 

이때 굉장히 유용하게 사용하였던 경험이 있습니다. 

Docker-compose 활용

개발을 할 때 FE 개발자 분들은 API 서버가 필요하다는 사실을 협업을 하면서 알게 되었습니다.
배포용 서버의 경우 환경변수를 별도로 주입해야할 필요성이 있고 개발을 할 때는 private server에 존재하는 DB container가 필요하지 않습니다.
따라서 Docker-compose를 분리할 필요가 있었습니다.
<img width="517" alt="dockercompose파일3개" src="https://github.com/user-attachments/assets/a155f1d7-683e-4332-b7d8-e36e59afa5df">

docker-compose.override.yml
docker-compose.prod.yml
docker-compose.yml

이 처럼 작성을 하면

docker-compose.yml에서 공통 사항을 관리하고
개발에 필요한 내용은 docker-compose.override.yml으로 override될 수 있게 하고 배포할 때는 docker-compose.prod.yml으로 사용될 수 있게 github action 스크립트를 작성하였습니다.

```
services:
  backend:
    build:
      context: .
      dockerfile: ./packages/backend/Dockerfile
    restart: unless-stopped
    environment:
      - NODE_ENV=development
    networks:ㄱ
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


docker-compose.yml 이 이렇게 작성되어있어도 override에 의해
`docker-compose up -d --build`만 작성해도 개발에 필요한 모든 부분을 실행할 수 있게 즉 개발하기 편한 환경으로 개선하였습니다.

참고로 FE뿐만 아니라 BE개발을 함에 있어서도 하나의 단축키만 사용해서 세팅을 할 수 있으므로 간편하게 개발을 할 수 있고
<img width="747" alt="swagger" src="https://github.com/user-attachments/assets/90f9095c-0c93-4b80-b9bd-27f478577396">


swagger를 설정하여 API 서버를 로컬에서 쉽게 테스트해볼 수 있도록 하였습니다.