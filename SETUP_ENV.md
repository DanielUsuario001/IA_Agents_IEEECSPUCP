# 🔒 Setup Guide - Variables de Entorno

## Quick Start

Después de clonar el repositorio, cada módulo necesita su propio `.env`:

### AI_Agent_Basic
```bash
cd AI_Agent_Basic
cp .env.example .env
# Editar .env y agregar:
# - TELEGRAM_TOKEN
# - LLM_API_KEY
# - LLM_BASE_URL
# - LLM_MODEL
```

### AI_Agent_Intermediate  
```bash
cd AI_Agent_Intermediate
cp .env.example .env
# Además de lo anterior, agregar:
# - OPENAI_API_KEY
# - SUPABASE_URL
# - SUPABASE_SERVICE_ROLE_KEY
```

### web_AI_Basic
```bash
cd web_AI_Basic
cp .env.example .env.local
# Agregar variables VITE_*
```

## ⚠️ Verificación de Seguridad

Este repositorio ha sido configurado para:

✅ **No subir datos sensibles:**
- `.env` archivos ignorados en `.gitignore`
- Conversaciones reales eliminadas/ejemplificadas
- URLs reales reemplazadas con placeholders

✅ **Archivos seguros a subir:**
- `.env.example` - Referencia de variables
- `.env.*.example` - Ejemplos por entorno
- `example_conversation.json` - Conversación de ejemplo

## 📖 Documentación

- [`ENVIRONMENT.md`](./ENVIRONMENT.md) - Guía completa de configuración
- Cada módulo tiene `config/system_prompt.txt` con instrucciones del sistema
- Documentos adicionales en carpetas `docs/` de cada módulo

## 🔑 Credenciales Necesarias

Antes de ejecutar, obtén:

1. **Telegram Token** → [@BotFather](https://t.me/BotFather)
2. **LLM API Key** → Tu proveedor (OpenAI, NVIDIA, Groq, etc.)
3. **Supabase** (solo Intermediate) → https://supabase.com
4. **OpenAI Key** (solo Intermediate) → https://platform.openai.com

## 💡 Consejos

- Revisa `ENVIRONMENT.md` para detalles completos
- Mantén `.env` fuera del control de versiones
- Regenera tokens si los expones accidentalmente
- Usa `.env.example` como referencia siempre
