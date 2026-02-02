```markdown
# Arquitetura Científica: Alpha, Beta e Hash Joins

A v2.0 do Ikin-Expert implementa o **Algoritmo Rete** completo. Abaixo explicamos o fluxo de dados.

## 1. Alpha Network (Filtragem)
É a primeira etapa. Os fatos passam por filtros simples.
* **Exemplo:** `idade > 18`.
* **Nodes:** `TypeNode` -> `AlphaNode`.
* **Complexidade:** O(1) devido ao cache de nós.

## 2. Beta Network (Memória e Junção)
É onde a mágica acontece. Os dados aprovados na Alpha são armazenados em **Memórias Beta**.
* **Objetivo:** Relacionar fatos diferentes (Ex: "Se A aconteceu E B aconteceu").
* **Tokens:** Um objeto especial chamado `Token` viaja por essa rede carregando o histórico. Se uma regra precisa de 3 fatos, o Token vai acumulando: `[Fato1]` -> `[Fato1, Fato2]` -> `[Fato1, Fato2, Fato3]`.

## 3. Hash Joins (A Otimização da v2.0)
Em sistemas ingênuos, juntar Pacientes e Exames exige comparar todos com todos (Produto Cartesiano - O(N²)).

O Ikin-Expert implementa **HashJoinNodes**.
1.  Quando você usa `id=MATCH.pid`, o sistema identifica a chave de junção.
2.  Ele cria uma Tabela Hash (Dicionário) na memória do nó.
3.  Quando um Exame chega, o sistema não varre a lista de pacientes. Ele calcula o Hash do ID e vai direto ao endereço de memória do Paciente correto.
4.  **Resultado:** Performance de **O(1)** (tempo constante), independente se você tem 10 ou 1 milhão de pacientes.

Isso torna a biblioteca viável para cenários de Big Data.