# Hextrike 🔥

> **Plataforma de ciberseguridad ofensiva con inteligencia artificial.**
>
> 152 herramientas de seguridad integradas en un único servidor MCP (Model Context Protocol),
> listo para que agentes de IA ejecuten evaluaciones de seguridad de forma autónoma.

Hextrike nace del [trabajo original de Muhammad Osama (@0x4m4) con **hexstrike-ai**](https://github.com/0x4m4/hexstrike-ai), y lo extiende con capas profesionales de autenticación, control de acceso, orquestación con IA local, y un sistema completo de análisis y auditoría.

---

## ¿Qué hace Hextrike?

Imagina tener **152 herramientas de seguridad** (nmap, nuclei, sqlmap, hydra, ghidra, y decenas más) todas accesibles desde un solo servidor, al que se conectan agentes de IA mediante el protocolo **MCP (Model Context Protocol)**.

Un agente como Claude, GPT, o un modelo local con Ollama puede:

1. **Descubrir** vectores de ataque en un objetivo
2. **Ejecutar** la herramienta adecuada para cada fase (reconocimiento, escaneo, explotación)
3. **Analizar** resultados y decidir el siguiente paso
4. **Documentar** hallazgos y recomendaciones

Sin intervención humana en cada paso.

---

## Capacidades clave

### 🧠 Motor de decisión inteligente
- Analiza el tipo de objetivo y selecciona la herramienta con mayor efectividad
- 11 tipos de error con estrategias de fallback automáticas
- Cachea resultados para evitar escaneos redundantes

### 🔐 Seguridad profesional
- **API Key obligatoria** en todas las rutas
- **JWT** opcional con access tokens (15 min) y refresh tokens (7 días)
- **Fail-closed**: por defecto, cualquier ruta sin autenticación devuelve 401
- **Rate limiting**: 100 peticiones/minuto por IP
- Rutas públicas marcables explícitamente

### ⚡ 152 herramientas integradas

| Categoría | Ejemplos | Cantidad |
|-----------|----------|----------|
| Network Recon | nmap, rustscan, masscan, amass, subfinder | 25+ |
| Web App Security | gobuster, ffuf, nuclei, sqlmap, nikto, dalfox | 40+ |
| Auth & Passwords | hydra, john, hashcat, crackmapexec | 12+ |
| Binary/RE | gdb, radare2, ghidra, binwalk, pwntools | 25+ |
| Cloud/Containers | prowler, trivy, kube-hunter, checkov | 20+ |
| CTF/Forensics | volatility3, steghide, exiftool, autopsy | 20+ |
| Bug Bounty/OSINT | sherlock, recon-ng, shodan, trufflehog | 20+ |
| AI/Intelligence | CVE monitor, exploit generator, attack chain | 6+ |

### 🔄 Integración MCP nativa
- 15 stubs de herramientas críticas listos para integración MCP completa
- Comunicación vía stdio o HTTP
- Ideal para agentes con herramientas (Claude, GPT, LLM locales)

---

## Arquitectura de alto nivel

```
┌──────────────┐    MCP Protocol     ┌────────────────────┐     subprocess     ┌────────────────┐
│   AI Agent   │ ◄──────────────────► │  Hextrike Server   │──────────────────► │  152 Security  │
│  (Claude,    │    (stdio/HTTP)     │  Flask API Server  │                   │   Tools        │
│   GPT, etc)  │                     │  17K+ líneas       │                   │   (nmap,       │
└──────────────┘                     │  152 rutas HTTP    │                   │    nuclei...)  │
                                     └─────────┬──────────┘                   └────────────────┘
                                               │
                                     ┌─────────▼──────────┐
                                     │  Capas de seguridad │
                                     │  ─────────────────  │
                                     │  • API Key check    │
                                     │  • JWT opcional     │
                                     │  • Rate limiter     │
                                     │  • Fail-closed      │
                                     └────────────────────┘
```

### Flujo de una operación típica

1. El agente de IA recibe una instrucción (ej: _"audita la seguridad de example.com"_)
2. Hextrike analiza el objetivo y determina la mejor estrategia
3. Ejecuta la herramienta adecuada (nmap para descubrimiento de puertos, nuclei para vulnerabilidades, etc.)
4. Captura stdout/stderr en tiempo real y retorna resultados estructurados
5. El motor de decisión evalúa los resultados y sugiere el siguiente paso
6. El agente de IA iterra hasta completar el objetivo o agotar las opciones

---

## ¿Qué lo hace diferente?

| Aspecto | Hexstrike original | Hextrike |
|---------|-------------------|----------|
| Autenticación | API Key básica | API Key + JWT + fail-closed |
| Control de acceso | No | Rate limiting + rutas públicas explícitas |
| Orquestación IA | No nativa | MCP nativo + stubs preparados |
| Análisis de seguridad | No | Auditoría completa + blueprint de replicación |
| Tests | No | Tests unitarios de autenticación, rate limiting, fail-closed |
| Documentación | README básico | Documentación de arquitectura, blueprint, informes |
| Estrategia de errores | Simple | 11 tipos de error con fallbacks inteligentes |

---

## Estado del proyecto

| Dimensión | Puntuación | Estado |
|-----------|------------|--------|
| Cobertura de herramientas | 9/10 | 152 herramientas integradas y funcionales |
| Motor de decisión | 8/10 | Selección inteligente + recuperación de errores |
| Integración MCP | 7/10 | Nativa, con stubs preparados |
| Arquitectura | 5/10 | Monolito de 17K líneas pendiente de refactor |
| Seguridad | 6/10 | Auth implementada, `execute_command()` sin restricciones |
| Tests | 4/10 | 6 tests, insuficientes para el tamaño del código |
| Documentación | 7/10 | Auditoría, blueprint, análisis detallados |

### Áreas de mejora identificadas

- **Refactor del monolito**: dividir `hexstrike_server.py` en módulos por categoría de herramientas
- **Sandboxing**: aislar `execute_command()` para evitar ejecución arbitraria
- **Tests**: aumentar cobertura significativamente
- **MCP completo**: migrar los 15 stubs a implementaciones full
- **Frontend**: interfaz web para monitoreo y operación manual

---

## Stack tecnológico

- **Backend**: Python 3.10+, Flask
- **Autenticación**: PyJWT, API Key (hash-based)
- **Rate Limiting**: Flask-Limiter (Redis-ready)
- **Testing**: pytest, pytest-flask
- **MCP**: Model Context Protocol (stdio/HTTP)
- **Orquestación**: Ollama (IA local), compatible con cualquier API de chat

---

## Reconocimiento

Este proyecto se construye sobre el trabajo de [**Muhammad Osama (@0x4m4)**](https://github.com/0x4m4) y su repositorio [`hexstrike-ai`](https://github.com/0x4m4/hexstrike-ai), que integra 152 herramientas de seguridad en un servidor MCP. Hextrike extiende esa base con capas de seguridad, orquestación y análisis.

---

## Sobre este repositorio

Este repositorio es la **carta de presentación pública** del proyecto.

> ⚠️ El código fuente completo reside en un repositorio privado.  
> Este README documenta la arquitectura, capacidades y estado del proyecto
> para quien quiera conocerlo sin acceso al código.

Si formas parte del equipo o necesitas acceso al código, contacta al mantenedor del proyecto.

---

**Hecho con ❤️ y mucha nmap.**
