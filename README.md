# Easysml 2.1.20

**Diagramas SysML leves, direto no navegador.** Nada a instalar, nada a pagar, nada sai do seu computador.

Feito para estudantes e grupos de trabalho que precisam desenhar diagramas de sistemas (contexto, blocos,
fluxos) sem a curva de aprendizado das ferramentas pesadas.

## Números das versões (19/11/2026)

A partir de hoje, novidade grande sobe o número do meio e conserto sobe o último. Por isso a numeração pulou: **2.0** = botão Linhas (era a 1.9.59) · 2.0.1 e 2.0.2 = Enter em tudo e caixas que crescem (1.9.60 e 1.9.61) · **2.1** = Sobre e licença (1.9.62) · 2.1.1 = este conserto.

## O que mudou na 2.1.20

- **Texto centrado de verdade nas caixas.** No diagrama de sequência, o participante com estereótipo («block» e o nome em negrito) ficava com o texto caído e grudado no fundo da caixa quando o nome quebrava em duas linhas, e a caixa ficava alta demais. Agora o estereótipo e o nome são medidos juntos e ficam no meio, e a caixa tem só a altura de que precisa.
- **A mesma regra no programa todo:** caixas comuns (com ou sem estereótipo) e os participantes sem estereótipo centram pelo meio da letra desenhada, medida na fonte do projeto (Segoe UI, Arial ou a que você escolher), e não por uma conta fixa. O texto desce de 1 a 3 px para o centro certo.

## O que mudou na 2.1.19

- **Agradecimentos com os nomes completos** dos professores e dos colegas do Grupo A, no Sobre (ⓘ) e aqui no manual.

## O que mudou na 2.1.18

- **Agradecimentos e "como foi feito" no Sobre (ⓘ) e aqui no manual.**

## O que mudou na 2.1.17

- **Os quadradinhos de ajuste não encolhem mais com o zoom.** As alças de redimensionar, a bolinha de girar, as pontas e as quebras das setas e a moldura do grupo ficam sempre do mesmo tamanho na tela, com o diagrama perto ou longe.
- **Ctrl+A seleciona tudo sempre.** Antes ele não funcionava se você tinha acabado de mexer numa caixinha ou numa cor do painel. Agora só os campos em que se digita ficam com o Ctrl+A (para selecionar o texto deles). Clicar no desenho devolve o teclado ao diagrama.

## O que mudou na 2.1.16

- **O menu Texto, com vários elementos selecionados, agora vem separado por tipo de texto:** Títulos das caixas · Texto dentro das caixas · Caixas de texto · Rótulos das setas. Cada bloco tem tamanho, cor, negrito, itálico, sublinhado e riscado só para aquele tipo. Exemplo: selecione tudo e mude só a letra das setas. O bloco **Todos os textos juntos** faz o que o menu antigo fazia.

## O que mudou na 2.1.15

- **Aumentar ou diminuir TODAS as letras do diagrama de sequência de uma vez.** No painel do diagrama, logo abaixo de "Editar participantes e mensagens", os botões **A+ letras do diagrama** e **A− letras** mudam juntos o título, os participantes, as mensagens e as molduras (alt, opt, loop: o tipo, o nome e as condições). Atalho: Ctrl+Shift+> e Ctrl+Shift+<. Ctrl+Z desfaz.
- **A seta não é mais comida pelo texto da mensagem.** Com letra grande, a perna das letras encostava na seta. Agora a folga entre o texto e a seta cresce junto com o tamanho da letra.

## O que mudou na 2.1.14

- **Tamanho de letra livre no ✎ Estilo do texto.** O tamanho virou um campo: digite qualquer valor (por exemplo 26,5 ou 36) e aperte Enter, ou escolha um da lista de sugestões. Vai de 6 a 200, de meio em meio. Se passar disso, o aviso amarelo diz para quanto foi ajustado.
- **No Chrome, o tamanho e a cor voltam a valer só para o trecho selecionado.** Ao clicar num campo da barra, o editor perdia a seleção e aplicava no texto inteiro.

## O que mudou na 2.1.13

- **O boneco não anda mais enquanto você escreve o nome.** Com o nome embaixo, o nome cresce para os dois lados e o boneco fica parado no lugar.
- Conferência geral: a 2.1.7 e a 2.1.13 fizeram as mesmas operações (inserir todas as variedades de todos os elementos, ligar, arrastar, redimensionar, desfazer, refazer, selecionar tudo, F5) e deram o mesmo resultado, sem erro, no Chrome e no Firefox.

## O que mudou na 2.1.12

- **Boneco de cabeça preenchida volta a sair preenchido.** Em projeto antigo com a opção geral de cabeça vazia, até o "Boneco: cabeça preenchida" saía vazio, no menu e no desenho. Agora a escolha de cada boneco vale mais que a opção geral (e a caixinha "Cabeça vazia" do painel liga e desliga de verdade).
- **Menu que abre pela setinha ▾ fecha quando você clica fora**, inclusive clicando no desenho (antes ele ficava preso na tela).

## O que mudou na 2.1.11

- **Aviso amarelo na caixa de texto, sempre que ela não fica onde você soltou:** quando a palavra mais longa não cabe na largura puxada · quando você puxa a altura, por qualquer alça (a altura vem das linhas) · e quando você alarga além do texto e solta (a caixa abraça o texto e o aviso explica por quê, ficando na tela por mais tempo).

## O que mudou na 2.1.10

- **Puxar a caixa de texto não aumenta mais a letra.** Como no Word: enquanto você puxa, a caixa segue o mouse e o texto quebra ou junta as linhas lá dentro, ao vivo. Ao soltar, a caixa abraça o texto, e o lado oposto à alça fica parado. A letra fica do tamanho dela (o tamanho muda no botão de fonte).

## O que mudou na 2.1.9

- **Retângulo de seleção em cima de um texto pega também a conexão que ele cruza.** Se o retângulo pegou só textos (nenhuma caixa), o conector que passa por dentro dele entra na seleção junto. E um texto preso a um conector sempre leva o conector dele. Quando o retângulo pega caixas, a regra continua a mesma de antes.

## O que mudou na 2.1.8

- **Bolinha no meio do trecho do conector.** Num conector com pontos de quebra (os quadradinhos rosa), cada trecho entre duas quebras ganha uma bolinha rosa no meio. Arraste a bolinha e o trecho inteiro anda para frente ou para trás, com as duas quebras juntas, sem desmontar o caminho. Trecho em pé anda só para os lados e trecho deitado anda só para cima e para baixo. Com Shift (ou com a grade ligada), o trecho encaixa de 10 em 10 e gruda na linha da ponta para a seta ficar reta. Ctrl+Z desfaz.

## O que mudou na 2.1.7

- **Copiar formato de um conector leva tudo**: cor, espessura, tracejado, pontas **e o estilo do que está escrito nele** (tamanho, cor, negrito, itálico, sublinhado). Vale também de caixa para conector e de conector para caixa.
- **✎ Estilo do texto mostra como o texto está agora**, como no Word: o tamanho atual aparece no seletor, a cor atual fica marcada, os botões B, I, U acendem quando estão ligados e a fonte do projeto aparece na barra. O texto aparece no editor no tamanho e na cor reais.
- **Vários selecionados: o texto dos conectores entra em tudo.** Tamanho, cor, negrito, itálico e os novos **sublinhado** e **riscado** valem ao mesmo tempo para títulos, textos e o que está escrito nos conectores. Ctrl+B, Ctrl+I e aumentar/diminuir fonte da barra também passam a valer para conectores.
- Por baixo: o estilo do texto inteiro agora mora num lugar só (na peça), e a marca dentro do texto fica só para um trecho. Projetos antigos são ajustados ao abrir, sem mudar a aparência.

