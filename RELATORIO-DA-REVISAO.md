# Auditoria do Projeto Mathematica

## Parecer

A v2 melhora o curso anterior. Ela mantém as 72 aulas e acrescenta 32 pontes, 15 figuras e um caderno de 260 questões suplementares. As adições de valor posicional, completude dos reais, quocientes e condicionamento preenchem lacunas que dificultavam seguir a sequência sem recorrer imediatamente aos livros. O HTML também torna mais fácil consultar as figuras e ler as fórmulas.

A revisão 2.1 mantém esses acréscimos, corrige erros de enunciado e de dependência e leva o caderno a 266 questões. O volume avançado segue como introdução a várias áreas, com teoremas aceitos explicitamente e indicações de aprofundamento. Disciplinas avançadas completas exigem mais demonstrações, prática e avaliações sistemáticas por área.

## O que foi corrigido

| Onde | O que encontrei | Correção aplicada |
|---|---|---|
| Ponte 0.2A | O exercício exigia escrever 405 usando centenas e dezenas. Qualquer soma desses grupos é múltipla de 10, e a resposta proposta recorria a unidades. | O enunciado pede centenas e unidades na primeira forma e a troca das centenas por dezenas na segunda. As soluções são 4 centenas e 5 unidades, e 40 dezenas e 5 unidades. |
| Aulas 3.2 e 5.3 | A área do disco era encaminhada ao cálculo polar. A derivação de seno e cosseno já usava a área do setor. Havia uma lacuna na ordem em que essas fórmulas eram justificadas. | A prova usa a aproximação poligonal da circunferência e compara o polígono aos discos inscrito e circunscrito. Depois deduz a área geral do setor a partir de frações racionais de uma volta. |
| Aula 5.3 | A regra do quociente começava diferenciando um produto que continha o próprio quociente. Para essa etapa, ainda faltava justificar a existência da derivada do quociente. | O cálculo parte do quociente incremental. A continuidade do denominador garante que a divisão é lícita perto do ponto, e a passagem ao limite demonstra a existência e a fórmula juntas. |
| Ponte 5.2A, aula 6.5 e guia inicial | O guia encaminhava ao volume 7 para a prova espectral, mesmo com a compacidade necessária em dimensão finita já tratada em 5.2A. A própria ponte mencionava o argumento posterior. | A rota aponta diretamente para a ponte 5.2A e para a derivação trigonométrica de 5.3. |
| Aula 5.7 | A geometria anunciava a dedução dos volumes por seções, mas o trecho correspondente fazia exemplos genéricos de discos e coroas. | Foram desenvolvidas as integrais da bola, do cone e da pirâmide, com a origem da área de cada corte. |
| Caderno E02, E03 e F03 | A família E02 anunciava probabilidades, mas só avaliava combinatória e congruências. F03 repetia na prática o pulso da prova do volume 8 e citava pré-requisitos que acabavam antes da aula sobre cadeias de Markov. | E02 recebeu um título preciso. E03 oferece seis problemas de probabilidade, expectativa, variância, ponderação, cobertura e viés. Em F03, o expoente do pulso passa a ser variável, e os pré-requisitos chegam a 8.10. |
| Caderno A10 e D02 | Os gabaritos de Euclides iniciavam pelo maior número sem o enunciar. As cotas de erro em D02 usavam coeficientes redundantes e frações aninhadas. | A10 explicita a convenção e inclui o resto zero. D02 mostra o erro exato, uma cota da forma $K/n$ e uma escolha suficiente de índice. |
| Diagnóstico e referências | O diagnóstico suplementar mandava fazer três questões de cada família, mesmo quando a primeira lacuna já estava localizada. O texto atribuía uso direto de Howlett sem haver uma cópia disponível para conferência neste pedido. | O diagnóstico encaminha do primeiro erro à família correspondente. Os quatro livros disponíveis são identificados como fontes diretas. Howlett aparece como leitura complementar. |

## Verificações realizadas

1. Comparei a ordem e os identificadores dos dez volumes e das 72 aulas com o curso anterior e a v2. As 32 pontes da v2 continuam nas posições correspondentes.
2. Extraí os enunciados e gabaritos suplementares por identificador, conferi a unicidade de cada código e recalculei os **228 itens computacionais** da v2. Usei aritmética exata, solução simbólica, substituição, enumeração ou cálculo de restos modulares, conforme a questão. Os resultados conferiram. Examinei as soluções dos itens argumentativos do caderno por leitura matemática.
3. Conferi as contas dos seis problemas novos. Por exemplo, enumerei os 45 pares possíveis no exercício de seleção de peças, e conferi a variância mínima do estimador ponderado resolvendo a derivada da variância. Na aula 9.3, rodei os dois métodos de busca até hipotenusa 1 000. Ambos encontraram as mesmas 158 ternas pitagóricas primitivas.
4. Regenerei o HTML a partir do Markdown corrigido. A saída tem 5 135 elementos MathML, dos quais 83 são equações destacadas, e inclui as 15 figuras com legenda e descrição acessível. Validei os 208 links internos, a unicidade dos identificadores e a ausência de dependências externas de carregamento. O teste final de HTML foi estrutural. A edição 2.1 ainda precisa de nova conferência visual em navegador em diferentes larguras.
5. O caderno revisado oferece **266 pares de enunciado e resposta**, além das práticas e avaliações das aulas. A checagem exata cobre o caderno computacional e os exemplos testados. O curso inteiro ainda precisa de uma auditoria exaustiva de todas as demonstrações e de um teste de aprendizagem com estudantes.

## Como abrir

Extraia o ZIP. Abra **Projeto-Mathematica.html** para ler com fórmulas e figuras já incorporadas, inclusive offline. Para editar ou estudar em Markdown, abra **Projeto-Mathematica.md** em um leitor que interprete LaTeX e mantenha a pasta **figuras** ao lado dele.
