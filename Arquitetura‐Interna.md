Ao rodar, note que o sistema identifica a regra correta baseada no valor numérico:

Plaintext
--- Iniciando Análise ---
🚨 [EMERGÊNCIA] Sr. João: Potássio 6.5 (Risco Cardíaco!)
✅ [OK] Dona Maria: Níveis normais.

---


```markdown
# Arquitetura Científica: O Algoritmo Rete

O diferencial do Ikin-Expert é sua implementação otimizada para performance. Diferente de sistemas baseados em busca linear (`for rule in rules`), utilizamos uma variação moderna do **Algoritmo Rete**.

## Fluxo de Processamento

1.  **Declaração (Fact Input):** O dado entra no sistema validado pelo Pydantic.
2.  **Type Node (Indexação):** O sistema utiliza um Hashmap para direcionar o fato imediatamente para o seu tipo. Fatos irrelevantes não consomem CPU.
3.  **Alpha Network (Filtragem):** O fato passa por uma rede de nós de teste.
    * *Node Sharing:* Se 50 regras testam `idade > 18`, o sistema realiza o teste matemático apenas uma vez.
4.  **Agenda (Conflict Resolution):** As regras ativadas não rodam imediatamente. Elas são colocadas em uma fila de prioridade (Heap) baseada na `salience`.
5.  **Execution:** O motor consome a Agenda da maior prioridade para a menor.

## Complexidade Assintótica

* **Busca Linear (Legado):** O(N) por fato, onde N é o número de regras.
* **Ikin-Expert (Rete):** Tende a O(1) ou O(log N) para a maioria dos cenários de correspondência de padrões (Pattern Matching).

Isso torna a biblioteca ideal para sistemas do SUS que podem vir a ter milhares de regras clínicas rodando simultaneamente.