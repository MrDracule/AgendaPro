# Agenda PRO

**Sistema de Gerenciamento de Contatos e Agendamentos**

---

## 1. Informações do Aluno

- **Número do aluno:** 11
- **Nome completo:** EDILSON MENEZES MAIA
- **Projeto:** Agenda PRO

## 2. Sobre o Projeto

O **Agenda PRO** é uma aplicação web desenvolvida com o objetivo de facilitar o gerenciamento e a organização de contatos por meio de uma interface intuitiva e funcional.

O sistema permite cadastrar, visualizar, pesquisar, editar e excluir contatos, oferecendo recursos para otimizar a administração das informações e proporcionar uma experiência prática ao usuário.

## 3. Funcionalidades Implementadas

O sistema conta com as seguintes funcionalidades:

- **Autenticação de usuários:** sistema de acesso com gerenciamento de usuários e permissões.
- **Gerenciamento de contatos:** cadastro, consulta, edição e exclusão de contatos.
- **Pesquisa de contatos:** busca de registros para facilitar a localização de informações.
- **Upload de imagens:** possibilidade de adicionar fotografias aos contatos.
- **Exportação de dados:** geração de documentos PDF com informações dos contatos.
- **Dashboard:** painel inicial com indicadores e estatísticas do sistema.
- **Controle de acesso:** diferenciação de permissões entre usuários e administradores.
- **Interface responsiva:** organização visual para facilitar a navegação e utilização do sistema.
- **Notificações:** mensagens de feedback para informar o resultado das operações realizadas.

## 4. Tecnologias Utilizadas

O desenvolvimento do Agenda PRO utiliza as seguintes tecnologias:

| Tecnologia | Aplicação |
|---|---|
| PHP 8.2 | Linguagem de programação principal |
| Laravel 12 | Framework de desenvolvimento |
| MySQL | Sistema de gerenciamento de banco de dados |
| HTML5 | Estrutura das páginas |
| CSS3 | Estilização da interface |
| JavaScript | Interatividade |
| Bootstrap | Componentes e organização visual |
| DataTables | Organização e pesquisa de registros |
| Composer | Gerenciamento de dependências PHP |
| DomPDF | Geração de documentos PDF |
| XAMPP | Ambiente de desenvolvimento local |
| Git e GitHub | Versionamento e hospedagem do código |

## 5. Requisitos para Execução

Para executar o projeto localmente, é necessário possuir:

- PHP 8.2 ou superior.
- Composer instalado.
- MySQL.
- XAMPP ou outro ambiente compatível.
- Git (opcional, para clonar o repositório).

## 6. Como Executar o Projeto

### 6.1. Clonar o repositório

Abra o terminal e execute:

```bash
git clone https://github.com/MrDracule/AgendaPro
```

Entre na pasta do projeto:

```bash
cd agendaEdi
```

### 6.2. Instalar as dependências

Execute:

```bash
composer install
```

### 6.3. Configurar o ambiente

Crie o arquivo `.env` a partir do modelo:

```bash
copy .env.example .env
```

Gere a chave da aplicação:

```bash
php artisan key:generate
```

### 6.4. Configurar o banco de dados

Crie um banco de dados MySQL com o nome:

```sql
CREATE DATABASE agendapro;
```

Configure as credenciais no arquivo `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=agendapro
DB_USERNAME=root
DB_PASSWORD=
```

Caso utilize outras credenciais, ajuste os valores conforme sua configuração local.

### 6.5. Executar as migrações

Execute:

```bash
php artisan migrate
```

### 6.6. Configurar o armazenamento

Execute:

```bash
php artisan storage:link
```

### 6.7. Iniciar a aplicação

Execute:

```bash
php artisan serve
```

A aplicação estará disponível no endereço:

http://127.0.0.1:8000

---

## 7. Estrutura do Projeto

O projeto segue a arquitetura MVC (Model-View-Controller), utilizada pelo Laravel para organizar e separar as responsabilidades da aplicação.

- **Models:** responsáveis pela representação e interação com os dados.
- **Views:** responsáveis pela interface apresentada ao usuário.
- **Controllers:** responsáveis pelo processamento das requisições e regras de negócio.
- **Routes:** responsáveis pelo gerenciamento das rotas da aplicação.
- **Migrations:** responsáveis pela estruturação do banco de dados.

## 8. Considerações Finais

O Agenda PRO foi desenvolvido como projeto acadêmico, aplicando conceitos de desenvolvimento web, programação orientada a objetos, integração com banco de dados, autenticação, controle de acesso e organização de aplicações utilizando o framework Laravel.

O projeto representa a aplicação prática dos conhecimentos adquiridos durante o processo de aprendizagem, buscando desenvolver uma solução funcional, organizada e de fácil utilização.

---

**Desenvolvido por:** EDILSON MENEZES

**Projeto acadêmico — Agenda PRO**
