# NLW Heat — Web (`reactjs-evaluation`)

Front-end web do NLW Heat (Rocketseat, DoWhile 2021): mural de mensagens em
tempo real. Login com GitHub (OAuth), lista das últimas mensagens atualizada
via Socket.io e formulário para enviar mensagem. Consome a API do projeto
irmão `nodejs-evaluation` em `http://localhost:4000`
(`src/services/api.ts` e socket em `MessageList`).

## Stack

- React 19 + TypeScript 5.9 + Vite 8 (`@vitejs/plugin-react` 6)
- Sass (CSS Modules `.module.scss`), react-icons
- axios 1 (REST) + socket.io-client 4 (tempo real, evento `new_message`)
- Contexto de autenticação (`src/contexts/auth.tsx`, token no localStorage)

## Como rodar

Pré-requisitos: Node.js atual (validado com Node 24) e a API
(`nodejs-evaluation`) rodando na porta 4000, com o app OAuth do GitHub
configurado nela.

```bash
npm install
npm run dev
```

## Scripts

| Script | O que faz |
| --- | --- |
| `npm run dev` | Vite em desenvolvimento |
| `npm run build` | `tsc --noEmit && vite build` (saída em `dist/`) |
| `npm run preview` | Serve o build localmente |
| `npm run typecheck` | `tsc --noEmit` |

## Estrutura

```
index.html               # entrada (fonte Roboto, título DoWhile 2021)
src/
  main.tsx / App.tsx     # bootstrap (createRoot) + layout
  contexts/auth.tsx      # AuthProvider: login GitHub, usuário, signOut
  components/
    LoginBox/            # botão de login com GitHub
    MessageList/         # últimas mensagens + socket.io
    SendMessageForm/     # envio de mensagem
  services/api.ts        # axios (baseURL localhost:4000)
  styles/                # global.css
  assets/                # logo, banner, background
```

## Status

Projeto de estudo, atualizado em 2026-12-21: Vite 2 → 8, React 17 → 19
(`ReactDOM.render` → `createRoot`), TypeScript 4.3 → 5.9, axios 0.23 → 1,
socket.io-client e react-icons atuais. Validado com `npm run build`.
Lockfile: `package-lock.json` (npm); `yarn.lock`/`yarn-error.log` legados
removidos. Sem testes automatizados. Sem a API na porta 4000, login e
mensagens não funcionam.
