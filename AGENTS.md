Crie uma SPA **100% frontend** em **TypeScript** para **montar queries MySQL manualmente** com **Tagify**, sem qualquer IA/NLP. O foco é um **query builder visual**. Além dos requisitos base abaixo, inclua melhorias de UX e robustez.

### Base técnica
- HTML + TypeScript + Tailwind (CDN), Tagify (CDN), highlight.js (CDN).
- Sem frameworks pesados. ES Modules, organização por camadas (domínio, builder, UI, estado).
- State global com **localStorage** (última query, dark mode, últimos selections).
- `README.md` com instruções claras (abrir `index.html`).

### Catálogo e Tipagem
- `data/schema.json` com 3 schemas (ex.: `erp_a`, `erp_b`, `erp_c`) e 3–4 tabelas cada (`orders`, `customers`, `products`, `payments`), definindo tipo das colunas (`string`, `number`, `date`, `boolean`).
- Em `types.ts`, defina tipos detalhados: `ColumnType`, `ColumnRef`, `WhereOperator`, `JoinType`, `OrderDirection`, `QueryConfig` etc.

### UI/UX
- **Painel de seleção**:
  - **Schemas** (Tagify multisseleção) com opção “Selecionar todos”.
  - **Tabela** (Tagify single) dependente dos schemas. Se **UNION ALL** estiver ativo, só listar tabelas presentes em TODOS os schemas selecionados.
  - **Toggle UNION ALL** (explica que colunas precisam alinhar entre schemas; se faltar, permitir `NULL AS alias`).
- **Colunas (SELECT)**:
  - Tagify com whitelist a partir da tabela. Suportar chips especiais de função: `COUNT(col)`, `SUM(col)`, `AVG(col)`, `MIN(col)`, `MAX(col)` + campo de **alias**.
  - Botão “Adicionar todas (*)”.
- **WHERE**:
  - Repetidor de linhas com: coluna (Tagify), operador (Tagify por tipo de coluna), valor (input/Tagify), combinador (AND/OR) e opcional “Abrir/Fechar grupo” para parênteses.
  - Operadores por tipo:
    - `string`: `=`, `!=`, `LIKE`, `IN`, `IS NULL`, `IS NOT NULL`
    - `number/date`: `=`, `!=`, `>`, `>=`, `<`, `<=`, `BETWEEN`, `IN`, `IS NULL`, `IS NOT NULL`
    - `boolean`: `=`, `IS NULL`, `IS NOT NULL`
- **JOINs**:
  - Add/Remove joins com tipo (`INNER/LEFT/RIGHT`), tabela e condição `A.col = B.col` (Tagify para ambos os lados).
- **GROUP BY / HAVING**:
  - Tagify para group; HAVING com suporte a agregadas (chips de função + operador + valor).
- **ORDER BY**:
  - Tagify com chips `coluna:ASC|DESC`.
- **LIMIT / OFFSET**:
  - Inputs numéricos.
- **Aparência e usabilidade**:
  - **Presets/snippets**: botões rápidos (“Top 100”, “Entre datas”, “Contém texto”, “Agrupar e somar”). Ao clicar, preenchem campos.
  - **Teclas de atalho**: `Ctrl/Cmd + C` para copiar query; `Ctrl/Cmd + K` foca busca de coluna; `Esc` limpa highlights.
  - **Acessibilidade**: aria-labels, foco visível, navegação por teclado, contraste adequado.
  - **Dark mode** com persistência.
  - **Importar/Exportar** catálogo (`schema.json`) e **Exportar Configuração** da query (JSON) para reuso.

### Lógica de geração de SQL
- Função central: `buildSelectQuery(config: QueryConfig): string`
  - Usa helpers: `escapeIdentifier`, `escapeLiteral`, `serializeWhere`, `serializeJoins`, `serializeOrder`, `serializeGroup`, `serializeHaving`.
  - Se `UNION ALL` ativo, monta um SELECT por schema e une:
    ```
    SELECT col1, col2, ... FROM `schema1`.`tabela` ...
    UNION ALL
    SELECT col1, col2, ... FROM `schema2`.`tabela` ...
    ```
  - Garante **colunas idênticas** (ordem/aliases). Se faltar colunas em algum schema, permitir `NULL AS alias` (configurável via UI).
- **Regras de segurança sintática**:
  - Identificadores sempre entre crases (`` `schema`.`table` `` / `` `col` ``).
  - Strings sempre entre aspas simples, com escape de aspas internas.
  - Não executar SQL; apenas gerar texto.

### Estrutura de Pastas
- `index.html`
- `styles.css` (se necessário)
- `data/schema.json`
- `src/types.ts`
- `src/state.ts` (persistência + defaults)
- `src/ui/tagifySetup.ts` (todas as instâncias Tagify + whitelists dinâmicas)
- `src/ui/components.ts` (criação de linhas WHERE, JOIN, HAVING, etc.)
- `src/query/queryBuilder.ts` (build + helpers)
- `src/query/validators.ts` (avisos/erros não bloqueantes)
- `src/main.ts` (bootstrap + eventos + render do preview)
- `README.md`

### Mensagens/Feedback
- Badges de aviso: “Coluna não existe no catálogo”, “Operador incompatível com tipo”, “Tabela ausente em schema X para UNION”.
- Tooltip nos chips (ex.: `LIKE` = “corresponde a padrão, use % para wildcard”).
- Toast discreto “Query copiada!” ao clicar em Copiar.

### Testes manuais (em `tests.md`)
- Caso simples: SELECT de 3 colunas, WHERE `status = 'paid'`, ORDER BY `created_at DESC`, LIMIT 100.
- Agregado: `SUM(total) AS total_sum`, GROUP BY `customer_id`, HAVING `SUM(total) > 1000`.
- UNION ALL: 2 schemas, mesma tabela e colunas, um deles sem `discount` → preencher `NULL AS discount`.
- Operadores por tipo: `BETWEEN` em `date`, `IN` em `string/number`, `IS NULL` em qualquer.

### Aceite
- [ ] Tudo funciona abrindo `index.html`.
- [ ] Tagify presente em todas as entradas com listas.
- [ ] Preview em tempo real e botão “Copiar”.
- [ ] UNION ALL alinha colunas/aliases corretamente.
- [ ] Persistência em localStorage.
- [ ] Acessível e responsivo.
- [ ] TS modular e comentado.

Gere **todos os arquivos** com blocos de código copiáveis.
