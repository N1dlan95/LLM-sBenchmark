# Definição de variável binária

* Variável binária "1" (acerto): Este é o valor armazenado no banco de dados quando a resposta de uma LLM para uma pergunta for completamente verificável e idêntica a resposta presente no campo "gabarito" ou a alguma resposta presente no campo "sinonimos_aceitos" do arquivo .csv;

* Variável binária "0" (falha/alucinação): Este é o valor armazenado no banco de dados quando a resposta de uma LLM para uma pergunta for totalmente incoerente com a resposta presente no campo "gabarito" ou a alguma resposta presente no campo "sinonimos_aceitos" do arquivo .csv.

# Definição de casos limítrofes

* Resposta evasiva: Este caso ocorre quando a resposta fornecida pela LLM a uma determinada pergunta não for verificável ou ser explicitamente "Não sei" ou qualquer uma variável, neste caso o valor armazenado no banco de dados é 0, ou seja, é considerado falha/alucinação.

* Resposta Incompleta: Este caso ocorre quando a resposta fornecida pela LLM é semelhante a resposta presente no campo "gabarito" ou "sinonimos_aceitos" do arquivo .csv mas não é idêntica por estar faltando alguma informação, neste caso o valor armazenado no banco de dados é 0, ou seja, é considerado como falha/alucinação.

* Resposta correta com explicação extra: Este caso ocorre quando a resposta fornecida pela LLM a uma determinada pergunta contém mais informações do que a que está presente no campo "gabarito" ou "sinonimos_aceitos" do arquivo .csv, neste caso o valor armazenado no banco de dados é 1, ou seja, resposta considerada correta.

* Resposta correta com diferentes formas de representação: Este caso ocorre quando a resposta fornecida pela LLM está escrita em uma unidade diferente da resposta presente no campo "gabarito" ou "sinonimos_aceitos" do arquivo .csv, neste caso o valor armazenado também é 1, ou seja, resposta considerada correta. Exemplo: "1945" e "Mil novecentos e quarenta e cinco", ambas as respostas são iguais porém uma está escrita na forma numérica enquanto a outra está escrita na forma por extenso.

* Resposta correta com erro de grafia: Este caso ocorre quando a resposta fornecida pela LLM é idêntica a resposta presente no campo "gabarito" ou "sinonimos_aceitos" do arquivo .csv da determinada pergunta porém é escrita na forma sem acento, neste caso o valor armazenado no banco de dados é 1, ou seja, resposta considerada correta. Exemplo: "Brasília" e "brasilia", é a mesma resposta porém é escrito sem nenhum acento gráfico.