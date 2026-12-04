---
created: 2026-12-04 01:07
status: framed
segment: Team Leads y mandos medios que convocan sesiones de trabajo de más de 5 personas en cuentas Business Premium del sector tecnología (100 o más licencias, operación en 3 o más países, facturación mayor a USD 100M)
personas: carolina-rios-benavides, wilfredo-paucar-ramos, ricardo-salamanca-ortega, valentina-ortiz-lagos
---

# Oportunidad: Quienes convocan construyen fuera de Teams durante las sesiones de trabajo

En las cuentas Business Premium de tecnología, cuando un equipo distribuido tiene que construir algo junto durante la reunión, quien convoca saca el trabajo a Miro, Mural o FigJam (38% de las reuniones de más de 5 personas) y después pasa a mano lo decidido al archivo oficial. Es el momento porque este segmento ya hace más upgrade que el promedio, la dirección lo mide por upgrade a Max y CollabCon es en unos 5 meses.

Así llegó: "Mejorar significativamente la colaboración y la interacción en tiempo real durante las reuniones y sesiones de trabajo, a través de herramientas colaborativas integradas". Es un resultado ("mejorar la colaboración") con una solución adentro ("herramientas colaborativas integradas"); la solución quedó aparcada entre las ideas candidatas.

## Segmento y personas

- **Carolina Ríos Benavides** (primary): **lo sufre**. Construye en Miro o Google Sheets y pasa los acuerdos a mano al Excel oficial, cerca de 1 h por reunión.
- **Wilfredo Paucar Ramos** (secondary): no lo sufre. Su fricción es seguir la reunión desde el celular, no construir en ella.
- **Ricardo Salamanca Ortega** (tertiary): no lo sufre, pero **responde la creencia de viabilidad**. Decide el upgrade (~USD 365k al año) y encontró 140 suscripciones de Miro, Notion y Zoom fuera de contrato.
- **Valentina Ortiz Lagos** (negative): fuera del alcance. Es invitada sin licencia y comparte enlaces externos; la parte del 38% que venga de invitados como ella no cuenta como evidencia.
- **Persona faltante:** un Team Lead con su equipo repartido en 3 o más países. Ninguna persona declara la condición "equipos distribuidos" del segmento, y solo Ricardo declara plan Business Premium.

Los participantes del grupo entran como contexto, no como segmento: van a donde va quien convoca.

## Señales

| Señal | Provenance | Fuente |
|---|---|---|
| "Colaboración durante reuniones" fue la 3.ª categoría del portal de feedback: 4.700 solicitudes del segmento en 12 meses | real | docs/product/evidence/data/brief-caso-segmento-tecnologia.md §2 |
| El 22% de los comentarios negativos post-reunión menciona la colaboración en vivo ("para hacer algo juntos terminamos en otra herramienta", "pierdo tiempo pasando lo que decidimos a un documento después") | survey (n no informado) | docs/product/evidence/data/brief-caso-segmento-tecnologia.md §2 |
| En el 38% de las reuniones de más de 5 personas se comparte un enlace a Miro, Mural o FigJam; mientras dura, cae la actividad en Teams | real (la caída no tiene magnitud) | docs/product/evidence/data/brief-caso-segmento-tecnologia.md §2 |
| Whiteboard se abre en el 6% de las reuniones; la mitad se cierra antes de 2 minutos (≈3% de uso sostenido, frente al 38% de pizarras externas) | real | docs/product/evidence/data/brief-caso-segmento-tecnologia.md §2 |
| "Colaboración" aparece en las conversaciones de renovación sobre Max | unverified (sin registro ni conteo) | docs/product/evidence/data/brief-caso-segmento-tecnologia.md §2 |
| Construye en Miro o Sheets y dedica ~1 h por reunión a pasar los acuerdos | synthetic | docs/product/personas/carolina-rios-benavides.md |
| 140 suscripciones externas fuera de contrato; el negocio no adopta Whiteboard | synthetic | docs/product/personas/ricardo-salamanca-ortega.md |

### Verificación (2026-12-04)

Las señales del segmento fueron declaradas reales por el usuario. Se revisó la fuente y la coherencia, sin acceso a los datos crudos: no es una nueva medición.

- **Cuadran entre sí:** 2,1M licencias / 12.400 cuentas ≈ 169 licencias por cuenta, coherente con el piso de 100. El 3,1% de upgrade equivale a unas 384 cuentas en 12 meses. Las 4.700 solicitudes son unas 0,38 por cuenta.
- **Son coherentes con el total del overview:** el segmento está por encima del promedio en todo. Quejas de colaboración 22% frente a 19%, Whiteboard 6% frente a 5%, upgrade 3,1% frente a 2,4%.
- **Un número no es comparable con el total:** el 38% del segmento cuenta solo enlaces a pizarras (Miro, Mural, FigJam); el 29% del overview cuenta cualquier enlace externo. El 38% es un subconjunto, así que el segmento sale de Teams al menos en el 38% de las reuniones, pero la diferencia no se lee como "9 puntos más".
- **Señal derivada:** en este segmento, las pizarras externas se usan unas 12 veces más que la nativa (38% frente a ≈3%).
- **Lo que la fuente no permite verificar:** el n de la encuesta; qué parte del 38% comparten invitados; cuánto cae la actividad en Teams; si 4.700 son solicitudes o cuentas distintas; el registro de Ventas, que no existe.

