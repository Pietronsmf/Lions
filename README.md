# Portal do Distrito LC-1 de Lions Clubes Internacional

Recriação do site institucional do DLC-1, site estático, sem build, sem dependências.
Todo o conteúdo veio do site original (`lionsclubes-dlc1.org`), reorganizado em seções.

---

## Como abrir

**Modo mais simples:** dê dois cliques em `index.html`. Funciona sem servidor.

**Com servidor local** (recomendado para testar como ficará publicado):

```bash
npx serve .
```

## Como publicar

É um site 100% estático: basta enviar a pasta inteira por FTP para a hospedagem,
ou conectá-la ao Netlify, Vercel, GitHub Pages ou Cloudflare Pages. Nada a compilar.

- **Endereços antigos continuam funcionando.** O `.htaccess` (Apache, a hospedagem atual)
  e o `_redirects` (Netlify/Cloudflare) redirecionam as páginas do site anterior, como
  `/FAF/FUNDACAO_ARMANDO_FAJARDO_LIONS_CLUBES.html`, para as novas. Páginas de clubes que
  no site antigo estavam "em construção" vão para a lista de clubes. Links já compartilhados
  e resultados do Google não quebram. No GitHub Pages esses arquivos não têm efeito.
- **Imagem de compartilhamento** (WhatsApp, Facebook): `assets/img/marcas/og-dlc1.jpg`,
  referenciada com o endereço completo `https://www.lionsclubes-dlc1.org/...`. Se o site for
  publicado em outro domínio, troque esse endereço nas páginas (busque por `og:image`).

---

## Estrutura

```
Lions/
├── index.html              Notícias (home)
├── distrito.html           Somos o DLC-1, missão, valores, estrutura
├── dirigentes.html         Governadores de 1952 até hoje (com busca)
├── governadora.html        Mensagem da Governadora + pin oficial
├── faf.html                Fundação Armando Fajardo
├── clubes.html             Lions, Leo e Castores (com busca e filtros)
├── causas.html             As oito causas globais
├── lideranca.html          Cursos de desenvolvimento da liderança
├── subsidios.html          Subsídios da LCIF
├── alac.html               Academia de Letras, Artes e Ciências
├── doe.html                Doe com segurança
├── editorial.html          Editorial do portal
├── clube-flamengo.html          ┐
├── clube-ama-xerem.html         │
├── clube-recreio.html           │ Páginas de clubes
├── clube-quitandinha.html       │ (Recreio traz a Ação Social do Terreirão,
├── clube-princesa-do-leme.html  │  usada também pelos outros clubes que a realizam)
├── clube-sao-cristovao.html     │
├── clube-vozes-da-polio.html    │
├── clube-sernambetiba.html      │
├── clube-taquara.html           ┘
├── noticia.html            Página de uma notícia (noticia.html?id=...), montada por site.js
├── 404.html                Página de erro com a marca
├── .htaccess               Redirecionamentos 301 do site antigo (Apache) e cache
├── _redirects              Os mesmos redirecionamentos para Netlify/Cloudflare
├── favicon.ico, site.webmanifest   Ícone DLC1 (púrpura sobre amarelo)
└── assets/
    ├── css/estilo.css      Design system (tokens, componentes, temas)
    ├── js/dados.js         ★ TODO O CONTEÚDO EDITÁVEL
    ├── js/site.js          Montagem da interface e interações
    └── img/                Fotos em WebP (noticias, anuncios, clubes), logos e ícones
```

---

## Como atualizar o conteúdo

Quase tudo se edita em **um único arquivo**: `assets/js/dados.js`.
Ele é um arquivo de texto comum, abra em qualquer editor, altere e salve.

### Publicar uma notícia

Adicione um bloco no **início** da lista `noticias` (o primeiro aparece primeiro no site):

```js
{
  id: 'nome-curto-sem-espacos',
  categoria: 'Saúde',                       // Saúde | Liderança | Distrito | Inclusão | Cultura | Internacional
  titulo: 'Título da notícia',
  resumo: 'Um parágrafo descrevendo a ação, com os nomes dos companheiros envolvidos.',
  imagem: 'assets/img/noticias/arquivo.webp', // coloque a foto nessa pasta (de preferência WebP)
  url: 'clube-flamengo.html',                // opcional, página interna ou link externo
  rotuloLink: 'Saiba mais',                  // opcional, texto do botão
  nota: 'Galeria de fotos',                  // opcional, texto no lugar do botão quando não há url
  ajuste: 'conter', fundo: '#000000',        // opcional, para artes com texto: mostra a imagem
                                             //   inteira, sem cortar, sobre a cor da própria arte
  posicao: 'top'                             // opcional, recorta a partir do alto (capas de vídeo
},                                           //   com título em cima)
```

