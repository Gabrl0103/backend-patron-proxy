# 🛡️ AI Proxy Platform — Backend

Proyecto Spring Boot que implementa el **Patrón Proxy** para controlar el acceso a un servicio de generación de texto con IA simulado.

## 🏗️ Arquitectura — Patrón Proxy

```
POST /api/ai/generate
        │
        ▼
RateLimitProxyService   ← Proxy 1: verifica N req/min por plan
        │
        ▼
QuotaProxyService       ← Proxy 2: verifica cuota mensual de tokens
        │
        ▼
MockAIGenerationService ← Servicio Real: genera texto (simula 1200ms)
```

Todos implementan la interfaz `AIGenerationService`, cumpliendo el contrato del patrón.

## 📋 Planes

| Plan       | Req/min    | Tokens/mes  |
|------------|-----------|-------------|
| FREE       | 10        | 50,000      |
| PRO        | 60        | 500,000     |
| ENTERPRISE | Ilimitado | Ilimitado   |

## 🚀 Endpoints

| Método | Ruta                  | Descripción                        |
|--------|-----------------------|------------------------------------|
| POST   | `/api/ai/generate`    | Genera texto (pasa por proxy chain)|
| GET    | `/api/ai/estimate`    | Estima tokens de un prompt         |
| GET    | `/api/quota/status`   | Estado de cuota del usuario        |
| GET    | `/api/quota/history`  | Historial de uso últimos 7 días    |
| POST   | `/api/quota/upgrade`  | Actualizar plan (FREE→PRO)         |

## ⚙️ Variables de Entorno

```env
PORT=8080
ALLOWED_ORIGINS=https://tu-frontend.vercel.app
```

## 🖥️ Ejecución local

```bash
./mvnw spring-boot:run
```

## 🚂 Despliegue en Railway

1. Subir repositorio a GitHub
2. En Railway: **New Project → Deploy from GitHub Repo**
3. Agregar variable `ALLOWED_ORIGINS` con la URL del frontend en Vercel
4. Railway detecta automáticamente Spring Boot y construye con Maven