## O que mudou na 2.1.6

- A mensagem de diagrama novo e a Ajuda mostram **a própria logo do Easysml** desenhada (no lugar de escrever 'clique na logo').

## O que mudou na 2.1.5

- **Logo do Easysml maior** no canto de cima. As mensagens que aparecem em cima ficam o tempo de ler (pelo tamanho do texto, de 2,5 a 7 segundos). O caminho dos projetos agora diz: clique na logo do Easysml.

## O que mudou na 2.1.4

- **Textos da tela revisados**: 44 travessões trocados por dois-pontos ou ponto, e a mensagem de diagrama novo agora aponta o caminho certo (Meus projetos, clicando no nome Easysml). O conferidor _Vera\conferir_textos.py roda antes de cada versão.

## O que mudou na 2.1.3

- **Licença trocada para PolyForm Noncommercial 1.0.0.** Usar, copiar, alterar e distribuir continuam livres e de graça, inclusive em escolas, universidades e órgãos públicos. **Vender ou usar com fim comercial não é permitido** (a MIT, que estava antes, permitia a venda).

## O que mudou na 2.1.2

- Autor na licença, no Sobre e na Ajuda: **Rafael Basilio**. O botão ⓘ ficou menor que o nome Easysml.

## O que mudou na 2.1.1

- **A caixa de edição abre com o que está escrito.** Antes, num elemento Texto cujo conteúdo estava no campo título, o duplo clique abria a caixa vazia. Agora o editor abre sempre o campo que tem o texto desenhado, em qualquer elemento.

## O que mudou na 1.9.62 (2.1.0)

- **Botão ⓘ Sobre**, antes do nome Easysml no canto de cima: abre dentro do programa a versão, o autor e a **licença** (o que ela permite e o que não garante, em português, e o texto oficial). Nenhum link para fora.

## O que mudou na 1.9.61 (2.0.2)

- **Enter pula linha em TODO texto de diagrama**: título de caixa e de fronteira, rótulo do conector, nome do participante e mensagem do sd, título do SWOT e os campos da tabela do sd (antes, alguns desses aceitavam uma linha só e o Enter fechava a edição).
- **Toda caixa de texto cresce sozinha** com o que você escreve **e tem a alça no canto** para puxar e aumentar (painel, tabela do sd, texto editado dentro do desenho e ✎ Estilo). Se você puxar, a caixa não volta a encolher.
- **Aviso amarelo só quando um limite segura de verdade** (antes aparecia em qualquer movimento, por causa do encaixe nas guias) e some 2 segundos depois.

## O que mudou na 1.9.60 (2.0.1)

- **A mesma regra do Enter em toda caixa de texto, inclusive no ✎ Estilo** (a janela de negrito, cor e tamanho): o Enter só pula linha. Se a linha já é um item de lista, ele cria o próximo item. Enter num item vazio sai da lista e o texto segue normal, como no Word e no Google Docs. No Estilo, Ctrl+Enter aplica.
- **A mesma instrução em todo lugar**: ao clicar numa caixa de texto do painel aparece por alguns segundos a legenda (Enter, Ctrl+Enter, Esc). No texto editado dentro do desenho e no ✎ Estilo ela fica embaixo do campo.

## O que mudou na 1.9.59 (2.0.0)

- **Botão Linhas** na barra, ao lado do Conector: os mesmos tipos de seta, só que soltos (não precisam ligar em nada). Escolha o tipo e arraste no vazio. A linha fica reta onde você soltou, as pontas se puxam pelas bolinhas, o corpo se arrasta para mover e o duplo clique na linha cria uma dobra. As setas soltas saíram do menu do Conector.
- **Enter faz nova linha** em toda caixa de texto de várias linhas, inclusive no texto editado dentro do desenho e no SWOT. Se a linha é um item de lista (• , - , 1. ), o Enter cria o próximo item. Enter num item vazio encerra a lista. Para terminar: Ctrl+Enter ou clique fora. Esc desfaz.
- **Aviso amarelo** embaixo quando um limite segura o que você está fazendo (por exemplo, o título em caixinha não deixa estreitar a fronteira). Diz o que travou e como destravar, e some sozinho.

## O que mudou na 1.9.58

- **Posição do título**: na caixa e na fronteira, a seção 📝 Título ganhou uma mini-caixa com 8 bolinhas (em cima à esquerda, no meio e à direita · nos dois lados · embaixo à esquerda, no meio e à direita). Clique numa bolinha e o título vai para lá, com ou sem caixinha. O conteúdo abre espaço sozinho. Clique de novo na bolinha marcada para voltar ao padrão.
- **Inverter uma mensagem do diagrama de sequência**: o botão **↹ Inverter sentido** agora fica no topo do painel da mensagem e mostra quem manda e quem recebe. Também aparece no botão direito sobre a mensagem.

## O que mudou na 1.9.57

- **O quadradinho rosa do meio da seta voltou a funcionar depois de mexer nas pontas.** Quando você prende as pontas numa posição da borda, arrastar o quadradinho rosa move a seta inteira: as duas pontas deslizam juntas, cada uma pela borda da sua caixa, e a seta continua reta. Ctrl+Z desfaz.

## O que mudou na 1.9.56

- **Nomes mais claros no ▾ do Ator**: **Boneco: cabeça preenchida** e **Boneco: cabeça vazia**. No diagrama de sequência, o botão de medidas prontas se chama **Medidas compactas** (boas para caber numa página deitada).

## O que mudou na 1.9.55

- **Boneco de cabeça vazia (18/11/2026)**: no ▾ do Ator há a opção **Pessoa, cabeça vazia**, o boneco só de traços. No painel do boneco a caixinha **Cabeça vazia** liga e desliga em qualquer ator.
- **Desfazer e Refazer moram no grupo Editar**, no começo dele.
- **Menu Iniciar com pasta própria**: o instalador cria a pasta **EasySML** com o programa e o **Desinstalar EasySML** (ele pergunta antes de tirar e não apaga os diagramas).

## O que mudou na 1.9.54

- **Cada grupo da barra tem contorno próprio (18/11/2026)**: no lugar das divisórias, cada conjunto (Editar, Juntar, Ver, Arquivo...) fica dentro de uma moldura arredondada, e o olho separa sozinho o que pertence a cada um. O grupo fechado (▸) volta a recolher de verdade, o que tinha quebrado na 1.9.53.
- **Todo botão, lista e campo explica o que faz ao deixar o mouse em cima**: 192 controles da barra e do painel que não tinham explicação ganharam uma frase curta e direta. Os que já tinham texto ficaram como estavam.

## O que mudou na 1.9.53

- **Saiu o botão "⋯ Mais ferramentas".** Ele escondia ferramentas sem uma lógica clara. Agora nenhum botão fica escondido.
- **A barra estica os botões.** Cada linha da barra é preenchida de ponta a ponta: os botões e os grupos crescem para não sobrar espaço vazio no fim da linha.
- **A letra se ajusta à largura da janela.** Em janela estreita ela diminui um pouco antes de a barra quebrar para outra linha.

