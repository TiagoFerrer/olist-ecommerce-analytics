# Project Charter — Olist E-Commerce Relational Modeling & Analytics

## 1. Contexto e Problema de Negócio
O marketplace brasileiro Olist conecta pequenos varejistas a grandes canais de venda online. Para suportar decisões estratégicas das áreas de Operações, Logística, Comercial e Experiência do Cliente (CX), os dados operacionais gerados pelo sistema transacional precisam ser extraídos via API, estruturados em um banco de dados relacional íntegro e consultados analiticamente.

Atualmente, os dados encontram-se fragmentados em múltiplos endpoints da plataforma, sem validação de integridade referencial consolidada nem camada analítica padronizada.

## 2. Objetivos do Projeto
1. **Modelagem Relacional (DER):** Projetar um esquema relacional normalizado no PostgreSQL garantindo integridade referencial, tipagem estrita e performance de leitura via indexação estratégica.
2. **Ingestão via API REST:** Desenvolver um pipeline de dados em Python capaz de consumir endpoints paginados em JSON, aplicar regras de qualidade e carregar os dados de forma idempotente no PostgreSQL.
3. **Auditoria de Qualidade de Dados:** Identificar, documentar e mitigar inconsistências inerentes aos dados brutos (duplicidade de CEPs, pedidos sem itens/pagamentos, divergências de valores).
4. **Análise SQL Avançada:** Construir consultas analíticas para responder a perguntas críticas de negócio envolvendo receita, logística, satisfação do cliente e performance de vendedores.

## 3. Perguntas de Negócio (Escopo Analítico)
1. **Crescimento e Sazonalidade:** Qual a evolução mensal do GMV (Gross Merchandise Value), volume de pedidos e ticket médio, incluindo a variação percentual mês a mês (MoM)?
2. **Performance Logística:** Quais estados apresentam os maiores prazos médios de entrega e as maiores taxas de atraso em relação à data estimada?
3. **Impacto da Logística no CX:** Existe correlação quantitativa entre dias de atraso na entrega e a queda na nota de avaliação (`review_score`) deixada pelo cliente?
4. **Concentração de Vendedores (Pareto):** Qual percentual dos vendedores responde por 80% do faturamento total do marketplace?
5. **Mix de Categorias:** Quais são as 10 categorias de produtos com maior receita e como se comportam suas margens de frete em relação ao preço do produto?
6. **Meios de Pagamento:** Qual a distribuição de pedidos e ticket médio por tipo de pagamento e número de parcelas?
7. **Retenção e Recorrência:** Qual a taxa de recompra de clientes únicos (`customer_unique_id`) ao longo do período analisado?
8. **Tempo de Aprovação:** Quanto tempo leva, em média, entre a criação do pedido e a aprovação do pagamento por meio de pagamento?

## 4. Stack Tecnológica e Ferramentas
- **Banco de Dados:** PostgreSQL 16+
- **Linguagem & ETL:** Python 3.11+ (`fastapi`, `uvicorn`, `requests`, `pandas`, `sqlalchemy`, `psycopg2-binary`)
- **IDE & Versionamento:** Visual Studio Code, Git e GitHub