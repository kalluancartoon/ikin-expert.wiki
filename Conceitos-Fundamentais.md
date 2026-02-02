```markdown
# Conceitos Fundamentais da IA Simbólica

O Ikin-Expert baseia-se no paradigma de **Sistemas de Produção** (Production Systems). Para dominar a biblioteca, você precisa entender quatro pilares.

## 1. Fact (Fatos)

Fatos são a "verdade" do sistema naquele momento. Eles representam os dados do mundo real. No Ikin-Expert, todo Fato é um modelo **Pydantic Imutável**.

```python
class Paciente(Fact):
    id: int
    nome: str

## 2. Rule (Regras)

Lógica de negócio condicional.

## 3. Pattern (Padrões)

Define o que buscar. Suporta operadores como __gt, __lt, __neq.

## 4. Variáveis de Ligação (MATCH) - NOVO na v2.0

Para cruzar dados de dois fatos diferentes (fazer um JOIN), usamos o objeto MATCH. Ele funciona como uma variável que "captura" um valor no primeiro padrão e exige que ele seja igual no segundo.

Exemplo:

Quero achar um Exame que pertença ao Paciente.

O Paciente.id deve ser igual ao Exame.paciente_id.

Python
Pattern(Paciente, id=MATCH.pid)           # Captura o ID na variável 'pid'
Pattern(Exame, paciente_id=MATCH.pid)     # Busca Exame onde paciente_id == pid
O Ikin-Expert detecta o uso do MATCH e cria automaticamente um Índice Hash para essa regra, tornando a busca instantânea.

## 5. Salience (Prioridade)

Define a ordem de execução. salience=100 roda antes de salience=0.