**- Open terminal**

**- Go to project folder**

### 1. Pull and run MySQL image
- Run command in your terminal
```docker
docker image pull mysql:8.3.0
```

```docker
docker run --name kdp-mysql-container -d -e MYSQL_ROOT_PASSWORD=123456 -p 6603:3306 -v init.sql:/docker-entrypoint-initdb.d/init.sql:ro mysql:8.3.0
```

### 2. Run application
- Run project in your IDE or run with CLI with `./mvnw spring-boot:run`

==> Access http://localhost:9091/swagger-ui/index.html to see Api document [see more]()