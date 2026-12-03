# Requisitos e Backlog Inicial

## Épicos

| ID  | Épico                       | Objetivo                                             |
| --- | --------------------------- | ---------------------------------------------------- |
| E1  | Conta e autenticação        | Cadastro, login, logout e proteção do painel         |
| E2  | Perfil público              | Nome, bio e slug único                               |
| E3  | Gestão de links             | Criar, editar, excluir, reordenar e ativar/desativar |
| E4  | Página pública e cliques    | Exibir perfil, redirecionar e contar cliques         |
| E5  | Qualidade e CI/CD           | Testes, cobertura, análise e pipeline                |
| E6  | Documentação e apresentação | Relatório, slides e evidências                       |

## Histórias de usuário

| ID    | Épico | História                        | Prioridade | Estimativa |
| ----- | ----- | ------------------------------- | ---------- | ---------- |
| US-01 | E1    | Cadastro de usuário             | P0         | 3          |
| US-02 | E1    | Login e logout                  | P0         | 3          |
| US-03 | E2    | Editar perfil público           | P0         | 2          |
| US-04 | E3    | Acessar painel de links         | P0         | 2          |
| US-05 | E3    | Criar link                      | P0         | 3          |
| US-06 | E3    | Editar link                     | P0         | 2          |
| US-07 | E3    | Excluir link                    | P0         | 2          |
| US-08 | E3    | Reordenar links                 | P0         | 2          |
| US-09 | E3    | Ativar ou desativar link        | P0         | 1          |
| US-10 | E4    | Visualizar página pública       | P0         | 2          |
| US-11 | E4    | Registrar clique e redirecionar | P0         | 3          |
| US-12 | E4    | Ver total de cliques no painel  | P1         | 2          |

As estimativas são provisórias e serão ajustadas depois do Sprint 0.

## Critérios de aceite

### US-01 — Cadastro de usuário

- Visitante informa nome, email, senha e slug.
- Email deve ser válido e único.
- Senha deve ter no mínimo 8 caracteres.
- Slug deve ter 3 a 30 caracteres, letras minúsculas, números e hífen, e ser único.
- Conta e perfil devem ser criados na mesma transação.
- Senha deve ser armazenada com hash.
- Email ou slug duplicado não pode criar conta.
- Erros devem ser claros e exibidos no formulário.

### US-02 — Login e logout

- Login com email e senha válidos cria uma sessão autenticada.
- Credenciais inválidas retornam erro genérico, sem revelar qual campo está errado.
- Logout encerra a sessão.
- Rotas do painel exigem autenticação.
- A sessão persiste durante a navegação normal.

### US-03 — Editar perfil público

- Usuário autenticado pode editar nome e bio.
- Nome deve ter 2 a 80 caracteres.
- Bio deve ter no máximo 160 caracteres.
- Slug é imutável no MVP.
- Apenas o dono do perfil pode editar.
- Alterações refletem na página pública.

### US-04 — Acessar painel de links

- Painel lista apenas os links do usuário autenticado.
- Estado vazio deve orientar a criação do primeiro link.
- Painel oferece ações de criar, editar, excluir, reordenar e ativar/desativar.
- Painel tem link para a página pública.
- Usuário não autenticado é redirecionado para o login.

### US-05 — Criar link

- Usuário autenticado informa título e URL.
- Título deve ter 1 a 60 caracteres.
- URL deve começar com `http://` ou `https://`.
- Link novo entra no final da ordem e fica ativo por padrão.
- Link ativo aparece na página pública.
- Erros de validação são exibidos no formulário.

### US-06 — Editar link

- Usuário autenticado pode editar título e URL do próprio link.
- Validações de título e URL são as mesmas da criação.
- Apenas o dono pode editar.
- Página pública reflete a alteração.

### US-07 — Excluir link

- Usuário autenticado pode excluir o próprio link.
- Exclusão exige confirmação.
- Link removido deixa de aparecer na página pública.
- Cliques associados ao link são removidos em cascata no MVP.

### US-08 — Reordenar links

- Usuário autenticado pode alterar a ordem dos próprios links.
- Ordem é persistida no banco.
- Operação deve ser transacional.
- Página pública exibe os links na nova ordem.

### US-09 — Ativar ou desativar link

- Usuário autenticado pode alternar o status do próprio link.
- Link inativo não aparece na página pública.
- Acesso direto ao redirecionamento de link inativo retorna 404 ou 410.
- Status é persistido.

### US-10 — Visualizar página pública

- Visitante acessa `/{slug}` sem autenticação.
- Página exibe nome, bio e links ativos na ordem definida.
- Slug inexistente retorna 404.
- Página é responsiva.
- Links inativos não aparecem.

### US-11 — Registrar clique e redirecionar

- Visitante acessa `/r/{linkId}`.
- Link ativo redireciona com HTTP 302 para a URL cadastrada.
- Clique é registrado com `link_id` e data/hora.
- Link inativo ou inexistente retorna 404 ou 410.
- Não armazenar IP nem user-agent no MVP.

### US-12 — Ver total de cliques no painel

- Painel mostra o total de cliques por link.
- Apenas o dono vê os números.
- Links sem cliques exibem zero.
- Totais são calculados a partir dos cliques registrados.

## Requisitos não funcionais

- **Segurança:** hash de senha, validação de entrada, rotas protegidas, CORS restrito e segredos fora do repositório.
- **Desempenho:** página pública responsiva e consultas com índices adequados.
- **Usabilidade:** interface em português, responsiva e com mensagens de erro claras.
- **Manutenibilidade:** Arquitetura Limpa, SOLID, testes automatizados e documentação.
- **Dados:** PostgreSQL, migrações com Flyway, constraints e transações.
- **Qualidade:** pipeline verde, análise estática e cobertura reportada.

## Tarefas do Sprint 0

| ID   | Tarefa                                                | Tipo     |
| ---- | ----------------------------------------------------- | -------- |
| T-01 | Criar estrutura multi-módulo Maven                    | Infra    |
| T-02 | Configurar PostgreSQL com Docker Compose              | Infra/BD |
| T-03 | Configurar Flyway e schema v1                         | BD       |
| T-04 | Criar esqueleto Spring Boot com health check          | Backend  |
| T-05 | Criar esqueleto Next.js com ESLint e Prettier         | Frontend |
| T-06 | Criar workflow inicial do GitHub Actions              | CI       |
| T-07 | Criar ER e diagrama de classes UML v1                 | BD/POO   |
| T-08 | Registrar ADR-002 da arquitetura modular              | Docs     |
| T-09 | Criar templates de issue e pull request               | Docs     |
| T-10 | Configurar branch protection após o primeiro workflow | Infra    |

## Definition of Ready

Uma história está pronta para entrar em sprint quando tem:

- descrição no formato “Como… quero… para…”;
- critérios de aceite claros;
- cenários Gherkin de caminho feliz e triste;
- dependências identificadas;
- estimativa;
- esboço de interface, quando aplicável.

## Definition of Done

Uma história está concluída quando:

- código implementado e revisado;
- testes unitários, de integração e BDD passando;
- E2E do fluxo crítico passando, quando aplicável;
- cobertura não regrediu;
- lint e análise estática passando;
- documentação atualizada;
- nenhum segredo no repositório;
- deploy local validado;
- issue movida para Done.

## Observações

- Os cenários Gherkin detalhados serão registrados em `docs/05-bdd.md` antes da implementação de cada história.
