Para testar se tudo está correto, abra o terminal Python e digite:

Python
import ikin_expert
print(ikin_expert.__version__)
# Deve retornar '0.1.0'

---

### Página 3: Conceitos Fundamentais
*Nome da página no GitHub:* `Conceitos-Fundamentais`

```markdown
# Conceitos Fundamentais da IA Simbólica

O Ikin-Expert baseia-se no paradigma de **Sistemas de Produção** (Production Systems). Para dominar a biblioteca, você precisa entender quatro pilares.

## 1. Fact (Fatos)

Fatos são a "verdade" do sistema naquele momento. Eles representam os dados do mundo real. No Ikin-Expert, todo Fato é um modelo **Pydantic Imutável**.

```python
class Paciente(Fact):
    nome: str
    temperatura: float

. Imutabilidade: Uma vez declarado, um fato não muda. Se o paciente piorar, você retira o fato antigo e insere um novo. Isso garante a consistência do Algoritmo Rete.