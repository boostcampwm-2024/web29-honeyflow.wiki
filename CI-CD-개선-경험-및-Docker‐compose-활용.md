이전 CI/CD 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/ec1fbf51-35af-4af3-82af-209addfb972e/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/2db195bd-af6b-4185-b1b2-290503502687/image.png)

이전 CICD는 이러한 흐름으로 되어있었고 중간에 Container Registry에 접근해서 다시 서버로 접근해서 이미지를 pull하는 비효율적인 방식으로 진행되었습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/125e6a04-6dd6-4c0c-808e-1fcbe7517f15/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/0b001fe9-01f0-4095-bbcb-06f22e1cf771/image.png)

이후에 Docker-compose를 활용하고 직접 서버에 ssh로 접속해서 github에서 clone하고 

docker compose (배포용)을 실행 시킵니다. 

추가로 github action 스크립트를 수정해서 최근에 realease된 변경 사항 3개를 저장할 수 있도록 수정하였습니다. 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/71c1396e-6380-4978-aa04-0c1bac8d970e/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/f1ca927e-ccfe-456f-989f-55294d8ed670/image.png)

5 주차때 hotfix를 할 일이 있었는데 

hotfix branch를 일단 merge해서 최신 버전을 실행해보고 오류가 발생하면 이전 버전으로 돌아가려고 했었던 적이 있습니다. 

이때 굉장히 유용하게 사용하였던 경험이 있습니다.


Docker-compose 활용

개발을 할 때 FE 개발자 분들은 API 서버가 필요하다는 사실을 협업을 하면서 알게 되었습니다.
배포용 서버의 경우 환경변수를 별도로 주입해야할 필요성이 있고 개발을 할 때는 private server에 존재하는 DB container가 필요하지 않습니다.
따라서 Docker-compose를 분리할 필요가 있었습니다. 
<img width="372" alt="image" src="https://github.com/user-attachments/assets/55233ee3-12c6-4e02-b956-798a0602bf94">

docker-compose.override.yml
docker-compose.prod.yml
docker-compose.yml 

이 처럼 작성을 하면  
docker-compose.yml에서 공통 사항을 관리하고
개발에 필요한 내용은 docker-compose.override.yml으로 override될 수 있게 하고 배포할 때는 docker-compose.prod.yml으로 사용될 수 있게 github action 스크립트를 작성하였습니다.


```yml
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

<img width="286" alt="image" src="https://github.com/user-attachments/assets/1861a977-d9ac-4a0a-9c42-31ad97e91095">

docker-compose.yml 이 이렇게 작성되어있어도 override에 의해 
`docker-compose up -d --build`만 작성해도 개발에 필요한 모든 부분을 실행할 수 있게 즉 개발하기 편한 환경으로 개선하였습니다.

참고로 FE뿐만 아니라 BE개발을 함에 있어서도 하나의 단축키만 사용해서 세팅을 할 수 있으므로 간편하게 개발을 할 수 있고 
<img width="1488" alt="image" src="https://github.com/user-attachments/assets/94bf0c3f-8763-4f29-af37-e535f225aa62">

swagger를 설정하여 API 서버를 로컬에서 쉽게 테스트해볼 수 있도록 하였습니다.