## Backend
- application.yml 
```
server: 
        servlet:
                context-path: /api
spring:
  datasource:
    driverClassName: com.mysql.cj.jdbc.Driver
    url: {mysql URL}
    username: {mysql.username}
    password: {mysql.password}

  jpa: 
    database-platform: org.hibernate.dialect.MySQL8Dialect
    properties: 
      hibernate:
        show_sql: true        
  cache:
    type: redis
    redis:
      time-to-live: {reids.ttl}
  redis:
    host: 127.0.0.1
    port: {redis.port}
    password: {redis.password}
    
    

firebase: 
  route: {firebase 키 파일}
      
Naver:
  geocode:
    id: {Naver-Geocode-Id}
    key: {Naver-Geocode-key}

springdoc:
  version: 1.0
  api-docs:
    path: /api-docs
  default-consumes-media-type: application/json
  default-produces-media-type: application/json
  swagger-ui:
    operations-sorter: alpha
    tags-sorter: alpha
    path: /swagger
    disable-swagger-default-url: true
    display-query-params-without-oauth2: true
  paths-to-match:
    - /**
```