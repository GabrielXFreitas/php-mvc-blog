# Blog PHP MVC
 
Um sistema de blog completo construído em PHP puro seguindo o padrão **MVC** (Model-View-Controller) implementado do zero, sem framework full-stack. Possui duas interfaces distintas: um site público para leitores e um painel administrativo protegido por autenticação.
 
## 🚀 Funcionalidades
 
- Site público com listagem de posts, leitura, busca e filtro por categoria
- Painel administrativo com CRUD completo de posts, categorias e usuários
- Autenticação segura com controle de sessão
- Upload de imagem de capa para posts
- Renderização de views com Twig (herança de templates, escaping automático)
- Roteamento HTTP com suporte a grupos e prefixos via `pecee/simple-router`
- Flash messages para feedback de ações
- Página 404 personalizada

## 🛡️ Problemas Resolvidos e Segurança

Além das funcionalidades, o projeto trata problemas comuns de aplicações web:

| Problema | Como foi resolvido |
|---|---|
| Acesso ao painel admin sem login | O `AdminControlador` (classe base de todos os controllers do admin) verifica a sessão a cada requisição. Sem usuário logado ou sem nível de administrador, limpa a sessão e redireciona para o login |
| Senhas expostas | Hash com `password_hash` / `password_verify` e validação de tamanho (6 a 50 caracteres) |
| Usuário sem permissão ou conta inativa entrando | O login valida o status da conta e o nível mínimo exigido, com mensagem genérica para e-mail ou senha incorretos |
| Cadastro de e-mail duplicado | Validação de e-mail único tanto no cadastro quanto na edição (ignorando o próprio registro) |
| Slugs (URLs) duplicados | Geração automática de slug único, com sufixo incremental (`titulo`, `titulo-1`, `titulo-2`...) |
| SQL Injection | Consultas com PDO e *prepared statements*. A busca do site foi corrigida para usar parâmetros nomeados. `ordem()` aceita apenas o formato `coluna ASC/DESC`, e `limite()` e `offset()` aceitam apenas inteiros |
| Vazamento de detalhes de erro | Erros de banco e de conexão são registrados em log (`error_log`). Em produção o usuário vê só uma mensagem genérica, e os detalhes técnicos aparecem apenas em `localhost` |
| XSS | Twig com *auto-escape* nas views, escape da saída da busca e filtro nas mensagens flash |
| Exclusão que quebra a integridade | Categorias com posts vinculados não podem ser apagadas |
| Arquivos órfãos no servidor | A imagem de capa é removida do disco ao excluir ou trocar o post |
| Upload inseguro | Apenas `png`, `jpg` e `jpeg`, com limite de 1 MB |
| Credenciais no repositório | `sistema/configuracao.php` está no `.gitignore`, com `configuracao_exemplo.php` como modelo. O `.htaccess` bloqueia a listagem de diretórios |

## 🔧 Melhorias Planejadas

- Proteção contra CSRF (tokens nos formulários) e exclusão via `POST` em vez de links `GET`
- `session_regenerate_id()` após o login
- Ajustar a validação da capa ao editar um post sem trocar a imagem, e evitar sobrescrever arquivos com o mesmo nome
- Validar o tipo real do arquivo enviado (MIME), além da extensão
- Incluir o script SQL do banco no repositório

 
## 🧠 Conceitos Aplicados
 
- Arquitetura MVC com separação clara entre Model, View e Controller
- Front controller pattern (`index.php` como ponto de entrada único)
- Classes base reutilizáveis para Controller e Model
- Singleton de conexão PDO
- Sistema de roteamento com grupos e middleware de autenticação
- Herança de templates Twig para site público e painel admin
- Autoload PSR-4 via Composer
 
## 🛠️ Tecnologias
 
- PHP 8+
- MySQL / MariaDB
- Twig 3.x
- pecee/simple-router
- PDO
- Composer
- Apache + mod_rewrite
 
## 📂 Estrutura do Projeto
 
```
/
├── index.php               # Front controller
├── rotas.php               # Definição de todas as rotas
├── sistema/
│   ├── configuracao.php    # Constantes globais (DB, paths, URL)
│   ├── Nucleo/             # Classes base: Controlador, Modelo, Sessao, Helpers...
│   ├── Controlador/        # Controllers do site público e admin
│   └── Modelo/             # Models: Post, Categoria, Usuario
├── templates/
│   ├── site/               # Views Twig do site público
│   └── admin/              # Views Twig do painel administrativo
└── vendor/                 # Dependências Composer
```
 
## ⚙️ Configuração
 
1. Clone o repositório
2. Instale as dependências:
   ```bash
   composer install
   ```
3. Importe o banco de dados e configure suas credenciais em `sistema/configuracao.php`:
   ```php
   define('DB_HOST', 'localhost');
   define('DB_NOME', 'nome_do_banco');
   define('DB_USUARIO', 'seu_usuario');
   define('DB_SENHA', 'sua_senha');
   define('BASE_URL', 'http://localhost/blog');
   ```
4. Configure o Apache com `mod_rewrite` habilitado (ou use XAMPP/Laragon)
5. Acesse o painel admin em `/admin`
 
## 📌 Autor
 
Gabriel Xavier
