## Follow the below steps to run the application locally

- UserManagement service

  ``` cd UserManagement ```

  ``` docker-compose build ```

  ``` docker-compose up ```

  - ``` docker run -it -p 27017:27017

- Datasource service
  ``` docker run -it -p 8000:8000 vinayakasgadag/decoders-datasource:latest ```

- ApiGateway service

- UI