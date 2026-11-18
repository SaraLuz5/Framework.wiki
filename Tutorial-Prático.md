# 4 - Tutorial Prático: Meu Primeiro Projeto (Hello World)
 
Nesta etapa você vai rodar o seu primeiro experimento no **Benchy** usando a página **`index.html`**. Você não precisa escrever código nem criar arquivos: basta abrir a página, escolher uma configuração e clicar em **Executar**. Não precisa instalar nada, nem Node.js. Tudo roda no navegador.

## Passo 1: Abra o index.html
 
Abra o index.html no seu navegador. Ele já vem com uma configuração pronta, escrita no campo de texto da seção **1. Configuração (JSON)**:
 
```json
{
  "problema": "ordenacao",
  "algoritmos": ["bubbleSort", "quickSort", "sortNativo"],
  "tamanhos": [100, 1000, 5000],
  "tiposDeDados": ["aleatorio", "ordenado", "invertido"],
  "repeticoes": 5,
  "semente": 42
}
```
 
Essa configuração diz ao Benchy: "compare três algoritmos de ordenação, com arrays de 100, 1000 e 5000 números, em três situações diferentes, repetindo cada teste 5 vezes".
 
> [!TIP]
> Se você clicar em outro exemplo e quiser voltar a este, use o botão **Exemplo: ordenação**.
 
## Passo 2: Execute o primeiro experimento
 
Clique no botão azul **Executar**.
 
- Durante a execução, o botão fica apagado e a **barra de progresso** ao lado vai enchendo.
- Ao terminar, a seção **2. Resultados (ms)** mostra uma tabela com os tempos.
Esse exemplo leva menos de 1 segundo na maioria dos computadores.
 
> [!NOTE]
> **Resultado esperado:** uma tabela com **27 linhas** (3 algoritmos × 3 tamanhos × 3 tipos de dados). Os números exatos mudam de computador para computador, e isso é normal.
 
## Passo 3: Entenda a tabela de resultados
 
| Coluna | O que significa |
|---|---|
| **Algoritmo** | Qual algoritmo foi testado. |
| **Tamanho** | Quantos números tinha o array. |
| **Dados** | Como os números estavam: `aleatorio`, `ordenado` ou `invertido`. |
| **Média** | O tempo médio das repetições, em milissegundos (ms). |
| **Mediana** | O tempo do "meio" das repetições. Ignora tempos fora do normal. |
| **Mínimo** | O teste mais rápido. |
| **Máximo** | O teste mais lento. |
 
**Como ler:** quanto **menor** o tempo, mais rápido o algoritmo. Procure as linhas com **Tamanho 5000** e **Dados aleatorio**: o `bubbleSort` deve ser bem mais lento que o `quickSort` e o `sortNativo`. Quanto maior o array, maior fica essa diferença.
 
## Passo 4: Mude a configuração
 
O campo de texto é editável. Tente isto:
 
1. No campo, troque `"tamanhos": [100, 1000, 5000]` por `"tamanhos": [100, 1000, 10000]`.
2. Clique em **Executar** de novo.
3. Veja o que acontece com o `bubbleSort` no tamanho 10000.

Outras mudanças seguras para experimentar:
- Tirar um algoritmo da lista (deixe pelo menos 2).
- Deixar só `"tiposDeDados": ["aleatorio"]` para uma tabela menor.
- Aumentar `"repeticoes"` para deixar os números mais estáveis.

## Passo 5: Teste o outro exemplo (buscas)
 
Clique em **Exemplo: buscas**. O campo de texto muda para:
 
```json
{
  "problema": "buscas",
  "algoritmos": ["buscaLinear", "buscaBinaria"],
  "tamanhos": [1000, 100000, 1000000],
  "tiposDeDados": ["aleatorio"],
  "repeticoes": 10,
  "semente": 42
}
```
 
Clique em **Executar**. Aqui são **6 linhas** (2 algoritmos × 3 tamanhos). Este exemplo pode levar alguns segundos, porque o maior array tem 1 milhão de números.
 
**O que observar:** a `buscaLinear` fica mais lenta conforme o array cresce, enquanto a `buscaBinaria` quase não muda. É a diferença entre O(n) e O(log n) aparecendo na prática.
 
## Passo 6: Carregue um arquivo .json
 
Em vez de digitar a configuração, você pode carregar um arquivo pronto:
 
