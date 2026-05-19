# LS Optimizer

![Versão](https://img.shields.io/badge/versão-1.0.0--beta-blue) ![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2B-0078d4) ![Status](https://img.shields.io/badge/status-beta-orange)

Software de performance para jogadores competitivos no Windows. Centraliza otimização de sistema, controle de processos, limpeza de memória e diagnóstico de hardware em uma interface profissional.

**[ls-optimizer-web.vercel.app](https://ls-optimizer-web.vercel.app)**

---

## Stack

| Camada | Tecnologias |
|--------|-------------|
| Desktop shell | Electron 33 |
| Interface | React 18, TypeScript, Vite |
| Estado | Zustand, TanStack Query |
| Validação | Zod |
| Estilos | Tailwind CSS v4 |
| IPC | Preload bridge tipado com contratos compartilhados |
| Engine nativa | C# / .NET (estrutura preparada para expansão futura) |

---

## Estrutura do repositório

```
ls-optimizer/
├── apps/
│   ├── desktop/              # Cliente Electron + React
│   │   ├── electron/main/    # Processo principal, serviços e engine
│   │   ├── src/              # Renderer (React)
│   │   └── build/            # Assets de empacotamento
│   └── windows-engine/       # Engine nativa .NET (expansão futura)
├── packages/
│   ├── shared-types/         # Modelos de domínio compartilhados
│   └── ipc-contracts/        # Contratos tipados de IPC
└── package.json
```

---

## Desenvolvimento

### Pré-requisitos

- Windows 10 x64 ou superior
- Node.js 20+

### Instalar dependências

```bash
npm install
```

### Rodar em dev

```bash
npm run dev
```

### Type-check

```bash
npm run typecheck
```

---

## Build e distribuição

### Build padrão

```bash
npm run build
```

### Gerar instalador Windows

```bash
npm run dist
```

### Instalador com permissão de administrador

```bash
npm run dist:admin -w @ls-optimizer/desktop
```

### Instalador sem elevação

```bash
npm run dist:user -w @ls-optimizer/desktop
```

O instalador gerado fica em `apps/desktop/dist/` com o nome `LS-Optimizer-Setup-{version}.exe`.

---

## Autenticação em desenvolvimento

```
email: lucas@lsoptimizer.dev
senha: 123456
```

Dado local apenas para ambiente de desenvolvimento. Não usar em produção.

---

## Observações

- Algumas otimizações requerem execução como Administrador
- Validar funcionalidades de sistema sempre a partir de uma build empacotada (`npm run dist`), não do modo dev
- O engine .NET em `apps/windows-engine` está em fase de estruturação para expansão futura
