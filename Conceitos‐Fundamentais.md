```markdown
# Conceitos Fundamentais da IA Simbólica

O Ikin-Expert baseia-se no paradigma de **Sistemas de Produção** (Production Systems). Para dominar a biblioteca, você precisa entender quatro pilares.

## 1. Fact (Fatos)

Fatos são a "verdade" do sistema naquele momento. Eles representam os dados do mundo real. No Ikin-Expert, todo Fato é um modelo **Pydantic Imutável**.

```python
class Paciente(Fact):
    nome: str
    temperatura: float
Imutabilidade: Uma vez declarado, um fato não muda. Se o paciente piorar, você retira o fato antigo e insere um novo. Isso garante a consistência do Algoritmo Rete.

## 2. Rule (Regras)

Regras são a lógica de negócio. Elas seguem a estrutura: SE (condições) ENTÃO (ações).

Python
@Rule(Pattern(Paciente, temperatura__gt=37.5))
def diagnosticar_febre(self, p):
    print(f"O paciente {p.nome} está com febre.")

## 3. Pattern (Padrões e Operadores)

O Pattern define o que a regra está procurando. Utilizamos sufixos especiais (inspirados no Django) para comparações:

campo__gt: Maior que (Greater Than)

campo__gte: Maior ou igual (Greater Than or Equal)

campo__lt: Menor que (Less Than)

campo__lte: Menor ou igual (Less Than or Equal)

campo__neq: Diferente de (Not Equal)

campo="valor": Igualdade exata (Padrão)

## 4. Salience (Saliência / Prioridade)

Em sistemas críticos (como o SUS), algumas regras são mais importantes que outras. A Saliência define a ordem de execução.

salience=100: Alta prioridade (Emergência).

salience=0: Baixa prioridade (Rotina).

O motor garante matematicamente que regras de maior saliência sejam disparadas primeiro.