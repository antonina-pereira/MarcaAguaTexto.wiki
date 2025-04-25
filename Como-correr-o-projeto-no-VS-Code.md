# Como correr o projeto no VS Code (em venv)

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

## ✅ 3. Criar e ativar um ambiente virtual (venv)

### Windows PowerShell:

```bash
python -m venv venv
.\venv\Scripts\Activate.ps1
```

---

## 4. Instalar as dependências do projeto

```bash
pip install -r MarcaAguaTexto/requirements.txt
pip install pytest
```

---

## 5. Definir o PYTHONPATH (apenas durante a sessão)

```powershell
$env:PYTHONPATH = "$PWD\MarcaAguaTexto"
```

> Isto garante que o Python encontra os módulos internos sem alterar os imports do projeto.

---

## 6. Correr o programa principal

```bash
python -m MarcaAguaTexto.main
```

---

## 7. Correr os testes

```bash
python -m pytest MarcaAguaTexto/tests/
```

---

## Automatizar o path com `.env`

Cria um ficheiro chamado `.env` na raiz do projeto com:

```ini
PYTHONPATH=${workspaceFolder}/MarcaAguaTexto
```

O VS Code usará esta variável automaticamente em sessões futuras.

---

## 8. Desativar o ambiente virtual

Quando terminarem o trabalho, podem sair do ambiente virtual com:

```bash
deactivate
```
