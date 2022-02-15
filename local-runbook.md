## Follow the below steps to run the application locally

### 1. UserManagement Service
- UserManagement service **using docker-compose**
  - git checkout feature/3-user-management-service

  ``` cd UserManagement ```

  ``` docker-compose build ```

  ``` docker-compose up ```

- Running UserManagement **standalone** docker image
  - First, run the mongo service before starting up the java application

  ``` docker run -it -p 27017:27017 mongo:4.0.4 ```

  ``` docker run -it -p 8080:8080 vinayakasgadag/dcoders-user-management:latest ```

### 2. Datasource Service
- Datasource service

  ``` docker run -it -p 8000:8000 vinayakasgadag/decoders-datasource:latest ```

### 3. ApiGateway service
- Run ApiGateway service locally (recommended) **without docker**
  - git checkout feature/4-api-gateway

  ``` cd api_gateway ```

  ``` npm install ```

  ``` node gateway.js ```

- Run API Gateway **using docker**

  ``` docker run -it -p 8081:8081 vinayakasgadag/dcoders-api-gateway ```

### 4. UI
- UI: Run locally **without docker**
  - git checkout feature/12-weather-ui

  ``` cd weather_ui ```

  ``` npm install ```

  ``` npm start ```
  
- Run UI **using docker**
  ```  docker run -it -p 3000:3000 vinayakasgadag/dcoders-weather-ui```

  - Access UI using *http://localhost:3000/*