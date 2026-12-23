# Lyrics Pro — visão do projeto

Levantamento de 18/12/2026, feito a partir dos arquivos do repositório.

## Finalidade

Central de projeção para igrejas, com telas de operador, público e retorno. Versão 0.2.0 no `package.json` (`lyrics-pro-windows`).

## Tecnologia e estrutura

O manifesto declara React 19.1, React DOM, Electron 37, Vite 6, Lucide React, ESLint 9 e electron-builder 26 (faixas declaradas, não versões instaladas verificadas).

- Entrada Electron: `electron/main.cjs`.
- Interface: `src/main.jsx` e `src/styles.css`.
- Módulos: `electron/louvor-ja.cjs`, `electron/state-store.cjs`, `electron/preload.cjs` e `src/obs-client.js`.
- Testes: Louvor Já, OBS e armazenamento de estado.
- Empacotamento Windows: NSIS e opção portátil.

A presença desses arquivos não comprova o funcionamento das integrações.

## Comandos declarados

| Comando | Finalidade declarada |
|---|---|
| `npm run dev` | Vite local e Electron |
| `npm start` | Abrir Electron |
| `npm test` | Testes com Node |
| `npm run lint` | ESLint em src, electron e test |
| `npm run build` | Build Vite |
| `npm run verify` | Lint, testes e build |
| `npm run dist:win` / `npm run dist:portable` | Empacotamento Windows |
