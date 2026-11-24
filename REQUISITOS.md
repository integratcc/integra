# Requisitos do Integra

Este documento complementa a seção de requisitos do artigo *Desenvolvimento de uma rede social de integração universitária: uma conexão entre alunos, instituições e empresas em um único lugar*.

## Como ler este documento

- **Requisitos inicialmente definidos (RF01–RF05 e RNF01–RNF05):** são os citados no artigo. Foram definidos no início do projeto, a partir das três personas (Quadro 2 do artigo).
- **Requisitos complementares (RF06–RF15 e RNF06–RNF09):** não estão na lista inicial. Detalham funcionalidades que o artigo descreve nos objetivos específicos, no quadro de funcionalidades desenvolvidas, na seção de interface e nas sprints. Sem eles, os objetivos de perfis e publicações e de segmentação por instituição ficariam sem nenhum requisito.
- **Situação:** é o estado ao fim desta etapa, igual ao quadro "Funcionalidades desenvolvidas por objetivo específico" do artigo. "Implementado" quer dizer que a funcionalidade pode ser usada de ponta a ponta na versão de demonstração, com dados simulados. **Não** quer dizer que foi testada com usuários reais nem que o desempenho foi medido.

## Tipos de conta

| Tipo | Descrição |
|---|---|
| Aluno | Estudante universitário. Pode se vincular a uma instituição, publicar no feed e se candidatar a vagas. |
| Instituição | Faculdade ou universidade, identificada por CNPJ. Cadastra cursos e matrículas e publica comunicados. |
| Empresa | Organização identificada por CNPJ. Publica vagas e vê as candidaturas recebidas. |

## Requisitos funcionais

### Inicialmente definidos

| Código | Requisito | Descrição | Origem (persona) | Objetivo específico | Situação |
|---|---|---|---|---|---|
| RF01 | Autenticação de usuários | Cadastro e login com e-mail e senha e vinculação a uma universidade. | Todas | 1 – Autenticação e validação de contas | Implementado. O detalhamento está em RF06, RF07, RF11 e RF12. |
| RF02 | Sistema de chat | Comunicação entre os usuários. | Lucia (criar conexões), Paulo (interagir com alunos), Joana (contato com candidatos) | 2 – Perfis e publicações | Não implementado. A interface já reserva o acesso às mensagens. |
| RF03 | Sistema de notificações | Avisar sobre novos eventos, vagas de interesse, interações nas próprias publicações, publicações de perfis seguidos e pedidos para seguir. | Lucia (acompanhar eventos e comunicados) | 2 e 5 | Não implementado. |
| RF04 | Gerenciamento de eventos | Universitários, instituições e empresas criam, editam e excluem eventos, publicados como posts. | Lucia (ver eventos), Paulo (divulgar eventos) | 5 – Divulgação de eventos | Não implementado (pilar Social, trabalho futuro). Hoje só dá para divulgar eventos de forma indireta, por comunicados e publicações. |
| RF05 | Publicação de vagas profissionais | Empresas cadastradas, universidades e estudantes publicam vagas de estágio e emprego. | Joana (divulgar vagas), Lucia (encontrar oportunidades) | 4 – Vagas e oportunidades | Implementado em parte. Na versão atual, só **empresas ativadas** publicam vagas. Instituições e alunos apenas veem as vagas. O detalhamento está em RF14. |

### Complementares

| Código | Requisito | Descrição | Origem (persona) | Objetivo específico | Situação |
|---|---|---|---|---|---|
| RF06 | Cadastro por tipo de conta | Formulários diferentes para aluno (dados pessoais, CPF e formação opcional), instituição e empresa (identificadas por CNPJ). | Todas | 1 | Implementado |
| RF07 | Análise e ativação de contas de organizações | Contas de instituições e empresas ficam em análise até a ativação e, antes disso, não publicam comunicados, não cadastram alunos e não divulgam vagas. | Paulo, Joana | 1 | Implementado. A validação com organizações reais ainda não foi testada. |
| RF08 | Perfil do usuário | Perfil com foto, biografia e formação, que funciona como currículo. Permite edição e permite seguir outros perfis. | Lucia (rede de contatos), Joana (encontrar estudantes) | 2 | Implementado |
| RF09 | Publicações e interação no feed | Publicações com texto e imagem, com curtidas e comentários. O feed profissional reúne publicações de alunos e empresas. | Lucia (discussões), Paulo (compartilhar conteúdos) | 2 | Implementado |
| RF10 | Busca | Barra de busca para encontrar perfis, inclusive o da instituição para pedir o vínculo. | Lucia, Joana | 2 e 3 | Implementado |
| RF11 | Gestão de cursos e matrículas pela instituição | A instituição cadastra seus cursos, matricula alunos informando CPF e curso e acompanha quais vínculos já foram confirmados. | Paulo (alcançar os alunos) | 3 – Segmentação por instituição | Implementado |
| RF12 | Confirmação do vínculo do aluno | O aluno informa o CPF no perfil da instituição. Se o CPF estiver na lista de matrículas, o vínculo é criado e a formação recebe o selo de confirmação. | Lucia (acompanhar comunicados da instituição) | 1 e 3 | Implementado. Testado só com dados de exemplo. |
| RF13 | Comunicados segmentados | A instituição publica comunicados com alcance público, institucional (só alunos vinculados) ou restrito a um curso. O aluno recebe, no pilar Acadêmico, só os comunicados que pode ver. | Paulo (divulgar comunicados), Lucia (acompanhar comunicados) | 3 | Implementado |
| RF14 | Vagas, filtros e candidatura | A empresa publica vagas com título, descrição, tipo (estágio, júnior ou trainee), modalidade (presencial, híbrido ou remoto) e cidade. O aluno filtra por tipo e modalidade, se candidata e acompanha as candidaturas. A empresa vê as candidaturas recebidas. | Joana, Lucia | 4 | Implementado |
| RF15 | Recuperação de senha | Recuperar o acesso pelo e-mail cadastrado. | Todas | 1 | Implementado (Sprint 3) |

