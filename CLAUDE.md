# CLAUDE.md · comunicações PL Resende

Ler o [`README.md`](README.md) antes de mexer em qualquer coisa.

- Repositório do subdomínio **comunicacao.plresende.pt** (cPanel, `public_html/comunicacao`). Emails para clientes: festividades e campanhas.
- Falar e escrever sempre em **português de Portugal**, frases simples.
- Uma pasta por comunicação (`natal-2026/`, …) com `email.html` (publicado), `email-brevo.html` (para colar no Brevo, com `{{ unsubscribe }}`), `email-egoi.html` (para a E-goi, que põe o cancelamento sozinha) e as imagens.
- Imagens com endereço completo `https://comunicacao.plresende.pt/<pasta>/…`.
- Assinatura sempre com «Tecnologia que avança.».
- Ficheiro novo a publicar: acrescentar ao `.cpanel.yml`.
- Trabalhar num ramo e abrir PR para `main`. Depois do merge, dizer ao Paulo para fazer **Update from Remote** e **Deploy HEAD Commit** no cPanel.
- Nunca pôr listas de clientes, emails pessoais ou credenciais no repositório.
