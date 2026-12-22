# Caso: Key Closing

Un CRM con agentes de IA que atienden a los clientes de una empresa por WhatsApp, Instagram y la web. Lo creé, lo desarrollé y hoy lo usan clientes que pagan por él.

*Case study of a production AI agent platform I built. The code is private; this page explains the decisions.*

**[key-closing.com](https://key-closing.com)** · El código es privado. Aquí cuento cómo está pensado, sin datos de clientes.

## El problema

En muchas empresas chicas, las consultas llegan de noche o todas juntas. Cuando alguien contesta, el cliente ya compró en otro lado.

## Qué construí

- Agentes que responden, consultan el catálogo, preparan presupuestos y agendan reuniones.
- Una bandeja donde el equipo ve cada conversación y puede tomarla.
- Métricas para saber qué falta cotizar y a quién hacerle seguimiento.

```mermaid
flowchart LR
  A[WhatsApp, Instagram y web] --> B[Recepción del mensaje]
  B --> C[Agente de IA]
  C <--> D[Información de la empresa]
  C <--> E[Presupuestos y agenda]
  C --> F[Respuesta al cliente]
  C -->|si hace falta| G[Persona del equipo]
```

**Tecnologías:** TypeScript, React, Next.js, PostgreSQL, Supabase, Vercel y modelos de Anthropic, OpenAI y Google.

## Un resultado

En los primeros ocho días con un comercio de materiales, el agente atendió el **81 % de las conversaciones**: 679 de 835. Es un solo cliente y un período corto, así que no lo presento como un promedio.

## Decisiones que volvería a tomar

**La IA conversa y el código hace las cuentas.** Un total equivocado cuesta más que una respuesta lenta. Lo muestro en [agente-que-cotiza](https://github.com/Lucasvidal190/agente-que-cotiza).

**Siempre se puede pasar a una persona.** El agente deriva cuando el cliente lo pide o cuando no tiene una respuesta segura.

**Probar conversaciones, no solo funciones.** Un cambio en las instrucciones puede arreglar un caso y romper otro. Lo muestro en [evaluador-de-agentes](https://github.com/Lucasvidal190/evaluador-de-agentes).

## Qué aprendí

- La mayoría de las mejoras salieron de leer conversaciones reales, no de cambiar de modelo.
- Una pregunta por mensaje funciona mejor que un formulario disfrazado de charla.
- Si falta un dato, decirlo es mejor que completar con algo probable.

Lo desarrollé con Claude Code: yo defino el problema, reviso lo que propone y lo pruebo antes de publicar.
