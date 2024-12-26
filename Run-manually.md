### 1. Pull and run MySQL image
**- Open terminal**

**- Go to project folder**

- Run 2 command under:

> - Command 1: pull image
```docker
docker image pull mysql:8.3.0
```

> - Command 2: Run image
```docker
docker run --name kdp-mysql-container -d -e MYSQL_ROOT_PASSWORD=123456 -e MYSQL_DATABASE=Vocabulary_KDP -p 6603:3306 mysql:8.3.0
```

> - Command: Run Maildev (Optional: if you want to test send mail)
```docker
docker run -d --name maildev --network kdp-network -p 1080:1080 maildev/maildev
```

### 2. Run application
- Run project in your IDE or run with CLI with `./mvnw spring-boot:run`

==> Access http://localhost:9091/swagger-ui/index.html to see Api document, read more [Usage wiki](https://github.com/K1ethoang/BE_Learn-Vocabulary_KDP/wiki/Usage)