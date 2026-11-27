# ThinkEthic

Protótipo estático de questionário interativo para reflexão sobre decisões éticas.

## Tecnologias
- HTML
- CSS
- JavaScript puro

## Como funciona
- 12 dilemas, exibidos um por vez.
- Uma resposta por pergunta, com feedback reflexivo.
- Barra de progresso e contador de perguntas restantes.
- Resultado com índice geral e gráfico de barras por dimensão.
- As respostas são processadas no navegador e não são enviadas a um servidor.

## Nota sobre a pontuação
Os critérios e pesos são experimentais e foram definidos para demonstrar o funcionamento do protótipo. O índice não mede a moralidade de uma pessoa, não é uma avaliação psicológica validada e não deve ser usado isoladamente em decisões de contratação, promoção ou penalização.

## Ordem aleatória
A cada carregamento, o navegador embaralha a ordem das perguntas e das alternativas com o algoritmo Fisher–Yates. Quando disponível, usa `crypto.getRandomValues` com rejeição para reduzir viés no sorteio. As pontuações e os feedbacks acompanham cada alternativa, então a ordem visual não altera a avaliação. Como o site é estático e não tem identificação de usuários, o sorteio acontece por carregamento/sessão, não por uma identidade persistente.

## Identidade visual cyberpunk
A interface foi redesenhada com uma linguagem visual futurista de terminal ético: fundo grafite, verde luminoso como cor de destaque, tipografia display condensada e monoespaçada, painéis angulares, grade técnica, linhas de varredura e indicadores de sistema. A estrutura funcional do questionário foi preservada.

### Arquivos principais alterados
- `style.css`: reformulação completa do sistema visual e responsividade.
- `index.html`: atualização de textos de interface, metadados e elementos decorativos.
- `script.js`: mantido para preservar o fluxo, os dilemas, o embaralhamento, os feedbacks e os cálculos já existentes.

A fonte é carregada pelo Google Fonts quando há conexão; fontes de sistema são usadas como alternativa.


## Diagnóstico local

1. Abra esta pasta no VS Code.
2. Execute `index.html` com Live Server.
3. Abra o Console do navegador com F12.
4. Ao carregar, deve aparecer: `[ThinkEthic] JavaScript carregado.`
5. Ao clicar no botão inicial, deve aparecer: `[ThinkEthic] Clique em Começar reflexão detectado.` e depois `Questionário iniciado.`

Se a primeira mensagem não aparecer, confira a aba Network e confirme que `script.js` foi carregado com status 200.
