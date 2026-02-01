Em sistemas críticos (como o SUS), algumas regras são mais importantes que outras. A Saliência define a ordem de execução.

salience=100: Alta prioridade (Emergência).

salience=0: Baixa prioridade (Rotina).

O motor garante matematicamente que regras de maior saliência sejam disparadas primeiro.


---

### Página 4: Tutorial: Seu Primeiro Sistema
*Nome da página no GitHub:* `Tutorial:-Seu-Primeiro-Sistema`

```markdown
# Tutorial: Monitoramento Renal Simplificado

Vamos construir um micro-sistema especialista para monitorar níveis de potássio em pacientes renais. Este exemplo demonstra o poder da sintaxe declarativa do Ikin-Expert.

## Passo 1: O Código

Crie um arquivo chamado `monitor_renal.py`:

```python
from ikin_expert import KnowledgeEngine, Rule, Fact, Pattern

# 1. Definição do Modelo de Dados
class ExameSangue(Fact):
    paciente: str
    potassio: float  # Nível de K+

# 2. Definição do Especialista
class NefrologistaIA(KnowledgeEngine):

    # Regra de Risco de Vida (Prioridade Máxima)
    @Rule(Pattern(ExameSangue, potassio__gt=6.0), salience=100)
    def hipercalemia_severa(self, e: ExameSangue):
        print(f"🚨 [EMERGÊNCIA] {e.paciente}: Potássio {e.potassio} (Risco Cardíaco!)")

    # Regra de Alerta (Prioridade Média)
    @Rule(Pattern(ExameSangue, potassio__gt=5.0), salience=50)
    def hipercalemia_leve(self, e: ExameSangue):
        print(f"⚠️ [ALERTA] {e.paciente}: Potássio {e.potassio} (Monitorar)")

    # Regra Normal (Prioridade Baixa)
    @Rule(Pattern(ExameSangue, potassio__lte=5.0), salience=0)
    def normal(self, e: ExameSangue):
        print(f"✅ [OK] {e.paciente}: Níveis normais.")

# 3. Execução
engine = NefrologistaIA()
engine.reset()

print("--- Iniciando Análise ---")
engine.declare(ExameSangue(paciente="Sr. João", potassio=6.5))
engine.declare(ExameSangue(paciente="Dona Maria", potassio=4.2))

engine.run()