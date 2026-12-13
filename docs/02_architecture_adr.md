# Architecture Decision Records (ADR)

## ADR-001: Simulação de Fonte Transacional via FastAPI Paginado
- **Status:** Aceito
- **Contexto:** O dataset público da Olist é distribuído em arquivos CSV estáticos, mas ambientes reais de engenharia e análise de dados exigem ingestão via APIs REST paginadas com autenticação e controle de falhas.
- **Decisão:** Implementar um microserviço local em **FastAPI** expondo os recursos da Olist em endpoints REST paginados (`GET /api/v1/{resource}?page=1&size=1000`) protegidos por `X-API-Key`.
- **Consequências:** Permite testar paginação dinâmica, tratamento de erros HTTP, retries com backoff exponencial e desacoplamento entre fonte e destino.

## ADR-002: PostgreSQL como Banco Relacional e Analítico
- **Status:** Aceito
- **Contexto:** Necessidade de validar modelagem entidade-relacionamento (DER), constraints de integridade (PK, FK, CHECK) e consultas analíticas complexas com CTEs e Window Functions.
- **Decisão:** Utilizar **PostgreSQL** organizado em schemas distintos: `olist` (tabelas base normalizadas) e `analytics` (views analíticas consolidadas).
- **Consequências:** Garante rigor na modelagem relacional e permite análise de planos de execução (`EXPLAIN ANALYZE`) e criação de índices.

## ADR-003: Convenção de Nomenclatura no Plural e Snake Case
- **Status:** Aceito
- **Contexto:** Padronização de objetos de banco de dados para facilitar leitura e manutenção.
- **Decisão:** Todas as tabelas relacionais serão nomeadas no **plural** e em `snake_case` (ex.: `customers`, `orders`, `order_items`), mantendo nomes de colunas descritivos e chaves explícitas.

## ADR-004: Tratamento da Tabela de Geolocalização (`geolocations`)
- **Status:** Aceito
- **Contexto:** No dataset original da Olist, um mesmo `geolocation_zip_code_prefix` possui múltiplas coordenadas (`lat`/`lng`), impedindo seu uso direto como chave primária referenciada por `customers` e `sellers`.
- **Decisão:** Durante a etapa de transformação (`transform.py`), agregar `geolocations` por `zip_code_prefix` calculando a mediana/média das coordenadas e padronizando cidade/estado, tornando `zip_code_prefix` uma `PRIMARY KEY` válida e íntegra.