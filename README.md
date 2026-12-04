# Site institucional com painel administrativo (PHP + MySQL)

Projeto acadêmico desenvolvido em 2023 no curso Técnico em Informática para Internet da Etec Professora Maria Cristina Medeiros.

## O que tem

- Site institucional estático em HTML e CSS
- Painel administrativo com login por sessão
- Cadastro, pesquisa, atualização e exclusão de clientes (CRUD) em MySQL
- Scripts do banco em `bd_empresa_prof.sql` e `bd_empresa_08-11.sql`

O visual do painel usa como base o template gratuito Sufee Admin (Colorlib).

## Como rodar localmente

1. Instale um ambiente com PHP e MySQL, como o XAMPP.
2. Importe `bd_empresa_prof.sql` no MySQL. O script cria o banco `empresa`.
3. Se necessário, ajuste usuário e senha do banco em `painel/conecta.php`.
4. Abra `index.html` pelo servidor local.

## Limitações conhecidas

Este é um trabalho de estudo e não deve ser usado em produção:

- As consultas SQL são montadas por concatenação de texto, o que permite SQL injection. O correto é usar prepared statements.
- As senhas são guardadas com MD5. O recomendado é `password_hash` e `password_verify`.
- A conexão usa o usuário `root` sem senha, configuração aceitável só em ambiente local.
