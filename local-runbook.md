## Follow the below steps to run the application locally

- UserManagement service using docker-compose

  ``` cd UserManagement ```

  ``` docker-compose build ```

  ``` docker-compose up ```

- Running standalone docker images

  ``` docker run -it -p 27017:27017 mongo:4.0.4 ```

  ``` docker run -it -p 8080:8080 -e "SPRING_DATA_MONGODB_HOST={docker_host_mongo}" vinayakasgadag/dcoders-user-management:latest ```

- Datasource service

  ``` docker run -it -p 8000:8000 vinayakasgadag/decoders-datasource:latest ```

- Run ApiGateway service locally without docker

  ``` cd api_gateway ```

  ``` npm install ```

  ``` node gateway.js ```

- Run using docker

  ``` docker run -it -p 8081:8081 vinayakasgadag/dcoders-api-gateway ```

- UI: Run locally without docker

  ``` cd weather_ui ```

  ``` npm install ```

  ``` npm start ```
  
- Run using docker
  ```  docker run -it -p 3000:3000 vinayakasgadag/dcoders-weather-ui```

  - Access UI using *http://localhost:3000/*