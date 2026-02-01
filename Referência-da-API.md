# Referência da API

Documentação técnica das classes e métodos expostos pelo pacote `ikin_expert`.

---

## 1. `class Fact(BaseModel)`

A classe base para todos os fatos do sistema. Herda de `pydantic.BaseModel` configurado para ser imutável (`frozen=True`).

**Uso:**
Deve ser herdada para criar tipos de dados específicos.

```python
class Paciente(Fact):
    nome: str
    idade: int
2. class KnowledgeEngine
O motor de inferência principal. Gerencia a memória de trabalho (Fatos), a rede Rete e a execução de regras.

Métodos Principais
__init__(self)
Inicializa a engine, constrói a rede Rete compilando os métodos decorados com @Rule e prepara a Agenda.

reset(self)
Limpa todos os fatos da memória e esvazia a agenda de execução.

Retorno: None

declare(self, fact: Fact)
Insere um novo fato no sistema.

Argumentos:

fact: Uma instância de uma subclasse de Fact.

Comportamento: O fato é indexado pelo seu tipo e propagado através da Alpha Network. Se satisfizer todas as condições de uma regra, a regra é ativada e adicionada à Agenda.

run(self)
Inicia o ciclo de execução.

Comportamento: Enquanto houver regras na Agenda, retira a de maior prioridade (salience) e executa.

Critério de Parada: Quando a agenda estiver vazia ou atingir o limite de segurança de ciclos.

3. class Rule (Decorator)
Decorador usado para marcar métodos de uma subclasse de KnowledgeEngine como regras de negócio.

Assinatura:

Python
@Rule(*patterns: Pattern, salience: int = 0)
Argumentos:

*patterns: Uma lista de objetos Pattern que definem as condições de ativação (LHS - Left Hand Side).

salience (int, opcional): A prioridade da regra. Valor padrão é 0. Números maiores têm preferência na execução.

4. class Pattern
Define um padrão de busca para encontrar fatos na memória.

Assinatura:

Python
Pattern(model_class: Type[Fact], **constraints)
Argumentos:

model_class: A classe do fato que está sendo buscado (ex: Paciente).

**constraints: Argumentos nomeados definindo as restrições de campo.

Operadores de Restrição Suportados:

campo__eq: Igual a (padrão se nenhum sufixo for usado).

campo__gt: Maior que (>).

campo__gte: Maior ou igual a (>=).

campo__lt: Menor que (<).

campo__lte: Menor ou igual a (<=).

campo__neq: Diferente de (!=).