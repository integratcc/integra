# Planejamento das sprints do Integra

Este documento complementa a seção 3.4 do artigo. As sprints foram **planejadas antes do início da implementação**. As durações são **estimativas desse planejamento** e consideram trabalho em tempo parcial. Não são registros dos prazos cumpridos.

As Sprints 0 e 1 são sequenciais e curtas. A partir da Sprint 2, as frentes do aplicativo e dos serviços avançam em paralelo. Cada sprint entrega uma fatia vertical: tabelas, endpoints e telas de um mesmo domínio são concluídos juntos. O pilar Social (eventos e interação social) ficou fora do escopo desta etapa.

Os códigos RF, RNF e RN são os do arquivo [REQUISITOS.md](REQUISITOS.md).

## Sprints

| Sprint | Duração estimada | Foco | Principais entregas | Critério de conclusão | Requisitos relacionados |
|---|---|---|---|---|---|
| 0 | ~2 semanas | Contrato e infraestrutura | Monorepo, Docker Compose, PostgreSQL e gateway Traefik com TLS; esqueleto FastAPI compartilhado; contratos OpenAPI (autenticação e usuários completos, demais em rascunho); VM na Oracle Cloud | Endpoint de saúde respondendo na VM com TLS e contrato de autenticação revisado pelos dois autores | RNF07, RNF09, RNF05 (TLS) |
| 1 | ~2 semanas | Estrutura do aplicativo | Estrutura por funcionalidade; Riverpod e go_router com guarda de autenticação; cliente HTTP com tokens; modelos gerados a partir do contrato; tema; repositórios simulados | Aplicativo navegável de ponta a ponta com dados simulados e testes de interface na integração contínua | RNF04, RNF06, RNF08, RNF01 (tema), RF01 (guarda de autenticação no app) |
| 2 | ~3 dias | Preparação da base do aplicativo | Estrutura relacional no PostgreSQL; regras de validação do protótipo; renomeação do pacote; configuração de testes e integração contínua | Estrutura e referências ao banco de dados no código e testes de validação rodando na integração contínua | RNF08, RF06 (regras de validação do cadastro) |
| 3 | ~3 semanas | Identidade e vínculo | Serviço de autenticação (cadastro, login, renovação de token, recuperação de senha); serviço de usuários (universidades, cursos e afiliações); carga inicial de universidades e cursos; telas de cadastro, perfil e busca | Cadastro, login, recuperação de senha e edição de perfil funcionando de ponta a ponta | RF01, RF06, RF08, RF10, RF12, RF15, RN06 |
| 4 | ~3 semanas | Pilar acadêmico | Serviço acadêmico: publicações gerais e restritas por curso, curtidas e comentários; regra de visibilidade validada no servidor; telas do feed institucional e da publicação pela instituição | Instituição publica para um curso; aluno do curso vê a publicação; aluno de outro curso não recebe. Verificado por `infra/portao_academico.py` | RF13, RF09 (curtidas e comentários), RN03, RN05 |
| 5 | ~3 semanas | Pilar profissional | Serviço de feed (publicações entre alunos, curtidas e comentários); serviço de vagas (cadastro de empresa, publicação de vaga, candidatura); telas do feed profissional e da área de vagas | Empresa publica vaga, aluno se candidata e empresa vê a candidatura. Verificado por `infra/portao_profissional.py` | RF05, RF09, RF14, RF06 (cadastro de empresa), RN01 |

## Cobertura dos requisitos

| Requisito | Sprint |
|---|---|
| RF01 Autenticação | 1 e 3 |
| RF02 Chat | Fora do escopo desta etapa |
| RF03 Notificações | Fora do escopo desta etapa |
| RF04 Eventos | Fora do escopo desta etapa (pilar Social) |
| RF05 Publicação de vagas | 5 |
| RF06 Cadastro por tipo de conta | 2, 3 e 5 |
| RF07 Análise e ativação de contas de organizações | Fora do planejamento inicial; implementado (ver abaixo) |
| RF08 Perfil | 3. A opção de seguir perfis ficou fora do planejamento inicial (ver abaixo) |
| RF09 Publicações e interação | 4 e 5 |
| RF10 Busca | 3 |
| RF11 Gestão de cursos e matrículas pela instituição | Fora do planejamento inicial; implementado (ver abaixo) |
| RF12 Confirmação do vínculo | 3 (afiliações). A tela em que o aluno informa o CPF ficou fora do planejamento inicial (ver abaixo) |
| RF13 Comunicados segmentados | 4 |
| RF14 Vagas, filtros e candidatura | 5 |
| RF15 Recuperação de senha | 3 |
| RNF01–RNF09 | 0 a 2 (base técnica). RNF02 e RNF03 são metas sem sprint de medição |

## Funcionalidades fora do planejamento inicial

Como esta tabela registra o planejamento, e não o que foi executado, algumas funcionalidades implementadas não aparecem nela:

- **RF07:** análise e ativação de contas de instituições e empresas. Nesta etapa, a ativação é feita por script administrativo, e não por uma rota da API;
- **RF11:** área de administração da instituição, com cadastro de cursos e matrícula de alunos por CPF;
- **RF08:** opção de seguir perfis;
- **RF12:** tela em que o aluno informa o CPF para confirmar o vínculo.

Todas estão na situação descrita no Quadro 4 do artigo e no arquivo [REQUISITOS.md](REQUISITOS.md).

## Situação da infraestrutura ao fim desta etapa

A Sprint 0 previa a implantação em uma máquina virtual na Oracle Cloud. Nesta etapa, o conjunto (gateway, serviços e banco de dados) é executado localmente com Docker Compose, e não na máquina virtual prevista. O envio das imagens ao Object Storage também ficou pendente: só a emissão das URLs pré-assinadas foi implementada.
