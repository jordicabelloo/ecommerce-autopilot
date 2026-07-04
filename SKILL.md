---
name: ecommerce-autopilot
description: Usar cuando el usuario quiere construir un sistema de automatizacion de ecommerce con IA: product research, gestion de anuncios (Meta Advantage+), recuperacion de carrito y atencion al cliente 24/7. Dispara con "ecommerce autopilot", "automatizar mi tienda", "product research con IA", "Meta Advantage+", "recuperacion de carrito", "soporte de ecommerce con IA", "Shopify automation", "dropshipping automatizado".
---

# Ecommerce Autopilot (tienda en piloto automatico con IA)

## Overview

Esta skill le da a Claude el contexto para construir un ecommerce en piloto automatico:
un conjunto de motores de IA (producto, ads, recuperacion de carrito y soporte) que
operan cada departamento de forma coordinada sobre una tienda existente. La IA ejecuta
lo repetitivo e intensivo en datos; el dueno decide la estrategia.

## When to Use

- El usuario quiere automatizar su ecommerce (Shopify, WooCommerce, TikTok Shop) con IA.
- El usuario habla de "product research", "Meta ads/Advantage+", "recuperacion de carrito", "soporte 24/7", "dropshipping automatizado".
- El usuario quiere escalar una tienda sin vivir dentro del negocio.

## Prerequisites

- Una tienda (Shopify recomendado; tambien WooCommerce, TikTok Shop) con acceso por API a catalogo, pedidos y clientes.
- Cuenta de Meta Ads y, para soporte, un LLM con RAG del catalogo y las politicas.
- Herramientas de email/WhatsApp para la recuperacion de carrito.
- Un panel de metricas con margen por producto.

## Build Workflow

Construir por motores. Empezar por la palanca de rentabilidad mas rapida: la recuperacion de carrito.

### 1. Motor de recuperacion de carrito (empezar aqui)
- El abandono de carrito ronda el 70-78% (movil ~80%): es gente que ya queria comprar.
- Montar la secuencia (1h, 24h, 48-72h) por email + WhatsApp + retargeting. El 47% abandona por costes extra: resolver la objecion concreta. Ver `references/ads-and-recovery.md`.

### 2. Motor de product research
- Convertir el research en un proceso: recoger senales, filtrar por criterios (margen, wow, angulo, competencia), analizar con IA y validar con tests baratos. Ver `references/product-research.md`.

### 3. Motor de ads (Meta Advantage+)
- Aprovechar Advantage+ Shopping (ASC): la IA de Meta automatiza creatividad, audiencia y presupuesto. Alimentar la maquina con muchos y buenos creativos. Ver `references/ads-and-recovery.md`.

### 4. Agente de soporte 24/7
- Montar un agente con RAG del catalogo y las politicas, conectado a los pedidos reales (API) para responder "donde esta mi pedido". Escalar lo complejo. Ver `references/support-agent.md`.

### 5. Operaciones y metricas
- Automatizar proveedores/logistica y medir margen por producto (tras ads y devoluciones). Vigilar ROAS, AOV, CAC, LTV. Ver `references/metrics-and-ops.md`.

## Architecture (resumen)

```
Tienda (Shopify / Woo / TikTok Shop)  <- base y datos por API
  + Motor de producto (research y validacion)
  + Motor de ads (Meta Advantage+ + creativos)
  + Motor de recuperacion (carrito + reactivacion)
  + Agente de soporte (RAG catalogo/politicas + pedidos)
  + Operaciones y analitica (margen por producto)
```

## Guardrails

- Medir el margen por producto DESPUES de ads y devoluciones, no antes: un best-seller con margen negativo tras ads es una trampa.
- No escalar presupuesto hasta confirmar que la unidad economica cierra (LTV > CAC con margen).
- El agente de soporte nunca promete plazos/condiciones fuera de la politica ni autoriza reembolsos fuera de las reglas sin una persona.
- APIs oficiales de cada plataforma: nada de trucos que tumben la tienda o la cuenta de anuncios.

## Resources

- `references/architecture.md` -- Base de tienda y los motores.
- `references/product-research.md` -- Criterios de producto ganador y validacion.
- `references/ads-and-recovery.md` -- Meta Advantage+, creativos y recuperacion de carrito.
- `references/support-agent.md` -- Agente de soporte con RAG y acceso a pedidos.
- `references/metrics-and-ops.md` -- ROAS/AOV/CAC/LTV/margen y operaciones.

## Key Principles

1. Automatiza la ejecucion, no la estrategia. La IA hace el trabajo de diez personas; el dueno decide.
2. La recuperacion de carrito y el AOV son las palancas de rentabilidad mas rapidas: exprimen el trafico que ya tienes.
3. La creatividad es el nuevo targeting: con Advantage+ optimizando, gana quien alimenta la maquina con mas y mejores creativos.
4. O mides bien (margen real, LTV vs CAC) o escalas perdidas creyendo que ganas.
