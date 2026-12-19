# FIAP X — frontend

Interface web do [FIAP X](https://github.com/arodri19/soat-fiap-hackathon): cadastro e login, envio de vários vídeos com progresso, status atualizado automaticamente, download do zip e uma página com atalhos para a infraestrutura.

| | |
|---|---|
| Stack | Vue 3.5 + Vuetify 3 + TypeScript, Vite 7, Pinia, Vue Router, Axios |
| Testes | Vitest + Vue Test Utils + MSW (API simulada) |
| Imagem | nginx não-root servindo a SPA, cerca de 53 MB |
| Acesso | http://localhost:8080, pelo gateway (mesma origem da API) |
| Repositório principal | [soat-fiap-hackathon](https://github.com/arodri19/soat-fiap-hackathon): serviços, infraestrutura, contratos e documentação |

## Telas

| Rota | Tela |
|---|---|
| `/login`, `/cadastro` | Entrar e criar conta. As regras de senha são as mesmas do backend, com indicador de força |
| `/videos` | Envio (arrastar e soltar ou seleção múltipla), cards por status que também servem de filtro, tabela paginada, download e mensagem de erro |
| `/infraestrutura` | Links para Grafana, RabbitMQ, Mailpit, MinIO e Prometheus |

Tema claro e escuro (a escolha fica salva) e layout responsivo.

## Sessão (login e senha)

- O **access token fica só em memória** (store Pinia), nunca no `localStorage`.
- O **refresh token** fica no cookie `HttpOnly; SameSite=Strict`, definido pelo auth-service. Como o front e a API estão na mesma origem (`/api` via gateway), o cookie funciona sem CORS.
- Ao abrir ou recarregar a página, o guard do router renova a sessão pelo cookie antes de mostrar as rotas protegidas.
- O interceptor do Axios responde a um `401` renovando a sessão **uma única vez** e repetindo a requisição. Chamadas simultâneas esperam a mesma renovação (*single-flight*). Se não der para renovar, o usuário volta para o login com `?redirect=`.

## Status em tempo real

A lista é atualizada a cada 3 s **só enquanto há vídeo na fila ou processando** e só com a aba visível. Quando um vídeo termina ou falha, aparece um aviso.

## Rodar

```bash
# sistema completo (usa a imagem publicada deste repositório)
git clone https://github.com/arodri19/soat-fiap-hackathon.git && cd soat-fiap-hackathon && make up   # http://localhost:8080

# desenvolvimento com hot reload, com o sistema acima no ar
npm ci && npm run dev            # http://localhost:5173 (proxy de /api → gateway)

# desenvolvimento sem backend: API simulada no navegador (MSW)
npm run dev:mock
```

No modo simulado, o processamento leva alguns segundos. Arquivos com "erro" ou "corrompido" no nome terminam em erro.

## Testes e qualidade

```bash
npm run test:cov    # stores, interceptors, fila de upload, validações e componentes (gate de 80%)
npm run lint && npm run typecheck
```

## CI/CD e branches

- **Branches:** `main` ⇒ `homologacao` ⇒ `feat/*`. `main` e `homologacao` são protegidas: só recebem código por PR com o check `ci-ok` aprovado, sem push direto nem force push.
- **CI:** lint, typecheck, testes com cobertura, build e auditoria. Depois, o **E2E do sistema** sobe a stack do repositório principal com a imagem deste commit.
- **CD:** cada merge publica `ghcr.io/arodri19/soat-fiap-hackathon-frontend` (amd64 e arm64) com a tag `:homolog` ou `:latest`, conforme a branch. O compose do repositório principal usa a `:latest`.

Os contratos da API ficam no repositório principal, em [contracts/openapi](https://github.com/arodri19/soat-fiap-hackathon/tree/main/contracts/openapi). Se um deles mudar, atualize `src/api/types.ts`.

## Configuração em runtime

O container gera o `/config.js` a partir das variáveis de ambiente (`docker/40-config.sh`), então a mesma imagem serve qualquer ambiente:

| Variável | Padrão | Descrição |
|---|---|---|
| `API_BASE_URL` | `/api` | Base da API |
| `USE_MOCK` | `false` | `true` liga a API simulada (MSW) |
| `POLL_INTERVAL_MS` | `3000` | Intervalo de atualização |
| `MAX_UPLOAD_MB` | `500` | Limite validado no navegador |
| `GRAFANA_URL`, `RABBITMQ_URL`, `MAILPIT_URL`, `MINIO_URL`, `PROMETHEUS_URL` | vazio | Links da página de infraestrutura |
