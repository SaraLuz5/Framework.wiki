# Instalação e Setup

## 1. Requisitos

| Item | Função | Obrigatório |
|------|--------|-------------|
| **Navegador moderno** (Chrome, Edge, Firefox ou Safari atualizados) | Executa o Benchy | Sim |
| **Editor de texto** (VS Code) | Edita o arquivo de configuração | Sim |
| **Extensão Live Server** do VS Code | Abre o projeto em um servidor local | Não, só para carregar `config.json` |
| **Git** | Baixa o projeto pelo repositório | Não, dá para baixar o ZIP |

> [!NOTE]
> O Benchy não depende de nenhum programa além do navegador. Todo o processamento (geração de dados, execução, cronometragem e estatísticas) acontece no próprio navegador.

---

## 2. Baixando o projeto

### Opção A: arquivo ZIP (mais simples)

1. Acesse o repositório em `<URL-DO-REPOSITÓRIO>`.
2. Clique em **Code → Download ZIP**.
3. Extraia a pasta onde preferir.

### Opção B: Git

```bash
git clone <URL-DO-REPOSITÓRIO>
```

---

## 3. Estrutura de pastas

> [!IMPORTANT]
> A estrutura abaixo é um exemplo. Ajuste-a conforme o seu projeto.

```
benchy/
├── index.html        ← página principal (abra este arquivo)
├── style.css         ← aparência
├── config.js         ← configuração do experimento
├── nucleo/           ← carregador, registro, gerador, executor, estatísticas
└── apps/             ← aplicações de ordenação e buscas
```

| Pasta ou arquivo | Papel |
|---|---|
| `nucleo/` | Código que roda qualquer experimento, sem saber nada sobre o problema |
| `apps/` | Algoritmos de cada aplicação, registrados com nome, descrição e função |
| `config.js` | Descreve o experimento: algoritmos, tamanhos, tipos de dados e repetições |

---

## 4. Executando pela primeira vez

1. Abra a pasta do projeto.
2. Dê um **duplo clique** em `index.html`. O Benchy abre no navegador.
3. Clique em **Executar** (ajuste conforme a sua interface).
4. A tabela comparativa aparece na tela, com média, mediana, melhor e pior tempo de cada algoritmo.

> [!TIP]
> Para ver detalhes da execução, abra o console do navegador com a tecla **F12**.

---

## 5. Configuração sem Node.js

Navegadores bloqueiam a leitura de arquivos `.json` quando a página é aberta por duplo clique (endereço `file://`). Há duas soluções.

### 5.1 Opção A: arquivo `config.js` (recomendada)

Guarde a configuração em JavaScript. O conteúdo é o mesmo do JSON, só muda a extensão:

```javascript
const config = {
  algoritmos: ["bubbleSort", "quickSort"],
  tamanhos: [100, 1000, 10000],
  tiposDeDados: ["aleatorio", "ordenado", "invertido"],
  repeticoes: 10
};
```

Edite os valores, salve e atualize a página com **F5**.

### 5.2 Opção B: `config.json` com Live Server

1. No VS Code, instale a extensão **Live Server**.
2. Clique com o botão direito em `index.html`.
3. Escolha **Open with Live Server**.
4. A página abre em `http://localhost:5500` e a leitura do JSON funciona.

### 5.3 Campos da configuração

| Campo | Tipo | Descrição |
|---|---|---|
| `algoritmos` | lista de textos | Nomes dos algoritmos que vão competir |
| `tamanhos` | lista de números | Quantidade de elementos de cada teste |
| `tiposDeDados` | lista de textos | `aleatorio`, `ordenado` ou `invertido` |
| `repeticoes` | número | Quantas vezes cada teste é repetido |

---

## 6. Verificando a instalação

A instalação está correta quando:

- [x] A página carrega sem mensagens de erro em vermelho.
- [x] Depois de clicar em **Executar**, aparece uma linha na tabela para cada algoritmo.
- [x] O console (F12) não mostra erros.

Resultado esperado (valores ilustrativos):

| Algoritmo | Média (ms) | Mediana (ms) | Mínimo (ms) | Máximo (ms) |
|---|---|---|---|---|
| bubbleSort | ... | ... | ... | ... |
| quickSort | ... | ... | ... | ... |

---

## 7. Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| Página em branco | Arquivo no caminho errado | Abra o console (F12) e leia a mensagem de erro |
| `Failed to fetch` ou erro de CORS | Página aberta com duplo clique tentando ler `.json` | Use a Opção A (`config.js`) ou o Live Server |
| Erro ao usar `import` | Módulos JavaScript exigem servidor local | Use o Live Server ou carregue os arquivos com `<script>` |
| A aba trava durante o teste | Tamanho grande demais para o algoritmo | Reduza `tamanhos` ou `repeticoes` |
| Tempos diferentes a cada execução | Outras abas e limites de precisão do navegador | Feche outras abas, mantenha a aba em primeiro plano e aumente as repetições |

> [!WARNING]
> O navegador limita a precisão de `performance.now()` por segurança e pode desacelerar abas em segundo plano. Para resultados confiáveis, use tamanhos que levem pelo menos alguns milissegundos e várias repetições.

---

## 8. Ver também

- [[Como o Benchy funciona]]
- [[Configuração do experimento]]
- [[Criando um novo algoritmo]]
- [[Interpretando os resultados]]

---

**Categorias:** Guias · Instalação · Iniciantes