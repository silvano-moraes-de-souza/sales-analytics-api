<p align="center">
  <img src="docs/assets/banner.svg" alt="Sales Analytics API" width="100%">
</p>

<p align="center">
  <a href="https://github.com/silvano-moraes-de-souza/sales-analytics-api/actions/workflows/ci.yml"><img src="https://github.com/silvano-moraes-de-souza/sales-analytics-api/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-2a78d6" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/FastAPI-OpenAPI%203.1-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/DuckDB-1.5-fff000?logo=duckdb&logoColor=black" alt="DuckDB">
  <img src="https://img.shields.io/badge/license-MIT-52514e" alt="MIT">
  <a href="https://github.com/silvano-moraes-de-souza/30-days-data-eng"><img src="https://img.shields.io/badge/30%20dias-dia%2006-0b0b0b" alt="30 Dias de Dados e Engenharia de Software"></a>
</p>

> Uma API REST somente leitura sobre o lakehouse do dia 04: vendas diárias, resumos, categorias principais e consulta de pedidos, servida por FastAPI e DuckDB direto do Parquet. Respostas tipadas, paginação keyset, erros como problem details, requisições condicionais e latência medida sob carga.

<table>
<tr>
<td align="center"><b>0 centavos de diferença</b><br/>faturamento da API contra a origem,<br/>verificado em toda execução de teste</td>
<td align="center"><b>24x</b><br/>resumo a partir de gold em 3,7 ms contra<br/>a partir de 1M de pedidos silver em 86 ms</td>
<td align="center"><b>3.763 req/s</b><br/>revalidação por ETag (304),<br/>p50 de 1,9 ms</td>
<td align="center"><b>1,7 ms</b><br/>custo de um parâmetro bound<br/>no cliente Python do DuckDB</td>
</tr>
</table>

<sub>Todos os números vêm de <a href="bench/run.py">bench/run.py</a> e de <a href="results/">results/</a>.</sub>

