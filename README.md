<div align="center">

# Chronos Pomodoro

Timer Pomodoro moderno, personalizável e preciso, desenvolvido com React 19, TypeScript e Vite.

**[Acessar a aplicação](https://chronos-pom.netlify.app/)**

<br />

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-8-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![Netlify](https://img.shields.io/badge/Deploy-Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)

[Sobre](#sobre-o-projeto) ·
[Funcionalidades](#funcionalidades) ·
[Ciclos](#funcionamento-dos-ciclos) ·
[Tecnologias](#tecnologias) ·
[Instalação](#instalação) ·
[Arquitetura](#arquitetura) ·
[Estrutura](#estrutura-de-pastas)

</div>

---

## Sobre o projeto

O Chronos Pomodoro é uma aplicação web que implementa a [Técnica Pomodoro](https://pt.wikipedia.org/wiki/T%C3%A9cnica_pomodoro), criada por Francesco Cirillo. O trabalho é dividido em blocos de foco intercalados com pausas curtas e, após alguns ciclos, uma pausa longa.

Além do conceito original, a aplicação oferece:

- Tempos configuráveis para foco, descanso curto e descanso longo.
- Sequência automática de ciclos, com indicação do próximo passo.
- Histórico de tarefas com status e ordenação.
- Cronômetro executado em um Web Worker, que mantém a precisão mesmo com a aba em segundo plano.
- Persistência local dos dados entre sessões.

**Aplicação em produção:** https://chronos-pom.netlify.app/

---

## Funcionalidades

| Recurso | Descrição |
| --- | --- |
| Cronômetro em Web Worker | A contagem é executada fora da thread principal e calculada a partir do horário de término (`Date.now()`), e não pela soma de ticks de `setInterval`. Não há desvio de tempo com a aba inativa. |
| Ciclos automáticos | Cada rodada possui 8 ciclos: ímpares são de foco, pares são de descanso curto e o oitavo é um descanso longo. |
| Indicador visual de ciclos | Marcadores coloridos mostram a posição atual na rodada. |
| Dicas contextuais | Informa a duração do ciclo em andamento ou do próximo ciclo. |
| Alerta sonoro | Um sinal sonoro é reproduzido ao fim de cada ciclo. |
| Título dinâmico | A aba do navegador exibe o tempo restante (`24:59 - Chronos Pomodoro`). |
| Configurações com validação | Foco (1 a 99 min), descanso curto (1 a 30 min) e descanso longo (1 a 60 min). |
| Histórico ordenável | Tabela com nome, duração, data, status e tipo, ordenável por tarefa, duração ou data. |
| Limpeza com confirmação | A exclusão do histórico exige confirmação em um diálogo próprio. |
| Tema claro e escuro | Alternância pelo menu, com preferência persistida. |
| Persistência em `localStorage` | Tarefas, ciclo atual, configurações e tema são mantidos após recarregar a página. |
| Notificações | Feedback ao iniciar, interromper ou salvar, via `react-toastify`. |
| Acessibilidade | Botões e indicadores com `aria-label` e `title`. |
| Página 404 | Tratamento de rotas inexistentes. |

### Status das tarefas

| Status | Condição |
| --- | --- |
| Completa | O ciclo chegou ao fim. |
| Interrompida | O usuário interrompeu a tarefa. |
| Em Progresso | É a tarefa ativa no momento. |
| Abandonada | A página foi fechada ou recarregada com a tarefa em andamento. |

---

## Funcionamento dos ciclos

Cada rodada é composta por 8 ciclos. Ao final do oitavo, a contagem reinicia no primeiro.

```mermaid
flowchart LR
    C1["1 · Foco"] --> C2["2 · Descanso curto"]
    C2 --> C3["3 · Foco"] --> C4["4 · Descanso curto"]
    C4 --> C5["5 · Foco"] --> C6["6 · Descanso curto"]
    C6 --> C7["7 · Foco"] --> C8["8 · Descanso longo"]
    C8 -. reinicia .-> C1
```

| Tipo de ciclo | Chave | Cor do indicador | Duração padrão |
| --- | --- | --- | --- |
| Foco | `workTime` | Amarelo | 25 min |
| Descanso curto | `shortBreakTime` | Verde | 5 min |
| Descanso longo | `longBreakTime` | Azul | 15 min |

A regra é implementada por duas funções puras em `src/utils`:

```ts
// getNextCycle.ts: avança o ciclo e retorna ao 1 após o 8
currentCycle === 0 || currentCycle === 8 ? 1 : currentCycle + 1

// getNextCycleType.ts: define o tipo a partir do número do ciclo
if (cycle % 8 === 0) return "longBreakTime"
if (cycle % 2 === 0) return "shortBreakTime"
return "workTime"
```

---

## Tecnologias

**Base**

- [React 19](https://react.dev/) com [React Compiler](https://react.dev/learn/react-compiler) (memoização automática)
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/)

**Bibliotecas**

- [React Router](https://reactrouter.com/): roteamento da SPA
- [React Toastify](https://fkhadra.github.io/react-toastify/): notificações e diálogo de confirmação
- [Lucide React](https://lucide.dev/): ícones
- [date-fns](https://date-fns.org/): formatação de datas

**Estilo e qualidade**

- CSS Modules e variáveis CSS para os temas
- ESLint com `typescript-eslint`, `react-hooks` e `react-refresh`

**APIs do navegador**

- Web Workers, `localStorage` e `HTMLAudioElement`

**Hospedagem**

- [Netlify](https://www.netlify.com/)

---

## Instalação

### Pré-requisitos

- [Node.js](https://nodejs.org/) 20.19+ ou 22.12+ (exigência do Vite)
- npm

### Executando localmente

```bash
git clone https://github.com/othigasdev/chronos-pomodoro.git
cd chronos-pomodoro
npm install
npm run dev
```

A aplicação estará disponível em `http://localhost:5173`.

### Scripts

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento com HMR. |
| `npm run build` | Verifica os tipos (`tsc -b`) e gera o build de produção em `dist/`. |
| `npm run preview` | Serve localmente o build de produção. |
| `npm run lint` | Executa o ESLint. |

### Deploy

O projeto está publicado na Netlify em https://chronos-pom.netlify.app/.

Configuração utilizada:

| Opção | Valor |
| --- | --- |
| Build command | `npm run build` |
| Publish directory | `dist` |

Por se tratar de uma SPA com `BrowserRouter`, todas as rotas devem ser redirecionadas para `index.html`. Na Netlify, isso é feito com o arquivo `public/_redirects`:

```
/*    /index.html   200
```

---

## Arquitetura

### Visão geral

```mermaid
flowchart TB
    subgraph UI["Interface"]
        Pages["Páginas<br/>Home · History · Settings · About · 404"]
        Comps["Componentes<br/>MainForm · Countdown · Cycles · Tips · Menu"]
    end

    subgraph State["Estado global"]
        Provider["TaskContextProvider"]
        Reducer["taskReducer"]
    end

    subgraph Side["Efeitos colaterais"]
        Worker["timerWorker.js<br/>(Web Worker)"]
        Storage[("localStorage")]
        Audio["Sinal sonoro"]
        Title["document.title"]
    end

    Pages --> Comps
    Comps -- "dispatch(action)" --> Provider
    Provider --> Reducer
    Reducer -- "novo estado" --> Provider
    Provider -- "state" --> Comps
    Provider -- "postMessage(state)" --> Worker
    Worker -- "segundos restantes" --> Provider
    Provider --> Storage
    Provider --> Audio
    Provider --> Title
```

### Gerenciamento de estado

O estado global é gerenciado com Context API e `useReducer`, sem bibliotecas externas.

```ts
type TaskStateModel = {
  tasks: TaskModel[]                // histórico de tarefas
  secondsRemaining: number          // segundos restantes do ciclo ativo
  formattedSecondsRemaining: string // "MM:SS"
  activeTask: TaskModel | null      // tarefa em andamento
  currentCycle: number              // 0 a 8
  config: {                         // duração, em minutos, de cada tipo de ciclo
    workTime: number
    shortBreakTime: number
    longBreakTime: number
  }
}
```

Ações do reducer:

| Ação | Efeito |
| --- | --- |
| `START_TASK` | Cria a tarefa, avança o ciclo e inicia a contagem. |
| `COUNT_DOWN` | Atualiza os segundos restantes, enviados pelo worker. |
| `COMPLETE_TASK` | Registra `completeDate` na tarefa ativa. |
| `INTERRUPT_TASK` | Registra `interruptDate` na tarefa ativa. |
| `CHANGE_SETTINGS` | Atualiza os tempos de foco e descanso. |
| `RESET_STATE` | Limpa o histórico e restaura o estado inicial. |

### Cronômetro em Web Worker

Os navegadores reduzem a frequência de timers em abas inativas, o que faz um `setInterval` baseado em decremento acumular atraso. A solução adotada:

1. O `TimerWorkerManager` (singleton) cria o worker e envia o estado ao iniciar uma tarefa.
2. O worker calcula o horário de término (`startDate + secondsRemaining * 1000`).
3. A cada segundo, envia `Math.ceil((endDate - Date.now()) / 1000)`, sempre medido em relação ao relógio real.
4. Ao chegar a zero, o provider reproduz o sinal sonoro, despacha `COMPLETE_TASK` e encerra o worker.

### Persistência

O estado completo é salvo no `localStorage` a cada alteração. Ao recarregar a página, histórico, ciclo atual e configurações são restaurados, mas a tarefa ativa é descartada; por isso, uma tarefa em andamento passa a constar como "Abandonada".

### Camada de mensagens

O arquivo `src/adapters/showMessage.ts` centraliza o uso do `react-toastify` (`success`, `error`, `warn`, `info`, `dismiss` e `confirm`). Os componentes não dependem diretamente da biblioteca, o que restringe uma eventual substituição a um único arquivo.

---

## Rotas

| Rota | Página | Descrição |
| --- | --- | --- |
| `/` | Home | Cronômetro, formulário de tarefa, dicas e indicador de ciclos. |
| `/history` | Histórico | Tabela ordenável de tarefas e exclusão do histórico. |
| `/settings` | Configurações | Ajuste dos tempos de foco e descanso. |
| `/about-pomodoro` | Sobre | Explicação da técnica e dos recursos da aplicação. |
| `*` | 404 | Página não encontrada. |

---

## Estrutura de pastas

```
chronos-pomodoro/
├── public/
│   └── images/favicon/           # Favicons e web manifest
├── src/
│   ├── adapters/
│   │   └── showMessage.ts        # Camada sobre o react-toastify
│   ├── assets/
│   │   └── audios/               # Sinais sonoros
│   ├── components/               # Componentes de UI, cada um com seu CSS Module
│   │   ├── Button/
│   │   ├── Container/
│   │   ├── Countdown/            # Exibição do tempo em MM:SS
│   │   ├── Cycles/               # Indicador de progresso dos ciclos
│   │   ├── Dialog/               # Diálogo de confirmação
│   │   ├── Footer/
│   │   ├── GenericHtml/          # Tipografia das páginas de conteúdo
│   │   ├── Heading/
│   │   ├── Input/
│   │   ├── Logo/
│   │   ├── MainForm/             # Formulário para iniciar e interromper tarefas
│   │   ├── Menu/                 # Navegação e alternância de tema
│   │   ├── MessagesContainer/    # ToastContainer global
│   │   ├── RouterLink/           # Wrapper do Link do React Router
│   │   └── Tips/                 # Dicas sobre o ciclo atual ou o próximo
│   ├── contexts/
│   │   └── TaskContext/          # Context, Provider, reducer, ações e hook
│   ├── models/                   # Tipos TaskModel e TaskStateModel
│   ├── pages/                    # Home, History, Settings, AboutPomodoro, NotFound
│   ├── routers/
│   │   └── MainRouter/           # Definição de rotas e scroll ao topo
│   ├── styles/
│   │   ├── global.css
│   │   └── theme.css             # Variáveis dos temas claro e escuro
│   ├── templates/
│   │   └── MainTemplate/         # Layout: Logo, Menu, conteúdo e Footer
│   ├── utils/                    # Funções puras: ciclos, datas, ordenação, status, áudio
│   ├── workers/
│   │   ├── TimerWorkerManager.ts # Singleton que gerencia o worker
│   │   └── timerWorker.js        # Contagem regressiva fora da thread principal
│   ├── App.tsx
│   └── main.tsx
├── index.html
├── package.json
├── tsconfig*.json
└── vite.config.ts                # React e React Compiler (Babel)
```

---

## Temas

As cores são definidas em `src/styles/theme.css` por meio de variáveis CSS. O tema ativo é determinado pelo atributo `data-theme` do elemento `<html>`:

```css
:root                     { /* tema escuro (padrão) */ }
:root[data-theme='light'] { /* tema claro */ }
```

Para criar uma nova paleta, basta sobrescrever as variáveis (`--primary`, `--gray-*`, `--text-*` etc.).

---

## Roadmap

- [ ] Testes unitários para `utils` e `taskReducer` (Vitest e Testing Library)
- [ ] Notificações nativas do navegador (Notification API) ao fim do ciclo
- [ ] Seleção do sinal sonoro nas configurações
- [ ] Estatísticas de produtividade por dia e por semana
- [ ] Suporte a PWA, com instalação e uso offline
- [ ] Exportação do histórico em CSV ou JSON

---

## Contribuição

1. Faça um fork do projeto.
2. Crie uma branch: `git checkout -b feature/nome-da-feature`.
3. Faça commit das alterações: `git commit -m "feat: descrição da alteração"`.
4. Envie para o seu fork: `git push origin feature/nome-da-feature`.
5. Abra um Pull Request.

Antes de enviar, execute `npm run lint` e `npm run build`.

---

## Autor

Desenvolvido por Thiago — [github.com/othigasdev](https://github.com/othigasdev)