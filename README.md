<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-Skill-blueviolet?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PHBhdGggZD0iTTEyIDJMNiA3djEwbDYgNSA2LTV2LTEweiIvPjwvc3ZnPg==" alt="Claude Code Skill">
  <img src="https://img.shields.io/badge/-Ecommerce-FF6B35?style=for-the-badge" alt="Ecommerce">
  <img src="https://img.shields.io/badge/Por-PRYXIS-2ea44f?style=for-the-badge" alt="Por PRYXIS">
  <img src="https://img.shields.io/badge/Licencia-MIT-blue?style=for-the-badge" alt="Licencia MIT">
</p>

<h1 align="center">ecommerce-autopilot</h1>

<p align="center">
  <strong>Tu tienda en piloto automatico con IA.</strong><br>
  Skill de Claude Code para automatizar product research, ads, carrito y soporte.
</p>

<p align="center">
  <a href="#el-problema">El problema</a> &bull;
  <a href="#que-construye">Que construye</a> &bull;
  <a href="#instalacion">Instalacion</a> &bull;
  <a href="#uso">Uso</a> &bull;
  <a href="#que-incluye">Que incluye</a>
</p>

---

## El problema

Escalar un ecommerce es operar cinco departamentos a la vez: producto, ads, soporte, logistica y contabilidad. Cuando lo haces todo tu, el research se queda corto, las campanas queman margen y los tickets se acumulan.

**ecommerce-autopilot** le da a tu Claude Code el contexto para construir los motores de IA que operan cada departamento mientras tu decides la estrategia.

---

## Que construye

Dile tu contexto y Claude Code construye el sistema entero:

```
       LO QUE LE DICES                     LO QUE CONSTRUYE
  ┌───────────────────────┐       ┌────────────────────────────────┐
  │                       │       │                                │
  │  Tu tienda            │       │ 1. RECUPERAR CARRITO           │
  │  Tu catalogo          │       │    Secuencia + retargeting     │
  │  Tu cuenta de ads     │       │                                │
  │  Tus politicas        │       │ 2. PRODUCT RESEARCH            │
  │                       │       │    Criterios + validacion      │
  └───────────────────────┘       │                                │
                                  │ 3. ADS (ADVANTAGE+)            │
                             ──>  │    Creativos a escala          │
                                  │                                │
                                  │ 4. SOPORTE 24/7                │
                                  │    RAG + pedidos reales        │
                                  │                                │
                                  │ 5. METRICAS + OPS              │
                                  │    Margen por producto         │
                                  │    LTV vs CAC                  │
                                  │                                │
                                  └────────────────────────────────┘
```

---

## Instalacion

Clona el repo dentro de tu carpeta de skills de Claude Code:

```bash
git clone https://github.com/jordicabelloo/ecommerce-autopilot \
  ~/.claude/skills/ecommerce-autopilot
```

A partir de ahi, Claude Code carga la skill cuando le pidas automatizar una tienda (o menciones "product research", "Meta Advantage+", "recuperacion de carrito", "soporte ecommerce").

---

## Uso

Pidele a Claude algo como:

> Ayudame a montar la recuperacion de carrito y el soporte 24/7 con IA para mi Shopify.

Seguira el workflow de construccion paso a paso (empezando por la palanca mas rentable) y consultara las referencias para el detalle tecnico.

---

## Que incluye

| Archivo | Que aporta |
|---------|-----------|
| `SKILL.md` | Definicion de la skill y workflow de construccion |
| `references/architecture.md` | Base de tienda y los motores |
| `references/product-research.md` | Producto ganador y validacion |
| `references/ads-and-recovery.md` | Meta Advantage+ y recuperacion de carrito |
| `references/support-agent.md` | Agente de soporte con RAG y pedidos |
| `references/metrics-and-ops.md` | ROAS/AOV/CAC/LTV/margen y operaciones |

---

<p align="center">
  Hecho por <a href="https://pryxis.es"><strong>PRYXIS</strong></a> &bull; Licencia MIT
</p>
