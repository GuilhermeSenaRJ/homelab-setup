# homelab-setup

Documentação e configurações do meu laboratório doméstico usado para testar tecnologias de infraestrutura, LLMs locais e automação.

---

## Hardware

| Componente | Especificação |
|---|---|
| CPU | AMD Ryzen 3 3100 (4c/8t) |
| RAM | 26 GB DDR4 |
| GPU | NVIDIA GTX 1060 Ti 6GB |
| OS Principal | Windows 11 |
| Rede | 192.168.5.0/24 |

---

## Projetos do Lab

### 🤖 LLM Local com Ollama + Claude Code
Configuração do Claude Code apontando para modelos locais via Ollama, sem dependência de API paga.

**Modelos testados:**
- `qwen2.5-coder:3b` — leve, bom para completions
- `qwen2.5-coder:7b` — melhor qualidade, 6GB VRAM
- `deepseek-coder:6.7b` — forte em raciocínio lógico

**Configuração rápida (PowerShell):**
```powershell
$env:ANTHROPIC_AUTH_TOKEN = "ollama"
$env:ANTHROPIC_API_KEY    = ""
$env:ANTHROPIC_BASE_URL   = "http://localhost:11434"
claude --model qwen2.5-coder:7b
```

**Alias permanente (bash/WSL):**
```bash
alias claude-local='ANTHROPIC_AUTH_TOKEN=ollama \
  ANTHROPIC_BASE_URL=http://localhost:11434 \
  ANTHROPIC_API_KEY="" \
  claude --model qwen2.5-coder:7b'
```

---

### 🌐 Topologia de Rede do Lab

```
Internet
   |
Roteador (192.168.5.1)
   |
Switch gerenciado
   |
   ├── PC Principal  (192.168.5.10) — Ryzen 3 / Win11
   ├── VMs de teste  (192.168.5.20-50)
   └── Dispositivos  (192.168.5.100+)
```

---

### 🧪 Ambientes Testados

| Tecnologia | Status | Notas |
|---|---|---|
| Ollama + Claude Code | ✅ Funcionando | qwen2.5-coder:7b recomendado |
| Docker Desktop | ✅ Testado | removido após testes |
| WSL2 (Ubuntu) | ✅ Testado | removido após testes |
| PacketFence (NAC) | 🔬 Em estudo | Debian 13 |
| Zabbix Agent | ✅ Testado | monitorando PC local |

---

## Documentação adicional

- [docs/ollama-setup.md](docs/ollama-setup.md) — guia completo de instalação e configuração do Ollama
- [docs/network-topology.md](docs/network-topology.md) — topologia completa da rede doméstica

---

## Autor

**Guilherme Sena** — Systems & Network Administrator  
Rio de Janeiro, RJ | [LinkedIn](https://linkedin.com/in/guilhermefelipe82) | [@GuilhermeSenaRJ](https://github.com/GuilhermeSenaRJ)
