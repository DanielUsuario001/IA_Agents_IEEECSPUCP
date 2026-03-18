# 🔐 Configuración de Variables de Entorno

Este documento explica cómo configurar las variables de entorno para cada módulo del proyecto.

## ⚠️ IMPORTANTE

**NUNCA** comitees archivos `.env` con valores reales al repositorio. Estos archivos contienen credenciales sensibles.

Siempre usa:
- `.env` para desarrollo local (NO subir a git)
- `.env.example` como referencia pública (subir a git)

## 📋 Estructura General

Cada módulo tiene su propio archivo `.env.example` que debes copiar y personalizar:

```bash
# Copiar el archivo de ejemplo
cp .env.example .env

# Rellenar con tus credenciales reales
nano .env  # o tu editor favorito
```

## 📦 AI_Agent_Basic

**Propósito:** Bot de Telegram con LLM básico.

### Setup

```bash
cd AI_Agent_Basic
cp .env.example .env
```

### Variables Requeridas

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `TELEGRAM_TOKEN` | Token del bot de Telegram | Obtener de [@BotFather](https://t.me/BotFather) |
| `LLM_API_KEY` | API Key de tu proveedor LLM | Obtener del dashboard de tu proveedor |
| `LLM_BASE_URL` | Endpoint de la API (OpenAI-compatible) | `https://api.openai.com/v1` |
| `LLM_MODEL` | Nombre del modelo | `gpt-4o-mini`, `llama-3.1-70b-versatile` |
| `MAX_HISTORY` | Mensajes a recordar (opcional) | `10` (por defecto) |

### Proveedores Soportados

- **OpenAI**: `https://api.openai.com/v1`
- **Groq**: `https://api.groq.com/openai/v1`
- **OpenRouter**: `https://openrouter.ai/api/v1`
- **NVIDIA**: `https://integrate.api.nvidia.com/v1`

## 📦 AI_Agent_Intermediate

**Propósito:** Bot de Telegram con RAG (Retrieval-Augmented Generation) y base de datos vectorial.

### Setup

```bash
cd AI_Agent_Intermediate
cp .env.example .env
```

### Variables Requeridas

| Variable | Descripción |
|----------|-------------|
| `TELEGRAM_TOKEN` | Token del bot de Telegram |
| `LLM_API_KEY` | API Key del proveedor LLM |
| `LLM_BASE_URL` | Endpoint de la API |
| `LLM_MODEL` | Modelo a usar |
| `OPENAI_API_KEY` | API Key de OpenAI (para embeddings) |
| `SUPABASE_URL` | URL del proyecto Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Service Role Key de Supabase ⚠️ |
| `MAX_HISTORY` | Mensajes a recordar |

### ⚠️ Notas Importantes

- **SUPABASE_SERVICE_ROLE_KEY**: Usar la rol key para poder insertar documentos. Nunca usar la anonymous key.
- Obtener credenciales en: https://supabase.com

## 📦 web_AI_Basic

**Propósito:** Aplicación web Next.js que se conecta a un LLM.

### Setup

```bash
cd web_AI_Basic
cp .env.example .env.local  # Nota: Next.js busca .env.local
```

### Variables Requeridas

| Variable | Descripción |
|----------|-------------|
| `VITE_LLM_API_KEY` | API Key del proveedor LLM |
| `VITE_LLM_BASE_URL` | Endpoint de la API |
| `VITE_LLM_MODEL` | Modelo a usar |
| `PORT` | Puerto del servidor (opcional, por defecto 3000) |

**Nota:** Los nombres tienen prefijo `VITE_` porque Next.js expo variables del navegador con este prefijo.

## 🔑 Cómo Obtener Credenciales

### Telegram
1. Abre [@BotFather](https://t.me/BotFather) en Telegram
2. Envía `/newbot` y sigue las instrucciones
3. Copia el token proporcionado

### LLM APIs

**OpenAI:**
- Web: https://platform.openai.com/api-keys
- Copiar la API Key

**NVIDIA NeMo:**
- Web: https://integrate.api.nvidia.com
- Solicitar acceso API
- Copiar la API Key

**Groq:**
- Web: https://console.groq.com/keys
- Crear nueva API Key

### Supabase
- Web: https://supabase.com
- Crear proyecto
- Obtener `SUPABASE_URL` desde Settings > API
- Obtener `SUPABASE_SERVICE_ROLE_KEY` desde Settings > API (bajo "Service role key")

## ✅ Verificar la Configuración

Para verificar que las variables de entorno están cargadas correctamente:

```bash
# Python
python -c "import os; from dotenv import load_dotenv; load_dotenv(); print(os.getenv('TELEGRAM_TOKEN', 'NOT SET'))"

# Node.js / JavaScript
node -e "require('dotenv').config(); console.log(process.env.VITE_LLM_API_KEY || 'NOT SET')"
```

## 🚨 Seguridad

**Checklist:**

- [ ] Nunca comitear `.env` con valores reales
- [ ] Usar `.env.example` para documentar qué variables son necesarias
- [ ] Regenerar tokens si son expuestos accidentalmente
- [ ] Usar Service Role Keys de Supabase en backends solo
- [ ] Rotar API Keys regularmente

## 📚 Referencias

- [dotenv Documentation](https://github.com/motdotla/dotenv)
- [Telegram Bot API](https://core.telegram.org/bots)
- [OpenAI API Documentation](https://openai.com/docs)
- [Supabase Vector Documentation](https://supabase.com/docs/guides/ai/vector-columns)
