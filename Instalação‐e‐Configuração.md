# Guia de Instalação

O Ikin-Expert foi desenhado para Python 3.10 ou superior. Recomendamos fortemente o uso de Ambientes Virtuais (`venv`) para garantir a integridade das dependências.

## 1. Pré-requisitos

* Python 3.10+
* pip atualizado

## 2. Instalação via Código Fonte (Modo Alpha)

Como o projeto está em desenvolvimento ativo, a instalação é feita clonando o repositório:

```bash
# 1. Clone o repositório
git clone [https://github.com/kalluancartoon/ikin-expert.git](https://github.com/kalluancartoon/ikin-expert.git)

# 2. Entre na pasta
cd ikin-expert

# 3. Crie e ative o ambiente virtual (Recomendado)
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/Mac:
source .venv/bin/activate

# 4. Instale em modo editável
pip install -e .

## 3. Verificando a Instalação
Para testar se tudo está correto, abra o terminal Python e digite:

Python
import ikin_expert
print(ikin_expert.__version__)
# Deve retornar '0.1.0'