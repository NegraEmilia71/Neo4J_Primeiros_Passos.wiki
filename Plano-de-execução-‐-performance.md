## EXPLAIN
Gera uma consulta simulado ao banco de dados.
Exemplo de consulta com EXPLAIN não gera retorno:
`EXPLAIN
MATCH (c:Cliente)-[:COMPROU]->(p: Produto)
WHERE c.Cidade = "São Paulo" AND p.nome= "Produto 77"
RETURN c.nome, c.email, c.categoria, p.preço `
**O DataBase Hits(DB HITS) quantas vezes se acessa ao banco para realizar cada etapa, ou seja, auxilia na mensuração da performance.**

## PROFILE
Gera uma consulta real ao banco de dados.
Exemplo de consulta com PROFILE gera retorno:
`PROFILE
MATCH (c:Cliente)-[:COMPROU]->(p: Produto)
WHERE c.Cidade = "São Paulo" AND p.nome= "Produto 77"
RETURN c.nome, c.email, c.categoria, p.preço `
**O DataBase Hits(DB HITS) quantas vezes se acessa ao banco para realizar cada etapa, ou seja, auxilia na mensuração da performance.**

## NodeByLabelScan ou Node By Label Scan 
É um operador de plano de execução que representa a tarefa de buscar todos os Nós com um determinado rótulo em uma base de dados grafo. 

## NodeIndexSeek ou Node Index Seek:
É uma operação de plano de execução que encontra e retorna Nós usando um índice de desempenho de pesquisa, como um índice de intervalo, 
índice de texto ou índice de ponto.

## Expand
Se refere a expandir uma consulta para mostrar mais Nós e relacionamentos em torno de um ponto de partida.

## Filter
É usado para adicionar filtros a consultas, semelhante ao WHERE.