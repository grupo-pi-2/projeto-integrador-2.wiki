# **Passo 1**
Para rodar o projeto precisa instalar:
- Python 3.13
- Vscode
- PostgreSQL 17.0

No vídeo https://www.youtube.com/watch?v=GGBzMpIAgz4&t=601s ensina a baixar o python e o vscode no windows a partir do minuto 1:53 até o minuto 4:09.<br>
No post https://www.edivaldobrito.com.br/ultima-versao-do-python-no-ubuntu/ ensina a baixar o python no linux

A documentação para download do postgres é essa: https://www.postgresql.org/download/

# **Passo 2**
Clonar o projeto do github https://github.com/grupo-pi-2/projeto-integrador-2, tem como fazer por HTTPS ou SSH se tiver configurada. Não esquecer de se adicionar como contribuidor do repositório antes, conforme a mensagem enviada no whatsapp alguns dias atrás.
![image](https://github.com/user-attachments/assets/ff5367cf-d001-4597-8eb8-3563b1dcd0fa)


# **Passo 3**
Abrir o projeto no vscode

# **Passo 4**
Configurar a venv. Essa ferramenta fornece ambientes python isolados, dessa forma é possível configurar as dependências específicas de cada projeto.

**Nome da venv: projeto-integrador-2**

No vídeo https://www.youtube.com/watch?v=GGBzMpIAgz4&t=601s ensina a configurar a venv no windows a partir do minuto 5:05 até o minuto 7:24

No linux:<br>
Criação da venv: `python3.13 -m venv projeto-integrador-2`<br>
Ativação da venv: `source projeto-integrador-2/bin/activate`<br>

# **Passo 5**
Instalar o pipenv, é uma ferramenta para gerenciar as dependências do projeto, por exemplo, a versão do django e a lib que abstrai a comunicação com o postgres:<br>
`pip install pipenv`

Executar o comando para instalar as dependências:<br>
`pipenv install`

# **Passo 6**
Criar o banco de dados e configurar seus dados no projeto:<br>
`psql -h localhost -U seu_usuario -d postgres`<br>
`CREATE DATABASE gestao_de_indicadores;`

**Problema 1**<br>
Se seu usuário não tiver permissão para criar um banco de dados, você pode dar a permissão com o usuário postgres:<br>
`psql -h localhost -U postgres`<br>
`ALTER USER seu_usuario CREATEDB;`<br>
`\q`<br>

E segue o passo acima novamente

**Problema 2**<br>
Se você não souber a senha do usuário postgres, altere:<br>
`sudo -u postgres psql`<br>
`ALTER USER postgres PASSWORD 'nova_senha';`<br>
`\q`<br>

E segue o passo acima novamente

**Configurar as credencias do banco no settings.py HOST, NAME e PASSWORD em DATABASES**

# **Passo 7**
Rodar as migrações, elas modificam a estrutura das tabelas do banco de dados, nesse momento só estão sendo criadas as tabelas dos recursos que já vem disponível no django:<br>
`python manage.py migrate`

# **Passo 8**
Executar o projeto:<br>
`python manage.py runserver`

No console vai exibir o link, estará rodando na porta 8000.
![image](https://github.com/user-attachments/assets/f2ddcb64-9943-4d4f-911e-20dfeb974ea8)

<hr>

# **Opcional**

- Existe uma funcionalidade do django para que possamos utilizar um painel de admin, fica em `http://127.0.0.1:8000/admin`, para acessar é necessário criar um usuário pelo terminal com o comando `python manage.py createsuperuser`.<br><br>
![image](https://github.com/user-attachments/assets/70949d9f-5154-4622-9f3e-021116d45280)
![image](https://github.com/user-attachments/assets/1df8bdc4-c98a-491c-b643-5e4d617155ee)




