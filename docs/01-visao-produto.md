# Visão do Produto

## Problema

Necessidade de um local para agregar links a serem compartilhados de uma vez só, como em bios de redes sociais.

## Solução

Um agregador de links com perfil público. O usuário cria uma conta, escolhe um slug único e mantém uma página responsiva com seus links organizados. Cada link pode ser criado, editado, reordenado, ativado ou desativado. A página pública registra cliques para dar visibilidade ao proprietário.

## Público-alvo

- Estudantes que querem reunir portfólio, projetos e redes sociais.
- Profissionais que precisam de um cartão digital.
- Criadores de conteúdo que divulgam múltiplos canais.

## Personas

### Ana — estudante

Precisa reunir trabalhos acadêmicos, GitHub e LinkedIn em um único endereço para enviar em processos seletivos.

### Carlos — profissional

Quer substituir o envio de vários links soltos por uma página simples, com seus contatos e projetos principais.

## Objetivos

1. Permitir que o usuário crie e mantenha um perfil público com slug único.
2. Gerenciar links com título, URL, ordem e status.
3. Registrar cliques nos links públicos.

## Escopo do MVP

- Cadastro e login com email/senha.
- Perfil público com slug único, nome e bio curta.
- CRUD de links com ordenação e ativo/inativo.
- Página pública responsiva.
- Registro de cliques por link.
- Testes unitários, de integração, BDD e um fluxo E2E.
- Pipeline de CI/CD com GitHub Actions.

## Fora do escopo

- Upload de avatar, temas e customização visual.
- Login social, recuperação de senha e verificação de email.
- Analytics avançado, QR code e agendamento de links.
- Domínio próprio e deploy público nesta etapa.
- Aplicativo mobile.

## Métricas de sucesso

- Fluxo completo funcionando localmente: cadastro, login, criação de link, acesso ao perfil público e clique.
- Pipeline do GitHub Actions verde.
- Cobertura de testes reportada e justificada.
- Documentação suficiente para outra pessoa executar o projeto.
