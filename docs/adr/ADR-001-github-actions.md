# ADR-001 — GitHub Actions como CI/CD

- Status: Aceito
- Data: 2026-12-03

## Contexto

Projeto acadêmico, com repositório público. O trabalho exige integração contínua e evidências de qualidade. Jenkins foi considerado, mas exigiria uma VM ou um servidor local, configuração de túnel/webhook e manutenção extra.

## Decisão

Usar GitHub Actions como plataforma oficial de CI/CD.

## Consequências

- O pipeline fica versionado em `.github/workflows/`.
- Execuções, logs e checks aparecem no GitHub.
- Pull requests podem exigir checks verdes.
- Relatórios de teste e cobertura serão publicados como artefatos.
- O deploy futuro pode usar GitHub Container Registry, Vercel ou outro provedor.
- Jenkins fica como estudo opcional (P2), não como dependência do projeto.

## Alternativas consideradas

- Jenkins local: exigiria túnel ou polling e máquina ligada.
- Jenkins em VM: exigiria conta em nuvem e manutenção de servidor.
- GitHub Actions: integração nativa, menor custo operacional e melhor visibilidade.
