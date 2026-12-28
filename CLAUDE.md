# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Monorepo de uma plataforma de cicloturismo: `frontend/` (React 19 + TypeScript + Vite + Tailwind 4) e `backend/` (Java 21 + Spring Boot 4 + PostgreSQL). Cada parte tem a sua CI e o seu deploy. Código, comentários, mensagens de erro e commits são em **português**.

## Comandos

### Frontend (em `frontend/`, Node 22+)

```bash
npm run dev                                  # http://localhost:5173
npm run check                                # tipos + lint + formatação + testes; rode antes de concluir
npm run build                                # a CI também roda, além do check
npm run format                               # Prettier (ordena imports e classes Tailwind)
npx vitest run src/lib/api.test.ts           # um arquivo de teste
npx vitest run src/lib/api.test.ts -t "nome" # um teste pelo nome
```

O lint reprova também com avisos (`--deny-warnings`).

### Backend (em `backend/`, JDK 21 e Docker aberto)

```bash
./mvnw spring-boot:run                       # http://localhost:8080, Swagger em /docs
./mvnw test                                  # Testcontainers: precisa do Docker
./mvnw -B verify                             # o que a CI roda
./mvnw test -Dtest=SaidaTest                 # uma classe
./mvnw test -Dtest='SaidaTest*#nasceComoRascunho'  # um método; o * inclui as classes @Nested
./mvnw test -Dtest=ArquiteturaTest           # só as regras de arquitetura (sem Docker)
```

- Sem o `*`, um método dentro de `@Nested` roda 0 testes e ainda assim termina em `BUILD SUCCESS`: confira o `Tests run`.
- O `mvnw` usa o `JAVA_HOME`, não o `java` do `PATH`. Se ele apontar para outra versão, defina-o para o JDK 21 só no comando.
- O Postgres do `compose.yaml` sobe sozinho com a aplicação. Porta 8080 ocupada: use `PORT=8081` e ajuste o `VITE_API_URL`.
- `APP_ADMIN_EMAIL` e `APP_ADMIN_SENHA` (12+ caracteres) criam o primeiro administrador, só enquanto não houver nenhum.

## Backend: arquitetura

Pacotes por módulo em `br.com.fbcicloturismo`: `expedicao` (roteiros e saídas), `autenticacao`, `institucional` (página Sobre) e `compartilhado`. Cada módulo tem as camadas `api` → `aplicacao` → `dominio`, com `infraestrutura` para os repositórios. O `ArquiteturaTest` (ArchUnit) derruba o build quando uma destas regras é quebrada:

- Controllers não acessam repositórios: passam por um `@Service` de `aplicacao`.
- `dominio` não depende do Spring, só do JPA.
- Um módulo não usa outro. O que é comum vai para `compartilhado`, que não conhece os módulos. Quando ele precisa de algo de um módulo, declara a interface e o módulo implementa (ex.: `ContasAtivas`).
- `LocalDate.now()` e `Instant.now()` sem argumento são proibidos: use o `Clock` injetado.
- Sem injeção em campo, `System.out` ou `java.util.logging`.

Fluxo típico: o `*Request` (validado) vira um record `Dados*` do domínio, o caso de uso chama métodos da entidade, que contém as regras, e devolve um `*Visao`. Entidades não saem pela API.

**Roteiro × Saída:** o roteiro é o produto (percurso, fotos, altimetria); a saída é cada edição vendável (datas, vagas, preço, opcionais). Só `SituacaoSaida` (rascunho, publicada, cancelada) é gravada; `StatusSaida` (aberta, esgotada, em andamento...) é calculado por `Saida.status(hoje)`. A saída usa `@Version` para concorrência otimista.

**Erros:** lance as exceções de `compartilhado/dominio`; `TratadorDeErros` as converte em Problem Details: validação 400, `NaoAutenticadoException` 401, `RecursoNaoEncontradoException` 404, conflito de versão 409, `RegraDeNegocioException` 422.

**Segurança** (`SegurancaConfig`): API stateless com JWT. `/api/adm/**` exige o papel ADM; um endpoint público novo precisa ser liberado ali, senão exige login. A API aceita os tokens próprios (HMAC) e, com `APP_KEYCLOAK_EMISSOR`, os do Keycloak; o claim `iss` decide quem confere. O login próprio deve ser removido no futuro (`docs/keycloak.md`).

**Banco:** o Hibernate só valida o esquema (`ddl-auto: validate`). Toda mudança de mapeamento pede uma migration Flyway nova em `db/migration`.

**Testes:** os de persistência e de API importam `TestcontainersConfiguration` (Postgres real). `RelogioFixo` fixa "hoje" em 2026-11-20: com `@Import` nos `@DataJpaTest`, com `@TestBean` nos `@SpringBootTest`.

## Frontend: arquitetura

Dependências só descem: `app/` → `pages/` → `features/` → compartilhado (`components`, `hooks`, `lib`, `utils`, `config`, `constants`). O lint (`no-restricted-imports`) confere:

- Importe um domínio só pelo `index.ts` dele (`@/features/roteiros`), nunca por um arquivo interno. Dentro do próprio domínio, use caminhos relativos.
- Uma página não importa arquivos de outra, e o compartilhado não conhece domínios nem páginas.
- `features/adm` pode usar `features/roteiros` e `features/institucional`, nunca o contrário.

Pontos que atravessam vários arquivos:

- **Com ou sem API:** sem `VITE_API_URL` (e sempre nos testes), o site público usa os dados de exemplo de `features/*/data`. Com ela, `adaptadorRoteiro.ts` converte o formato da API para o das telas. Mudou o contrato público da API, ajuste o adaptador; o do painel fica em `features/adm/types.ts`.
- **Busca de dados:** `useRecurso` devolve `carregando | erro | pronto` e cancela a requisição anterior; as chamadas passam por `requisitar`, de `lib/api.ts`, que lança `ErroApi` com o `detail` do Problem Details.
- **Sessão do ADM:** `ProvedorSessaoAdm` escolhe entre o login próprio e o Keycloak (`VITE_KEYCLOAK_URL`). As telas usam só `useSessaoAdm` e `useApiAdm`, sem saber qual está ativo.
- **Área do cliente:** ainda não tem login; `useClienteLogado` devolve sempre `false` e é o ponto onde ele vai entrar.

Convenções:

- Conversões, validações e cálculos ficam em funções puras em `utils/`, não no componente (veja `FormularioRoteiro` e `utils/formularioRoteiro.ts`).
- Cores e fontes só pelos tokens do `@theme` em `styles/global.css`, nunca hexadecimal no componente. Há também variantes pela altura da janela (`baixa`, `mini`, `curta`).
- Junte classes com `cn()`. Quem usa um componente só acrescenta margem e largura; para mudar o visual, use ou crie uma variante.
- Caminhos vêm de `constants/rotas.ts`; dados da empresa e menu, de `config/`.
- Testes ficam ao lado do arquivo e rodam em Node; os que desenham na tela começam com `// @vitest-environment jsdom`. Dados válidos vêm de `src/test/fabricas.ts`.

Página nova: `pages/X/X.tsx` com `index.ts` (`export { X as default } from './X'`), caminho em `constants/rotas.ts`, rota em `app/Rotas.tsx`, caso em `app/Rotas.test.tsx` e, se for do menu, `config/navegacao.ts`.

## Git e deploy

- Branches `feature-*` saem da `develop` e voltam por Pull Request; a `main` só recebe a `develop`.
- Commits com prefixo: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`.
- Cada merge na `main` publica o site (Vercel) e a API (Render, com banco no Supabase). Detalhes e variáveis em `docs/deploy.md`.
