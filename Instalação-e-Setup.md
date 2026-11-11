# Guia de instalação rápida do **Benchy**!

## 1. Requisitos

| Item | Função | Obrigatório |
|---|---|---|
| Navegador moderno (Chrome, Edge, Firefox ou Safari atualizados) | Executa o Benchy | Sim |
| Editor de texto (VS Code) | Editar arquivos JSON fora da tela | Não |
| Git | Baixa o projeto pelo repositório | Não, dá para baixar o ZIP |

_O Benchy não depende de nenhum programa além do navegador. Geração de dados, execução, cronometragem e estatísticas acontecem no próprio navegador._

## 2. Baixando o projeto

1. Acesse o repositório em [benchy](https://github.com/SaraLuz5/Framework).
2. Clique em **Code → Download ZIP** (ou baixe o arquivo `benchy.zip`).
2. Extraia a pasta onde preferir.

_A pasta extraída pode se chamar `Framework-main`. O nome não importa, desde que `index.html` fique ao lado das pastas `nucleo/`, `aplicacoes/` e `configs/`._

## 3. Estrutura de pastas

```
benchy/
├── index.html           ← página principal (abra este arquivo)
├── nucleo/benchy.js     ← núcleo: registro, gerador, executor, estatísticas
├── aplicacoes/          ← ordenacao.js e buscas.js
├── configs/             ← exemplos de experimentos em JSON
└── testes/              ← testes.html e testes.js
```

| Pasta ou arquivo | Papel |
|---|---|
| `nucleo/` | Roda qualquer experimento, sem saber nada sobre o problema |
| `aplicacoes/` | Algoritmos de cada aplicação, registrados com nome, descrição e função |
| `configs/` | Experimentos prontos, que você pode carregar ou copiar |

## 4. Executando pela primeira vez

1. Abra a pasta do projeto.
2. Dê um duplo clique em `index.html`.
3. Clique em **Exemplo: ordenação**.
4. Clique em **Executar**.
5. A tabela mostra média, mediana, mínimo e máximo (em ms) de cada algoritmo, para cada tamanho e tipo de dado.

_Para trocar de aplicação, clique em **Exemplo: buscas** e execute de novo._

## 5. Configurando o experimento

A configuração é um JSON, editado na caixa de texto da página ou carregado de um arquivo:

```json
{
  "problema": "ordenacao",
  "algoritmos": ["bubbleSort", "quickSort"],
  "tamanhos": [100, 1000, 5000],
  "tiposDeDados": ["aleatorio", "ordenado", "invertido"],
  "repeticoes": 10,
  "semente": 42
}
```

- **Editar na tela:** altere o texto e clique em **Executar**.
- **Carregar arquivo:** clique em **Carregar arquivo .json** e escolha um arquivo, como os da pasta `configs/`.

| Campo | Tipo | Descrição |
|---|---|---|
| `problema` | texto | `ordenacao` ou `buscas` |
| `algoritmos` | lista de textos | Pelo menos 2 algoritmos registrados para esse problema |
| `tamanhos` | lista de inteiros | Quantidade de elementos de cada teste |
| `tiposDeDados` | lista de textos | `aleatorio`, `ordenado` ou `invertido` |
| `repeticoes` | inteiro | De 1 a 1000 |
| `semente` | inteiro (opcional) | Deixa os dados aleatórios reproduzíveis |

## 6. Verificando a instalação

* A página carrega sem mensagens em vermelho.
* Após **Executar**, a tabela mostra uma linha por algoritmo em cada combinação de tamanho e tipo.
* Ao abrir `testes/testes.html`, aparece "Todos os testes passaram."

Resultado esperado (valores ilustrativos):

| Algoritmo | Tamanho | Dados | Média (ms) | Mediana (ms) | Mínimo (ms) | Máximo (ms) |
|---|---|---|---|---|---|---|
| bubbleSort | 1000 | aleatorio | ... | ... | ... | ... |
| quickSort | 1000 | aleatorio | ... | ... | ... | ... |

## 7. Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| Mensagem vermelha "Configuração inválida" | Campo faltando ou valor errado no JSON | Leia a lista de erros e corrija o campo indicado |
| "JSON inválido" | Vírgula sobrando ou aspas faltando | Confira a sintaxe do JSON |
| Página em branco | Arquivos fora da estrutura de pastas | Mantenha as pastas como na seção 3 |
| A aba trava durante o teste | Tamanho grande demais para o algoritmo | Reduza `tamanhos` ou `repeticoes` |
| Tempos diferentes a cada execução | Outras abas abertas e limite de precisão do navegador | Feche outras abas e aumente `repeticoes` |
| Tempo `0.0000` | Algoritmo rápido demais para o relógio do navegador | Aumente os `tamanhos` |


_O navegador limita a precisão de `performance.now()` e pode desacelerar abas em segundo plano. Para resultados confiáveis, mantenha a aba em primeiro plano, use tamanhos que levem alguns milissegundos e várias repetições._

[[voltar|home]]
