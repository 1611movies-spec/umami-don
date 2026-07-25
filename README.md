# Umami Don — site

Site estático (HTML/CSS/JS, sem build) para o Umami Don — cozinha japonesa na
Rua dos Aranhas 16, 9000-044 Funchal, Madeira.

## Estrutura

```
index.html              Página principal
menu.html               Menu completo (8 categorias, 54 itens)
.gitignore

umami_hero.jpg          Hero — desktop (1920px)
umami_hero_mobile.jpg   Hero — crop vertical para mobile (900px)
umami_chef.jpg          Secção "A casa" — chef ao balcão
umami_sala.jpg          Faixa larga — sala
umami_fachada.jpg       Secção "Visitar" — esplanada

act_mesa.jpg            Bloco de ação — Reservar
act_sushi.jpg           Bloco de ação — Menu
act_takeaway.jpg        Bloco de ação — Entrega

dish_bao_camarao.jpg    Carrossel de favoritos (8 pratos)
dish_ramen_kimchi.jpg
dish_tataki.jpg
dish_combinado.jpg
dish_gyoza.jpg
dish_bao_porco.jpg
dish_yakisoba.jpg
dish_korokke.jpg
```

Todos os ficheiros têm de ficar na **mesma pasta** — os caminhos são relativos.

## Como correr localmente

Abrir `index.html` no browser funciona. Para testar o iframe do mapa sem
avisos, servir por HTTP:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Notas de manutenção

**Fonte** — Quicksand (Google Fonts), 400 para corpo e 700 para títulos e menu.
Nota: `a`, `button` e `input` têm `font-family` declarada explicitamente,
porque estes elementos não herdam a fonte do `body`.

**Barra da Madeira** (base do hero) — três blocos alimentados por APIs públicas:
- Notícias: RSS de dnoticias.pt, funchalnoticias.net e jm-madeira.pt via `api.rss2json.com`
- Câmbio: `api.frankfurter.dev` (base EUR)
- Meteorologia: `api.open-meteo.com` (timezone Atlantic/Madeira), escondida no mobile

O scroll é movido por JS (`window.__startMarquee`) em px/segundo constante, não
por `animation-duration` do CSS. Cache em localStorage: notícias 15min,
câmbio 1h, tempo 1h.

**Carrossel de favoritos** — os dados dos 8 pratos estão no array `FAVS` no fim
do `index.html` (nome PT/EN, preço, descrição, ingredientes, imagem). Para
alterar preços ou pratos, editar aí.

**Reservas** — o modal monta uma mensagem e abre o WhatsApp. Não há backend
nem email; o número está no `sendReserva()`.

**Idiomas** — PT/EN via atributos `data-pt` / `data-en` nos elementos `.i18n`.
A escolha fica em localStorage (`umami_lang`).

## Pendente

- [ ] Contas de **X** e **LinkedIn** ainda não existem — os links no bloco
      `<aside class="follow">` do hero apontam para URLs provisórios
      (`x.com/umamidon`, `linkedin.com/company/umamidon`). Atualizar quando
      as contas forem criadas, ou remover os dois ícones.
- [ ] O link de **Glovo** aponta para `glovoapp.com` genérico — trocar pelo
      URL da página do restaurante.
- [ ] O restaurante não tem email conhecido; contacto por telefone,
      Instagram ou WhatsApp.

## Contactos do cliente

- Rua dos Aranhas 16, 9000-044 Funchal
- +351 291 605 110
- Instagram: [@umami.don](https://instagram.com/umami.don)
- Facebook: [umamidonfx](https://www.facebook.com/umamidonfx)
- Horários: Seg–Qui 12–15h e 19–23h · Sex–Sáb até 23h30 · Dom só jantar 19–23h
- Entregas: Glovo