**Conteúdo:** [Problema](#problema) · [Endpoints](#endpoints) · [Quickstart](#quickstart) · [Resultados](#resultados) · [Como funciona](#como-funciona) · [Decisões de engenharia](#decisoes-de-engenharia) · [Testes](#testes) · [Limitações](#limitacoes)

## Problema

Uma camada gold que ninguém consegue consultar é uma pasta de arquivos. Dashboards, outros serviços e pessoas precisam dela atrás de um contrato estável: campos e tipos conhecidos, erros previsíveis, páginas que não ficam mais lentas conforme os dados crescem, e respostas que batem com a origem.

Esta API coloca esse contrato na frente do [mini-lakehouse](https://github.com/silvano-moraes-de-souza/mini-lakehouse) construído no dia 04, sem copiar os dados para um banco antes.

## Endpoints

| Método e caminho | Retorna | Lê |
|---|---|---|
| `GET /v1/sales/daily?start&end&channel&limit&cursor` | pedidos e faturamento por dia e canal, paginado | gold |
| `GET /v1/sales/summary?start&end&group_by=channel\|month` | totais de um período | gold |
| `GET /v1/categories/top?month&limit` | categorias ordenadas por faturamento | gold |
| `GET /v1/customers/{id}/orders?limit&cursor` | pedidos de um cliente, mais recentes primeiro, paginado | silver |
| `GET /v1/orders/{id}` | um pedido com seus itens | silver |
| `GET /health` | status, versão dos dados, contagens de linhas | gold |

Dinheiro em centavos inteiros. Timestamps em UTC. Dias de negócio em UTC-3. Documentação interativa em `/docs`, o contrato em `/openapi.json`.

```mermaid
flowchart LR
    C[client] -->|HTTP| M[ETag check<br/>304 without a query]
    M --> V[validation<br/>types, ranges, cursor]
    V --> Q[queries<br/>typed literals + bound text]
    Q --> D[(DuckDB<br/>one cursor per request)]
    D --> G[gold tables<br/>in memory]
    D --> S[silver Parquet<br/>partitioned by month]
    V -. bad input .-> P[problem+json<br/>400 / 404 / 422]
```

## Quickstart

```bash
git clone https://github.com/silvano-moraes-de-souza/sales-analytics-api
cd sales-analytics-api
docker compose up --build     # constrói um lakehouse pequeno, serve em localhost:8000
curl "localhost:8000/v1/sales/summary?start=2025-01-01&end=2025-12-31&group_by=month"
```

Sem Docker:

```bash
uv sync
uv run pytest                                  # 20 testes
uv run sales-api seed --scale 0.1 --lake lake  # lakehouse pelo pipeline do dia 04
uv run sales-api serve --lake lake             # http://127.0.0.1:8000/docs
uv run python -m bench.run                     # reconstrói results/ e os gráficos
```

## Resultados

Medido em um laptop (Intel Tiger Lake de 11ª geração, 6 núcleos, 24 GB de RAM, Windows 11) com um lakehouse ShopFlow na escala 10: 1.000.000 de pedidos ao longo de 731 dias, 2.193 linhas em `daily_sales`. A API roda num único processo uvicorn; o gerador de carga roda na mesma máquina com uma thread e uma conexão keep-alive por cliente, 8 segundos por caso. Cada JSON em [`results/`](results/) registra a máquina e o commit.

### Latência e throughput sobre HTTP

| Endpoint | 1 cliente: p50 / p95 | 8 clientes: p50 / p95 / p99 | Requisições por segundo (1 / 8 / 32 clientes) |
|---|---:|---:|---:|
| Resumo por mês (gold) | 4,6 / 7,2 ms | 15,4 / 24,5 / 36,0 ms | 198 / 489 / 465 |
| Página de vendas diárias (gold) | 4,2 / 7,6 ms | 14,9 / 32,1 / 53,7 ms | 190 / 473 / 554 |
| Categorias principais (gold) | 3,0 / 6,4 ms | 11,6 / 16,0 / 19,4 ms | 285 / 661 / 667 |
| Pedidos de um cliente (silver) | 20,3 / 26,1 ms | 92,1 / 169 / 205 ms | 45 / 81 / 78 |
| Detalhe de pedido (silver) | 30,2 / 40,1 ms | 130 / 198 / 249 ms | 31 / 60 / 63 |
| Resumo revalidado com ETag (304) | | 1,9 / 3,4 / 4,9 ms | 3.763 com 8 clientes |

![Latência por endpoint](docs/assets/latency_by_endpoint.png)

![Throughput por concorrência](docs/assets/throughput_by_concurrency.png)

Duas coisas se destacam. O throughput para de crescer depois de 8 clientes: um processo Python é o teto, e mais clientes só enfileiram. E os endpoints silver são 4 a 10 vezes mais lentos que os gold com um cliente, porque encontrar um cliente ou um pedido no Parquet significa varrer: não há índice. Esses dois endpoints são o que o dia 07 coloca um cache na frente.

### O que a camada gold economiza

O resumo mensal de 2025, mesma resposta dos dois jeitos (assertado), em processo.

| Origem | Linhas lidas | Mediana |
|---|---:|---:|
| Gold `daily_sales`, carregada em memória | 2.193 | 3,7 ms |
| Pedidos silver, agregados a cada chamada | 1.000.000 | 86,4 ms |

### O que um parâmetro bound custa

Em processo, mediana de 300 execuções.

| Consulta | Mediana |
|---|---:|
| `SELECT 1` | 0,19 ms |
| `SELECT ?` com um parâmetro bound | 1,88 ms |
| Resumo com literais tipados | 2,35 ms |
| Resumo com dois parâmetros bound | 5,67 ms |

Um parâmetro bound adiciona cerca de 1,7 ms no cliente Python do DuckDB, mais do que a própria consulta numa tabela pequena. Preparar um statement uma vez e executá-lo com parâmetros não está disponível a partir do Python (`EXECUTE` não aceita valores bound). Então datas e inteiros são renderizados como literais tipados e só texto livre é bound.

### O gerador de carga importou

A primeira versão do benchmark dirigia a API com `httpx.AsyncClient` a partir do processo do benchmark. Ela reportava uma fração do throughput mostrado aqui, e um 304 que não roda consulta saía mais lento que uma consulta real, o que não fazia sentido. Chamar o servidor com uma conexão `http.client` simples mostrou que o cliente era o gargalo. Os números acima usam uma thread e uma conexão crua por cliente; aquela execução anterior foi descartada.

## Como funciona

### Uma conexão, um cursor por requisição

[`store.py`](src/sales_analytics_api/store.py) abre o DuckDB uma vez. As duas tabelas gold são pequenas e são carregadas em memória na inicialização; a silver fica em disco como Parquet atrás de views. Cada requisição pega seu próprio cursor da conexão compartilhada, que é como o DuckDB deve ser usado a partir de várias threads.

Configurações não se propagam para os cursores. O fuso foi definido primeiro só na conexão principal, então as requisições caíam para o fuso da máquina e um pedido perto da meia-noite mudou de dia. Um teste que compara o resumo gold com o mesmo resumo computado da silver capturou isso. A configuração agora é `SET GLOBAL`.

### Paginação keyset com cursores opacos

Uma página retorna `next_cursor`, a chave de ordenação da sua última linha codificada em base64. A próxima requisição retoma logo depois dessa chave, então a página 500 custa o mesmo que a página 1. Um teste percorre todas as páginas de uma listagem e verifica que as linhas são exatamente o resultado sem paginação: nada repetido, nada pulado.

### Valores em SQL

Texto livre vindo de uma requisição (um nome de canal) é sempre um parâmetro bound. Inteiros, datas e timestamps são renderizados como literais tipados por uma pequena função que recusa qualquer coisa que não seja `int`, `date` ou `datetime`. Valores dentro de um cursor fornecido pelo cliente são parseados para esses tipos primeiro; se isso falhar a resposta é 400. Nenhum texto de requisição é concatenado em SQL, e os testes enviam filtros e cursores hostis para provar isso.

O motivo está nos resultados: fazer bind de um parâmetro custa mais que a consulta.

### Erros e requisições condicionais

Todo erro é `application/problem+json` (RFC 9457) com `title`, `status` e, para erros de validação, os campos ofensores. Os dados só mudam quando a camada gold é reconstruída, então cada `GET /v1/...` carrega um ETag derivado da versão dos dados e da URL. Um cliente que o envia de volta recebe `304 Not Modified` antes de qualquer consulta rodar.

## Decisões de engenharia

| Decisão | Alternativa | Motivo |
|---|---|---|
| DuckDB lendo Parquet no lugar | Carregar a camada gold no PostgreSQL | Nenhuma segunda cópia para manter sincronizada; o lakehouse continua a fonte única. O custo são lookups pontuais lentos na silver, medidos acima. |
| Gold em memória, silver em disco | Tudo como views Parquet | Gold tem 2.193 linhas; memória deixa esses endpoints em poucos milissegundos. Silver tem um milhão de linhas e fica em disco. |
| Literais tipados para ints e datas, parâmetros bound para texto | Bind de tudo | Resumo 2,4x mais rápido (2,35 contra 5,67 ms). Seguro porque só valores já parseados para `int`, `date` ou `datetime` são renderizados, e os testes atacam isso. |
| Cursores keyset, opacos para o cliente | `page` e `OFFSET` | Custo constante por página (o dia 05 mediu OFFSET 5.141x mais lento na metade de um milhão de linhas), e o cliente não pode depender do formato do cursor. |
| `SET GLOBAL TimeZone = 'UTC'` | Configuração de sessão | Cursores não herdam configurações de sessão; um fuso errado move pedidos silenciosamente entre dias. |
| Centavos inteiros em tudo | Floats ou decimais como números JSON | Sem arredondamento. A camada gold do dia 04 foi corrigida para guardar BIGINT em vez de double quando este projeto encontrou isso. |
| ETag de versão dos dados + URL | Sem headers de cache | Os dados só mudam quando gold é reconstruída, então revalidar é seguro e custa 1,9 ms em vez de uma consulta. |
| `application/problem+json` para todo erro | Corpos de erro padrão do FastAPI | Um formato de erro para os clientes tratarem, com detalhe por campo nos erros de validação. |


## Testes

20 testes em Python 3.11, 3.12 e 3.13 no CI, mais um job Docker Compose que sobe o container e chama a API.

| O quê | Verificado por |
|---|---|
| Faturamento bate com a origem ShopFlow ao centavo | total do resumo contra uma consulta nos arquivos de origem |
| Gold e silver dão o mesmo resumo | igualdade campo a campo (isso capturou o bug de fuso) |
| Paginação cobre cada linha exatamente uma vez, em ordem | percorrendo todas as páginas de duas listagens |
| Detalhe de pedido fecha | itens somam o subtotal; subtotal, desconto e frete dão o total |
| Erros | nove requisições ruins, cada uma respondida com o status certo como problem+json |
| Injeção | um filtro `OR '1'='1'` com aspas não retorna nada; cursores hostis recebem 400 ou são tratados como valores simples; dados inalterados depois |
| Requisições condicionais | mesma URL com `If-None-Match` dá 304 com corpo vazio |
| Contrato | `/openapi.json` lista exatamente as seis rotas e o schema `Problem` |

## Limitações

- Um processo. O throughput estaciona perto de 500 a 670 requisições por segundo nos endpoints gold; mais workers uvicorn escalaria, cada um com sua própria cópia de gold em memória. Não medido.
- Lookups pontuais na silver varrem Parquet (20 a 30 ms cada, 60 a 80 requisições por segundo). Um cache (dia 07) ou um armazenamento indexado é necessário para esses.
- Sem autenticação ou rate limiting; o gateway do dia 18 adiciona isso.
- A versão dos dados é lida na inicialização. Reconstruir a camada gold exige reiniciar a API.
- Gerador de carga e servidor dividem uma máquina, então competem por CPU. A latência é medida no cliente.
- O ETag é fraco e por URL; não há tratamento de `Vary` porque as respostas não dependem de headers.


## Estrutura do projeto

```
src/sales_analytics_api/
  app.py          rotas, validação, erros problem+json, middleware de ETag
  queries.py      SQL por endpoint, literais tipados e texto bound
  store.py        conexão DuckDB, gold em memória, views silver, versão dos dados
  models.py       contrato de resposta (Pydantic)
  pagination.py   cursores keyset opacos
  seed.py         constrói um lakehouse com o pipeline do dia 04
  cli.py          sales-api seed | serve
bench/            gerador de carga, benchmarks e gráficos
results/          saída do benchmark (JSON, com máquina e commit)
tests/
```

## Parte da série

Dia 06 de [30 Dias de Dados e Engenharia de Software](https://github.com/silvano-moraes-de-souza/30-days-data-eng). Serve as camadas gold e silver de [mini-lakehouse](https://github.com/silvano-moraes-de-souza/mini-lakehouse) (dia 04). O dia 07 coloca um cache na frente dos endpoints lentos medidos aqui.

## Autor

**Silvano Moraes de Souza** · [LinkedIn](https://www.linkedin.com/in/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/)
