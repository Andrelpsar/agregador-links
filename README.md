# Agregador de Links

Agregador de links, desenvolvido como projeto acadêmico das disciplinas de Programação Orientada a Objetos, Banco de Dados e Tópicos Especiais em Programação — IFPI.

## Objetivo

Permitir que um usuário cadastre uma conta, crie um perfil público com um slug único e organize seus links em uma página responsiva. O projeto aplica Arquitetura Limpa, SOLID, Design Patterns, BDD, testes automatizados e CI/CD.

## Escopo do MVP

- Cadastro e login com email/senha
- Perfil público com slug único
- CRUD e ordenação de links
- Página pública responsiva
- Contador de cliques por link
- Testes unitários, de integração, BDD e E2E
- Pipeline de CI/CD com GitHub Actions

## Stack

| Camada       | Tecnologia                                             |
| ------------ | ------------------------------------------------------ |
| Frontend     | Next.js (JavaScript), ESLint, Prettier                 |
| Backend      | Java 21, Spring Boot 3.5.x, Maven Wrapper              |
| Banco        | PostgreSQL, Flyway                                     |
| Testes       | JUnit 5, Mockito, Testcontainers, Cucumber, Playwright |
| CI/CD        | GitHub Actions                                         |
| Documentação | Markdown, Mermaid, OpenAPI                             |

## Arquitetura

Backend modular com deploy único, seguindo a regra de dependências da Arquitetura Limpa:

- `domain`: entidades, value objects e interfaces de repositório
- `application`: casos de uso e portas
- `infrastructure`: JPA, segurança e Flyway
- `web`: controllers REST
- `bootstrap`: aplicação Spring Boot

## Status

Em planejamento. As funcionalidades serão implementadas em sprints e rastreadas no GitHub Projects.

## Documentação

A documentação fica em [`docs/`](docs/). Decisões de arquitetura ficam em [`docs/adr/`](docs/adr/).

## Como executar

Em construção. As instruções serão adicionadas quando o backend e o frontend forem criados.

## Licença

A definir.
