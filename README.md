# Dados de empréstimos de bibliotecas

Ambiente Python para análise dos dados CSV e Parquet deste projeto.

## Requisitos

- Python 3.10 ou superior
- Windows PowerShell

## Criar e ativar o ambiente

Na pasta do projeto, execute:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Se a política do PowerShell bloquear a ativação, execute `python` diretamente pelo ambiente:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Usar JupyterLab

Com o ambiente ativado:

```powershell
jupyter lab
```

Os arquivos de dados estão na pasta `datasets/`. `pandas` lê os CSVs e `pyarrow` habilita a leitura dos arquivos Parquet.
