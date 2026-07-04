# Agente de soporte 24/7

El soporte mal llevado destruye margen (chargebacks, resenas negativas, horas
perdidas). Bien llevado, fideliza y hasta vende: es el ultimo punto de venta.

## Que resuelve
- Donde esta mi pedido, cambios de direccion y seguimiento.
- Dudas de producto, tallas, compatibilidad y recomendaciones.
- Devoluciones y cambios segun la politica.
- Objeciones previas a la compra que, resueltas, cierran la venta.

## Montarlo bien: RAG + acceso a pedidos

- **RAG del catalogo y las politicas**: el agente NO inventa plazos ni condiciones, las
  consulta. Conectar catalogo, politicas de envio/devolucion y FAQs, y responder citando
  la fuente real. Si algo no esta, escala.
- **Conectar con pedidos**: para responder "donde esta mi pedido" de verdad, consultar
  el estado real via la API de la tienda y del transportista. Sin esa conexion, solo da
  respuestas genericas que frustran.

## Escalado inteligente
El agente resuelve lo repetitivo (la gran mayoria) y escala a una persona solo los casos
complejos o sensibles, con todo el contexto.

## Guardrails
- Nunca prometer plazos o condiciones fuera de la politica.
- Nunca autorizar reembolsos fuera de las reglas sin una persona.
- Escalar quejas serias y casos de fraude o chargeback.
- Ser transparente si el cliente pregunta si habla con una IA.

## Idea clave
Un agente de soporte sin acceso a pedidos reales y sin politicas conectadas genera mas
problemas de los que resuelve. Conocimiento conectado, siempre.
