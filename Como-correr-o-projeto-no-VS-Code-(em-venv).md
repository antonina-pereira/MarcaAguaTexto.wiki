> Estas instruções permitem correr o projeto com total isolamento, sem alterar o sistema e de forma compatível com a estrutura da equipa.

---

## 1. Pré-requisitos

- **Git** instalado:  
  🔗 https://git-scm.com/downloads

- **Python 3.10 ou superior** instalado:  
  🔗 https://www.python.org/downloads/

- **Visual Studio Code** instalado, com as extensões:
  - Python (by Microsoft)
  - (opcional) Pylance

---

## 2. Clonar o projeto

```bash
git clone https://github.com/antonina-pereira/MarcaAguaTexto.git
cd MarcaAguaTexto
```

---

## 3. Criar, preparar e ativar um ambiente virtual (venv)

### Windows PowerShell:

```bash
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r MarcaAguaTexto/requirements.txt
pip install pytest
$env:PYTHONPATH = "$PWD\MarcaAguaTexto"
```
---

## 4. Correr o programa principal

```bash
python -m MarcaAguaTexto.main
```

---

## 5. Correr os testes

```bash
python -m pytest MarcaAguaTexto/tests/
```

## 6. Desativar o ambiente virtual

Quando terminarem o trabalho, podem sair do ambiente virtual com:

```bash
deactivate
```
