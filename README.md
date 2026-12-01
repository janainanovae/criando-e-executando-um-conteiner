# API Spring Boot Containerizada com Docker

API REST simples em Spring Boot expondo um endpoint `GET` com dado estático, empacotada em container Docker.

## Comandos Docker

### 1. Gerar a imagem Docker
```bash
docker build -t spring-boot-docker-api .
```

### 2. Executar o container mapeando a porta 8080
```bash
docker run -d -p 8080:8080 --name minha-api-spring spring-boot-docker-api
```

### 3. Testar o endpoint (Postman, navegador ou curl)
- `GET http://localhost:8080/api/status`
