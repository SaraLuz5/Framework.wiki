# Análise Crítica
 
## Vale a pena usar o Benchy?
 
**Opinião geral:** o Benchy é um framework pequeno, simples e fácil de estender para comparar algoritmos em JavaScript, direto no navegador. Ele mede **tempo** (média, mediana, mínimo e máximo) e **quantidade de operações**. Para ensino e comparações rápidas, vale a pena. Para benchmark rigoroso, ainda tem limitações.
 
---
 
## Pontos fortes
 
- **Zero instalação.** Basta abrir o `index.html`. Não precisa de Node.js, `npm` nem build, e qualquer pessoa da equipe roda no próprio computador.
- **Fácil de estender.** Um algoritmo novo é um `Benchy.registrar({...})` de poucas linhas, e um problema novo é um `registrarProblema`. O núcleo não muda. O problema de matrizes, por exemplo, entrou sem alterar a lógica de execução.
- **Duas métricas, não só uma.** O tempo mostra o comportamento real, e a contagem de operações mostra a teoria na prática. Em ordenação, o `bubbleSort` com 5000 elementos fez cerca de 12,5 milhões de comparações contra cerca de 79 mil do `quickSort`. Em busca, a binária precisou de 37 comparações em 1 milhão de itens.
- **Contagem que não atrapalha o tempo.** As operações são contadas em uma execução separada, fora do cronômetro, então o contador não deixa o algoritmo mais lento.
- **Mostra que operações iguais não significam tempos iguais.** Nas três multiplicações de matrizes, o número de operações é idêntico (n³), mas no n = 200 a versão clássica foi mais lenta que as outras duas. A diferença vem da ordem de acesso à memória, algo que a análise teórica sozinha não mostraria.
- **Configuração declarativa e reproduzível.** O experimento inteiro é descrito em um JSON, e os dados aleatórios usam semente fixa. Dá para repetir o teste ou compartilhá-lo trocando só o arquivo.
- **Validação com mensagens claras.** Configurações erradas (problema inexistente, algoritmo de outro problema, tamanho negativo, menos de 2 algoritmos) geram erros que dizem o que corrigir. Isso ajuda iniciantes.
- **Testes automatizados.** São 29 testes (normais, inválidos e extremos), incluindo contagens exatas (por exemplo, `bubbleSort` em lista invertida faz n(n−1)/2 comparações) e o resultado correto da multiplicação de matrizes.
- **Didático.** Os tipos de dado (aleatório, ordenado, invertido) deixam visível a diferença entre melhor e pior caso.
---
 
## Pontos fracos
 
- **Não verifica se o algoritmo está correto durante a execução.** O Benchy só mede. Um algoritmo com bug que não ordena nada pareceria "rápido". Hoje a correção só é testada à parte, no caso das matrizes.
- **Medição de tempo simples.** Não há aquecimento (*warm-up*) do JIT, desvio padrão nem tratamento de valores atípicos. Com poucas repetições, os resultados oscilam.
- **Operações muito rápidas ficam imprecisas.** O navegador limita a resolução do `performance.now()`. A busca binária leva microssegundos e aparece quase como `0.0000 ms`. Nesses casos, a contagem de operações é a métrica confiável.
- **Contagem duplicada no código.** Cada algoritmo tem duas versões, a que é cronometrada e a que é contada. Se alguém alterar uma e esquecer a outra, a contagem deixa de corresponder ao que foi medido. Além disso, o código fica mais longo.
- **A "operação" não é universal.** Conta comparações em ordenação e busca, e multiplicações em matrizes. Ela não conta trocas nem acessos à memória, e os números não são comparáveis entre problemas diferentes.
- **Tudo roda na thread principal.** Um algoritmo demorado (por exemplo, `bubbleSort` com n muito grande, ou matrizes grandes) trava a página, e não dá para cancelar. Web Workers resolveriam.
- **Dados de teste limitados.** O gerador cria só permutações de 1 a n, sem valores repetidos. Nas buscas, `ordenado` e `invertido` não mudam nada, porque a lista é sempre reordenada, e o alvo é sempre o elemento na posição de 75%. As matrizes são montadas a partir desses mesmos números.
- **Resultados só em tabela.** Não há gráficos, exportação para CSV nem comparação com a curva teórica. Para analisar, é preciso copiar os números manualmente.
- **Código muito compacto.** Nomes curtos (`g`, `t`, `q`, `l`, `r`) e funções densas.
- **Dependência da ordem dos scripts e de um objeto global.** O `benchy.js` precisa ser carregado antes das aplicações.
- **Testes manuais.** É preciso abrir o `testes.html` no navegador, sem execução automática nem integração contínua.
---
 
##  Quando vale a pena usar
 
| Vale a pena | Não vale a pena |
| --- | --- |
| Em aulas e trabalhos de Algoritmos e Estruturas de Dados, para ver na prática a diferença entre O(n), O(n log n), O(n²) e O(log n) | Para benchmark científico ou de produção, que exige rigor estatístico, ambiente isolado e precisão de microssegundos (ferramentas como `benchmark.js` ou `tinybench` são mais adequadas) |
| Para comparar duas ou três implementações e descobrir qual é bem mais rápida, olhando tempo e operações juntos | Para estruturas mais complexas (grafos, árvores, strings), porque o gerador de dados só cria listas de números |
| Como base para estudar a arquitetura de um framework com plugins (registro de algoritmos e validação de configuração) | Para entradas muito grandes ou algoritmos demorados, por causa do travamento da página |
| Quando é preciso rodar em qualquer máquina, sem instalar nada | |
 
---
 
## Conclusão
 
O Benchy é simples, organizado e bem validado, e cumpre bem o papel de ferramenta didática. A contagem de operações compensa a imprecisão do cronômetro e mostra por que um algoritmo é mais rápido. O risco principal é passar uma falsa sensação de precisão: os tempos servem para ver a ordem de grandeza, não para afirmar diferenças pequenas.
 