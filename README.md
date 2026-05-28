# Sistema Academico Web

Interface web em Flask para cadastrar alunos, professores, disciplinas e
matriculas usando MySQL.

Se o MySQL nao estiver instalado ou iniciado, a aplicacao usa automaticamente
um banco SQLite local chamado `sistema_academico.sqlite3`, para permitir testar
a interface sem travar na conexao.

## 1. Criar o banco

No MySQL, execute:

```bash
mysql -u root -p < schema.sql
```

O script cria o banco `sistema_academico`, as tabelas e alguns dados iniciais.

## 2. Instalar dependencias

```bash
python3 -m pip install -r requirements.txt
```

## 3. Configurar conexao

Por padrao, a aplicacao usa:

```text
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=
MYSQL_DATABASE=sistema_academico
```

Se precisar, defina as variaveis antes de iniciar:

```bash
export MYSQL_USER=root
export MYSQL_PASSWORD=sua_senha
export MYSQL_DATABASE=sistema_academico
```

No PowerShell do Windows, use:

```powershell
$env:MYSQL_USER="root"
$env:MYSQL_PASSWORD="sua_senha"
$env:MYSQL_DATABASE="sistema_academico"
```

## 4. Rodar a interface

```bash
python app.py
```

Depois acesse:

```text
http://127.0.0.1:5000
```

Para obrigar o uso do MySQL e desativar o modo SQLite local:

```bash
MYSQL_REQUIRED=1 python3 app.py
```

No PowerShell do Windows:

```powershell
$env:MYSQL_REQUIRED="1"
python app.py
```

## 5. Configuracoes para uso fora do desenvolvimento

Antes de usar fora do ambiente de testes, defina uma chave secreta e mantenha
o debug desligado:

```bash
export FLASK_SECRET_KEY=uma_chave_grande_e_segura
export FLASK_DEBUG=0
export MYSQL_REQUIRED=1
```

No PowerShell do Windows:

```powershell
$env:FLASK_SECRET_KEY="uma_chave_grande_e_segura"
$env:FLASK_DEBUG="0"
$env:MYSQL_REQUIRED="1"
```

O modo debug fica desligado por padrao. Para ligar apenas durante testes locais:

```bash
FLASK_DEBUG=1 python app.py
```

No PowerShell do Windows:

```powershell
$env:FLASK_DEBUG="1"
python app.py
```

## 6. Validacoes implementadas

O sistema valida no servidor:

- Campos obrigatorios de alunos, professores e disciplinas.
- Carga horaria como numero inteiro maior que zero.
- Aluno e disciplina existentes antes de criar ou editar matriculas.
- Professor existente quando uma disciplina recebe professor.
- Duplicidade de CPF, matricula, registro, codigo e matricula aluno/disciplina.

## 7. Testes e homologacao

Os cenarios de testes manuais estao em `testes_manuais.txt`.

A homologacao final deve confirmar, no minimo:

- Cadastro e edicao de alunos, professores e disciplinas.
- Pesquisa de alunos por nome completo, parte do nome e letras maiusculas/minusculas.
- Matricula, bloqueio de duplicidade, remocao logica e reativacao.
- Relatorios JSON e PDF.
- Execucao com MySQL criado pelo `schema.sql`.
- Execucao local com SQLite quando MySQL nao estiver disponivel.
- Uso com `FLASK_SECRET_KEY` configurada e debug desligado.

Responsaveis sugeridos para aprovacao: secretaria academica, professor
orientador e equipe desenvolvedora.

## Interface

![Interface do sistema](sistemaacademicocompleto/interface.png)

## Arquivos adicionados

- `app.py`: rotas da aplicacao Flask.
- `db.py`: conexao e funcoes simples para consultar o MySQL.
- `schema.sql`: criacao do banco e tabelas.
- `testes_manuais.txt`: roteiro de testes de cadastro, edicao, pesquisa,
  matricula, remocao e relatorios.
- `checklist_questoes.txt`: verificacao dos 20 pontos do arquivo
  `questoes.txt`.
- [`documentacao_questoes.txt`](documentacao_questoes.txt): respostas do arquivo
  [`questões.txt`](questões.txt).
- [`respostaquestões2.txt`](respostaquestões2.txt): respostas do arquivo
  [`questões2.txt`](questões2.txt).
- `interface.png`: imagem da interface do sistema.
- `templates/`: telas HTML.
- `static/styles.css`: estilo visual da interface.
