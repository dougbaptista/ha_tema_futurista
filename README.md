# Doug Temas: Doug Futurista e Doug Neon para Home Assistant

Dois temas escuros no mesmo pacote: o **Doug Futurista** e, a partir da 2.0, o **Doug Neon**. Até a 2.0.0, o pacote se chamava Doug Futurista.

## Doug Futurista

Tema em **vidro azul-marinho** para o Home Assistant: cartões translúcidos com borda ciano,
menu lateral e barra do topo combinando, e um fundo com grade de circuito feito só com CSS
(nenhuma imagem para baixar). Vale para os painéis, as páginas de área, as configurações e os diálogos.

Feito pelo canal **[Doug Smart Home](https://www.youtube.com/@dougsmarthome)**.

![Página de área com o tema Doug Futurista](https://raw.githubusercontent.com/dougbaptista/ha_tema_futurista/main/images/area.png)

![Configurações com o tema Doug Futurista](https://raw.githubusercontent.com/dougbaptista/ha_tema_futurista/main/images/configuracoes.png)

## Doug Neon

Grafite quase preto com brilho roxo nas bordas da tela, cartões em relevo, ícones em círculos rebaixados, lilás como
destaque e ciano como segunda cor. Os cartões `fx_*` mudam junto com o tema.

Com os [Doug Cards](https://github.com/dougbaptista/ha_doug_cards), instalados à parte:

![Tema Doug Neon com os Doug Cards](https://raw.githubusercontent.com/dougbaptista/ha_tema_futurista/main/images/neon-doug-cards.jpg)

Com os cartões `fx_*` deste repositório, mais simples:

![Home de exemplo com o tema Doug Neon](https://raw.githubusercontent.com/dougbaptista/ha_tema_futurista/main/images/neon.jpg)

## Privacidade

O modelo `fx_pessoa` mostra foto, onde a pessoa está, bateria e passos, lidos do seu Home Assistant. Nada é gravado nem enviado pelos cartões.
Se você usar em `foto` um endereço da internet, o navegador busca a imagem nesse site. Fotos em `/local/` abrem sem login para quem souber o endereço.
Quem acessa o painel vê esses dados: combine com as pessoas da casa.

## Vindo da 1.x

- **Menu, topo e janela de detalhes em relevo** vêm com os [Doug Cards](https://github.com/dougbaptista/ha_doug_cards), que também trazem termostato circular e cartões com barra. Sem eles, o tema muda só as cores.
- **O tema Doug Futurista não mudou.** O Doug Neon só aparece se você escolher.
- **Mais seguro:** no `fx_acesso`, portão e porta agora abrem os detalhes ao tocar. Antes, um relé `switch` acionava com um toque só. Vale depois de colar os cartões de novo.
- **O Marketplace atualiza só os temas.** Para os cartões `fx_*` acompanharem o Doug Neon, cole de novo o conteúdo de
  [`cards/doug-futurista-cards.yaml`](cards/doug-futurista-cards.yaml) no painel, uma vez. Nomes e variáveis são os mesmos.
  Se você editou os modelos, guarde uma cópia antes.
- **Sem colar de novo**, os cartões continuam funcionando, em azul-marinho, mesmo no Doug Neon.
- **Corrigido:** no Home Assistant 2027.1, o `fx_aspirador` podia abrir com o erro "Custom element doesn't exist:
  horizontal-stack" no lugar dos botões.

## Instalação

### Pelo Marketplace (recomendado)

1. No Home Assistant, abra **Configurações → Marketplace**.
2. Procure **Doug Temas** e instale. Se não aparecer, procure pelo nome antigo, **Doug Futurista**.
3. Rode a ação `frontend.reload_themes` (ou reinicie o Home Assistant).

No Home Assistant 2026.10 ou anterior, o caminho é o mesmo na loja da comunidade que você já tem instalada: procure **Doug Temas** (ou **Doug Futurista**, o nome antigo) e baixe.

### Manual

1. Copie `themes/doug-futurista.yaml` para a pasta `themes/` da sua configuração.
2. Garanta que o `configuration.yaml` carrega os temas:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

3. Reinicie o Home Assistant (ou rode `frontend.reload_themes`).

## Como usar

- **Só para você:** clique no seu nome (canto de baixo do menu) → **Tema** → **Doug Futurista** ou **Doug Neon**.
- **Para a casa toda:** rode a ação abaixo em **Ferramentas → Ações**. Quem estiver com "Padrão do servidor" passa a ver o tema.

  ```yaml
  action: frontend.set_theme
  data:
    name: Doug Futurista
  ```

  Repita com `mode: dark` para valer também no modo escuro.

## Vidro de verdade (opcional, Doug Futurista)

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

## Mudar a cor de destaque (Doug Futurista)

Quer na cor do seu time? No arquivo `doug-futurista.yaml`, troque os dois valores marcados com `DESTAQUE`
(`primary-color` e `accent-color`) e rode `frontend.reload_themes`. Botões, abas, menu, interruptores, bordas e a grade
do fundo seguem essas duas linhas.

## Outros ajustes

- **Transparência dos cartões:** os números `0.78` em `card-background-color` e `ha-card-background`. Menor = mais vidro.
- **Cantos:** `ha-card-border-radius` (`18px`). Menor = mais quadrado.
- **Imagem no fundo:** coloque a imagem em `www/` e troque o `lovelace-background` por
  `lovelace-background: center / cover no-repeat url("/local/fundo.jpg") fixed`.

## Cores dos cartões no seu próprio tema

Os cartões `fx_*` leem as variáveis abaixo. Sem elas, usam as cores do Doug Futurista. Para criar a sua versão, copie o bloco
`Doug Neon` com outro nome (no título e em `card-mod-theme`) e mude os valores. Defina todas: a que faltar volta para o azul-marinho.

| variável | o que muda |
|---|---|
| `fx-superficie`, `fx-superficie-2`, `fx-superficie-ativa` | fundo dos cartões grandes, dos botões e do que está ligado |
| `fx-borda`, `fx-sombra`, `fx-raio`, `fx-desfoque` | cor da borda, sombra, cantos e desfoque (`fx_sensor` e `fx_acesso` usam a sombra de `ha-card-box-shadow`) |
| `fx-texto`, `fx-texto-2`, `fx-icone` | texto principal, texto secundário e ícone em repouso |
| `fx-destaque`, `fx-ativo` | botões do aspirador; movimento e "na base" |
| `fx-disco`, `fx-disco-sombra`, `fx-disco-folga`, `fx-brilho` | círculo do ícone (fundo, sombra, tamanho) e brilho do ícone ligado |
| `fx-aceso`, `fx-aberto`, `fx-erro`, `fx-ok`, `fx-indisponivel` | cores dos estados |

Se uma view tiver `theme: Doug Futurista` fixo e o usuário estiver no Doug Neon, os cartões `fx_*` dela seguem o Doug Neon.

## Não perca suas mudanças

Atualizar pelo Marketplace substitui o arquivo `themes/doug-futurista/doug-futurista.yaml`. Para personalizar sem perder nada:

1. Crie outro arquivo dentro de `themes/`, por exemplo `themes/minha-casa.yaml`.
2. Copie para ele **só o bloco** do tema que você vai mudar (`Doug Futurista:` ou `Doug Neon:`), não o arquivo inteiro.
3. Troque o nome na primeira linha e em `card-mod-theme`, por exemplo para `Minha Casa`.
4. Rode `frontend.reload_themes`.

O tema "Minha Casa" aparece na lista e nenhuma atualização mexe nele.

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
Since 2.0 the package also includes **Doug Neon**: soft-relief graphite with purple and cyan. To make the `fx_*` cards follow it, paste `cards/doug-futurista-cards.yaml` into your dashboard again.
Install it through **Settings → Marketplace** (search for *Doug Temas*, formerly *Doug Futurista*; on older versions, the community store you already have) or copy
`themes/doug-futurista.yaml` into your `themes/` folder. Optional: install **card-mod** for the frosted-glass blur and load it with `frontend: extra_module_url: - /local/community/lovelace-card-mod/card-mod.js` (restart once).
Change the Doug Futurista accent color by editing its two `DESTAQUE` values.

## Créditos e licença

Criado por [Douglas Baptista](https://dougsmarthome.com.br) (Doug Smart Home).
Licença [Apache 2.0](LICENSE). Se fizer fork ou redistribuir, mantenha o arquivo
[NOTICE](NOTICE) e indique que o projeto se baseia neste, com link para o original.
