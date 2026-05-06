# 🔱 First Minute Sniper v5 — Pump.fun

Sniper bot for newly launched tokens on **Pump.fun** (Solana). Detects whale buys in the first seconds of a token's life, scores each opportunity using multiple signals, and executes entries automatically. Includes built-in paper trading — no API key required to run in simulation mode.

---

## ¿Qué hace?

Conecta vía WebSocket a **PumpPortal** y monitorea cada token nuevo desde el momento de su creación. Cuando detecta una compra whale dentro de la ventana de tiempo configurada, calcula un **score de 0 a 100** combinando múltiples señales. Si el score supera el umbral mínimo, ejecuta el snipe.

---

## Sistema de scoring

Cada oportunidad se puntúa en tiempo real combinando:

| Signal | Descripción |
|--------|-------------|
| ⏱️ Edad del token | Tokens ≤ 3s suman 35 pts. A mayor edad, menos puntos. |
| 🐋 Tamaño de la whale | Rango óptimo: 0.8x–3x del mínimo configurado |
| 🔥 Actividad reciente | Cantidad de trades en los últimos 3 segundos |
| 📈 Buy ratio | Proporción compras/ventas en los últimos 10 trades |
| 💰 Market cap | Rango saludable: 0.1–5 SOL |
| 🛡️ Saturación | Penalización si hay demasiados snipes recientes |

---

## Gestión de posiciones

- **Take Profit** configurable con cierre automático
- **Stop Loss** fijo en entrada
- **Break Even** automático al llegar a % de ganancia configurable
- **Trailing Stop** activable desde % de ganancia con distancia configurable
- **Timeout** máximo por posición (cierre forzado)
- **Cooldown** entre snipes para evitar sobreexposición

---

## Parámetros configurables

| Parámetro | Default | Descripción |
|-----------|---------|-------------|
| SOL / Trade | configurable | Tamaño de cada entrada |
| Min Score | 80 | Score mínimo para ejecutar (60–95) |
| Whale Min | configurable | Compra mínima en SOL para activar evaluación |
| Max Age | configurable | Edad máxima del token en segundos |
| Cooldown | 8s | Tiempo mínimo entre snipes distintos |
| Max Positions | configurable | Posiciones simultáneas máximas |
| Stop Loss | configurable | % de pérdida para cerrar |
| Take Profit | configurable | % de ganancia para cerrar |
| Break Even At | configurable | % de ganancia para mover SL a entrada |
| Trailing Activate | configurable | % de ganancia para activar trailing |
| Trailing Distance | configurable | % de distancia del trailing stop |
| Max Hold | configurable | Tiempo máximo de posición abierta (seg) |
| Priority Fee | configurable | Fee de prioridad para ejecución rápida |

---

## Cómo usar

1. Abrí `sniper_v5.html` en Chrome
2. Sin API key → opera en **modo PAPER** automáticamente
3. Con API key de PumpPortal → opera en **modo LIVE** con transacciones reales
4. Configurá los parámetros y presioná **CONECTAR**

No requiere instalación, servidor ni dependencias. Archivo HTML autocontenido.

---

## Disclaimer

Este software es para uso educativo y experimental. El sniping de tokens en lanzamiento implica riesgo extremo de pérdida total. Usalo bajo tu propia responsabilidad.
