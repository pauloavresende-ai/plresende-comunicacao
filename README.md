# PL Resende · comunicações por email

Repositório do subdomínio **comunicacao.plresende.pt**: emails da PL Resende para clientes (festividades, campanhas de serviços, novidades). Cada comunicação tem a sua pasta com o email em HTML e as imagens que ele usa. As imagens ficam alojadas aqui para aparecerem no email de quem o recebe.

Segue a regra da PL Resende: **um serviço = um subdomínio = um repositório** (ver `plresende-sites`).

## Comunicações

| Pasta | Assunto | Data de envio | Como foi enviado |
|---|---|---|---|
| `natal-2026/` | Boas Festas da PL Resende | dezembro de 2026 | E-goi |
| `lp-resende/natal-2026/` | Feliz Natal e um Bom Ano de 2027 (LP Resende) | dezembro de 2026 | E-goi |

Em cada pasta:
- `email.html`: versão para ver no browser (ligação «Abrir no browser»). É publicada.
- `email-brevo.html`: versão para colar no Brevo, com a ligação obrigatória `{{ unsubscribe }}`. Não é publicada.
- Imagens (`fundo.jpg`, `logo.png`, etc.).

## LP Resende

Os emails da **LP Resende** (Contabilidade e Assessoria) ficam em `lp-resende/` e são publicados em **comunicacao.lpresende.com** (raiz `public_html/comunicacao-lpresende`, mesmo cPanel). O `.cpanel.yml` copia-os para lá no mesmo deploy. Cores e letra da LP Resende: verde `#358D8A`, verde escuro `#1F5E5C`, dourado `#F4CF7A`, letra Montserrat. Assinatura «A equipa da LP Resende», sem o slogan da PL Resende.

## Envio

Envio em massa pelo **Brevo** (plano gratuito: 300 emails por dia, selo «Sent with Brevo» no fim). O domínio plresende.com tem de estar autenticado no Brevo (registos DNS no Zone Editor do cPanel). Listas com mais de 300 contactos: dividir em listas de 300 e agendar uma campanha por dia.

## Publicar

1. Trabalhar num ramo e abrir PR para `main`.
2. Depois do merge, no cPanel: **Git™ Version Control › Manage › Pull or Deploy › Update from Remote** e **Deploy HEAD Commit**.
3. Ficheiros novos só são publicados se forem acrescentados ao `.cpanel.yml`.

## Configuração inicial no cPanel (uma vez só)

1. Domains › Create a New Domain: `comunicacao.plresende.pt`, raiz `public_html/comunicacao`, desmarcar «Share document root».
2. Git™ Version Control › Create: clonar `https://github.com/pauloavresende-ai/plresende-comunicacao.git` para `repositories/plresende-comunicacao` (o repositório tem de estar público, ou usar chave SSH).
3. Manage › Pull or Deploy › Deploy HEAD Commit.
4. SSL/TLS Status › Run AutoSSL.
5. Testar: https://comunicacao.plresende.pt/natal-2026/email.html

## Regras de texto

- Português de Portugal, frases simples, sem superlativos nem números que não se possam provar.
- Cores: laranja `#c44e1b`, laranja escuro `#7a2c0c`, creme `#fff6ee`, dourado `#f3c48a`; letra DM Sans (com Arial como alternativa).
- Assinatura sempre com o slogan: **PL Resende · Tecnologias de Informação · Tecnologia que avança.**
- Contactos: 22 201 2425, WhatsApp 96 340 1241, info@plresende.com, Rua da Alegria, 1035, 4000-048 Porto.
- Emails em tabelas com estilos em linha (para o Outlook) e testados em computador e telemóvel.
- Nunca pôr listas de clientes, emails ou credenciais neste repositório.