1. Clique em **Carregar arquivo .json**.
2. Escolha um arquivo, por exemplo `configs/ordenacao.json` ou `configs/buscas.json`, que estão na pasta do projeto.
3. O conteúdo aparece no campo de texto. Clique em **Executar**.
Isso é útil para guardar seus próprios experimentos: crie um arquivo `.json` com a sua configuração e carregue quando quiser.
 
## Explicando o código, linha por linha.
 
| Linha | O que faz |
|---|---|
| `"problema": "ordenacao"` | Diz **qual tarefa** será comparada. Os problemas disponíveis são `ordenacao` e `buscas`. |
| `"algoritmos": [...]` | Os algoritmos que vão competir. É preciso ter **pelo menos 2**, e todos precisam resolver o mesmo problema. |
| `"tamanhos": [100, 1000, 5000]` | Quantos números terá o array em cada rodada. Use números inteiros maiores que 0. |
| `"tiposDeDados": [...]` | Como os números vêm: `aleatorio`, `ordenado` ou `invertido`. |
| `"repeticoes": 5` | Quantas vezes cada teste é repetido, para calcular média, mediana, mínimo e máximo. Aceita de 1 a 1000. |
| `"semente": 42` | Faz os números "aleatórios" serem **sempre os mesmos**. Assim, dois testes diferentes recebem exatamente os mesmos dados. |
 
Algoritmos disponíveis:
 
| Problema | Algoritmos |
|---|---|
| `ordenacao` | `bubbleSort`, `quickSort`, `sortNativo` |
| `buscas` | `buscaLinear`, `buscaBinaria` |
 
## Erros comuns (e como resolver)
 
Quando algo der errado, a mensagem aparece em **vermelho** logo abaixo do botão Executar.
 
**1. `JSON inválido: ...`**
O JSON é mais exigente que o JavaScript. Confira: use **aspas duplas** em tudo, **sem vírgula** depois do último item de uma lista ou objeto, e não esqueça nenhuma chave `{ }` ou colchete `[ ]`.
 
**2. `"algoritmos" deve ser uma lista com pelo menos 2 nomes`**
O Benchy compara algoritmos, então um só não basta. Deixe ao menos dois na lista.
 
**3. `Algoritmo não registrado: 'quicksort'`**
Erro de digitação. Os nomes diferenciam maiúsculas de minúsculas: o correto é `quickSort`. Use os nomes da tabela de algoritmos disponíveis.
 
**4. `'buscaLinear' resolve 'buscas', não 'ordenacao'`**
Você misturou algoritmos de problemas diferentes. Não dá para comparar um algoritmo de busca com um de ordenação. Troque o `"problema"` ou os `"algoritmos"` para combinarem.
 
**5. `"problema" inválido: 'xyz'. Disponíveis: ordenacao, buscas.`**
O nome do problema está errado. A própria mensagem lista os nomes aceitos.
 
**6. `"tamanhos" deve ser uma lista de inteiros positivos`**
Os tamanhos precisam ser números inteiros maiores que 0, dentro de colchetes. Não use decimais (`1.5`), negativos (`-5`) ou textos (`"mil"`).
 
**7. `"tiposDeDados" deve usar apenas: aleatorio, ordenado, invertido`**
Algum tipo está escrito errado. Use só esses três nomes, em minúsculas e sem acento.
 
**8. `"repeticoes" deve ser um inteiro entre 1 e 1000`**
Use um número inteiro de 1 a 1000.
 
**9. A tela fica parada e a barra de progresso demora**
Você usou tamanhos muito grandes com um algoritmo lento, como o `bubbleSort`. Comece com tamanhos pequenos (`100`, `1000`) e aumente aos poucos.
 
**10. Alguns tempos aparecem como `0.0000` ou valores minúsculos**
Não é erro. O algoritmo foi tão rápido que o relógio do navegador quase não consegue medir. Aumente o `"tamanhos"` para ver diferenças maiores.
 
**11. O botão Executar não responde ao clicar**
Ele fica desativado enquanto um teste está rodando. Espere a barra de progresso terminar.
 
**12. Nada acontece ao carregar o arquivo .json**
Confira se o arquivo termina em `.json`. Se o conteúdo aparecer no campo mas der erro ao executar, ele provavelmente tem um problema de formato (veja o erro 1).
 
> [!TIP]
> Os resultados variam um pouco a cada execução. Feche abas e programas pesados antes de testar, e prefira olhar a **mediana** e rodar mais de uma vez antes de tirar conclusões.
 