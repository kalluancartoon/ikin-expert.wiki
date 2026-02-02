```markdown
# Referência da API v2.0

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

```

---

## 2. `class MATCH` (NOVO na v2.0)

Objeto especial utilizado para criar **Variáveis de Ligação (Bindings)** entre regras. É fundamental para realizar junções (Joins) entre fatos diferentes.

**Uso:**
Ao atribuir `MATCH.nome_da_variavel` a um campo no `Pattern`, o sistema entende que aquele valor deve ser capturado e comparado com outros padrões.

```python
# Exemplo: Captura o ID do paciente na variável 'pid'
Pattern(Paciente, id=MATCH.pid)

```

**Atributos Dinâmicos:**

* Você pode usar qualquer nome após o ponto: `MATCH.x`, `MATCH.id_cliente`, `MATCH.valor`.
* O sistema cria índices Hash automáticos baseados nessas variáveis para garantir performance O(1).

---

## 3. `class Pattern`

Define um padrão de busca para encontrar fatos na memória.

**Assinatura:**

```python
Pattern(model_class: Type[Fact], **constraints)

```

* **Argumentos:**
* `model_class`: A classe do fato que está sendo buscado (ex: `Paciente`).
* `**constraints`: Argumentos nomeados definindo as restrições de campo.



**Tipos de Restrições Suportados:**

1. **Literais:** Valores exatos (ex: `status="Ativo"`).
2. **Operadores de Comparação (Sufixos):**
* `campo__gt`: Maior que (`>`).
* `campo__gte`: Maior ou igual a (`>=`).
* `campo__lt`: Menor que (`<`).
* `campo__lte`: Menor ou igual a (`<=`).
* `campo__neq`: Diferente de (`!=`).


3. **Bindings (MATCH):** Uso do objeto `MATCH` para igualdade entre fatos (ex: `id=MATCH.pid`).

---

## 4. `class Rule` (Decorator)

Decorador usado para marcar métodos de uma subclasse de `KnowledgeEngine` como regras de negócio.

**Assinatura:**

```python
@Rule(*patterns: Pattern, salience: int = 0)

```

* **Argumentos:**
* `*patterns`: Lista de objetos `Pattern` (LHS).
* Se houver múltiplos padrões com variáveis `MATCH` compartilhadas, a engine compila automaticamente um **Hash Join**.
* Se não houver variáveis compartilhadas, realiza um **Produto Cartesiano** (Beta Join simples).


* `salience` (int, opcional): Prioridade de execução. Padrão 0. (Maior valor = Executa primeiro).



---

## 5. `class KnowledgeEngine`

O motor de inferência principal. Gerencia a memória de trabalho (Fatos), a rede Rete (Alpha e Beta) e a execução.

### Métodos Principais

#### `__init__(self)`

Inicializa a engine e compila a rede Rete. Nesta versão 2.0, constrói os nós de indexação (HashJoinNodes) baseados nas regras declaradas.

#### `reset(self)`

Limpa todos os fatos da memória, reinicia os índices Hash e esvazia a agenda.

* **Retorno:** `None`

#### `declare(self, fact: Fact)`

Insere um novo fato no sistema.

* **Comportamento:**
1. O fato entra na **Alpha Network** para filtragem simples.
2. Se aprovado, passa para a **Beta Network**, onde é armazenado e indexado (se houver Joins).
3. Se completar uma regra, a ativação vai para a Agenda.



#### `run(self)`

Inicia o ciclo de execução.

* **Comportamento:** Processa a Agenda respeitando a `salience`.

---

## 6. `class Token` (Avançado)

Representa um caminho parcial de sucesso na rede Beta. Exposto na v2.0 para fins de debug e rastreabilidade.

* **Atributos:**
* `parent`: O token anterior na cadeia.
* `fact`: O fato adicionado neste passo.


* **Métodos:**
* `to_list() -> List[Fact]`: Retorna a lista completa de fatos que compõem este token (ex: `[PacienteA, ExameB]`).

