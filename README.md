# BB Estudo Adaptativo

> PWA de estudos com inteligência artificial que cria um plano personalizado de 90 dias 
> e adapta automaticamente conforme seu desempenho

## 🎯 O Problema

Estudar para concursos é desafiador:
- ❌ Planos genéricos que não se adaptam ao seu ritmo
- ❌ Sem feedback personalizado sobre erros
- ❌ Dificuldade em priorizar matérias fracas
- ❌ Sem integração offline para estudar em qualquer lugar

## ✨ A Solução

**BB Estudo Adaptativo** é uma aplicação web progressiva (PWA) que:

- 📅 **Gera plano inteligente de 90 dias** baseado em IA
- 🤖 **Explica cada erro** com IA (Claude API)
- 📊 **Adapta o plano** conforme seu desempenho real
- 📱 **Funciona offline** - estude em qualquer lugar
- 🎓 **Recomenda vídeos** para aprofundar aprendizado
- ⚡ **Rápido e leve** - sem lag, sem travamento

## 🚀 Features

### Core
- [x] Cadastro de usuário com nível e disponibilidade
- [x] Geração automática de plano de 90 dias
- [x] Banco de questões dos últimos 5 concursos BB
- [x] Interface de treino intuitiva
- [x] Explicações com IA para acertos e erros
- [ ] Recomendações de vídeos no YouTube
- [ ] Gráficos de progresso semanal
- [ ] Sincronização entre dispositivos

### Tech
- [x] PWA offline-first (IndexedDB)
- [x] React 18 + TypeScript
- [x] Tailwind CSS (interface moderna)
- [x] Vite (build rápido)
- [ ] Claude API (explicações IA)
- [ ] Backend Node.js (em breve)

## 📸 Screenshots

(você pode adicionar imagens depois)

## 🛠️ Tech Stack

| Camada | Tech |
|--------|------|
| **Frontend** | React 18 + TypeScript + Vite |
| **UI** | Tailwind CSS + Lucide Icons |
| **Banco Local** | IndexedDB (Dexie.js) |
| **PWA** | vite-plugin-pwa |
| **IA** | Claude API (em desenvolvimento) |
| **Backend** | Node.js + Express (planejado) |

## 🚀 Quick Start

### Pré-requisitos
- Node.js 16+
- npm ou yarn

### Instalação
```bash
# Clone o repositório
git clone https://github.com/GilvaneAlves/bb-estudo-adaptativo.git
cd bb-estudo-adaptativo

# Instale as dependências
npm install

# Rode em desenvolvimento
npm run dev
