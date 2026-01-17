# 🏗️ Photo Manager - Infraestrutura

Módulo de configurações de infraestrutura do Photo Manager.

## 📋 Visão Geral

Este módulo contém as configurações de infraestrutura necessárias para deploy e operação do Photo Manager em diferentes ambientes.

## 🐳 Docker Compose

O arquivo `docker-compose.yml` na raiz do projeto orquestra todos os serviços:

### Serviços Disponíveis

| Serviço | Imagem | Porta | Descrição |
|---------|--------|-------|-----------|
| `db` | postgres:15-alpine | 5432 | Banco de dados PostgreSQL |
| `redis` | redis:7-alpine | 6379 | Cache e sessões |
| `gateway` | nginx:alpine | 8080 | API Gateway |
| `front` | Dockerfile local | 3000 | Frontend React |
| `user-service` | Dockerfile local | 8080 | Serviço de usuários |
| `photo-service` | Dockerfile local | 8081 | Serviço de fotos |

### Comandos Úteis

```bash
# Subir todos os serviços
docker-compose up -d

# Subir apenas infraestrutura (banco, redis, gateway)
docker-compose up -d db redis gateway

# Ver logs de um serviço específico
docker-compose logs -f [service-name]

# Parar todos os serviços
docker-compose down

# Parar e remover volumes
docker-compose down -v

# Rebuild de um serviço
docker-compose up -d --build [service-name]
```

## 🌐 Nginx Gateway

O API Gateway (Nginx) é responsável por:

- Roteamento de requisições para os microserviços
- Load balancing (quando configurado)
- SSL termination (em produção)

### Configuração de Rotas

```nginx
# User Service
/api/users/*     -> http://user-service:8080

# Photo Service  
/api/photos/*    -> http://photo-service:8081
```

### Arquivo de Configuração

Localizado em: `/nginx/nginx.conf`

## 🗄️ PostgreSQL

### Configuração Padrão

```yaml
POSTGRES_USER: user
POSTGRES_PASSWORD: password
POSTGRES_DB: photomanager
```

### Acesso ao Banco

```bash
# Via psql no container
docker exec -it user-service-db psql -U user -d photomanager

# Via cliente local
psql -h localhost -p 5432 -U user -d photomanager
```

### Backup

```bash
# Criar backup
docker exec user-service-db pg_dump -U user photomanager > backup.sql

# Restaurar backup
cat backup.sql | docker exec -i user-service-db psql -U user photomanager
```

## 📦 Redis

### Configuração

O Redis é utilizado para:
- Cache de sessões de autenticação
- Cache de dados frequentemente acessados

### Acesso

```bash
# Via redis-cli no container
docker exec -it photo-manager-redis redis-cli

# Comandos úteis
KEYS *           # Lista todas as chaves
GET <key>        # Obtém valor de uma chave
FLUSHALL         # Limpa todo o cache
```

## 🔧 Variáveis de Ambiente

### Desenvolvimento Local

Crie arquivos `.env` em cada módulo:

#### User Service
```env
DATABASE_URL=postgres://user:password@localhost:5432/photomanager
PORT=3000
BETTER_AUTH_SECRET=dev-secret
REDIS_URL=redis://localhost:6379
```

#### Photo Service
```env
DATABASE_URL=postgres://user:password@localhost:5432/photomanager
PORT=4000
GCP_PROJECT_ID=your-project
GCP_BUCKET_NAME=your-bucket
USER_SERVICE_URL=http://localhost:3000
```

#### Frontend
```env
VITE_API_URL=http://localhost:8080/api
```

## 🚀 Deploy

### Produção

Para deploy em produção, considere:

1. **SSL/TLS**: Configure certificados no Nginx
2. **Secrets**: Use gerenciador de secrets (Vault, AWS Secrets Manager)
3. **Volumes**: Configure volumes persistentes para PostgreSQL
4. **Scaling**: Configure replicas para os serviços
5. **Monitoring**: Adicione Prometheus + Grafana

### Kubernetes (Futuro)

Arquivos de configuração Kubernetes serão adicionados em:
```
infra/
├── k8s/
│   ├── deployments/
│   ├── services/
│   ├── configmaps/
│   └── secrets/
```

## 📊 Monitoramento

### Health Checks

Cada serviço expõe um endpoint de health check:

- User Service: `GET /health`
- Photo Service: `GET /health`

### Logs

```bash
# Ver logs de todos os serviços
docker-compose logs -f

# Ver logs de um serviço específico
docker-compose logs -f user-service

# Com timestamp
docker-compose logs -f -t user-service
```

## 🔐 Segurança

### Checklist de Produção

- [ ] Alterar senhas padrão do PostgreSQL
- [ ] Configurar firewall/security groups
- [ ] Habilitar SSL no Nginx
- [ ] Configurar rate limiting
- [ ] Habilitar logs de auditoria
- [ ] Configurar backup automático do banco
- [ ] Rotacionar secrets periodicamente

## 📄 Licença

Este projeto é privado e de uso restrito.
