# Guia: Ollama + Claude Code no Windows

Configuração completa para rodar modelos de linguagem localmente no Windows usando Ollama, integrado ao Claude Code CLI.

---

## Pré-requisitos

- Windows 10/11 64-bit
- NVIDIA GPU com 6GB+ VRAM (recomendado) ou CPU com 16GB+ RAM
- [Ollama](https://ollama.com) instalado
- [Claude Code](https://claude.ai/code) instalado via winget

```powershell
# Instalar Claude Code
winget install Anthropic.ClaudeCode
```

---

## 1. Instalar e iniciar o Ollama

```powershell
# Baixar e instalar
winget install Ollama.Ollama

# Verificar se está rodando
ollama list
```

---

## 2. Baixar um modelo

```powershell
# Leve - bom para máquinas com menos VRAM
ollama pull qwen2.5-coder:3b

# Melhor qualidade - recomendado (6GB VRAM)
ollama pull qwen2.5-coder:7b

# Alternativa forte em raciocínio
ollama pull deepseek-coder:6.7b
```

---

## 3. Configurar Claude Code para usar o Ollama

### Via variáveis de ambiente (sessão atual)

```powershell
$env:ANTHROPIC_AUTH_TOKEN = "ollama"
$env:ANTHROPIC_API_KEY    = ""
$env:ANTHROPIC_BASE_URL   = "http://localhost:11434"

claude --model qwen2.5-coder:7b
```

### Via arquivo de configuração (permanente)

Edite `C:\Users\<usuario>\.claude\settings.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL":   "http://localhost:11434",
    "ANTHROPIC_AUTH_TOKEN": "ollama",
    "ANTHROPIC_API_KEY":    ""
  }
}
```

### Via alias no PowerShell Profile (permanente)

Adicione ao seu `$PROFILE`:

```powershell
function claude-local {
    $env:ANTHROPIC_AUTH_TOKEN = "ollama"
    $env:ANTHROPIC_API_KEY    = ""
    $env:ANTHROPIC_BASE_URL   = "http://localhost:11434"
    claude --model qwen2.5-coder:7b @args
}
```

---

## 4. Teste rápido

```powershell
claude-local -p "Escreva um script PowerShell que lista os serviços parados"
```

---

## Modelos recomendados por caso de uso

| Caso de uso | Modelo recomendado | VRAM |
|---|---|---|
| Completions rápidos | `qwen2.5-coder:3b` | 2-3 GB |
| Uso geral / scripts | `qwen2.5-coder:7b` | 5-6 GB |
| Raciocínio / análise | `deepseek-coder:6.7b` | 5-6 GB |
| Sem GPU (CPU only) | `qwen2.5-coder:3b` | — |

---

## Solução de problemas

**Ollama não responde:**
```powershell
# Verificar se o serviço está rodando
Get-Process ollama
# Reiniciar
ollama serve
```

**Erro de VRAM insuficiente:**
- Tente um modelo menor (`3b` em vez de `7b`)
- Ou force uso de CPU: `OLLAMA_NUM_GPU=0 ollama run qwen2.5-coder:3b`
