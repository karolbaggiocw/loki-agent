# Loki — OpenClaw Agent

Agent Loki rodando no Slack via OpenClaw.

## Setup

### 1. Instalar OpenClaw

```bash
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

### 2. Configurar tokens

```bash
cp openclaw.json.example ~/.openclaw/openclaw.json
# Edite ~/.openclaw/openclaw.json com os tokens reais:
# - ANTHROPIC_API_KEY
# - Slack botToken (xoxb-...)
# - Slack appToken (xapp-...)
```

### 3. Linkar o workspace

```bash
# Opção A: symlink (recomendado — mudanças no git refletem direto)
ln -s ~/loki-agent/workspace ~/.openclaw/workspace

# Opção B: copiar
cp -r ~/loki-agent/workspace ~/.openclaw/workspace
```

### 4. Subir o gateway

```bash
openclaw gateway --port 18789
openclaw channels login slack
```

### 5. Verificar

```bash
openclaw agents list --bindings
open http://127.0.0.1:18789
```

## Estrutura

```
workspace/
├── SOUL.md        — personalidade e tom de voz
├── IDENTITY.md    — nome, papel, comportamento por canal
├── USER.md        — perfis dos usuários
├── AGENTS.md      — regras de operação e segurança
├── TOOLS.md       — ferramentas, APIs, CLIs disponíveis
├── MEMORY.md      — memória de longo prazo (curada)
├── HEARTBEAT.md   — checklist de tarefas periódicas
├── BRAIN.md       — projetos ativos
├── memory/        — logs diários (YYYY-MM-DD.md)
└── skills/        — skills customizadas
    ├── daily-standup/
    ├── incident-triage/
    └── code-review-summary/
```

## O que vai pro git

- Todo o workspace/ (personalidade, skills, regras)
- openclaw.json.example (template sem segredos)
- README.md, .gitignore

## O que NÃO vai pro git

- openclaw.json (contém tokens)
- workspace/memory/*.md (logs diários — opcional)
- .env
