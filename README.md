# Desafio - Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

## Introdução

Nesse ultimo desafio nós aprendemos a como adicionar uma nova persona ao dio-agent e usá-la na  analise e correção de um script em python de autenticação .  E ao final também acrescentamos uma skill, um arquivo de conhecimento e uma persona voltados para segurança.

## 1. Adição da skill de análise de vulnerabilidades

Nesse ultimo Desafio do curso nos adicionamos uma skill de análise de vulnerabilidades ao dio-agent e pedimos fizesse a analise de um [scrpit python](./dio-agent/app.py) de autenticaçãõ que continha uma consulta mal feita, vulneravel a SQL Injection.
Após uma breve análise ele sugeriu  as seguintes alterações:

```python
 import sqlite3
+from contextlib import closing

  def fazer_login(usuario, senha):
-    conexao = sqlite3.connect('banco_de_dados.db')
-    cursor = conexao.cursor()
+    query = "SELECT 1 FROM usuarios WHERE username = ? AND password = ? LIMIT 1"

-    query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = {senha}"
-    
-    cursor.execute(query)
-    resultado = cursor.fetchone()
-    conexao.close()
+    with closing(sqlite3.connect('banco_de_dados.db')) as conexao:
+        resultado = conexao.execute(query, (usuario, senha)).fetchone()
      if resultado:
          return "Acesso Permitido!"
```

O agente ressaltou que as alterações resolveriam apenas ataques de SQL injection, e sugeriu que fossem implementadas alterções para migrar o armazenamento das senhas de texto puro para hashes.

## 2. Criação de uma nova especialização

Como ultima tarefa foi pedido a criaçãõ de mais uma especialização. Eu então decidi criar uma especializaçãõ com foco em analisar um cenário e recolher e organizar informações relacionadas a vulnerabilidades encontradas e ajudar na criaçãõ de um plano de ação para melhorar á segurança do sistema.

Para criar essa nova especializaçãõ foram criados/alterados os seguintes arquivos:

| Arquivo | Diretório |
---|---
| [vulnerability-assessment.md](./dio-agent/agent/knowledge/vulnerability-assessment.md) | ./dio-agent/agent/knowledge/vulnerability|
| [persona.md](./dio-agent/agent/persona.md) | ./dio-agent/agent/|
| [README.md](./dio-agent/skills/patch-buddy/) | ./dio-agent/skills/patch-buddy/|
| [SKILL.md](./dio-agent/skills/patch-buddy/) | ./dio-agent/skills/patch-buddy/|
| [AGENTS.md](./dio-agent/) | ./dio-agent|
