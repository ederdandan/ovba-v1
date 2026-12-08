# OVBA — site oficial (versão do Claude, revisada)

Orquestra de Viola Brasileira de Atibaia · Atibaia/SP · desde 2005
Single-file (`index.html`) + dados em `data/`, pronto para GitHub Pages.

## O que já está neste pacote

- `index.html` — versão do Claude, com o WhatsApp novo **(11) 98181-4474**
  (`wa.me/5511981814474`) em todos os lugares.
- Notas internas removidas da tela (“ilustrativa, troque…”, “Coloque o ID…”).
- Agenda com as datas inventadas de 2027 removidas — agora mostra
  “Datas a confirmar” até as datas reais serem preenchidas no array `AGENDA`.
- Vídeos: `index.html` lê `data/videos.json` e mostra os 4 últimos vídeos
  do canal. Se o JSON falhar, usa os 4 últimos reais como reserva
  (Violerim / Projeto Culturando OVBA, jul/2026).
- Fotos: `index.html` lê `data/photos.json`. Sem fotos reais ainda —
  ver “Instagram” abaixo.

## Publicar no GitHub Pages

Repo esperado: `ederdandan/ovba-v1` — **em 08/12/2026 ele não existia
na conta ederdandan (conferido via `gh repo list`, 56 repos, nenhum
`ovba-v1`) e `ederdandan.github.io/ovba-v1/` retornava 404.** Antes de
subir, confirme o nome do repo ou crie-o; depois:

```bash
cd ovba-v1
git init && git add . && git commit -m "Site OVBA v1"
git branch -M main
git remote add origin https://github.com/ederdandan/ovba-v1.git
git push -u origin main
# Settings > Pages > Deploy from a branch > main / (root)
```

## Vídeos sempre atualizados — como funciona

O YouTube tem RSS público, sem chave de API:
`https://www.youtube.com/feeds/videos.xml?channel_id=UC9Tu4fLFJg42OkiFVKhmjgA`
(canal “Ponto de Cultura OVBA”).

A Action `.github/workflows/update-videos.yml` roda todo dia às 09h
(Brasília), lê esse RSS e atualiza `data/videos.json` com os 4 vídeos
mais recentes. O site lê o JSON local — sem CORS, sem chave, sem
depender de serviço de terceiro. Para testar agora: Actions > Run workflow.

Últimos vídeos conferidos em 08/12/2026 (RSS):
1. A Barata Diz que Tem | Violerim — 01/07/2026 — `2qXk-Lxwx4s`
2. Peixe Vivo | Violerim — 01/07/2026 — `GOCaVJFZgdM`
3. Andorinha Preta | Violerim — 30/06/2026 — `cWKjmMRLLlE`
4. Estória da Coca (Abóbora) | Violerim — 30/06/2026 — `33-WmsDl0rs`

## Fotos do Instagram sempre atualizadas — o limite real

O Instagram **não tem feed público** como o YouTube. Não há RSS, e
raspar `instagram.com` é bloqueado. O automático só funciona com:

1. A conta @ovba.atibaia como conta profissional/business, ligada a uma
   Página do Facebook;
2. Um token de acesso da Meta Graph API (`instagram_basic` /
   `instagram_manage_insights`), salvo como secret no repo;
3. Uma Action que chama
   `https://graph.instagram.com/me/media?fields=id,caption,media_url,permalink,timestamp`
   e grava `data/photos.json` no formato:
   `{"photos": [{"caption": "...", "url": "https://www.instagram.com/p/...", "img": "https://...jpg"}]}`.

Enquanto não houver esse token, `data/photos.json` é atualizado manualmente
a cada post (copiar link + imagem de capa) — já está preenchido com os
4 posts mais recentes conferidos em 08/12/2026, e o site mostra esses
cartões com link direto para cada post no Instagram.

## Links das redes no site — conferidos

- YouTube: https://www.youtube.com/@ovba.atibaia ✓ (canal Ponto de Cultura OVBA)
- Instagram: https://www.instagram.com/ovba.atibaia ✓ (1.484 seguidores, 411 seguindo em 08/12/2026)
  Últimos posts conferidos: 23/11/2026 Violerim (18/12), 20/11/2026 Domingo Livre
  (06/12), 15/09/2026 Artesanato no Festival de Artes, 13/09/2026 JSG Classic.
  Estão em data/photos.json, com link direto para cada post.
- Facebook: https://www.facebook.com/ovba.atibaia ✓
- WhatsApp: https://wa.me/5511981814474 (novo, trocado em 08/12/2026)
