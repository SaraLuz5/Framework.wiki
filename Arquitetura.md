# Como o Benchy funciona? 
O Benchy funciona como uma corrida de atletas com cronometrista:

- Os **atletas** são os algoritmos.
- A **pista** é o conjunto de dados de teste.
- A **ficha de inscrição** é o arquivo JSON: quem corre, em qual pista e quantas voltas.
- O **cronometrista** é o Benchy, que mede cada volta.
- O **placar** mostra média, mediana, melhor e pior tempo de cada atleta.

Todos correm na mesma pista, com cópias idênticas dos dados. Assim a comparação é justa.

 ### Esquema
```
┌──────────────────────────┐   ┌──────────────────────────┐
│ App 1: Ordenação:        │   │ App 2: Buscas:           │
│ bubbleSort, quickSort    │   │ busca linear, binária    │
│                          │   │                          │
└────────────┬─────────────┘   └────────────┬─────────────┘
             │  registram algoritmos e      │
             ▼  entregam a configuração     ▼
═════════════════════════ NÚCLEO ═════════════════════════
             │
             ▼
   ┌────────────────────┐
   │ Carregador de      │  lê o JSON e valida
   │ configuração       │  (mensagens de erro claras)
   └─────────┬──────────┘
             ▼
   ┌────────────────────┐        ┌─────────────────────┐
   │ Registro de        │        │ Gerador de dados    │
   │ algoritmos         │        │ aleatório/ ordenado │
   │ nome+descrição+fn  │        │  /invertido         │ 
   └─────────┬──────────┘        └──────────┬──────────┘
             └──────────────┬───────────────┘
                            ▼
                  ┌────────────────────┐
                  │ Executor           │  cópia idêntica dos
                  │                    │  dados para todos.   
                  │ N repetições       │  mede o tempo      
                  └─────────┬──────────┘
                            ▼
                  ┌────────────────────┐
                  │ Estatísticas       │  média, mediana,
                  │                    │  mínimo, máximo     
                  └─────────┬──────────┘
                            ▼
                  ┌────────────────────┐
                  │ Saída no console   │  tabela comparativa 
                  └────────────────────┘
```
As aplicações fornecem os algoritmos e a configuração. O núcleo faz todo o resto.

## Os 3 conceitos mais importantes

### 1. Núcleo separado da aplicação

O núcleo não sabe nada sobre ordenação ou busca. Ele só sabe: “receba algoritmos, rode com dados, meça e calcule estatísticas”. Quem fornece os algoritmos e o problema é a aplicação. Por isso o mesmo núcleo serve para qualquer problema.

### 2. Algoritmos como peças intercambiáveis

Cada algoritmo é registrado com nome, descrição e função de execução.
```js
registrar({
  nome: "bubbleSort",
  descricao: "Troca vizinhos fora de ordem repetidamente. O(n²)",
  executar: (entrada) => { /* devolve o resultado */ }
});
```
Todos seguem a mesma regra (recebem a entrada e devolvem o resultado), então o núcleo troca um pelo outro sem mudar nada.

### 3. Configuração externa em JSON

O experimento é descrito em um arquivo, sem mexer no código:

```json
{
  "algoritmos": ["bubbleSort", "quickSort"],
  "tamanhos": [100, 1000, 10000],
  "tiposDeDados": ["aleatorio", "ordenado", "invertido"],
  "repeticoes": 10
}
```

[[voltar|home]]

[[instalação e setup]]