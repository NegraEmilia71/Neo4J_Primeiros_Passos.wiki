## Range Index (índice de intervalo)
Agrega propriedades de valores que podem ser comparados. 
Permite a recuperação rápida de dados através de consultadas exatas, 
verificações de intervalos e varreduras de prefixo.
Exemplo: `'->', '=', '<', '>'ou IN (lista)`
 
## Text Index (índice de texto)
Uso para consultas de texto que otimiza consultadas de busca de texto com uso do CONTAINS E ENDS WITH.  
Exemplo: `para criar: CREATE TEXT INDEX para consultar CONTAINS, START WITH ou ENDS WITH`

## Point Index (índice de ponto)
Uso para consultas de espaciais, georreferenciado e distância em propriedade do tipo POINT na busca de valores próximo ou dentro de uma caixa delimitadora (BOUNDING BOX).  
Exemplo: `latitude e longitude da cidade de Contagem/ MG`

## Full-Text Index (índice de texto exato)
Uso para consultas específicas de textos dentro dos nós e relacionamentos. Permite o uso de analisadores customizados, ordenação por relevância e busca por fragmentos do texto.
Exemplo: ``
