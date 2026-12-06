# Recomendações de Músicas
Projeto DIO em parceria com a Neo4j de recomendações de músicas em grafo.

Consulta em linguagem cypher e visualização de gráficos para recomendações de músicas.

Obs. Somente nome dos artistas ou bandas e nomes das músicas foram incluídos e os usuários. Não adicionando letras das músicas.

# Exemplo de Gráfico de Recomendação

Descrição: Gráfico de música gerado para identificar padrões de escuta e sugerir novas faixas aos usuários.

<img width="550" height="351" alt="image" src="https://github.com/user-attachments/assets/cb703668-d3c5-4d5d-8305-b9214341d8c6" />


 Exemplo de consulta de gênero e seus artistas :
 # <img width="382" height="35" alt="image" src="https://github.com/user-attachments/assets/632d68df-c8f3-43b6-974d-76bf715a5955" />

 <img width="497" height="335" alt="image" src="https://github.com/user-attachments/assets/5fa3633c-e5e1-42cc-bff7-5378dab0f29f" />

Exemplo de consulta:
# <img width="450" height="56" alt="image" src="https://github.com/user-attachments/assets/a3168202-7e08-43c4-bc89-52eb4c77763f" />

*Obs: Caso NÃO apareça o gráfico, execute esse comando CALL db.schema.visualization()

<img width="818" height="423" alt="image" src="https://github.com/user-attachments/assets/2fb5d8ff-3109-4d15-a71d-1025b6110202" />

No gráfico acima, você visualiza a cadeia completa desde os nós de usuário (Flaviano e Priscila), passando pelas playlists criadas, músicas contidas e artistas, até chegarem aos respectivos nós de gênero (Rock e Pop Rock).
