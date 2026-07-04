# Arquitectura del Ecommerce Autopilot

Se apoya en la plataforma de tienda existente y le conecta motores de IA por encima. No
reinventa la tienda: la potencia.

## Las piezas

1. **Tienda**: Shopify, WooCommerce o TikTok Shop como base.
2. **Datos**: catalogo, pedidos y clientes, accesibles por API.
3. **Motores de IA**: producto, ads, recuperacion y soporte.
4. **Orquestacion**: automatizaciones que conectan eventos (carrito, pedido) con acciones.
5. **Analitica**: metricas unificadas (con margen por producto) para decidir con datos.

## Los motores

| Motor | Que hace |
|-------|----------|
| Producto | Investiga y valida productos ganadores con datos |
| Ads | Crea/optimiza campanas y genera decenas de creativos |
| Recuperacion | Rescata carritos y reactiva clientes |
| Soporte | Resuelve tickets 24/7 y escala solo lo complejo |
| Operaciones | Proveedores, envios y contabilidad (margen por producto) |

## Stack recomendado

| Pieza | Opcion recomendada | Alternativas |
|-------|--------------------|--------------|
| Tienda | Shopify | WooCommerce, TikTok Shop |
| Ads | Meta Advantage+ (ASC) | Google Shopping, TikTok Ads |
| Soporte | Agente LLM con RAG del catalogo | Helpdesk con IA integrada |
| Recuperacion | Email + WhatsApp + retargeting | Solo email para empezar |
| Datos/analitica | Panel unificado propio | Analitica nativa de la tienda |

## Orden de construccion
Empezar por la palanca mas rapida (recuperacion de carrito), luego producto, ads y
soporte. Demostrar valor en dias antes de montar todo el sistema.

## Principio
APIs oficiales de cada plataforma. Nada de trucos que puedan tumbar la tienda o la
cuenta de anuncios. La infraestructura separa un experimento de un negocio.
