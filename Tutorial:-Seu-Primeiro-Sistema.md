```markdown
# Tutorial: Sistema de Detecção de Fraude (v2.0)

Neste tutorial, vamos explorar o poder da **Indexação (Hash Joins)** criando um motor de regras para um Banco Digital.

O objetivo é cruzar o **Perfil do Cliente** (dado estático) com suas **Transações** (dado dinâmico) em tempo real para bloquear compras suspeitas.

## Passo 1: O Código

Crie um arquivo chamado `sistema_bancario.py`. Observe como usamos o objeto `MATCH` para "ligar" a conta à transação.

```python
from ikin_expert import KnowledgeEngine, Rule, Fact, Pattern, MATCH

# 1. Definindo o Modelo de Dados
class Conta(Fact):
    id: int
    titular: str
    status: str  # "VIP", "Comum", "Bloqueada"

class Transacao(Fact):
    conta_id: int  # Chave que liga à Conta
    valor: float
    local: str

# 2. A Lógica do Especialista (Banco IA)
class AntiFraudeIA(KnowledgeEngine):

    # REGRA 1 (JOIN): Proteção para Clientes VIP
    # "Se a Conta é VIP e a transação for acima de R$ 5.000..."
    @Rule(
        Pattern(Conta, id=MATCH.cid, status="VIP"),
        Pattern(Transacao, conta_id=MATCH.cid, valor__gt=5000.00),
        salience=100  # Alta prioridade
    )
    def alerta_vip(self, c: Conta, t: Transacao):
        print(f"🚨 [VIP] Transação suspeita de R$ {t.valor} na conta de {c.titular}!")

    # REGRA 2 (SIMPLES): Bloqueio Preventivo
    # "Qualquer transação acima de R$ 10.000, independente do cliente"
    @Rule(Pattern(Transacao, valor__gt=10000.00), salience=50)
    def valor_exorbitante(self, t: Transacao):
        print(f"⚠️ [MONITORAR] Valor muito alto detectado: R$ {t.valor}")

# 3. Execução
engine = AntiFraudeIA()
engine.reset()

print("--- Carregando Base de Clientes ---")
# O sistema indexa estes dados na memória Beta
engine.declare(Conta(id=1, titular="Carlos Silva", status="VIP"))
engine.declare(Conta(id=2, titular="Ana Souza", status="Comum"))

print("\n--- Processando Transações em Tempo Real ---")
# Transação 1: Carlos (VIP) gastando muito -> Ativa Regra 1
engine.declare(Transacao(conta_id=1, valor=7500.00, local="Internet"))

# Transação 2: Ana (Comum) gastando pouco -> Nenhuma regra ativa
engine.declare(Transacao(conta_id=2, valor=200.00, local="Mercado"))

# Transação 3: Valor absurdo -> Ativa Regra 2
engine.declare(Transacao(conta_id=2, valor=15000.00, local="Carro Novo"))

engine.run()

```

## Por que isso é poderoso?

Neste exemplo, utilizamos a **Beta Network** com **Hash Joins**:

1. **Indexação Automática:** Quando você declarou `Conta`, o sistema criou um índice pelo `id`.
2. **Performance:** Quando a `Transação` entrou, o sistema **NÃO** comparou ela com todas as contas do banco. Ele foi direto na conta do Carlos (O(1)).
3. **Segurança:** Regras de negócio complexas (VIP vs Comum) são aplicadas sem misturar os dados dos clientes.

```