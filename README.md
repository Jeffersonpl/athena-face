# Athena Face

[![CI](https://github.com/Jeffersonpl/athena-face/actions/workflows/ci.yml/badge.svg)](https://github.com/Jeffersonpl/athena-face/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**English** · [Português](#português)

**Multi-tenant face recognition platform with liveness detection (anti-spoofing).**

A high-performance face recognition API for access control, identity verification (KYC) and biometric login, with
per-tenant data isolation and a browser capture page.

## Features
- **Multi-tenancy:** full data isolation per customer (one database per tenant).
- **Face recognition:** InsightFace `buffalo_l`, 512-d embeddings, 1:1 compare and 1:N search.
- **Liveness detection:** anti-spoofing from blur, texture, moiré/frequency, brightness and color checks, plus a
  blink challenge.
- **REST API:** FastAPI with automatic docs (Swagger/ReDoc).
- **Rate limiting:** Redis or in-memory.
- **Embedding cache** for fast 1:N search.
- **Docker ready:** Docker Compose deployment.
- **Prometheus metrics.**

## Quick start
```bash
git clone https://github.com/Jeffersonpl/athena-face.git
cd athena-face
cp .env.example .env
docker compose up -d
curl http://localhost:8001/health
# {"status": "healthy", "model": "buffalo_l"}
```
Capture page (demo tenant):
```
http://localhost:8001/facial?api_key=demo_api_key_12345&tenant_id=DEMO&user_id=1&mode=register
```

## API
| Endpoint | Method | Description |
|---|---|---|
| `/health` | GET | Health check |
| `/api/tenants` | GET | List tenants |
| `/api/face/register` | POST | Register a face |
| `/api/face/recognize` | POST | Recognize a face (1:N) |
| `/api/face/compare` | POST | Compare two faces (1:1) |
| `/facial` | GET | Browser capture page |

Authentication uses the `X-API-Key` header: a missing key returns **401**, an unknown key returns **403**.

```bash
curl -X POST http://localhost:8001/api/face/register \
  -H "X-API-Key: your_api_key" -F "image=@photo.jpg" -F "user_id=123"

curl -X POST http://localhost:8001/api/face/recognize \
  -H "X-API-Key: your_api_key" -F "image=@photo.jpg"
```

## Architecture
```
                    +------------------+
                    |      Client      |
                    | (Web/Mobile/API) |
                    +--------+---------+
                             |
                    +--------v---------+
                    |   Athena Face    |
                    |    (FastAPI)     |
                    +--------+---------+
        +--------------------+--------------------+
+-------v-------+    +-------v-------+    +------v------+
|   Liveness    |    |     Face      |    |    Cache    |
| anti-spoofing |    |  InsightFace  |    | Redis / mem |
+---------------+    +-------+-------+    +------+------+
                             |                   |
                    +--------v-------------------v----+
                    |        MySQL (one per tenant)   |
                    +---------------------------------+
```

## Use cases
Access control (events, buildings, restricted areas) · identity verification / KYC onboarding · passwordless login ·
time and attendance · anti-fraud checks at service desks.

## Tech stack
| Component | Technology |
|---|---|
| Backend | FastAPI (Python 3.11+) |
| ML | InsightFace `buffalo_l` |
| Database | MySQL 8.0 |
| Cache | Redis / in-memory |
| Front-end | Vanilla JS + MediaPipe |
| Deploy | Docker Compose |
| CI | GitHub Actions (lint, tests, Bandit, Docker build) |

## Development
```bash
make dev      # local setup
make hooks    # pre-commit
make test     # pytest
make check    # lint + typecheck + security
make format
```

## Important before production
- **Model license:** this code is MIT, but the pretrained InsightFace model weights (`buffalo_l`) are released for
  **non-commercial research use**. For commercial use, obtain a commercial license from InsightFace or replace the
  model.
- **Biometric data is sensitive personal data** (LGPD art. 11, GDPR art. 9). You need a legal basis and clear consent,
  should store embeddings rather than photos, and must allow deletion. You are responsible for your deployment.
- Liveness checks raise the cost of spoofing but are not certified presentation-attack detection (ISO/IEC 30107-3).

## Documentation
[Installation](docs/guides/installation.md) · [Quick start](docs/guides/quickstart.md) ·
[C4 architecture](docs/architecture/c4-overview.md) · [Use cases](docs/architecture/use-cases.md) ·
[API reference](docs/api/reference.md) · [Tenants](docs/guides/tenants.md) · [Liveness](docs/guides/liveness.md)
(guides in Portuguese).

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).

## License
MIT — see [LICENSE](LICENSE). Contact: jefferson@jeffersonpl.dev · [Issues](https://github.com/Jeffersonpl/athena-face/issues)

---

## Português

**Plataforma de reconhecimento facial multi-tenant com detecção de vivacidade (anti-fraude).**

API de reconhecimento facial de alta performance para controle de acesso, verificação de identidade (KYC) e login
biométrico. Os dados ficam isolados por cliente, e há uma página de captura no navegador.

### Funcionalidades
- **Multi-tenant:** isolamento total dos dados por cliente (um banco por tenant).
- **Reconhecimento facial:** InsightFace `buffalo_l`, embeddings de 512 dimensões, comparação 1:1 e busca 1:N.
- **Detecção de vivacidade:** anti-fraude por análise de:
  - nitidez;
  - textura;
  - padrão moiré e frequência;
  - brilho e cor;
  - desafio de piscar.
- **API REST:** FastAPI com documentação automática (Swagger/ReDoc).
- **Limite de requisições:** Redis ou memória.
- **Cache de embeddings** para busca 1:N rápida.
- **Pronto para Docker:** deploy com Docker Compose.
- **Métricas Prometheus.**

### Começo rápido
```bash
git clone https://github.com/Jeffersonpl/athena-face.git
cd athena-face
cp .env.example .env
docker compose up -d
curl http://localhost:8001/health
```
Página de captura (tenant de demonstração):
`http://localhost:8001/facial?api_key=demo_api_key_12345&tenant_id=DEMO&user_id=1&mode=register`

### API
| Endpoint | Método | Descrição |
|---|---|---|
| `/health` | GET | Saúde do serviço |
| `/api/tenants` | GET | Lista tenants |
| `/api/face/register` | POST | Cadastra rosto |
| `/api/face/recognize` | POST | Reconhece rosto (1:N) |
| `/api/face/compare` | POST | Compara dois rostos (1:1) |
| `/facial` | GET | Página de captura |

A autenticação usa o cabeçalho `X-API-Key`. Sem chave, a API responde **401**. Com chave desconhecida, responde **403**.

### Casos de uso
- Controle de acesso: eventos, prédios, áreas restritas.
- Verificação de identidade e onboarding (KYC).
- Login sem senha.
- Registro de ponto.
- Anti-fraude no atendimento.

### Desenvolvimento
Use `make dev`, `make hooks`, `make test`, `make check` e `make format`.

### Importante antes de produção
- **Licença do modelo:** o código é MIT, mas os pesos pré-treinados do InsightFace (`buffalo_l`) são liberados só para
  **pesquisa não comercial**. Para uso comercial, licencie com a InsightFace ou troque o modelo.
- **Biometria é dado pessoal sensível** (LGPD art. 11).
  - Precisa de base legal e consentimento claro.
  - Guarde embeddings, não fotos.
  - Permita a exclusão dos dados.
  - Quem faz o deploy é o responsável pelo uso.
- A detecção de vivacidade dificulta fraudes, mas não é certificada (ISO/IEC 30107-3).

### Documentação
Os guias em [`docs/`](docs/) estão em português: instalação, começo rápido, arquitetura C4, casos de uso, referência
da API, tenants e vivacidade.

### Contribuição e licença
Veja [CONTRIBUTING.md](CONTRIBUTING.md). Licença MIT, em [LICENSE](LICENSE).

Contato: jefferson@jeffersonpl.dev

## Acknowledgments / Agradecimentos
[InsightFace](https://github.com/deepinsight/insightface) · [FastAPI](https://fastapi.tiangolo.com/) ·
[MediaPipe](https://mediapipe.dev/)