## O que mudou na 1.9.52

- **Laço pela maior parte.** Arrastar o laço no fundo agora pega o elemento quando metade ou mais da caixa ficou dentro. Moldura e bloco que tem coisa dentro só entram se o laço cobrir a moldura inteira. A seta entra quando está inteira dentro e as duas pontas estão em elementos que entraram.
- **Laço fino pega a seta.** Se o laço não pegou nenhum elemento e só cruzou uma seta, a seta é selecionada.
- **Desancorar.** Botão novo no grupo Juntar (depois de Ancorar), com ícone de âncora cortada, e também no menu do botão direito quando o item está ancorado. Solta o item do pai e do conector, e ele volta a andar sozinho.
- **Ícones no Juntar.** Travar (cadeado), Destravar (cadeado aberto) e Ancorar (âncora) agora aparecem nos botões, inclusive quando o grupo vem pelo botão "Mais ferramentas".
- **O grupo Mais saiu.** Desvio, Maiúscula e Fonte agora ficam no fim do grupo Ver.
- **Teste de frente e trás.** Conferido com mouse: Trazer à frente e Enviar para trás funcionam para caixa, seta e moldura (a moldura vai pro fundo e as caixas ficam sempre acima dela), pelos botões, pelo botão direito e por Ctrl+Shift+] e Ctrl+Shift+[. Nada precisou ser consertado.

## O que mudou na 1.9.51

- **Seleção por laço que pega só o que você quis (18/11/2026)**: antes o retângulo pegava tudo que *encostava* nele, então a moldura de fora e os vizinhos entravam junto. Agora entra só o que fica **inteiro** dentro do retângulo (elemento e seta). Arrastar no **fundo** de uma moldura que ainda não está selecionada faz o laço lá dentro; clique simples seleciona a moldura, e a faixa do título continua movendo. **Alt** ao soltar volta ao modo antigo (encostou, entrou); **Alt+arrastar** em cima de qualquer elemento começa um laço.

## O que mudou na 1.9.50

- **Setas soltas** (Conector > Seta solta / Linha solta): arraste no vazio; as duas pontas são arrastáveis e encaixam numa caixa.
- **Seta para si mesmo** (laço): botão no painel do elemento, ou clicar duas vezes no mesmo elemento no modo Conector.
- **Inverter sentido** no topo do painel da seta e no **menu do botão direito** (clique sem arrastar); **Trocar pontas**.
- **Trazer à frente / Enviar para trás** vale para elementos e setas (ordem z única); fronteira nunca esconde caixa.
- **Seleção múltipla** bem marcada; mover tudo junto (arrastar ou setas do teclado) leva também os pontos de quebra das setas.
- Grupo **Juntar** na barra: Travar (cadeado laranja maior), Destravar, **Ancorar** (1º selecionado = pai).
- Clicar fora da caixa de texto confirma (como Enter). Tutorial com X e Esc.
- **PDF** (Arquivo): janela de impressão do navegador com o diagrama vetorial (Destino: Salvar como PDF).
- **Salvar** baixa `.easysml` (JSON); **Salvar estado / Restaurar estado** = ponto de volta dentro do navegador.
- **Elemento de outro diagrama**: liga o mesmo elemento em vários diagramas; o nome fica sincronizado.
- **Windows**: `Instalar EasySML no Windows.bat` (sem administrador) faz `.easysml` abrir com duplo clique, ícone e Menu Iniciar; `Desinstalar EasySML do Windows.bat` desfaz.
- **Instalador num arquivo só (18/11/2026)**: `para enviar\Instalar EasySML 1.9.50.exe` leva o programa inteiro. Em qualquer PC com Windows, 2 cliques instalam em `AppData\Local\Programs\EasySML` (sem administrador), registram o `.easysml`, põem no Menu Iniciar e em Aplicativos instalados, e abrem o programa. Desinstala por Configurações > Aplicativos ou pelo `.bat` na pasta instalada. Feito com o IExpress do próprio Windows; a receita (`easysml.sed` + `instalar.ps1`) está em `_Vera\instalador\`. O formato dos projetos é um só: `.easysml` (os `.json` antigos continuam abrindo).
- Exemplos e modelos genéricos (SWOT e sd sem termos de trabalho). Texto solto: alças de cima/baixo e cantos escalam a letra; letra grande não "sobe" mais a cada desenho.

## Como usar

1. Abra o `index.html` em qualquer navegador (Chrome, Firefox, Edge, Safari), mesmo sem internet. Ou use o link do GitHub Pages.
2. Na primeira vez, clique em **🎓 Tutorial guiado**: são 7 passos e você aprende fazendo.
3. Tudo fica salvo sozinho no seu navegador, a cada mudança. Para levar o diagrama pra outro computador, use **💾 Salvar projeto** (.json)
   e depois **📂 Abrir**.

## Instalar como aplicativo

Pelo link (GitHub Pages), o Chrome e o Edge mostram **Instalar Easysml** na barra de endereço: ele ganha ícone no
menu Iniciar, abre em janela própria e **funciona sem internet**. Grátis, sem .exe e sem cadastro.

## O que ele faz

- **Elementos:** caixa, bloco SysML (com compartimentos), ator, texto, porta e fronteira.
- **24 tipos de conector SysML:** associação (simples, direcionada e de mão dupla), agregação, composição, contenção ⊕, generalização,
  dependência, realização, «satisfy», «verify», «deriveReqt», «refine», «trace», «allocate», «copy», «include», «extend»,
  binding «equal», «import», «expose», «conform» e item flow.
- **Setas que se arrumam sozinhas:** desviam das caixas, **não se cruzam** (se for impossível, cruzam do lado de fora),
  e o botão **🧭 Arrumar** reposiciona todos os rótulos.
- **Guias e réguas rosa** (como no PowerPoint): alinhamento, mesma largura/altura, espaçamento igual e ângulo.
- **Atalhos do Office:** Ctrl+C/X/V/D/Z/Y, Ctrl+Shift+C/V (formato), Ctrl+G (travar juntos), setas do teclado. **F1** lista todos.
- **Mouse:** rodinha rola, **Shift+rodinha** dá zoom no ponto do mouse, **botão direito** arrasta a tela.
- **Exportar PNG/SVG** de qualquer tamanho: o editor mede o desenho e garante a menor letra legível (14 px) no PNG.
- **Meus projetos:** cada diagrama guardado separado; dá pra abrir projetos diferentes em abas diferentes, e o mesmo
  projeto em duas abas é avisado. **📦 Backup de todos** leva tudo pra outro computador num arquivo só.
- **Modelos** (diagrama de contexto, blocos/BDD e um exemplo completo) no menu de abertura.

## Privacidade

O Easysml é um arquivo HTML só, que roda inteiro no seu navegador. Não há servidor, conta nem rastreamento.

## Agradecimentos

Este é um agradecimento aos professores e colegas da disciplina Tópicos Especiais em Engenharia de Sistemas do Instituto Militar de Engenharia (IME), turma 2026.2, que incentivaram e deram sugestões para o desenvolvimento deste programa: Cel. Antônio Eduardo Carrilho da Cunha e Maj. Pablo Santos Torres, professores, e Carlos de Mello Rodrigues Coelho, Gabriel Granato Alves Rocha e Itair Silva Rodrigues, colegas do Grupo A.

## Como foi feito

Programado com uma versão personalizada e modificada do [Claude Code](https://www.anthropic.com/claude-code) (Anthropic).

## Licença

PolyForm Noncommercial 1.0.0: uso, cópia, alteração e distribuição livres e gratuitos, sem fins comerciais (vender não é permitido). Veja `LICENSE`.

Ícones: [Lucide](https://lucide.dev) v0.460.0, licença ISC (Copyright (c) Lucide Contributors), embutidos no `index.html`; não usa CDN, funciona offline.

---
Criado por Rafael Basilio, 2026.

## Histórico de versões

$L
- **1.9.49** (17/11/2026): **alças do boneco seguem a direção certa.** O boneco sem contorno não tem caixa própria: as alças ficam em volta do desenho (boneco + nome), e puxar mexia numa caixa invisível que o desenho ignorava (a da direita não fazia nada, os cantos de cima não mudavam a altura, o boneco escorregava). Agora puxar a alça do boneco é escala vetorial dele mesmo (o motor do grupo, 1.9.39): direita e esquerda mandam pela largura, cima e baixo pela altura, cantos pelo eixo que mais andou, o lado oposto fica parado e o boneco cresce inteiro, sem esticar torto. Bloco, elipse, caixa e nota continuam com eixos livres (testado com mouse de verdade nas 8 alças). Regra geral: elemento cujo desenho não preenche a própria caixa (boneco sem contorno, com nome ao lado ou embaixo) redimensiona por escala vetorial; os que preenchem (bloco, caixa, elipse, nota, porta, SWOT) seguem a alça com eixos livres. Pendente: texto solto (crescer não tem efeito visível; a escala vetorial nele ainda escorrega 6 a 12 px).
- **1.9.48** (17/11/2026): **redimensionar com o mouse, de verdade, não move mais o elemento.** Havia uma regra de "o texto tem que caber" que rodava depois do arraste e recentrava a caixa/elipse (e o boneco centrado) , empurrando o lado parado. Agora o ajuste acontece dentro do arraste e o lado oposto é fixado por último. Ator e porta: o lado parado é o da área desenhada (a que tem as alças). A linha da alça de rotação não rouba mais o clique da alça de cima.
- **1.9.47** (17/11/2026): **redimensionar não move mais o elemento.** Ao puxar uma alça, o lado ou canto oposto fica parado, igual ao PowerPoint. Antes o boneco (e o ator com contorno), a caixa girada e outras peças deslizavam quando o tamanho mínimo do texto ou do boneco entrava em ação. Agora uma regra única (âncora) vale para todos os elementos.
- **1.9.46** (17/11/2026): **o que saiu do seminário de 10/11 (Carrilho e Cel. Torres) e mais.** (1) **Cabeçalho SysML automático**: no painel do diagrama (sd) e da caixa/fronteira (bdd, uc, stm…), escolha tipo, tipo do elemento, dono e nome e o título sai montado, ex.: `sd [package] SAD [Cenário 1]`, só o tipo em negrito; título digitado à mão continua valendo. (2) **parte:Bloco**: o participante do sd escolhe um Bloco da lista dos blocos do projeto e a linha de vida mostra `parte:Bloco`; renomear o bloco atualiza todas. (3) **Mensagens com sintaxe SysML**: síncrona = linha cheia + ponta cheia, assíncrona = linha cheia + ponta aberta, retorno = tracejada + ponta aberta (o retorno agora tem ponta aberta); combinação fora disso ou síncrona e assíncrona misturadas dá só um aviso amarelo. (4) **Composição/agregação na vertical**: losango na base do todo, linha no topo da parte (rota manual continua mandando). (5) **Ontologia (verbo)**: linha sem ponta com triângulo de leitura ▶ colado ao verbo, que gira com a linha e pode ser invertido. (6) Negrito e itálico do título do bloco, (7) borda tracejada do bloco e (8) preenchimento do ator agora mudam o desenho (SVG e PNG). (9) A altura do participante do sd também diminui, até o mínimo em que o texto cabe. (10) O quadro do sd ganhou alças em cima, à esquerda e nos outros cantos (lado oposto parado). (11) **Ligação no boneco**: a linha encosta no traço do boneco (ator com o nome embaixo) e não na caixa de seleção; várias ligações saem de alturas diferentes; se cruzaria o nome, fica como antes. (12) **Painel do conector em seções** que abrem e fecham (Tipo, Textos, Linha, Pontas, Rota). (13) O **Save state** voltou a ter o ícone de disquete (Lucide).
- **1.9.45** (17/11/2026): **nenhum texto sai da caixa, em nenhum elemento.** Regra central: depois de desenhar, o app mede o texto real e, se ele passa da borda (ou fica a menos de 2 px), o contêiner cresce até sobrar a folga max(6 px; 0,4 × letra); largura fixa quebra o texto em linhas e só cresce o que o texto não consegue evitar (palavra longa, letra grande, contorno curvo da elipse/losango). Vale para caixa, bloco (os compartimentos agora quebram), ator, texto solto, fronteira, SWOT (quadrantes e eixos), participante «block» do sd (o nome quebra e a coluna alarga pela maior palavra, mesmo com largura fixa), nome e condição das molduras alt/opt, rótulo de automensagem. **Teste automático geral** (getBBox de cada texto contra o contêiner, nos 6 diagramas da pasta Torres, nos 3 modelos e num diagrama sintético com [tam=40]): de 84 violações para 0; os 9 PNG de regressão ficaram idênticos. **Painel Quadro e título do sd:** tamanho, cor e negrito agora valem para o título inteiro (o [tam=N] e o [cor=] do texto não vencem mais o campo). **Escalar seleção/grupo:** as 8 alças (cantos e meios) escalam a partir do lado oposto, que fica parado de verdade; Shift mantém a proporção também nas alças dos lados. **sd:** o botão **+ Participante** é um botão de verdade (ícone + rótulo), fora do PNG e do mesmo tamanho em qualquer zoom. **Arquivo:** Criar versão virou **Save state**, Restaurar versão virou **Restaurar**, Backup de todos saiu da barra (continua em Meus projetos). **Painel:** a lingueta voltou na borda do painel (recolhe e reabre). **Galeria de variedades:** Caixa, Bloco, Ator, Texto, Porta e Sequência viraram botões divididos; o ▾ abre a lista com o mini-desenho real e o nome de cada variedade (teclado ↑ ↓ Home End Enter Esc), e a última usada vira o padrão do botão.
- **1.9.44** (16/11/2026): **ícones novos (Lucide, licença ISC)**, um desenho DIFERENTE por ação, no lugar do conjunto feito à mão (eram quase todos quadrados, e Copiar/Duplicar/Trazer à frente/Enviar para trás pareciam iguais; Criar versão e Backup usavam o mesmo disquete). Agora Caixa, Bloco SysML, Porta e SWOT têm desenhos próprios; Criar versão é um ramo, Backup de todos é uma caixa de arquivo, Restaurar versão é a seta de volta; Colar formato virou rolo de pintura; Recolher/Mostrar barra e painel mudam de desenho conforme o estado. O botão do fim da barra, que se chamava "Menos", virou só o ícone **⋯** com a dica "Mais ferramentas" (some quando não há excedente). Maiúscula perdeu o "Aa" repetido; o seletor de Fonte usa o ícone de letras. Tamanho 16 px, traço 2, pontas redondas. O PNG/SVG não mudou (conferido nos 9 arquivos).
- **1.9.43** (16/11/2026): o dropdown fechado mostra desenho + nome da opção (o texto sumia por causa do hover do botão); mensagem **perdida** termina em bolinha cheia e **encontrada** começa em bolinha cheia (mini-desenho, Roteiro e desenho do sd); duas vias com seta nas duas pontas no mini; botões da mensagem viraram ícone + rótulo (Subir, Descer, Inverter sentido, Excluir em vermelho, com confirmação só se a mensagem tem texto), e os do participante também; marcadores de lista e estereótipos ganharam dropdown com desenho; redundâncias removidas: botão Menu (a marca Easysml já abre), lingueta do painel (o botão Recolher painel faz o mesmo), link "atalhos (F1)" (igual ao Ajuda), seta/espessura duplicada em Bordas e linhas x Aparência das mensagens (ficou só em Aparência das mensagens), títulos PNG/SVG que repetiam o rótulo; nomes unificados (Inverter sentido, Excluir); "Em todas as mensagens"; tutorial: todos os 7 passos destacam um alvo visível.
- **1.9.42** (16/11/2026): **dropdown próprio** (role=listbox, setas, Enter, Esc, clique fora) com mini-desenho à esquerda, no lugar do select nativo: tipo e ponta da mensagem do sd, relação e pontas do conector, tipo e direção da porta, tipo de moldura e fonte (amostra "Aa"); o valor gravado é o mesmo. Ícone do elemento no título do painel e seta do tipo nos itens do Roteiro. "Estilo" virou "Estilo do título / das mensagens / do nome / do texto". Barra: se os grupos abertos passam de 2 linhas, o excedente vai para "Mais" no fim (o tutorial abre todos). Separador de compartimento do bloco = 0,75 x a espessura da borda. Não feito: marcadores de lista e estereótipos ainda são lista nativa; fusão de botões duplicados não foi varrida.
- **1.9.41** (16/11/2026): **aba segue a moldura.** A aba de título (sd, uc, bdd, ibd, act, caixa/fronteira com título, abas de alt/opt/loop, divisórias) usa a MESMA espessura, cor, tracejado e junção da moldura a que pertence (antes era fixa: 1,5 ou 87%). **Ponta solta:** apagar uma bolinha/âncora não apaga mais a seta (a ponta fica solta no mesmo lugar, sem desenhar nada); Alt+Delete num elemento solta as pontas das setas; arrastar a alça da ponta até uma caixa prende, até o vazio solta. **Barra:** Ferramenta, Inserir e Desfazer sempre abertos; Ver, Editar, Mais e Arquivo (Projeto+Exportar fundidos) começam recolhidos, estado guardado; máximo 2 linhas em 1366×768. **Ícones SVG lineares** (um conjunto só) na barra, painel, menus, modais e no indicador de salvo.
- **1.9.40** (16/11/2026): **escala vetorial idêntica.** Ao escalar seleção/grupo (alças ou Escala %), cada conector automático com as duas pontas dentro da seleção tem a rota desenhada congelada (pontos de quebra + pontas presas) e escalada pelo mesmo fator; o roteador não a refaz. Conector com uma ponta só continua automático. 🧭 Arrumar devolve as rotas ao automático. Também escalam o boneco, as folgas internas, o tracejado e a quebra de linha do texto; fronteira não cresce mais por medida velha. Tudo em um passo de desfazer.
- **1.9.39** (16/11/2026): **escala vetorial.** Redimensionar uma seleção múltipla ou um grupo (alças da moldura azul ou o campo Escala (%)) escala como uma imagem: posições, tamanhos, letras (fs, tfs, lfs, [tam=N], padrões do sd), espessuras, folgas e as folgas do roteador de setas. Fator não uniforme: a letra e as linhas usam o menor fator e o texto reflui. Um passo de desfazer. Alt escala só a geometria. Um elemento sozinho segue como antes: mais ou menos espaço, letra intacta. Linha nova na Ajuda (F1).
- **1.9.38** (16/11/2026): **auditoria de UX, lote simples.** Vocabulário do guia (Ator, Baixar projeto (.json), Criar versão, Restaurar versão… com confirmação, Exportar PNG/SVG, Excluir, Sair do guia); emojis decorativos tirados da barra, dos resumos do painel e da abertura; foco de teclado visível, aria-pressed nos botões liga/desliga, botões de 32 px, painel de 320 px, cores do guia; botões Copiar, Duplicar, Frente, Trás e Colar ficam desabilitados quando não se aplicam; indicador Salvando… / Salvo neste navegador / Falha ao salvar; abertura com Continuar, Novo, Abrir e os modelos recolhidos; PNG e SVG com aviso Gerando… e mensagem de erro. Formato salvo e roteamento não mudaram.
- **1.9.37** (16/11/2026): **SWOT como um componente só** (type swot): quadrantes, rótulos de eixo e grade 2×2 calculados pelo tamanho; o texto reflui e o componente cresce o mínimo se o texto exigir; seleção e PNG rentes. Botão SWOT insere o componente; Converter em SWOT único transforma o SWOT de 9 peças soltas (o programa avisa ao abrir, não converte sozinho). **Redimensionar vários elementos é uma transformação única:** mesmo fator em x e y a partir da âncora oposta, filho nunca sai do pai, o pai nunca fica menor que o texto, a letra não escala (Alt escala junto), Shift mantém a proporção nos cantos, um Ctrl+Z desfaz. **Área real de elemento girado** na caixa do grupo, nas alças e na seleção por retângulo.
- **1.9.36** (16/11/2026): **interface mais enxuta** (parecer de UX). A área do desenho agora usa layout flexível (barra fixa em cima, desenho e painel preenchendo o resto), e ao abrir projeto ou modelo o diagrama é enquadrado de novo depois do layout. Barra: Editar, Projeto e Exportar começam recolhidos; Desvio, Maiúscula e Fonte foram para o grupo recolhível Mais; a Mão virou Mover tela; a frase longa de atalhos saiu (continua no F1). Painel do sd: botão em destaque Editar participantes e mensagens logo abaixo do título, depois Roteiro e Molduras; Medidas, Bordas, Cores e Aparência dos participantes e das mensagens começam fechados. Painel sem seleção só pede para selecionar, com link para F1. Tutorial: contorno estático (sem pulso). No sd, [tam=N] no nome do participante ou no texto da mensagem agora escala a altura da caixa, a altura da linha e a largura da coluna. O formato salvo e o roteamento dos conectores não mudaram.
- **1.9.35** (16/11/2026): **área de interação = área desenhada, em todo elemento** (nenhuma medida fixa onde a medida vem do conteúdo). Clique, contorno azul de seleção e alças usam a área REAL medida do desenho (função areaTinta): boneco solto e porta com rótulo (antes a área clicável cobria até 166 px de vazio, e o rótulo da porta não clicava); fronteira e caixa vazia (borda = espessura da linha + 4 px, aba, título e texto cada um no seu retângulo, sem faixa fixa no topo); rótulo da mensagem do sd agora seleciona a mensagem; área clicável de seta/conector = espessura desenhada + 5 px (era 16 px de largura); rótulo do conector = retângulo real de cada linha; cabeçalho dos participantes do sd acompanha o texto na letra que for; rótulos girados do SWOT abraçam o texto. Pendências da 1.9.33: compartimentos e lista do bloco seguem a maior letra de cada linha e o bloco cresce até caber; aba da fronteira/caixa/bloco: o contêiner cresce até caber o título; folga lateral do texto proporcional à letra [tam=] (com letra padrão fica igual). Boneco abaixo cresce pela maior letra.
- **1.9.34** (16/11/2026): área de clique, contorno azul de seleção e realce de arraste dos participantes do sd passam a usar a altura real do cabeçalho (caixa ou boneco com o nome), não mais uma altura fixa.
- **1.9.33** (16/11/2026): **medida derivada do texto, não px fixo** (funções centrais escalaEl, letraEf, lhLinha, caixaTexto): linha, aba de título, bloco, rótulo de conector e boneco novo seguem a maior letra, inclusive [tam=]; o contêiner cresce para caber o texto. **Porta (port)** SysML: tipo (genérica, «proxy», «full»), direção (entra, sai, entra e sai, com seta dentro do quadrado acompanhando o lado da borda), item que flui (ex.: alerta : Sinal), escala pela letra, rótulo para fora da borda e dentro do PNG. **Bordas e linhas** (espessura −/+, cor, tracejado, folga interna −/+) no painel de caixa, bloco, fronteira, SWOT e conector.
- **1.9.32** (16/11/2026): **Bordas e linhas** no painel do sd (moldura externa, linhas de vida, barras de ativacao, mensagens; molduras alt/opt/loop): espessura com menos e mais, cor, tracejado e folga interna, tudo por uma funcao central; painel Molduras e Medidas do diagrama desespremidos (campo de texto em linha inteira, ajustes avancados recolhidos).
- **1.9.31** (16/11/2026): **boneco proporcional à letra** na sequência (escala = letra/14; nome e linha de vida descem junto) e botões **− Mais apertado / + Mais folgado** em Medidas do diagrama (×0,9 / ×1,1 em todas as medidas de espaço, Ctrl+Z desfaz).
- **1.9.30** (13/11/2026): **SWOT nativo** (INSERIR > SWOT): moldura, quatro blocos independentes (Forças, Fraquezas, Oportunidades, Ameaças, com título em faixa e lista), rótulos de eixo em itálico (os da lateral girados 90°), tudo editável e reflui ao redimensionar. **Listas como no Word** em todo texto de caixa, bloco e texto solto (alinhado à esquerda): marcadores • ◦ ▪ – ✓, números 1. e 1), letras a. A., romanos i. I., ordinais 1º; recuo pendente, **numeração automática** (refeita no desenho), subnível com Tab / Shift+Tab (1.1., ◦, ▪). Seletor **lista…** na janela ✎ Estilo (sem seleção = texto inteiro). Figura 8 do artigo (sem a aba) refeita com o modelo: `SWOT (Figura 8).json/.png`.
- **1.9.29** (13/11/2026): **Divisória** nos títulos: botão **│ Divisória** na janela ✎ Estilo insere o caractere U+2502 "│" (com espaços) no cursor; em título de caixa, bloco, grupo, moldura do sd e título do sd o texto vira **células** separadas por uma linha vertical (estilo por célula vale, ex.: só "sd" em negrito). Uma função única (`tituloCelulas`) desenha a faixa do título do sd, a aba de caixa/bloco/grupo e a aba do alt/opt/loop (visual do alt igual ao anterior). Em texto solto, porta e conector o │ aparece como caractere comum.
- **1.9.28** (13/11/2026): janela **✎ Estilo do texto**: sem seleção (só o cursor) o botão vale para o **texto inteiro**; com seleção, só para o trecho. B, I, U, S, x², x₂ ligam e desligam (B no texto todo em negrito tira o negrito) e **acendem** conforme o estado; Ctrl+B/I/U seguem a mesma regra; cor e tamanho também. Vale em todo lugar que usa a janela.
- **1.9.27** (13/11/2026): sd: seletor **Estereótipo** acima do Nome do participante (lista ESTEREO da 1.8 + «actor» UML 2.5.1, «boundary», «control», «entity» Jacobson 1992); põe a linha menor em cima do nome, "— nenhum —" tira, mostra o atual. Vale também para boneco (ator) e continua no topo do título de caixa/bloco.
- **1.9.26** (13/11/2026): **Enter = nova linha** em todo campo de texto do painel (nome de participante, mensagem, guarda, título de moldura, nome do diagrama...); confirmar = clicar fora, Tab ou Ctrl+Enter; Esc desfaz a edição em curso. A quebra manual aparece no desenho e no PNG (nome de participante, mensagem, guarda, nome de moldura e título do sd crescem em altura) e convive com a quebra automática. **Painel da direita recolhível**: lingueta ◀/▶ na borda, botão "Recolher painel" na barra e Ctrl+\; fica salvo no F5 e selecionar algo não reabre.
- **1.9.25** (13/11/2026): sd: folga das molduras e separadores sobe para **max(rowh, 28) px**, em cima e embaixo; nas laterais a moldura fica ≥16 px para fora da caixa/linha mais externa e do texto mais largo. Novo campo **Folga das molduras (px)** em 📏 Medidas (vazio = automático), salvo no diagrama e respeitado pela alça de redimensionar.
- **1.9.24** (13/11/2026): sd: **folga mínima de moldura** (alt/opt/loop/par…) e de separador de operando: metade do rowh, nunca menos que 14 px, entre a borda/separador e a seta mais perto, em cima e embaixo; a guarda [..] também ganha folga da 1ª mensagem. A folga entra na altura (o diagrama cresce) e vale depois de puxar a alça.
- **1.9.23** (13/11/2026): sd: **quebra de rótulo com medida real** (canvas, mesma fonte, peso e itálico) em vez de estimar 0,56×fonte por letra; o rótulo só quebra se não couber no vão entre as barras. Vale para mensagens e nomes de ator; o fundo atrás do texto também usa a largura real.
- **1.9.22** (13/11/2026): sd: **puxar a alça do quadro** (direita, embaixo ou canto, aparecem com o sd selecionado) **redistribui tudo como vetor**: colunas (colw) e espaço entre mensagens (rowh) se ajustam à nova largura/altura, rótulos se re-quebram no vão novo, molduras acompanham, fonte não muda; mínimo = caixas dos participantes sem encostar. Ctrl+Z volta; fica salvo.
- **1.9.21** (13/11/2026): sd: **todo texto leva fundo** da cor do quadro (ou branco) com 2 px de margem (nome de ator, guardas das molduras), então a linha de vida tracejada não cruza as letras · **nome do ator quebra em linhas** e nunca passa da largura da coluna (a altura do cabeçalho cresce sozinha).
- **1.9.20** (13/11/2026): sd: **rótulo da mensagem nunca passa do vão entre as barras** (quebra em linhas, Enter manual vale; com colw vazio a coluna alarga sozinha; o n.lw antigo deixou de alargar o rótulo), fica **acima da seta com folga de ~4 px** e ganha **fundo da cor do quadro (ou branco)** com 2 px de margem, que esconde o tracejado atrás das letras. Vale para resposta e automensagem; sem encolher fonte.
- **1.9.19** (13/11/2026): diagrama de sequência: **resposta sai com ponta fechada cheia** (o tipo define a ponta padrão; arquivos antigos abrem com a ponta nova) · seletor **Ponta da seta** (fechada cheia, fechada vazada, V aberto, nenhuma) no painel da mensagem selecionada · título do sd com texto rico (só o **sd** em negrito) · a ponta toca a barra sem invadir · Delete com o sd inteiro selecionado não apaga o diagrama.
- **1.9.18** (13/11/2026): sd com **largura mínima do rótulo** (n.lw, o texto da mensagem pode passar das linhas de vida, como nas figuras do artigo) · a 2ª linha de um rótulo quebrado à mão **não ganha maiúscula** (opção Aa Maiúscula).
- **1.9.17** (13/11/2026): **medidas do diagrama de sequência** (para reproduzir as figuras 6 e 7 do artigo). No painel do sd, seção **📏 Medidas do diagrama**: largura igual para todas as caixas de participante, altura da caixa, distância fixa entre as linhas de vida, passo vertical entre mensagens (rótulo de 2 linhas ganha o espaço extra), largura da barra de ativação, posição da 1ª linha de vida e a opção de não desenhar barrinha nas mensagens de retorno. Campo vazio = automático, como sempre. O botão **Medidas do artigo** põe 222 · 52 · 245 · 37 · 12 de uma vez, e **Tudo automático** volta ao original. As molduras alt, opt e loop acompanham as colunas.
- **1.9.16** (13/11/2026): **texto estilizado, como no Word**, em qualquer texto do app (título e texto de caixa, bloco e grupo, elemento Texto, rótulo e textos das pontas da seta, título da aba, nomes e mensagens do diagrama de sequência). No painel, ao lado de cada campo de texto, o botão **✎ Estilo** abre uma caixinha: selecione um trecho e aplique **B, I, U, S, x², x₂**, **cor** e **tamanho** (ou **limpar estilo**); Ctrl+B, Ctrl+I e Ctrl+U funcionam lá dentro. O estilo fica guardado dentro do próprio texto: `**negrito**`, `*itálico*`, `__sublinhado__`, `~~riscado~~`, `^{sobrescrito}`, `_{subscrito}`, `[cor=#rrggbb]…[/cor]`, `[tam=NN]…[/tam]` (use `\` antes do símbolo para escrever o símbolo mesmo). Texto sem marcação sai igual a antes. A caixa Negrito/Itálico do painel continua sendo o estilo-base do campo todo, e a marcação vale por trecho (para tirar um negrito que vem da base, desmarque a caixa). Quebra de linha e largura da aba medem trecho por trecho; vai no PNG/SVG. O cabeçalho automático (`sd`, `bdd`, `uc`… em negrito) continua, mas se o título já tem marcação a marcação manda. O caractere invisível que vinha em títulos de arquivos gerados é ignorado ao abrir (por isso o `uc` do Casos de uso agora aparece em negrito e o resto normal). **Pontas das setas**: a ponta de INÍCIO (cauda) estava 1,6 unidade fora do eixo da linha; agora a ponta de qualquer extremidade encosta exatamente na borda da caixa, afiada. A linha termina onde começa o corpo do marcador (seta, triângulo, losangos, bolinha, ⊕); no marcador só de traço (**Aberta, o V**) a linha vai até o vértice. Linha tracejada: o primeiro e o último traço ficam cheios, encostando nas pontas. **Dependência e estereótipos** (depend, satisfy, verify, deriveReqt, refine, trace, allocate, include, extend, copy, import, expose) agora usam a ponta **Aberta (V)**, como pede a UML/SysML; o ícone do menu também mostra a seta cheia onde a seta é cheia. Setas que já estavam nos seus arquivos não mudam sozinhas. Os seletores de ponta do painel (e da seleção múltipla) passam a listar **todas** as pontas, geradas a partir do próprio código: Seta, Aberta (V), Triângulo vazio, Losango cheio, Losango vazio, Contenção ⊕, Seta com bolinha, Bolinha e Nenhuma.
- **1.9.15** (13/11/2026): **ponta de seta afiada**: a linha não vai mais até a ponta do triângulo (ela sobrava para fora e deixava a seta rombuda). Agora a linha para dentro do marcador (seta, seta com bolinha, triângulo, losango cheio e vazio) e a **ponta continua exatamente no mesmo lugar**; vale para setas retas, com pontos de quebra, em degrau, com rota automática, em árvore e também na ponta inicial. **Juntar setas que chegam**: no painel da seta (e também com várias setas selecionadas), a caixinha **🌿 Juntar com as outras que chegam nesta caixa (tronco)** faz as marcadas virarem uma árvore, com um tronco e uma ponta só; arrastar a ponta move o tronco inteiro e a alça da barra continua funcionando.
- **1.9.14** (13/11/2026): losango e triângulo **não engordam** quando se aumenta o "Tamanho da ponta", e o losango vazado **não sai mais cortado** na borda.
- **1.9.13** (13/11/2026): **guias, ângulos e geometria**. Ao arrastar uma caixa, um ponto de quebra ou uma ponta de seta: linha rosa tracejada e encaixe quando alinha (a até 7 px na tela) com borda, centro ou meio de outro elemento, ou com o x/y de outro ponto. **Selo ao vivo**: na caixa, x, y, largura, altura e a folga até a vizinha de cada lado; no ponto e na ponta, o **ângulo** (0° = direita, sentido anti-horário) e o comprimento de cada trecho vizinho. Perto de 0°, 45°, 90°... (até 4°) o ponto encaixa no ângulo exato e o selo fica **verde**. **Alt** segurado = sem encaixe. Painel da seta: seção **📐 Geometria** com x e y de cada ponto (editáveis), comprimento e ângulo de cada trecho, e o botão **⟂ Endireitar**, que deixa cada trecho horizontal ou vertical mexendo só nos pontos de quebra. **Ver › Guias** liga ou desliga tudo (fica guardado no navegador). Nada disso sai no PNG/SVG.
- **1.9.12** (13/11/2026): **ponta que desliza pela borda**: com a seta selecionada, arraste a bolinha de uma ponta e ela anda pela borda da caixa, em qualquer lado (cima, baixo, laterais), já durante o arrasto. **Shift** encaixa em 1/4, 1/3, 1/2, 2/3 e 3/4 da borda. Solte longe da caixa (mais de 40 px) e nada muda; solte em outra caixa e a seta é religada. Vale também com pontos de quebra e nas setas em árvore (a saída do tronco anda junto). No painel, **📍 Soltar ponta** volta ao automático. **Tamanho da ponta**: campo novo no painel (0,5 a 3) que aumenta ou diminui o losango, a seta e o triângulo.
- **1.9.11** (13/11/2026): **pontos de quebra no conector**, como no draw.io: com a seta selecionada, **duplo clique na linha** cria um ponto; arraste o quadradinho pra dobrar a seta (com **Shift** ou grade ligada ele encaixa e alinha com o vizinho); **duplo clique no quadradinho** apaga; no painel, **✂ Tirar quebras** apaga todos. Os pontos ficam fixos: mover a caixa não mexe neles. A ponta presa na borda (arrastar a bolinha e soltar na mesma caixa) funciona junto. Entram no Ctrl+Z e no arquivo salvo. **Menu "Tipo de conector"**: agora abre embaixo do botão (antes cobria o botão) e fecha com **Esc**, com clique fora ou clicando no botão de novo; o menu "Inserir aqui" também fecha com Esc.
- **1.9.10** (12/11/2026): **boneco de cabeça vazada** (projeto com `"bonecoOco": true`): o boneco sai no desenho UML das figuras do artigo, com a cabeça vazada, os braços mais abertos e o traço fino, tanto no diagrama livre quanto no sd.
- **1.9.9** (12/11/2026): **fonte por projeto**: ao lado do botão **Aa Maiúscula** há um seletor de fonte (Padrão Segoe UI, Arial, Times New Roman, Calibri). A escolha vale para todo o desenho, na tela e no PNG/SVG, e fica salva junto com o projeto (campo `fonte` do .json). Sem escolher nada, tudo continua como antes.
- **1.9.8** (12/11/2026): **diagrama de sequência na notação SysML**: se o título da moldura começa com o tipo (`sd`, `bdd`, `ibd`, `uc`, `act`, `stm`, `req`, `par`, `pkg`), só o tipo fica em negrito e o resto em letra normal. E a linha de vida com estereótipo (`«block» Nome`) mostra o `«block»` pequeno em cima e o nome em negrito embaixo.
- **1.9.7** (09/11/2026): **o nome da seta não cobre mais a linha**: o texto fica logo acima da seta (se ela é deitada) ou ao lado (se ela é em pé), sem a caixinha cinza por baixo. Se a seta é curta, o texto continua acima dela, na mesma letra, e não encosta na ponta. Vale na tela, no PNG e no SVG.
- **1.9.6** (09/11/2026): **alça do cotovelo**: toda seta em cotovelo (degrau ou árvore) tem um quadradinho rosa no meio do trecho do meio; arraste e esse trecho anda de lado (ou pra cima e pra baixo), com as pontas coladas nas caixas, e as setas ficam mais compridas ou mais curtas. Setas que saem do mesmo ponto andam juntas. A posição fica salva no arquivo .json e Ctrl+Z desfaz. Seta antiga continua igual.
- **1.9.5** (09/11/2026): **Abrir com Easysml**: no Explorer, botão direito num arquivo .json do Easysml > Abrir com > Easysml, e o diagrama abre direto no navegador como projeto novo (seus projetos salvos ficam). Na pasta `_lancador`, o `Registrar Easysml em Abrir com.bat` faz o cadastro (dois cliques, uma vez só).
- **1.9.4** (09/11/2026): **espessura da seta (conector)**: campo "Espessura" no painel da seta e "Espessura das setas" no painel geral (Ctrl+A); a ponta engrossa junto. Padrão 1,9 = igual ao de antes, diagramas salvos não mudam.
- **1.9.3** (03/11/2026, 16h55): **arrastar a alça rosa move a seta junto com o mouse** (na reta de frente, o sentido estava trocado e travava); a seta que você mexeu por último tem prioridade, e a vizinha é que sai da frente.
- **1.9.2** (03/11/2026, 16h45): seta inclinada não chega mais no **canto** da caixa: a ponta cai na parte reta do lado, a pelo menos raio do canto + 10 px dele.
- **1.9.1** (03/11/2026, 16h40): setas do mesmo par de caixas nunca dividem a mesma linha, **seja qual for a rota** (antes só valia na automática), e se afastam o bastante pro **rótulo** não encavalar; **Largura toda** da moldura vai da caixa do 1º participante à do último, longe da borda do diagrama (padrão UML).
- **1.9** (03/11/2026, tarde): **setas que não entortam nem se atropelam** — duas caixas de frente uma pra outra ligam por reta horizontal ou vertical no meio da faixa comum (antes ligava centro com centro e entortava); setas do mesmo par que a rota automática deixava na mesma linha se afastam 18 px; arrastar a bolinha da ponta e soltar na mesma caixa **prende a ponta** ali (escolhe altura e comprimento; botão "Soltar as pontas presas"); a ponta para 6 px antes do boneco; "a caixa debaixo do mouse" passa a ser a MENOR que contém o ponto (não religa mais na moldura de fora); opção "Reta livre" por seta. **Sequência**: arrastar a ponta de uma mensagem troca origem/destino; molduras se esticam puxando as bordas (cima/baixo = mensagens, lados = linhas) e ficam 16 px longe da borda; "Vai da linha de … até a linha de". **Painel**: caixas de texto que crescem com o texto; Roteiro e Cores recolhem. **Aa Maiúscula** (opção geral) que não toca palavra-chave UML/SysML (alt, opt, loop, sd, parts, values…).
- **1.8** (03/11/2026): **árvores SysML de verdade** — a 🌿 Saída única faz um tronco por tipo de ponta (losango cheio, losango vazio, triângulo), vale também na chegada (generalização desenhada do filho pro pai) e uma parte pode reramificar; **texto nas pontas** do conector (papel e multiplicidade, ex. "motor 1"); o estereótipo do bloco («block», {abstract}) vai numa linha própria, sem negrito, com o nome embaixo; bloco sem conteúdo não desenha a linha vazia. **Lista de estereótipos SysML** (opcional) no painel da caixa e do bloco: «block», «interfaceBlock», «constraint», «valueType», «enumeration», «requirement», «testCase», «signal», «activity» e as extensões «system», «subsystem», «external», mais a caixinha {abstract}. **Molduras no diagrama de sequência** (alt, opt, loop, par, break, critical, neg, seq, strict, assert, ignore, consider — os operadores da UML 2.5.1): caixinha do tipo + título opcional numa 2ª caixinha, condições entre [ ] separadas por tracejado, aninhadas, com cor e fonte próprias; também pelo texto (Mermaid: alt/else/opt/loop/end). O conteúdo do bloco obedece aos botões de alinhamento; opção de tirar a divisão do bloco.
- **1.7.5** (02/11/2026): **🌿 Saída única** — numa caixa com 2 ou mais setas saindo, uma caixinha no painel (da caixa ou de qualquer uma das setas) faz todas partirem de um ponto só e se dividirem numa barra, como chave de organograma, sem precisar esticar a caixa. Ctrl+Z desfaz.
- **1.6** (02/11/2026): caixa sem preenchimento e fronteira passam a ser "vazias" (o miolo deixa o clique passar pro que está embaixo; pega-se pela borda ou pelo título) e deixam de ser obstáculo (seta não desvia delas, o Arrumar não empurra nada pra fora); botão **🧭 Desvio** liga/desliga o desvio automático de todas as setas de uma vez; **⚡ Marcar ponto** virou **⚡ Save state**.
- **1.5** (28/10/2026): toda caixa, bloco e fronteira pode ter o título numa caixinha (igual à etiqueta do diagrama de sequência); todo boneco pode ter o nome embaixo (padrão SysML); a linha que separa os compartimentos do bloco não encosta mais no texto.
- **1.4** (27/10/2026): conectores SysML completos (23 tipos, com seta de mão dupla, «include», «extend», contenção ⊕ e outros); rótulo da seta clicável; painel lateral com rolagem.
- **1.3** (26/10/2026): abrir vários projetos de uma vez (pacote), sem apagar os que já existem.
- **1.2** (21/10/2026): diagrama de sequência com estilo próprio em cada participante e mensagem (fundo, borda, fonte), copiar e colar formato.
- **1.1** (21/10/2026): diagrama de sequência por tabela (participantes e mensagens numeradas) e 8 consertos de uso.
- **1.0** (20/10/2026): primeira versão oficial: caixas, blocos, atores, 13 conectores, setas que se arrumam sozinhas, guias, atalhos do Office, exportar PNG/SVG, projetos separados.
