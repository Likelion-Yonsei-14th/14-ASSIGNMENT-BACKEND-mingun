# 14-ASSIGNMENT-BACKEND-mingun

Spring Boot 과제 레포입니다.

## 요구사항

- Java 17

## 실행 방법

```bash
cd backend
chmod +x gradlew
./gradlew bootRun
```

기본 포트는 **8081**입니다. (`backend/src/main/resources/application.properties`)

## API 확인

### Hello World

```bash
curl -i http://127.0.0.1:8081/hello
```

응답 바디:

```
Hello World
```

## 테스트

```bash
cd backend
./gradlew test
```

