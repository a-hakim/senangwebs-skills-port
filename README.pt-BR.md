---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta tradução foi feita com auxílio de tradução automática. O [README em inglês](README.md) é a referência principal. Os exemplos de código e os identificadores da API foram mantidos sem alterações.

Esta é a principal habilidade para todas as bibliotecas SenangWebs. Não repete os detalhes da API. Ajuda-o a escolher a biblioteca certa, e depois envia-o para o `SKILLS.md` da própria biblioteca, que é a referência autorizada.

<a id="how-to-use-this-skill"></a>
## Como usar esta habilidade

1. **Encontre a biblioteca.** Use o nome do pacote (`senangwebs-*`), o`SWM`, `SWN`, ...), o prefixo do atributo (`data-swm-*`), ou o prefixo CSS (`swm-`). Se você está começando com uma tarefa, veja [Escolha por tarefa](#choose-by-task).
2. **Abre o seu `SKILLS.md`** do [catálogo](#library-catalog). Carregue apenas as habilidades necessárias.
3. **Segue essa habilidade.** Quando é diferente da [Convenções partilhadas](#shared-conventions) Abaixo, a biblioteca `SKILLS.md` Ganha.

<a id="naming-scheme"></a>
## Sistema de denominação

Há uma biblioteca para cada letra do alfabeto, e cada prefixo é `sw` mais a primeira letra do nome da biblioteca:

| Peça | Padrão | Exemplo (modelos) |
|---|---|---|
| Pacote / repo | `senangwebs-<name>` | `senangwebs-modals` |
| Nome curto / global | `SW` + primeira letra | `SWM` |
| Atributos HTML | `data-sw<letter>-*` | `data-swm-btn` |
| Classificações CSS | `sw<letter>-*` | `.swm-overlay` |
| Eventos do DOM | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| Arquivos Dist | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

As exceções são enumeradas na secção [Cnotas peculiaridades](#known-quirks).

<a id="library-catalog"></a>
## Catálogo da biblioteca

Cada célula **Skill** liga ao `SKILLS.md` dessa biblioteca no GitHub.

| A chave | Biblioteca | Entrada / global | Usá-lo para | Competências |
|---|---|---|---|---|
| A | Animações | `SWA.init()` | Animação de elementos à medida que rolam na visão, usando atributos de dados | [SKILLS.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | Comprar | `SWB.refresh()` | Uma loja do WhatsApp: catálogos de produtos, carrinhos, filtragem, várias lojas, caixa | [SKILLS.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | Chatbot | `new SWC.SenangWebsChatbot()` | Um chatbot de site que responde por palavra-chave, através de uma IA compatível com o OpenRouter, ou ambos | [SKILLS.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | Deck | `new SWD()` | Presentações de diapositivas a partir de HTML, Markdown ou JSON, com temas, transições e exportação | [SKILLS.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | Época | `new SWE()` | Contas regressivas para uma data, temporizadores de duração e relógios ao vivo | [SKILLS.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | Quadro | `new SWF()` | Um toque amigável carousel/slider com jogos automáticos e pontos de interrupção | [SKILLS.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | Galeria | `new SWG()` | Uma caixa de luz de imagem acessível com legendas e keyboard/swipe Navegação | [SKILLS.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | O rebanho | `new SWH()` | Um gerente de guia que carrega páginas em iframes sob demanda e lembra as fichas abertas | [SKILLS.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | Indice | `new SWI()` | Listas HTML pesquisáveis e paginadas construídas a partir de JSON | [SKILLS.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | Jot | `SWJ.init()` | Botões de clicar para copiar com copied/failed Feedback | [SKILLS.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | Forno | `new SWK()` | Um editor de modelagem 3D construído em Three.js (formas, transformações, exportação para GLTF/GLB/STL) | [SKILLS.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | Carregamento | apenas auto-init | Uma tela de carga de página inteira (spinner, pulso ou imagem) | [SKILLS.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | Módulos | `SWM.createModal()` | Diálogos móveis com o seu próprio conteúdo, definidos em marcação ou JS | [SKILLS.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | Notificações | `new SWN()` | Alerta baseada em promessas, confirmações e diálogos, brindes e filas | [SKILLS.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | - Um . | `new SWO()` | Um live incorporável HTML/CSS/JS editor com uma prévia em caixa de areia e um console | [SKILLS.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | Fotobooth | `new SWP()` | Um editor de imagem do navegador com camadas, modos de mistura, ferramentas e filtros | [SKILLS.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | Questão | `SWQ.init()` | Quizzes com 5 tipos de perguntas, 3 modos de feedback e temporizadores | [SKILLS.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | Rolo | `new SWR()` | Uma alimentação de mídia vertical, deslizável, no estilo de rolos ou shorts | [SKILLS.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | História | `new SWS()` | Novelas visuais: cenas, personagens e diálogo de máquina de escrever | [SKILLS.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | Excursão | `new SWT.Tour()` | Visitas virtuais 360° (A-Frame), além de um editor visual sem código | [SKILLS.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | Desdobrar | `new SWU()` | Um visualizador e editor de fluxo JSON que permanece sincronizado com o texto bruto | [SKILLS.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | Versículo | `data-swv-player` (Componente A-Frame) | Controle de jogadores em terceira pessoa A-Frame/WebXR Escenas | [SKILLS.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | Tabela branca | `SWW.init()` | Um quadro branco digital para desenho vetorial, com camadas e exportação | [SKILLS.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | Experiência | `new SWX()` | Jogos baseados em rede, tutoriais e quebra-cabeças de estilo Sokoban | [SKILLS.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | Rendimento | `SWY.initBarChart()` … | Gráficos de barras, pastas e linhas sem dependências | [SKILLS.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | Cero | `new SWZ()` | Passagens que destacam partes da página passo a passo | [SKILLS.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

<a id="extra-skill-files"></a>
### Arquivos de habilidades extras

Senangwebs-tour também tem guias de agentes mais detalhadas:

- [Visão geral da arquitetura](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md): como o espectador (`SWT.Tour`) e o editor se encaixam
- [Tour criação e configuração](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md): o formato JSON para tours
- [Editor development](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md): como alterar ou ampliar o editor visual

<a id="choose-by-task"></a>
## Escolha por tarefa

| Precisas de... | Utilização |
|---|---|
| Um diálogo que mostra a sua marcação ou conteúdo | **Módulos** (M) |
| `alert` / `confirm` / `prompt` Substituições, brindes ou resultados esperados | **Notificações** (N) |
| Um carregador de página inteira que permanece até que a página tenha sido carregada | **Carregamento** (L) |
| Elementos que se animam ao rolar | **Animações** (A) |
| Um botão de cópia para clipboard | **Jot** (J) |
| Um passo-a-passo de sua própria interface | **Cero** (Z). Isto não é Tour. |
| Um passeio panorâmico a 360° por um local | **Excursão** (T). Isto não é o Zero. |
| Um carrossel horizontal de slides | **Quadro** (F) |
| Uma caixa de luz de imagem para clicar para aumentar | **Galeria** (G) |
| Uma alimentação de deslizamento vertical de tela inteira | **Rolo** (R) |
| Uma apresentação de slideshow | **Deck** (D) |
| Uma história interativa com diálogo ramificado | **História** (S) |
| Uma lista de páginas pesquisáveis a partir de JSON | **Indice** (I) |
| Gráficos | **Rendimento** (Y) |
| Uma maneira de ver ou editar uma estrutura JSON como um gráfico | **Desdobrar** (U) |
| Contas a revés, temporizadores ou relógios | **Época** (E) |
| Uma loja que verifica através do WhatsApp | **Comprar** (B) |
| Um widget de bate-papo, com script ou apoiado por IA | **Chatbot** (C) |
| Um questionário ou avaliação | **Questão** (Q) |
| Várias páginas em tabelas dentro de uma concha | **O rebanho** (H) |
| Um campo de jogos de código ao vivo | **- Um .** (O) |
| Edição de imagem | **Fotobooth** (P) |
| Desenho, diagramação ou quadro branco | **Tabela branca** (W) |
| Modelagem 3D | **Forno** (K) |
| Um caminhão 3D/WebXR Avatar | **Versículo** (V) |
| A 2D tile/grid jogo ou quebra-cabeça | **Experiência** (X) |

<a id="shared-conventions"></a>
## Convenções compartilhadas

Estas regras aplicam-se a todas as bibliotecas, a menos que o seu próprio `SKILLS.md` diga o contrário.

<a id="workflow"></a>
### Fluxo de trabalho

- Cada biblioteca tem seu próprio repositório Git (`github.com/a-hakim/senangwebs-<name>`). Trabalhe, execute comandos e comprometa-se dentro desse repositório, um repositório de cada vez.
- Antes de editar, leia `README.md`, `package.json` e os arquivos fonte que você tocará. Correspondem ao estilo existente. As bibliotecas não usam estruturas. A maioria é escrita em vanilla JS; Zero e Um são escritos em TypeScript.
- Os ramos padrão são diferentes: alguns repositórios usam `main` e outros usam `master`. O GitHub liga no ponto do catálogo à direita.

<a id="compatibility"></a>
### Compatibilidade

- Mantenha a API documentada compatível para trás: atributos HTML, assinaturas de método, nomes de exportação, nomes de eventos, classes CSS e nomes de arquivos dist.
- Quando a API pública ou o comportamento mudar, atualize `README.md` e o `SKILLS.md` da biblioteca também, e mantenha os exemplos copiáveis.

<a id="build-and-release"></a>
### Construir e liberar

- O `dist/` é o artefato publicado. Execute `npm run build` após qualquer alteração de fonte ou CSS.
- Algumas bibliotecas também têm cheques de pacotes, tais como: `check:package`, `verify:package`, `test:package` ou `npm pack --dry-run`. Execute-os quando tocar em pontos de entrada ou `package.json`.
- Nunca publique para npm automaticamente.

<a id="testing"></a>
### Ensaios

- **Pergunte antes de executar testes de unidade** Em qualquer biblioteca, a menos que o usuário já tenha permitido durante esta sessão. Isto inclui scripts que chamam os testes, tais como `prepublishOnly`, `check` ou `release`. Cada um `SKILLS.md` termina com esta regra.
- Execute os comandos na seção **Validation** da biblioteca `SKILLS.md`.
- Verifique bibliotecas de renderização por olho em um navegador, porque uma construção passando não prova que eles desenham nada:
  - Forno (canvas WebGL)
  - Fotobooth e Whiteboard (2D tela)
  - Tour e Versos (Escenas de A-Frame)
  - Um (previsão do iframe e consola)
  - Roll (reprodução de vídeo e toque)

<a id="security"></a>
### Segurança

- Construa DOM dinâmico com `createElement` / `textContent`, e use ouvintes delegados em vez de manipuladores em linha.
- Opções que aceitam HTML (`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`, Jot estados atributos, etc) tomar apenas conteúdo de confiança. O texto simples é o padrão seguro.
- Deck e Chatbot desinfectam HTML com DOMPurify. Mantenha isso no lugar.
- Apenas permitir URLs `http`/`https` em que os dados do usuário se tornem um link (ver `isSafeUrl()` do Buy).
- Mantenha chaves de API reais no servidor (Chatbot).

<a id="lifecycle"></a>
### Ciclo de vida

- A maioria das bibliotecas inicia-se automaticamente a partir do seu `data-sw*` Container em DOM pronto. Para conteúdo adicionado posteriormente, utilizar `refresh()` / `init()` / `autoInit()` - Para fazer uma nova varredura da página.
- O `destroy()` deve remover todos os ouvintes, temporizadores, observadores, quadros de animação e recursos WebGL da instância criada. Quando a biblioteca o documenta, `destroy()` é idempotente e o elemento pode ser iniciado novamente posteriormente.

<a id="shared-dependency"></a>
### Dependência compartilhada

- Os ícones vêm da `@bookklik/senangstart-icons`. Compre e Galeria copiar os poucos ícones que usam em sua própria fonte, e Kiln, One, Photobooth, Tour e Whiteboard dependem do pacote ou agrupá-lo. Mantenha a atribuição quando adicionar ícones.

<a id="known-quirks"></a>
## As peculiaridades conhecidas

Não remova isto. São comportamentos documentados, e alguns só existem para que o código mais antigo continue a funcionar.

- **Experiência** Leia seus atributos de grade e posicionamento como `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` e `data-swx-size` a partir de 1.0.4. Os mais velhos `data-swc-*` As ortografias (prefixo do Chatbot) ainda são lidas para compatibilidade retrospectiva. Escreva `data-swx-*` em uma nova marcação, e ler o contexto antes de assumir um velho `data-swc-*` O atributo pertence ao Chatbot.
- **Tabela branca** Começa com: `SWW.init()`. A minúscula global `sww` é um alias de `SWW` Mantido para um código mais antigo.
- **Cero** define o global `SWZ` (o fabricante) a partir de 0,9.4, e as exportações `SWZ` como um alias de `SenangWebsZero`. O espaço de nomes mais antigo global `swz` (`new swz.SenangWebsZero()`) ainda funciona. O seu arquivo final é `swz.umd.js`.
- **Comprar** cria uma instância compartilhada automaticamente. A partir de 1.4.1, chamem os seus métodos através da `SWB` (Globais`SWB.refresh()`, `SWB.addToCart()`, ...), e obter a própria instância com `SWB.getInstance()`. O caso também é exposto como `window.swb`, tão mais velho `window.swb.refresh()` O código ainda funciona.
- **Verse** registra o componente A-Frame `data-swv-player`, que você configura com a sintaxe da propriedade A-Freme, não atributos de dados separados.
- **Excursão** e **Chatbot** utilizar constructores com espaços de nome: `SWT.Tour` e `SWC.SenangWebsChatbot`.

<a id="skillsmd-format"></a>
## Formatos SKILLS.md

A `SKILLS.md` de cada biblioteca segue o mesmo layout, para que os agentes possam encontrar a mesma informação no mesmo lugar.

1. **Material de frente** com exatamente `name` (`senangwebs-<name>`), `description` (uma frase), `version` (deve ser igual `package.json`) e `package`.
2. **Title**: `# SenangWebs <Name> (SW<Letter>)`
3. **`## Quick Reference`**As balas . `Purpose`, `Entry` (fonte → arquivos publicados), `Global`, `Types` (apenas quando as declarações são enviadas), `Dependencies` (tempo de execução) e `Scripts` (cada roteiro em `package.json`, em ordem). Uma opção `Node.js (development)` A bala é a última.
4. **`## Workflow`**: começa com "Trabajar a partir da raiz do repositório. " Ele nomeia o prefixo CSS e, em negrito, qualquer verificação visual que a biblioteca precisa. Nunca contém caminhos de arquivos locais.
5. **`## HTML Data Attributes`**: só quando a biblioteca lê `data-sw<letter>-*` atributos.
6. **`## JavaScript API`**, com `###` Subseções como Métodos, Eventos, Opções ou Ciclo de Vida.
7. Seções opcionais específicas de bibliotecas, como Controle ou modelo de dados, colocadas aqui.
8. **`## Focus Areas`**, então **`## Implementation Guidance`**.
9. **`## Validation`** Último: a `bash` Bloco de comandos, notas sobre as quais os scripts executam os testes unitários e esta linha final:
   > Pergunte ao usuário antes de executar quaisquer testes unitários, incluindo os scripts que os executam, a menos que já tenha permitido isso nesta sessão.

<a id="maintaining-this-index"></a>
## Manter este índice

Quando adicionar, renomear ou retirar uma biblioteca:

1. Adicionar ou atualizar a sua linha no [catálogo](#library-catalog), com o ramo GitHub correto, e em [Escolha por tarefa](#choose-by-task).
2. Certifique-se de que a biblioteca tem um `SKILLS.md` na sua raiz que segue o formato [SKILLS.md](#skillsmd-format).
3. Mantenha os números de versão no `SKILLS.md` de cada biblioteca, não aqui, para que este índice não seja desactualizado.
