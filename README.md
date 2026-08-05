# 🤖 Agente Local — ReAct Demo (PT/EN)

> Um mini-agente que roda 100% no navegador e demonstra o loop **ReAct** (Reason + Act) sem nenhum LLM real e sem chamadas externas. Tudo é mockado em JavaScript puro.
>
> A mini-agent that runs 100% in the browser and demonstrates the **ReAct** loop (Reason + Act) with no real LLM and no external calls. Everything is mocked in plain JavaScript.

---

## 🇧🇷 Português

### O que é

Você digita um objetivo em linguagem natural (ex.: *"quanto é 15% de 240 e resuma num arquivo"*) e o agente simula, passo a passo, o ciclo **Pensamento → Ação → Observação → Resposta final** — exatamente a ideia por trás de agentes com LLM, mas aqui as "ferramentas" são falsas e determinísticas.

### Ferramentas mockadas

- **calculadora** — avalia expressões aritméticas com um parser seguro (sem `eval`): `+ − × ÷ %`, parênteses e decimais. Também entende porcentagem no estilo "15% de 240".
- **busca** — retorna um número simulado de resultados sobre o termo.
- **escrever-arquivo** — finge gravar um arquivo e reporta o tamanho.

### Como usar

1. Abra o `index.html` direto no navegador (duplo clique).
2. Escolha o idioma no toggle **PT / EN**.
3. Digite um objetivo ou clique num dos exemplos.
4. Clique em **Executar** e veja a timeline do agente se preencher em tempo real.
5. **Limpar** zera tudo.

### Recursos

- Toggle **PT/EN** funcional em toda a interface.
- Timeline animada com etiquetas de Pensamento / Ação / Observação / Resposta.
- Parser aritmético seguro, sem `eval`.
- Arquivo único, zero dependências, zero build.
- **Não usa** `localStorage` nem `sessionStorage` — todo o estado vive em memória.

---

## 🇺🇸 English

### What it is

You type a goal in natural language (e.g., *"what is 15% of 240 and summarize into a file"*) and the agent simulates, step by step, the **Thought → Action → Observation → Final answer** cycle — the very idea behind LLM agents, except here the "tools" are fake and deterministic.

### Mocked tools

- **calculator** — evaluates arithmetic with a safe parser (no `eval`): `+ − × ÷ %`, parentheses and decimals. Also understands percentages like "15% of 240".
- **search** — returns a simulated number of results about the term.
- **write-file** — pretends to write a file and reports its size.

### How to use

1. Open `index.html` directly in your browser (double-click).
2. Pick a language with the **PT / EN** toggle.
3. Type a goal or click one of the examples.
4. Click **Run** and watch the agent timeline fill in real time.
5. **Clear** resets everything.

### Features

- Working **PT/EN** toggle across the whole UI.
- Animated timeline with Thought / Action / Observation / Answer tags.
- Safe arithmetic parser, no `eval`.
- Single file, zero dependencies, zero build.
- **Does not use** `localStorage` or `sessionStorage` — all state lives in memory.

---

## ▶️ Rodar / Run

Nenhuma instalação. É só abrir o arquivo:

```
index.html
```

## 🧪 Testes / Tests

A lógica principal é coberta por testes headless com **jsdom** (10 asserts: inicialização, toggle PT→EN, estado inicial, avaliação da calculadora, planejamento de ferramentas, loop ReAct completo e reset).

## 📄 Licença / License

MIT © 2026 Jonathan Ferreira Soares