A categoria vira automaticamente um filtro na home. Categoria nova = filtro novo, sem mexer em código.

### Incluir ou corrigir um clube

Na lista `clubes`:

```js
{ nome: 'LC RJ Exemplo', tipo: 'lions' },                              // tipo: lions | leo | castor
{ nome: 'LC RJ Exemplo', tipo: 'lions', pagina: 'clube-exemplo.html' } // se o clube tiver página própria
{ nome: 'LC RJ Exemplo', tipo: 'lions', pagina: 'https://site-do-clube.org/',
  rotuloPagina: 'Site do clube' }                                       // link externo, com texto próprio
```

Os contadores da página de clubes (121 / 10 / 29) se recalculam sozinhos.

### Registrar um novo governador

No **início** da lista `governadores`, o primeiro da lista é marcado como "Gestão atual":

```js
{ periodo: '2027/2028', nome: 'GD CaL Fulana de Tal', pagina: 'governadora.html' },
```

### Trocar a arte de um apoiador

Na lista `apoiadores`. O campo `fundo` é opcional e serve para artes que já vêm
com cor de fundo própria, evitando tarjas brancas em volta da imagem:

```js
{ nome: 'Nome do apoiador',
  imagem: 'assets/img/anuncios/arquivo.png',
  url: 'https://site-do-apoiador.com/',
  fundo: '#14305c' }   // opcional
```

### Trocar telefone, e-mail, endereço ou redes sociais