### Critérios de aceite verificados na versão de demonstração

Estes critérios vêm das sprints descritas no artigo. Foram verificados com dados simulados, não com usuários reais.

- **RF01/RF15:** cadastro, login, recuperação de senha e edição de perfil funcionam de ponta a ponta.
- **RF13:** a instituição publica para um curso; o aluno do curso vê o comunicado e o aluno de outro curso não recebe.
- **RF14:** a empresa publica uma vaga, o aluno se candidata e a empresa vê a candidatura.

## Regras de negócio

| Código | Regra | Requisitos relacionados |
|---|---|---|
| RN01 | Só alunos se candidatam a vagas. Empresas e instituições apenas veem as vagas. | RF14 |
| RN02 | O vínculo institucional só é criado se o CPF do aluno estiver na lista de matrículas da instituição. | RF11, RF12 |
| RN03 | A formação declarada no perfil não equivale ao vínculo institucional ativo. Só o vínculo dá acesso aos comunicados internos. | RF08, RF12, RF13 |
| RN04 | Contas de instituições e empresas só publicam depois de ativadas. | RF07, RF13, RF14 |
| RN05 | As regras de visibilidade dos comunicados são validadas no servidor, não só no aplicativo. | RF13 |
| RN06 | O CPF é usado só na confirmação do vínculo e nunca aparece no perfil. | RF06, RF12 |

## Requisitos não funcionais

> Os valores numéricos são **metas de projeto não verificadas nesta etapa**. Não foram feitas medições de desempenho, disponibilidade nem escalabilidade.

### Inicialmente definidos

| Código | Requisito | Descrição | Situação |
|---|---|---|---|
| RNF01 | Usabilidade | Interface responsiva para diferentes dispositivos e design intuitivo. **Meta:** tempo de resposta máximo de 2 segundos. | Interface com padrão visual único para os três tipos de conta, navegação por pilares e tema claro e escuro. O plano inicial citava o Material Design, mas a implementação usa a biblioteca **shadcn_ui**. Usabilidade e tempo de resposta não foram avaliados. |
| RNF02 | Disponibilidade | **Metas:** disponível em 99,9% do tempo, backup automático diário e recuperação de falhas em até 4 horas. | Não verificado |
| RNF03 | Escalabilidade | **Metas:** suporte a 10.000 usuários simultâneos, armazenamento escalável com PostgreSQL e cache de dados frequentes. | Arquitetura de microsserviços pensada para favorecer a escalabilidade. Não verificado. |
| RNF04 | Manutenibilidade | Código documentado segundo os padrões de Dart e Flutter e arquitetura de microsserviços para separar responsabilidades. | Cinco serviços independentes (autenticação, usuários, acadêmico, feed e vagas) e aplicativo organizado por funcionalidade, cada uma com camadas de dados, domínio e apresentação. |
| RNF05 | Segurança | Prever mecanismos de proteção dos dados pessoais, considerando os princípios e as exigências da LGPD (Lei nº 13.709/2018). | Em parte. Ver a seção "Segurança" abaixo. |

### Complementares

| Código | Requisito | Descrição | Situação |
|---|---|---|---|
| RNF06 | Portabilidade | Um único código para várias plataformas, com Flutter. | Implementado. A demonstração rodou no navegador simulando um celular. |
| RNF07 | Interoperabilidade | Cada serviço tem um contrato OpenAPI escrito antes do código. Ele é a fonte única de verdade para o aplicativo e para os serviços. | Implementado |
| RNF08 | Testabilidade | Integração contínua com análise estática e testes automatizados a cada alteração. Os testes de interface usam repositórios simulados e rodam sem servidor. | Implementado |
| RNF09 | Implantação reproduzível | Gateway, serviços e banco de dados em contêineres Docker, orquestrados com Docker Compose e hospedados em máquina virtual na Oracle Cloud. | Implementado |

## Segurança: o que foi implementado e o que está previsto

**Implementado nesta versão:**

- autenticação por tokens JWT, validados por um componente compartilhado entre os serviços, com renovação de token;
- conexões cifradas (TLS) encerradas no gateway (Traefik);
- controle de acesso conforme o tipo de conta e o vínculo do usuário;
- regras de visibilidade dos comunicados validadas no servidor (RN05);
- contas de instituições e empresas em análise até a ativação (RF07);
- CPF usado só para confirmar o vínculo e nunca exibido no perfil (RN06);
- imagens acessadas por URLs pré-assinadas.

**Previsto para versões futuras:**

- criptografia dos dados sensíveis armazenados;
- avaliação da adequação à LGPD. A conformidade integral com a lei não foi avaliada neste trabalho.

## Rastreabilidade: objetivos específicos × requisitos

| Objetivo específico | Requisitos | Situação no artigo |
|---|---|---|
| 1 – Autenticação e validação de contas | RF01, RF06, RF07, RF12, RF15 | Parcial: validação ainda não testada com organizações reais |
| 2 – Perfis e publicação de conteúdos | RF08, RF09, RF10 (RF02 e RF03 não implementados) | Implementada |
| 3 – Segmentação por instituição | RF11, RF12, RF13 | Implementada |
| 4 – Vagas e oportunidades | RF05, RF14 | Implementada |
| 5 – Divulgação de eventos | RF04 (RF03 em parte) | Não implementada (pilar Social) |
