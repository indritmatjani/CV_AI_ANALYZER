# 🤖 CV AI Analyzer

Applicazione web full-stack per l'analisi di CV/curriculum, costruita su **React Router 7** e **React 19** con **TypeScript**.

> ⚠️ **Progetto in sviluppo.** L'impalcatura e lo stack tecnologico sono pronti (parsing PDF, gestione dello stato, styling, Docker); le funzionalità di analisi vera e propria sono in costruzione.

## 🎯 Obiettivo

Caricare un CV in formato PDF ed estrarne/analizzarne i contenuti direttamente nel browser.

## 🛠️ Stack

- **React Router 7** — routing e rendering server-side (SSR)
- **React 19** + **TypeScript**
- **pdfjs-dist** — lettura e parsing dei file PDF
- **Zustand** — gestione dello stato
- **Tailwind CSS** (con `tailwind-merge` e `clsx`)
- **Docker** — `Dockerfile` incluso per il deploy

## 🚀 Avvio locale

```bash
npm install
npm run dev
```

## 📦 Build & deploy

```bash
npm run build
```

È incluso un `Dockerfile` per costruire l'immagine di produzione.

## 📂 Struttura

```
app/
  root.tsx      layout radice
  routes.ts     definizione delle rotte
  routes/       pagine dell'app
```
