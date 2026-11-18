# 4 - Tutorial Prático: Meu Primeiro Projeto - como usar
 
Nesta etapa você vai criar o seu primeiro experimento no **Benchy**: cadastrar um algoritmo novo e compará-lo com o `bubbleSort` que já vem no projeto. Não precisa instalar nada, nem Node.js. Tudo roda no navegador.
 
## Passo 1: Crie o arquivo
 
Dentro da pasta `benchy/` (ao lado do `index.html`), crie um arquivo chamado **`meu-primeiro-teste.html`** e cole:
 
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <title>Meu primeiro Benchy</title>
</head>
<body>
  <h1>Meu primeiro Benchy</h1>
  <pre id="saida">Executando…</pre>
 
  <script src="nucleo/benchy.js"></script>
  <script src="aplicacoes/ordenacao.js"></script>
 
  <script>
    // 1. Cadastra um algoritmo novo
    Benchy.registrar({
      nome: "insertionSort",
      problema: "ordenacao",
      descricao: "Insere cada item na posição certa. O(n²)",
      executar: (a) => {
        for (let i = 1; i < a.length; i++) {
          const x = a[i];
          let j = i - 1;
          while (j >= 0 && a[j] > x) { a[j + 1] = a[j]; j--; }
          a[j + 1] = x;
        }
        return a;
      }
    });
 
    // 2. Monta a configuração do experimento
    const config = {
      problema: "ordenacao",
      algoritmos: ["bubbleSort", "insertionSort"],
      tamanhos: [100, 1000],
      tiposDeDados: ["aleatorio"],
      repeticoes: 3
    };
 
    // 3. Executa e mostra o resultado
    Benchy.executar(config)
      .then((resultado) => {
        console.table(resultado);
        document.getElementById("saida").textContent =
          JSON.stringify(resultado, null, 2);
      })
      .catch((e) => {
        document.getElementById("saida").textContent = e.message;
      });
  </script>
</body>
</html>
```
 
## Passo 2: Abra no navegador
 
Dê dois cliques no arquivo. Em poucos segundos o texto "Executando…" será substituído por uma lista de resultados, com média, mediana, mínimo e máximo (em milissegundos) de cada algoritmo. Se quiser a visão em tabela, aperte **F12** e abra a aba **Console**.
 
> [!NOTE]
> **Resultado esperado:** o `insertionSort` deve aparecer mais rápido que o `bubbleSort` nos dois tamanhos. Os números exatos mudam de computador para computador, e isso é normal.
 
## O que cada parte do código faz
 
| Trecho | O que faz |
|---|---|
| `<script src="nucleo/benchy.js">` | Carrega o **motor** do Benchy e cria o objeto global `Benchy`. Tem que vir **primeiro**. |
| `<script src="aplicacoes/ordenacao.js">` | Carrega o problema `"ordenacao"` e os algoritmos que já vêm prontos (`bubbleSort`, `quickSort`, `sortNativo`). |
| `Benchy.registrar({...})` | Cadastra o seu algoritmo no Benchy para que ele possa ser usado nos experimentos. |
| `nome: "insertionSort"` | O nome que você vai usar na lista `algoritmos` da configuração. |
| `problema: "ordenacao"` | Diz **qual tarefa** o algoritmo resolve. O Benchy só deixa comparar algoritmos do mesmo problema. |
| `executar: (a) => {...}` | A função que será **cronometrada**. Ela recebe uma cópia do array `a` e deve ordená-lo. |
| `algoritmos: [...]` | Os algoritmos que vão competir. É preciso ter **pelo menos 2**. |
| `tamanhos: [100, 1000]` | Quantos números terá o array em cada rodada. |
| `tiposDeDados: ["aleatorio"]` | Como os números vêm: `"aleatorio"`, `"ordenado"` ou `"invertido"`. |
| `repeticoes: 3` | Quantas vezes cada teste é repetido, para o Benchy calcular média e mediana. |
| `Benchy.executar(config)` | Valida a configuração, roda tudo e **devolve** a lista de resultados. |
| `.then(...)` / `.catch(...)` | O `.then` recebe os resultados. O `.catch` mostra a mensagem se algo der errado. |
 
## Erros comuns (e como resolver)
 
> [!TIP]
> Quando algo der errado, aperte **F12 → Console**. A mensagem em vermelho quase sempre diz exatamente o que houve.
 
**1. `Benchy is not defined`**
O navegador não achou o `benchy.js`. Confira se o arquivo está na pasta `benchy/` (e não em outra) e se o caminho `nucleo/benchy.js` está escrito certinho.
 
**2. `usa um problema não registrado: 'ordenacao'`**
Você esqueceu a linha `<script src="aplicacoes/ordenacao.js">`, ou colocou ela **depois** do bloco que usa o Benchy. A ordem dos scripts importa: primeiro o `nucleo`, depois as `aplicacoes`, e por último o seu código.
 
**3. `"algoritmos" deve ser uma lista com pelo menos 2 nomes`**
O Benchy compara algoritmos, então um só não basta. Coloque ao menos dois na lista.
 
**4. `Algoritmo não registrado: 'insertionsort'`**
Erro de digitação. Os nomes diferenciam maiúsculas de minúsculas: `insertionSort` ≠ `insertionsort`.
 
**5. `'bubbleSort' resolve 'ordenacao', não 'buscas'`**
Você misturou algoritmos de problemas diferentes. Não dá para comparar um algoritmo de ordenação com um de busca.
 
**6. A página fica em "Executando…" por muito tempo**
Você usou tamanhos grandes com algoritmos lentos como o `bubbleSort`. Comece com `100` e `1000`. Só aumente (por exemplo, `5000`) quando já estiver tudo funcionando.
 
**7. Todos os tempos aparecem como `0`**
O teste foi rápido demais para o relógio do navegador medir. Aumente o valor em `tamanhos`.
 
**8. A tela fica em branco e nada aparece**
Abra **F12 → Console**. Um erro de sintaxe (uma vírgula ou chave faltando) trava o script inteiro, e o Console mostra a linha do problema.
 
**9. `JSON inválido` (no `index.html`)**
Se você estiver colando a configuração no campo de texto do `index.html`, lembre que JSON é mais exigente que JavaScript. Use **aspas duplas** em tudo e **sem vírgula** depois do último item.
 