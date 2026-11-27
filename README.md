# Sawaru — Massoterapia & Acupuntura (site institucional)

Refação do site [sawaru.com.br](https://www.sawaru.com.br/) com a estrutura do projeto **Lumina Estética & Bem-estar**, mas com a tonalidade do original da Sawaru: verde-oliva (#1c3c04 / #326c07), creme e dourado suave (#a4994a / #eac461), tipografia Playfair Display + Quicksand/Poppins e um tom de texto mais zen. Foco em SEO e agendamento pelo WhatsApp.

Site estático (HTML + CSS + JS), responsivo, em uma única página. A tonalidade geral segue a página inicial original: fundo verde-oliva profundo (#1c3c04), cabeçalho verde (#326c07), textos creme (#eee8d8) e detalhes em dourado (#a4994a / #eac461).

## Como abrir

Abra `index.html` no navegador. Para testar como site real, rode um servidor local na pasta:

```powershell
python -m http.server 8080
```

Depois acesse `http://localhost:8080`.

## Estrutura

```
index.html              Home, sobre, terapias, equipe, investimento, FAQ e contato
robots.txt              Instruções para rastreadores
sitemap.xml             Mapa do site para o Google
assets/css/style.css    Estilos (paleta original da Sawaru, pegada zen)
assets/js/main.js       Menu mobile, FAQ, header, popup e envio pelo WhatsApp
assets/images/          Fotos da Sawaru (JPG + WebP)
```

A navegação usa âncoras: `#sobre`, `#terapias`, `#massagem-terapeutica`, `#acupuntura`, `#equipe`, `#investimento`, `#faq` e `#contato`.

## Dados usados (conferidos no site original)

| Informação | Valor |
|---|---|
| Nome | Sawaru |
| Telefone / WhatsApp | (61) 99155-0963 — `https://wa.me/556191550963` |
| E-mail | sawaruspa@gmail.com |
| Instagram | @sawaruspa |
| Endereço | SRTV/Norte QD.702, Conj. P, Sala 1041, Asa Norte, Brasília/DF, CEP 70719-900 |
| Funcionamento | Todos os dias, das 9h às 21h |
| Equipe | Rayane França — massoterapia (SENAC-DF, 2010) e Medicina Chinesa (ENAC) |
| Significado | Sawaru vem do japonês: tocar com as mãos, sentir |

## Antes de publicar

- Confira se o domínio em `canonical`, Open Graph, `robots.txt` e `sitemap.xml` continua sendo `www.sawaru.com.br`. Se for publicar em outro endereço, troque em todos os arquivos.
- A seção **Investimento** usa os valores publicados no site original da Sawaru (extraídos das tabelas em iframes da Wix): sessões avulsas de 30/60/90/120 minutos e pacotes de 60 e 90 minutos. Confirme com a equipe antes de publicar, caso os preços tenham mudado.
- As fotos vieram do site original da Sawaru (Wix) e foram salvas em JPG e WebP. A logo redonda do cabeçalho e do rodapé veio da foto de perfil do [@sawaruspa](https://www.instagram.com/sawaruspa/) (`logo-sawaru.jpg` / `.webp`). O favicon usa a logo original do site antigo (`favicon-32.png`, `favicon-64.png` e `apple-touch-icon.png`), embutida em base64 no `index.html` para evitar o cache do antigo “S”.
- E-mail e Instagram aparecem como links ativos na seção de contato e no rodapé (o e-mail abre o app de e-mail com assunto preenchido).
- Se quiser alterar o número do WhatsApp, troque em `index.html` e em `WHATSAPP_NUMERO` dentro de `assets/js/main.js`.
- O mapa exibe uma busca do Google Maps pelo endereço e o botão **Como chegar** usa o link exato da clínica (`https://maps.app.goo.gl/xp1EEy9Cqzrv6cQL9`). Se esse link mudar, troque no botão e no campo `hasMap` do Schema.org.
- O formulário envia nome, telefone, dia/horário desejados (opcionais), terapia e mensagem pelo WhatsApp. Ao lado dele há um botão de contato direto para quem prefere falar na hora.

## SEO incluído

- Título e descrição únicos, canonical, Open Graph, Twitter Card e `robots` index/follow
- Schema.org: `HealthAndBeautyBusiness` (com `sameAs`, `geo`, `hasMap` e a Rayane com `hasCredential`), `WebSite`, `ItemList` e `FAQPage`
- Sitemap XML e `robots.txt`
- Um único H1, hierarquia de títulos, textos completos no HTML
- Imagens com `alt` descritivo, `width`/`height` e `loading="lazy"`
- Links internos por âncoras para cada seção
- Layout responsivo, hero com `preload`, botão fixo de WhatsApp que abre a conversa diretamente e botão de WhatsApp direto no contato
- Contraste de texto verificado (WCAG AA) em todos os elementos, inclusive sobre o fundo creme
- Respeito a `prefers-reduced-motion`
- Lighthouse: 100 em acessibilidade, boas práticas e SEO

## GitHub Pages

- Repositório: https://github.com/Nakshimov/sawaru
- Site publicado: https://nakshimov.github.io/sawaru/

O projeto é estático e usa apenas caminhos relativos, então funciona normalmente no subdiretório `/sawaru/`. Conforme solicitado, `canonical`, Open Graph e `sitemap.xml` permanecem apontando para `www.sawaru.com.br`; se o endereço definitivo passar a ser o GitHub Pages, atualize esses campos antes de indexar.