Tudo fica no bloco `instituicao`, no topo do arquivo. Mudou ali, muda no cabeçalho
e no rodapé de todas as páginas de uma vez. O canal **Envie sua notícia** (e-mail e
WhatsApp da #oMINIMÍDIA) fica em `instituicao.envieNoticia` e aparece abaixo das
notícias na home e no rodapé.

### Criar a página de um novo clube

Duplique `clube-flamengo.html`, troque o texto, e aponte o clube para ela em `dados.js`
usando o campo `pagina`.

---

## Identidade visual

O site usa os pantones oficiais do Lions International e segue o padrão das artes do
Instagram [@distritolc1](https://www.instagram.com/distritolc1):

- **Royal Azure** `#0A3DAA` como base da marca, com brilho `#1a52c2` no centro e `#05215e`
  nas bordas das faixas azuis.
- **Yellow Superstar** `#F9C911` como única cor de destaque (botões principais, régua sob os
  títulos, sóis). Para texto pequeno sobre azul usa-se `#fbd54a`, que mantém contraste AA
  mesmo no ponto mais claro do gradiente.
- **Laviathan Purple** `#8A2993` em papel restrito: etiquetas de categoria das notícias,
  marcador dos Leo Clubes e o ícone DLC1 (púrpura sobre amarelo, 4,8:1). No tema escuro
  vira `#d08cd8` para manter o contraste.
- **Sol de raios** (`assets/img/marcas/raios-sol.svg`) surgindo dos cantos das faixas azuis,
  sempre do lado oposto ao texto. Um grão finíssimo tira o aspecto de gradiente digital.
- **Palavra-chave destacada** no título: envolva o trecho em `<span class="realce">…</span>`.
- **Régua dourada** sob os títulos de seção, aplicada automaticamente.

### Regras do sistema

Estão escritas no topo de `assets/css/estilo.css`. Em resumo:

- **Tipografia oficial do Lions**: Helvetica Neue em tudo, de títulos a textos de apoio;
  Arial é a alternativa oficial (Windows) e Roboto cobre o Android. São fontes do sistema:
  nada a baixar, nenhuma requisição a terceiros. Pesos usados: regular, médio e negrito.
- **Formas**: botões, chips e busca em pílula; etiquetas com 6px; cartões com 20px;
  blocos de destaque com 28px. Cartões e blocos usam borda única de 1px, sem anel duplo.
- **Leitura**: texto base de 17px e resumos de 16px, pensando no público mais velho.
- **Hierarquia**: seções de conteúdo com título à esquerda; faixas de chamada (causas,
  convite) centralizadas. Seções de apoio, como a dos patrocinadores, usam o cabeçalho
  compacto (`.cabecalho-secao--compacto`) para não disputar com as notícias.
- **Ações**: a ação principal de cada bloco é um botão; a secundária é um link com seta
  (`.link-seta`). O botão dourado leva a seta num círculo próprio (`.botao--com-icone`).
- **Rótulos acima dos títulos** (`.sobretitulo`): no máximo um a cada três seções. O do topo
  de cada página identifica a página; nas seções, o próprio título deve bastar.
- **Ícones**: [Phosphor](https://phosphoricons.com), estilo regular (licença MIT). Para um
  ícone novo, baixe o SVG de `cdn.jsdelivr.net/npm/@phosphor-icons/core@2/assets/regular/`.
- **Movimento**: só `transform` e `opacity`; toque responde no `:active`; hover só existe
  em dispositivos com mouse. Com "reduzir movimento" ligado, os deslocamentos somem e ficam
  apenas as transições de opacidade.

### Linha do tempo das notícias

- **Topo, como num portal**: a primeira notícia com `destaque: true` vira a manchete, só de
  texto, com o tema em cima e o título grande em azul. Ao lado (embaixo, no celular) fica a
  vitrine: as duas próximas notícias que têm foto e link, com o título branco sobre a foto.
  Artes com texto (`ajuste: 'conter'`) e anúncios não entram na vitrine, porque o título por
  cima ficaria ilegível. As demais notícias seguem na ordem de `dados.js`.
- **Blocos de notícia**, como num portal: foto, tema e título, sem o resumo na grade.
  No celular as fotos ocupam a largura toda (pedido de leitores mais velhos), com letra base
  de 18px.
- **Manchete**: a primeira notícia com `destaque: true`. Com `imagem`, mostra a foto grande;
  sem imagem, fica só com o texto. Notícia ainda sem foto aparece na grade com o emblema.
- **Texto completo**: o campo opcional `texto` (lista de parágrafos) aparece na página da
  notícia; o `resumo` continua curto, para os cartões. Na manchete sem link, aparece o botão
  "Ler a notícia completa".
- **Clique vai direto para a notícia**: se ela tem `url` (vídeo, página do clube, site
  externo), o clique leva para lá; se não tem, abre a página própria da notícia,
  `noticia.html?id=<id>`, com foto, data, texto completo e as notícias vizinhas (mais
  recente e mais antiga). Esse endereço serve para compartilhar no WhatsApp. Links antigos
  no formato `index.html#noticia-<id>` levam à mesma página.
- **Na home** aparecem as 10 primeiras; o botão "Ver todas as notícias" revela o resto.
  Escolher um tema também mostra todas daquele tema. (O número 10 aparece em dois lugares:
  `LIMITE` em `site.js` e a regra `nth-child(n+11)` em `estilo.css`.)
- **Manchete e anúncio** mostram o resumo no próprio cartão, com "Continuar lendo" quando
  o texto é cortado.
- **Fotos** aparecem com as cores reais, sem véu por cima.
- **Anúncio de patrocinador**: uma notícia com o campo `anuncio` vira uma faixa compacta, com
  selo "Patrocinador", tom dourado e a marca com botão para o site do patrocinador:

  ```js
  anuncio: {
    marca: 'Instituto Flumignano de Medicina',
    logo: 'assets/img/anuncios/instituto-flumignano.webp',
    fundo: '#14305c',                          // opcional, cor por trás da logo
    url: 'https://www.medicina.flumignano.com/',
    rotulo: 'Conhecer o Instituto'
  }
  ```

### Acesso aos clubes (logo abaixo das notícias)

- **Bento**: à esquerda, o cartão azul "Acesse os Lions Clubes do DLC-1", com busca de clube
  (envia para `clubes.html?busca=...`) e os números de Lions, Leo e Castores, que abrem a
  lista já filtrada (`clubes.html?tipo=leo`). À direita, Doe, Liderança e Subsídios numa
  lista com ícone, texto e seta.
- `clubes.html` aceita `?busca=` e `?tipo=` (lions, leo, castor): já abre filtrada e rola
  até a lista.
- **Moldura dupla** (`.moldura` + `.moldura__nucleo`): casca translúcida com contorno fino e o
  núcleo dentro, com cantos concêntricos. Usada no acesso e nos patrocinadores.
- **Patrocinadores**: selo "Patrocinadores" acima do título e o convite "Quer patrocinar o
  site? Fale com o Distrito", que abre o pop-up de contato.

### Fim da home

- **Patrocinadores** ("Quem caminha ao nosso lado"): uma barra única, com os logos separados
  por linhas finas. No computador todos aparecem lado a lado; no celular a barra desliza com o
  dedo e para encaixada em cada logo. Basta incluir o apoiador em `apoiadores`, no `dados.js`.
- **Causas globais**: título e texto em cima, botão à direita; as oito causas num painel só,
  dividido em células (4 colunas no computador, 2 no celular). Cada causa é um atalho para o
  seu trecho em `causas.html` (por exemplo `causas.html#meio-ambiente`).
- **Sem traço dourado** sob os títulos dessas duas seções (classe `sem-regua`).
- **Editorial e convite lado a lado**: a citação num cartão claro, com aspas douradas, e o
  convite "Existe, sim, gente…" no cartão azul. No celular, um embaixo do outro.

## Versão mobile

Testado de 320px a 1600px, em todas as páginas, sem rolagem horizontal.

- **Cabeçalho**: faixa própria de até 1320px, mais larga que o corpo do site, senão o menu
  e o botão de contato não caberiam. Abaixo de 1340px o botão fica só com o ícone e o
  subtítulo da marca recolhe; abaixo de 1180px o menu vira gaveta lateral; no celular
  (até 760px) a marca vira a logo com a sigla **DLC-1** ao lado.
  Quem empurra os botões para a direita é a marca (`margin-right:auto`), não o menu:
  como o menu some abaixo de 1180px, os botões ficavam grudados na logo.
- **Alvos de toque** de no mínimo 44px; botões ocupam a largura toda.
- **Painel de busca e filtros**: em coluna, com `flex-wrap:nowrap` e `flex:0 0 auto` nos
  filhos. Sem isso, o eixo principal vira o vertical e o `flex:1 1 260px` do campo de
  busca vira 260px de *altura*, soltando a lupa do input.
- **Faixa de chips** rola na horizontal, com `min-width:0` para encolher em vez de
  esticar a página, e barra de rolagem fina.
- **Grades** usam `minmax(min(310px,100%),1fr)`: sem o `min()`, a coluna mínima fixa
  estoura telas de 320px.
- **Cartão em destaque**: `min-height` zerado no celular, porque junto de `aspect-ratio`
  ele derivava a largura (230 × 1.6 = 368px) e passava da coluna.
- **Índice das páginas longas** aparece **antes** do texto, compacto e com rolagem própria.
- **Logos dos apoiadores** em duas colunas, com a última linha centralizada; demais
  grades em coluna única.
- **Notícias**: linhas compactas com miniatura, resumo em 3 linhas (ver "Linha do tempo").
- **Clubes com página**: o link fica embaixo do nome, que assim não quebra em 3 linhas, e a
  linha inteira é clicável.
- **Sóis de raios** reduzidos abaixo de 900px, com o deslocamento proporcional ao tamanho
  (metade do sol para fora). No hero do celular só fica o sol de baixo, porque o de cima
  bateria no selo do ano leonístico.

## Depois de publicar uma alteração

HTML, CSS e JavaScript são sempre revalidados (`.htaccess`): o navegador pergunta ao
servidor se o arquivo mudou e só baixa de novo quando mudou. Assim uma notícia nova em
`dados.js` aparece na hora para todo mundo.

As páginas também chamam `estilo.css?v=20261214c`, `dados.js?v=…`, `site.js?v=…` e os
ícones com `?v=dlc1`. Isso força a troca para quem guardou a versão antiga antes desta
regra existir. Numa mudança grande de visual, trocar essa data (buscar e substituir em
todas as páginas) é uma garantia extra; para o dia a dia não é preciso.

## Recursos da interface

- **Botão "Contato"** no cabeçalho: abre uma janela com telefone, WhatsApp, e-mail,
  endereço e redes sociais. Fecha com Esc, com o X ou clicando fora. No celular o mesmo
  botão aparece dentro do menu lateral. Os dados vêm do bloco `instituicao`.
- **Tema claro e escuro**, botão no cabeçalho; a escolha fica salva no navegador.
- **Busca instantânea** em clubes e governadores, com tolerância a acentos
  (digitar "petropolis" encontra "Petrópolis").
- **Filtros por categoria** nas notícias e por tipo nos clubes.
- **Índice lateral automático** nas páginas longas, gerado a partir dos títulos.
- **Barra de progresso de leitura** e botão "voltar ao topo".
- **Menu lateral no celular**, fecha com Esc ou toque fora.
- **Acessibilidade**: link "pular para o conteúdo", navegação por teclado, foco visível,
  rótulos ARIA, respeito a `prefers-reduced-motion`.
- **Impressão**: folha de estilo dedicada, as páginas de texto saem limpas no papel e em PDF.

---

## Créditos do conteúdo

Todo o texto, as fotos e os dados são do site oficial do Distrito LC-1 de Lions Clubes
Internacional, operado sob concessão de direitos outorgada à FAF, Fundação Armando
Fajardo de Lions Clubes.
