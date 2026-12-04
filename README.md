# Integra

Rede social de integração universitária. Projeto de TCC: aplicativo Flutter sobre um
backend de cinco microsserviços FastAPI, atrás de um gateway Traefik.

A ideia do produto são três pilares — **Acadêmico** (comunicados e posts da faculdade),
**Profissional** (publicações e vagas de empresas e alunos) e **Social** (eventos e mapa,
fora do escopo desta entrega).

## O modelo

Três entidades separam o que o currículo *diz* do que a instituição *confirma*:

| Entidade | O que é |
|---|---|
| **Formação** | Autodeclarada, acumula, cosmética. Aparece no perfil; não concede acesso a nada. |
| **Vínculo** | 0..1 por usuário, e **o único que concede visibilidade**. A faculdade pode removê-lo. |
| **Matrícula** | A lista de CPF que a faculdade cadastra, com curso e prazo. Sem FK para `usuarios`: a faculdade matricula quem ainda não tem conta. |

Toda consulta de visibilidade filtra por **vínculo**, nunca por formação — quem se formou
mantém o selo no perfil e volta a ver apenas posts públicos.

## Stack

- **App:** Flutter · Riverpod · go_router · dio · freezed · shadcn_ui
- **Serviços:** Python 3.12 · FastAPI · SQLAlchemy async · Alembic · workspace `uv`
- **Infra:** Postgres 17 (um schema por serviço) · Traefik v3.7 · MinIO/Oracle Object Storage · Docker Compose
- **Segurança:** Argon2id, JWT de acesso curto, refresh token rotativo com detecção de reuso

## Estrutura

```
app/        o projeto Flutter (features por pilar, não por camada)
services/   auth · user · academic · feed · jobs · shared
contracts/  um OpenAPI por serviço — o contrato vem antes do código
infra/      compose, Traefik, seed e os roteiros de portão
reference/  o protótipo anterior, fora do build
```

## Rodando

```bash
cd infra && cp .env.example .env   # preencha os dois segredos de 32+ caracteres
docker compose up --build          # http://localhost:8080/health/auth
```

```bash
cd app && flutter pub get && dart run build_runner build && flutter run
```

O app sobe contra dados falsos ou contra os serviços reais; a troca é uma condição em
`app/lib/core/providers.dart`.

## Testes

```bash
cd services && uv run ruff check . ../infra && uv run pytest -q
cd app && flutter analyze && flutter test
```

Os testes de integração exigem **as duas** variáveis de DSN — `INTEGRA_TEST_DATABASE_URL` e
`INTEGRA_DATABASE_URL`. Com apenas uma, metade da suíte pula em silêncio. Postgres de verdade,
nunca SQLite: o projeto usa schemas, `pg_trgm`, `ON CONFLICT` e UUID nativo.

A CI roda os dois trabalhos com duas guardas assimétricas: contrato sem implementação apenas
avisa; **rota no ar fora do contrato reprova**. `alembic check` guarda a mesma fronteira no banco.

Os roteiros `infra/portao_academico.py` e `infra/portao_profissional.py` exercitam as regras de
visibilidade e de curadoria contra a stack no ar, pelo gateway — não rodam na CI.
