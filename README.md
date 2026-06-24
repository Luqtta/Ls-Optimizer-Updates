# LS Optimizer

![Versão](https://img.shields.io/badge/versão-1.0.0--beta-blue) ![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2B-0078d4) ![Status](https://img.shields.io/badge/status-beta-orange)

Software de performance para jogadores competitivos no Windows. Centraliza otimização de sistema, controle de processos, limpeza de memória e diagnóstico de hardware em uma interface profissional.

**[ls-optimizer-web.vercel.app](https://lsoptimizer.com)**

---

## Stack

| Camada | Tecnologias |
|--------|-------------|
| Desktop shell | Electron |
| Interface | React, TypeScript, Vite |
| Estado | Zustand, TanStack Query |
| Validação | Zod |
| Estilos | Tailwind CSS |
| IPC | Preload bridge tipado com contratos compartilhados |
| Engine nativa | C# / .NET (estrutura preparada para expansão futura) |

---

## Observações

- Algumas otimizações requerem execução como Administrador
- Validar funcionalidades de sistema sempre a partir de uma build empacotada (`npm run dist`), não do modo dev
- O engine .NET em `apps/windows-engine` está em fase de estruturação para expansão futura
