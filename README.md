# Project readme

### Quick start guide

**Install Python depencies:**

```bash
pip install -r requirements.txt
```

**Download dataset:**

```bash
New-Item -ItemType Directory -Force -Path .\data | Out-Null

Invoke-WebRequest `
  -Uri "https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2022.bak" `
  -OutFile ".\data\AdventureWorks2022.bak"
```