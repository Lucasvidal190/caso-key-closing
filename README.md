*Español · [English](README.en.md)*

# Caso: Key Closing

**En siete días, el agente puso el precio en 116 de los 163 presupuestos de un comercio de materiales.** Los otros 47 quedaron para que los cotizara un vendedor.

Key Closing es un CRM con agentes de IA que atienden a los clientes de una empresa por WhatsApp, Instagram y la web. Lo creé, lo desarrollé y hoy lo usan empresas reales.

**[key-closing.com](https://key-closing.com)** · El código es privado. Aquí cuento cómo funciona.

**[Entrar a la plataforma](https://empresa.key-closing.com/login?modo=clave&usuario=agente)** · usuario **agente** · contraseña **agente**

Es Key Closing, el producto real, con una agencia de viajes inventada. Puedes recorrer las conversaciones, los contactos y las métricas.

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

## Así trabaja con un cliente real

FS Materiales vende materiales de construcción en La Plata, Argentina. Su agente se llama Ramiro. Estas capturas son de su cuenta y se publican con su autorización; los datos de las personas están ocultos.

**1. El cliente manda una imagen con su lista y el agente la lee.**

![Imagen con la lista de materiales y lo que leyó el agente](docs/lista-del-cliente.png)

**2. El agente busca los precios y responde con el presupuesto.** El cuadro y los totales los arma el código, no el modelo.

![Presupuesto de cinco productos enviado por WhatsApp](docs/presupuesto.png)

**3. El equipo ve qué pasa con cada consulta.**

![Indicadores: 661 conversaciones, 163 presupuestos y 22 ventas](docs/indicadores.png)

![Evolución por día y embudo de conversión](docs/rendimiento.png)

<details>
<summary>Más métricas: anuncios, materiales y horarios</summary>

**Qué anuncio trae presupuestos, no solo mensajes**

![Conversaciones y presupuestos por anuncio](docs/anuncios.png)

**Qué materiales se piden más**

![Materiales más pedidos](docs/materiales.png)

**Cuándo escriben los clientes**

![Conversaciones por horario](docs/horarios.png)

</details>

*Datos del panel del 22 de diciembre de 2026, período «7 días». Es un solo cliente y una semana: muestran cómo se usa el producto, no un promedio. Las ventas las cierra el equipo de FS y no se le pueden atribuir solo al agente.*

## Decisiones que volvería a tomar

**La IA conversa y el código hace las cuentas.** Un total equivocado cuesta más que una respuesta lenta. Lo muestro en [agente-que-cotiza](https://github.com/Lucasvidal190/agente-que-cotiza).

**Siempre se puede pasar a una persona.** El agente deriva cuando el cliente lo pide o cuando no tiene una respuesta segura.

**Probar conversaciones, no solo funciones.** Un cambio en las instrucciones puede arreglar un caso y romper otro. Lo muestro en [evaluador-de-agentes](https://github.com/Lucasvidal190/evaluador-de-agentes).

## Qué aprendí

- La mayoría de las mejoras salieron de leer conversaciones reales, no de cambiar de modelo.
- Una pregunta por mensaje funciona mejor que un formulario disfrazado de charla.
- Si falta un dato, decirlo es mejor que completar con algo probable.

Lo desarrollé con Claude Code: yo defino el problema, reviso lo que propone y lo pruebo antes de publicar.
