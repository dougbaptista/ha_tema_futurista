# Doug Futurista — tema para Home Assistant

Tema escuro em **vidro azul-marinho** para o Home Assistant: cartões translúcidos com borda ciano,
menu lateral e barra do topo combinando, e um fundo com grade de circuito feito só com CSS
(nenhuma imagem para baixar). Vale para os painéis, as páginas de área, as configurações e os diálogos.

Feito pelo canal **[Doug Smart Home](https://www.youtube.com/@dougsmarthome)**.

![Página de área com o tema Doug Futurista](https://raw.githubusercontent.com/dougbaptista/ha_tema_futurista/main/images/area.png)

![Configurações com o tema Doug Futurista](https://raw.githubusercontent.com/dougbaptista/ha_tema_futurista/main/images/configuracoes.png)

## Instalação

### Pelo Marketplace (recomendado)

1. No Home Assistant, abra **Configurações → Marketplace**.
2. Procure **Doug Futurista** e instale.
3. Rode a ação `frontend.reload_themes` (ou reinicie o Home Assistant).

No Home Assistant 2026.10 ou anterior, o caminho é o mesmo pelo **HACS**: procure **Doug Futurista** e baixe.

### Manual

1. Copie `themes/doug-futurista.yaml` para a pasta `themes/` da sua configuração.
2. Garanta que o `configuration.yaml` carrega os temas:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

3. Reinicie o Home Assistant (ou rode `frontend.reload_themes`).

## Como usar

- **Só para você:** clique no seu nome (canto de baixo do menu) → **Tema** → **Doug Futurista**.
- **Para a casa toda:** rode a ação abaixo em **Ferramentas → Ações**. Quem estiver com "Padrão do servidor" passa a ver o tema.

  ```yaml
  action: frontend.set_theme
  data:
    name: Doug Futurista
  ```

  Repita com `mode: dark` para valer também no modo escuro.

## Vidro de verdade (opcional)

O desfoque atrás dos cartões e da barra do topo usa o **[card-mod](https://github.com/thomasloven/lovelace-card-mod)**.
Sem ele, o tema funciona igual, só sem o desfoque.

1. Instale o **card-mod** pelo Marketplace.
2. Para o card-mod valer no tema (e não só nos cartões de um painel), carregue-o como módulo do frontend no
   `configuration.yaml`, embaixo de `frontend:`:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
     extra_module_url:
       - /local/community/lovelace-card-mod/card-mod.js
   ```

3. Reinicie o Home Assistant uma vez.

O efeito aparece mais com uma imagem no fundo (veja abaixo). Com a grade padrão, que é quase transparente, ele é discreto.

## Mudar a cor de destaque

Quer na cor do seu time? No arquivo `doug-futurista.yaml`, troque os dois valores marcados com `DESTAQUE`
(`primary-color` e `accent-color`) e rode `frontend.reload_themes`. Botões, abas, menu, interruptores, bordas e a grade
do fundo seguem essas duas linhas.

## Outros ajustes

- **Transparência dos cartões:** os números `0.78` em `card-background-color` e `ha-card-background`. Menor = mais vidro.
- **Cantos:** `ha-card-border-radius` (`18px`). Menor = mais quadrado.
- **Imagem no fundo:** coloque a imagem em `www/` e troque o `lovelace-background` por
  `lovelace-background: center / cover no-repeat url("/local/fundo.jpg") fixed`.

## Não perca suas mudanças

Atualizar o tema pelo Marketplace substitui o arquivo `themes/doug-futurista/doug-futurista.yaml`. Para personalizar sem
perder nada, salve uma cópia com outro nome dentro de `themes/` (por exemplo `themes/minha-casa.yaml`), troque a primeira
linha `Doug Futurista:` por `Minha Casa:` e rode `frontend.reload_themes`. O tema "Minha Casa" aparece na lista e nenhuma
atualização mexe nele.

## Cartões (button-card)

Além do tema, o repositório traz os **cartões do vídeo** em [`cards/`](cards):

| arquivo | o que é |
|---|---|
| [`doug-futurista-cards.yaml`](cards/doug-futurista-cards.yaml) | 9 modelos do button-card: `fx_pill`, `fx_pessoa`, `fx_cotacao`, `fx_aspirador`, `fx_ambiente`, `fx_luz`, `fx_sensor`, `fx_acesso`, `fx_pilula` (as variáveis de cada um estão no topo do arquivo) |
| [`exemplo-home.yaml`](cards/exemplo-home.yaml) | uma Home completa usando os modelos: faixa com hora, pílulas, pessoas, aspirador, cotações, luzes, segurança e ambientes, em grade que se adapta ao celular |

Precisa de **button-card** e **layout-card** (os dois no Marketplace); o **card-mod** é opcional.

1. Painel → editar → ⋮ → **Editor de configuração RAW**.
2. No topo, cole `button_card_templates:` e, embaixo (com 2 espaços), o conteúdo de `doug-futurista-cards.yaml`.
3. Dentro de `views:`, cole a view de `exemplo-home.yaml`.
4. Troque os `entity_id` de exemplo (`person.voce`, `light.sala_teto`, ...) pelos da sua casa.
   Entidade que não existir aparece como "entidade não encontrada", em vez de quebrar o cartão.

---

## English

**Doug Futurista** is a dark navy glass theme for Home Assistant: translucent cards with a cyan border,
matching sidebar and header, and a CSS-only circuit-grid background (no image to download).
Install it through **Settings → Marketplace** (search for *Doug Futurista*; HACS on older versions) or copy
`themes/doug-futurista.yaml` into your `themes/` folder. Optional: install **card-mod** for the frosted-glass blur and load it with `frontend: extra_module_url: - /local/community/lovelace-card-mod/card-mod.js` (restart once).
Change the accent color by editing the two `DESTAQUE` values.

## Créditos e licença

Criado por [Douglas Baptista](https://dougsmarthome.com.br) (Doug Smart Home).
Licença [Apache 2.0](LICENSE). Se fizer fork ou redistribuir, mantenha o arquivo
[NOTICE](NOTICE) e indique que o projeto se baseia neste, com link para o original.