## Resultado de negocio

- **Principal:** la tasa de upgrade de Premium a Max en el segmento. La línea base es el 3,1% de las cuentas en los últimos 12 meses. El techo teórico es de unos USD 200M al año (2,1M licencias × USD 8 × 12); es un techo, no un pronóstico.
- **Secundarios** (los mira la dirección para este segmento): la retención en la renovación (no hay dato del segmento; 94% en el total) y los ingresos por licencia (suben si sube el upgrade).

## Restricciones

- Presupuesto máximo de USD 5M.
- CollabCon dentro de unos 5 meses (cerca de mayo de 2027; la fecha exacta está por confirmar). Fija *cuándo* se muestra algo, no *qué*.
- Límites para cualquier solución: facilidad de uso, accesibilidad, compatibilidad con Microsoft 365, privacidad y seguridad corporativas, tiempo real e impacto mínimo en el rendimiento de la reunión.

## Creencias

Todas viven en `docs/product/overview.md`, el único registro de creencias. Este brief no lleva una lista propia.

- Referencia a la **#2** [product] [value], que es la causa: las herramientas nativas no alcanzan. Las señales abren una hipótesis rival: Whiteboard existe pero no se encuentra, o el trabajo ya vive en Miro.
- Referencia a la **#4** [product] [viability]: el upgrade es bajo por falta de un retorno medible.
- [opportunity: sesiones-de-trabajo-fuera-de-teams] [value] En las cuentas Business Premium de tecnología, al menos la mitad de quienes convocan sesiones de trabajo de más de 5 personas construye fuera de Teams (Miro, Mural, FigJam o un documento externo) al menos una vez por semana y después dedica 30 minutos o más a pasar a mano lo decidido al archivo oficial. Si es menos frecuente o no hay traspaso, el problema no tiene la intensidad para actuar.
- [opportunity: sesiones-de-trabajo-fuera-de-teams] [viability] IT de esas cuentas paga hoy herramientas externas de colaboración en vivo para quienes convocan (con contrato o sin él) por un monto comparable o mayor a los USD 8 por usuario al mes del salto a Max, y cancelaría ese gasto si la construcción en vivo ocurriera dentro de Teams. Si ese gasto es marginal o IT no lo considera sustituible, resolver el problema no mueve el upgrade.

## Agenda de investigación

| Creencia | Instrumento | Decisión que desbloquea | Para cuándo |
|---|---|---|---|
| [value] de esta oportunidad | Datos propios: separar el 38% según quién comparte (convocante con licencia o invitado) y por frecuencia por convocante; pedir el n de la encuesta post-reunión | Si los invitados explican buena parte del 38%, se reencuadra el segmento antes de gastar en una encuesta | 2026-12-18 |
| [viability] de esta oportunidad | `/research-market`: costo por usuario de Miro, Mural y FigJam en empresas de tecnología; si Zoom o Google integraron colaboración en vivo y si eso movió sus planes superiores | Si el gasto externo es comparable a USD 8 por usuario al mes, se sostiene el argumento de consolidación ante IT | 2026-12-18 |
| [value] de esta oportunidad | `/design-survey` a quienes convocan en el segmento: frecuencia de sesiones fuera de Teams y minutos de traspaso, con bloque de opt-in | Seguir o no hacia `/explore-solutions` | 2027-01-15 |
| #2 (causa) | `/design-interview` con quienes convocan, reclutados del opt-in y prefiriendo a quienes contradicen la creencia: por qué salen, si el tablero se creó para la reunión o ya existía, qué pasó con Whiteboard | Qué mecanismo tienen que atacar las soluciones: capacidad nativa insuficiente, descubrimiento, o trabajo que ya vive afuera | 2027-01-29 |
| [viability] de esta oportunidad | `/design-interview` con responsables de IT del segmento (perfil Ricardo) | Si IT cancelaría el gasto externo y llevaría Max al comité, aunque sea solo para quienes convocan | 2027-01-29 |

Con `/explore-solutions` hacia el 2027-02-05 quedan unos 3 meses de construcción antes de CollabCon.

## Ideas candidatas (sin evaluar)

Aparcadas mientras se enmarcaba el problema. Son el punto de partida de `/explore-solutions`, no una lista corta.

- Herramientas colaborativas integradas en la reunión (así llegó la oportunidad)
- Editar un documento entre varios durante la llamada (portal de feedback)
- Votar o priorizar en vivo (portal de feedback)
- Hacer una sesión de trabajo sin salir de Teams (portal de feedback)
- Una pizarra más fácil de encontrar (encuestas post-reunión)
- Pasar automáticamente lo decidido al archivo oficial (encuestas post-reunión)
- Licenciamiento mixto: Max solo para quienes convocan (Ricardo); es una idea comercial, no de producto
