# Rochedo

Design system de Filipe Costa, usado pelo [Life OS](https://github.com/soumfilipe/Sdv) (e pelo [Paquiderme](https://github.com/soumfilipe/paquiderme), que está entrando nele como a área Social). CSS puro: não depende de framework.

Desde o **1.0** o Rochedo segue o visual **Vidro**: camadas de vidro translúcido sobre um fundo de cor suave, como nas Human Interface Guidelines da Apple, na fonte do sistema. Este repositório é a fonte da verdade; o design system Vidro no Claude é atualizado a partir daqui.

Documentação ao vivo: `docs/index.html` (publicada no GitHub Pages, em `/docs/`).

## O que tem

| Peça | Arquivo | Conteúdo |
| --- | --- | --- |
| Variáveis | `dist/tokens.css` | cores (claro e escuro), vidro, manchas, sombras, tipografia, raios, alvo de toque (44 px), movimento |
| Fundo | `fundo.css` | `.ro-fundo` no body: cor suave com três manchas; `--tarefas`, `--feeds`, `--social`, `--habitos` |
| Vidro | `vidro.css` | `.ro-vidro` (`--forte`, `--barra`, `--painel`): superfície translúcida avulsa |
| Check | `check.css` | `.ro-check`: círculo de concluir tarefa (`aria-pressed`) |
| Número | `numero.css` | `.ro-numero`: dado em destaque num cartão |
| Semana | `semana.css` | `.ro-semana`: sete dias com o anel do que foi feito |
| Tocador | `tocador.css` | `.ro-tocador`: mini player de áudio acima da barra |
| Aviso (JS) | `dist/aviso.js` | `aviso(texto, { tipo, duracao, acao })` |
| Confirmar (JS) | `dist/confirmar.js` | `confirmar(botao, aoConfirmar, { rotulo, tempo })`: dois toques |
| Folha (JS) | `dist/folha.js` + `folha.css` | `abrirFolha({ titulo, itens, conteudo })`: menu de ações ou formulário curto |
| Rótulo | `rotulo.css` | `.ro-rotulo`: eyebrow em caixa alta; `.ro-secao`: título de seção |
| Barra de status | `barra-status.css` | `.ro-barra-status`: faixa de vidro fixa atrás da barra de status do iPhone |
| Cabeçalho | `cabecalho.css` | `.ro-cabecalho`: título grande de tela; `--barra` para a barra de topo em vidro |
| Cartão | `cartao.css` | `.ro-cartao` de vidro (`--preenchido`, `--clicavel`, `--lista`) |
| Caixa | `caixa.css` | `.ro-caixa` (checkbox/radio) dentro de `.ro-opcao` |
| Avatar | `avatar.css` | `.ro-avatar` redondo (`--pequeno`, `--grande`, `--quadrado`) |
| Progresso | `progresso.css` | `.ro-progresso` sobre `<progress>`; `--feito` |
| Fab | `fab.css` | `.ro-fab`: ação principal flutuante |
| Barra de ações | `barra-acoes.css` | `.ro-barra-acoes`: rodapé de formulário; `--sobre-barra` em telas com a `.ro-barra` (fica acima da navegação no celular) |
| Svelte | `svelte/` | `import { Abas, BotaoConfirmar, Check, Folha, Icone, Interruptor } from 'rochedo/svelte'` (Svelte 5) |
| Barra | `barra.css` | `.ro-barra`: pílula de vidro flutuante com ação central; `--lateral` vira painel de 220 px a partir de 768 px |
| Seletor | `seletor.css` | `.ro-seletor`: `select` nativo estilizado; `--compacto` para uso em frase |
| Faixa | `faixa.css` | `.ro-faixa` (`--erro`, `--alerta`): mensagem fixa até o problema passar, com ação opcional |
| Ícones | `dist/icones.js` | Hugeicons (versão gratuita, MIT): `icone(nome, tamanho)` devolve um `<svg>` |
| Componentes | `dist/rochedo.css` | tudo junto (variáveis + componentes). Hoje: **abas**, **linha de lista**, **chips de filtro**, **selo**, **botões**, **campos**, **interruptor**, **aviso rápido**, **estados** (vazio/erro/carregando) e **ação destrutiva** |

Todo nome começa com `ro-` (`--ro-acento`, `.ro-abas`), para não colidir com o CSS do projeto.

## Como usar

**Sem build** (ex.: Paquiderme): copie `dist/` para o projeto, na versão escolhida, e ligue `rochedo.css`. Fica no repositório do projeto, então funciona offline.

**Com build** (ex.: Life OS):

```sh
npm i github:soumfilipe/rochedo#v1.2.0
```

```js
import 'rochedo';                              // tudo
import { icone } from 'rochedo/icones.js';     // ícones
```

**Fundo:** `<body class="ro-fundo ro-fundo--tarefas">` (ou `--feeds`, `--social`, `--habitos`). Já define fonte, cor do texto e suavização.

**Tema:** automático pela preferência do sistema. Para forçar: `<html data-tema="claro">` ou `<html data-tema="escuro">`.

**Preferências do sistema:** com "reduzir transparência" o vidro vira superfície sólida (`--ro-superficie`); com "aumentar contraste" as bordas e o texto de apoio ficam mais fortes; com "reduzir movimento" as transições param.

## Do 0.x para o 1.0

- **Fontes:** Bricolage Grotesque e JetBrains Mono saíram; a fonte é a do sistema. `rochedo/fontes.css` ficou vazio (apague o import) e `rochedo/fontes/*` não existe mais. `--ro-fonte-titulo` e `--ro-fonte-mono` apontam para `--ro-fonte` até o 2.0.
- **Tema:** o claro é a base e o escuro vem pela preferência do sistema (antes era o contrário); `data-tema` continua forçando.
- **Mesmos nomes, valores novos:** `--ro-fundo`, `--ro-superficie`, `--ro-texto`, `--ro-apoio`, `--ro-borda`, `--ro-acento`, `--ro-perigo` etc. Escala de texto do iOS (`--ro-tam-corpo` 17, `--ro-tam-titulo` 34, `--ro-tam-rotulo` 13, `--ro-tam-pequeno` 15) e `--ro-raio-campo` 12.
- **Barra:** flutua 12 px acima do pé; `--ro-barra-altura` passou para 74 px. Na lateral, use `--ro-barra-largura` (236 px) no padding do conteúdo, em vez de um número fixo.
- **Obsoletos (saem no 2.0):** `--ro-noite`, `--ro-nevoa`, `--ro-roxo`, `--ro-profundo`, `--ro-erro`, `--ro-fonte-titulo`, `--ro-fonte-mono`, `.ro-avatar--redondo`, `.ro-cabecalho__cursor` (escondido).

## Novo no 1.1

- `ro-marca`: selo com iniciais ou ícone sobre a cor de uma fonte, autor ou hábito (`--ro-marca-cor`).
- `ro-habito`: linha de hábito com traços dos últimos dias e botão do dia ou contador (`--ro-habito-cor`).
- `ro-feed`: item de notícia, newsletter ou episódio, com ler depois ou tocar.
- `ro-publicacao`: post do fediverso em vidro, com `ro-aviso-conteudo` e `ro-enquete`.
- Ícones `play`, `book` e `droplet`.

## Novo no 1.2

- **Regra dos cantos:** o que se toca (botões, abas, chips) é pílula; cartões, listas e avisos usam `--ro-raio-card`; folhas e painéis, `--ro-raio-painel`; campos e peças dentro de um cartão, `--ro-raio-campo` ou `--ro-raio-pequeno`. As abas (`.ro-abas`) passaram do raio de campo para pílula, no trilho e na aba atual.
- `--ro-topo-respiro` (16 px): distância entre a área segura do topo e o primeiro elemento sem fundo próprio. Use `calc(env(safe-area-inset-top, 0px) + var(--ro-topo-respiro))`.
- `ro-barra-status`: faixa de vidro fixa com a altura da área segura do topo, para o conteúdo não rolar por baixo do relógio.

## Versões

Cada mudança sai com tag semântica (`v0.2.0`). Projetos fixam a versão e só atualizam quando quiserem.

- **patch**: correção que não muda o visual esperado.
- **minor**: componente ou variável nova.
- **major**: renomear ou remover variável, classe ou ícone.

## Como mexer

1. Edite `src/` (`tokens.css`, `componentes/*.css`, `icones.js`).
2. `npm run build` gera `dist/`. **`dist/` é versionado** (os projetos instalam direto do GitHub), e o CI falha se estiver defasado (`npm run check`).
3. Atualize a página em `docs/` com um exemplo e a regra de uso do que mudou.
4. Mude a versão em `package.json` e crie a tag.

## Regras de componente

- Alvos de toque com no mínimo 44 px; itens dentro de um trilho podem ter 36 px se o trilho somar 44 px.
- Uma fonte só, `--ro-fonte` (a do sistema). `--ro-fonte-codigo` só para código.
- Texto nunca direto sobre as manchas do fundo: sempre dentro de vidro (`.ro-cartao`, `.ro-vidro`).
- `--ro-acento` é o roxo de texto e ícone (passa 4,5:1 nos dois temas); `--ro-acento-cheio` é o roxo de preenchimento, com `--ro-sobre-acento-cheio` em cima. Um botão principal por área de tela.
- Cor só por variável. Nada de valor fixo dentro de componente.
- Estados pela semântica (`aria-current`, `aria-selected`, `aria-pressed`), não por classe, para o CSS e a acessibilidade andarem juntos.

## Próximos componentes

Do Vidro ainda faltam linha de hábito, item de feed, cartão de publicação (com aviso de conteúdo e enquete) e fonte de feed; entram quando as telas do Life OS e do Social forem passadas para o 1.0.

## Licenças

Hugeicons gratuito: MIT.
