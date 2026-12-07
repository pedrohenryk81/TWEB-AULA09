# Respostas

Passo 2:

Pois retirar a regra italic removeu o italico do texto.

## .titulo-curto e .codigo-longo

Com o white-space: no-wrap o texto não quebra e fica escondido.
Com o overflow-wrap: o texto quebra normalmente.

## Passo 9

Usaria o display: none, pois visibility: hidden apenas esconde o item e não o remove da árvore.

## Questões

### 1 Quais valores de font-family, font-size e line-height .resumo herda? Como .apresentacao afeta o cálculo da altura de linha?

.resumo herda Arial, Helvetica, sans-serif, 1rem e line-height: 1.6 do body. .apresentacao usa 1.125rem, aumentando sua altura de linha proporcionalmente.

### 2 Por que a abreviação font pode remover um itálico anterior?

Porque font redefine as subpropriedades omitidas para seus valores iniciais, incluindo font-style: normal.

### 3 Qual a diferença entre white-space, overflow-wrap e text-overflow? Cite os exemplos utilizados. 

white-space controla espaços e quebras; overflow-wrap permite quebrar palavras longas; text-overflow indica cortes com reticências. Exemplos: .mensagem-pre, .codigo-longo e .titulo-curto.

### 4 O que mudou entre inline, block e inline-block? Qual a diferença entre display: none e visibility: hidden?

inline mantém na linha, block ocupa uma linha e respeita dimensões; inline-block respeita dimensões sem obrigar quebra de linha. display: none remove o espaço; visibility: hidden mantém o espaço, mas oculta o elemento.

### 5 Escolha uma sombra de cartão e identifique deslocamentos, desfoque, propagação e cor. Por que ela não substitui margem nem foco de teclado? 

Exemplo: box-shadow: 0 4px 12px 0 rgb(23 40 59 / 18%).

- Horizontal: 0px.
- Vertical: 4px.
- Desfoque: 12px.
- Propagação: 0px.
- Cor: RGB com 18% de opacidade.

A sombra é apenas visual, não cria margem e nem da foco do teclado.
