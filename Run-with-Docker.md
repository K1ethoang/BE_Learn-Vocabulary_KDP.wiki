### 1. Checking version after install
```docker
 docker -v
```
> Example output: Docker version 27.3.1, build ce12230

```docker
docker-compose -v
```
> Example output: Docker Compose version v2.29.7-desktop.1

### 3. Run Maildev (Optional: if you want to test send mail)

```docker
docker run -d --name maildev --network kdp-network -p 1080:1080 -p 1025:1025 maildev/maildev
```

### 2. Build and run docker image
- **_NOTE_**: Open terminal and go to project folder

```docker
docker-compose up --build
```

==> Access http://localhost:9091/swagger-ui/index.html to see Api document, read more [Usage wiki](https://github.com/K1ethoang/BE_Learn-Vocabulary_KDP/wiki/Usage)