### Relacionamentos
É o vínculo entre os nós (entidade) e a interação ([]) que estabelecem entre si com ou sem sentido (->, - ; <-).    
Símbolos:
``Nós = '()' parentes   
Relação = `[]` colchetes  
Tipo de relação = `->`, `<-`, '-' (sentido da setas)`   

Exemplo: O relacionamento de Celeste e Piedade em que o nó Celeste esta indo VISITA o nó Piedade.  
`(Celeste)-[VISITAR]->(Piedade)`

### MATCH
### CREATE
### MERGE
### WHERE 
### RETURN
### ORDEM BY
### LIMIT
### DISTINCT

### CONSTRAINT (Restrição) [Boas Práticas]
São comandos que impõe regras de qualidade e integridade aos dados.   
Existe a restrição por UNIQUE (unicidade) de propriedade para garantir que os valores sejam únicos em um Nó ou relacionamento sem duplicidade.  
Exemplo:   <br>
CREATE CONSTRAINT usuario_username_unique   <br>
FOR (u: Usuario) <br>
REQUIRE u.username IS UNIQUE   <br>

Bem como a restrição por EXISTS (existência) de propriedade para garantir que todos os valores de um tipo específico estejam presentes em todos os Nós ou relacionamento.   

[Em caso de duplicidade, o comando para Deletar/Excluir o Nó use:]  
'MATCH (n: Usuario {id: '12345678'}) DELETE n'  

### DROP CONSTRAINT (Deletar restrição)
Use o comando para Deletar/Excluir a restrição CONSTRAINT use:
'DROP CONSTRAINT usuario_email_exists'

### CALL
### LOAD
### WITH
### HEADERS 
### IN TRANSACTIONS OF
### SET
### DELETE
### FOR IT
### SHOW 