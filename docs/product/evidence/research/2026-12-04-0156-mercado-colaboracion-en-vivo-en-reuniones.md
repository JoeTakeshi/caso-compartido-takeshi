---
source: secondary
method: web
date: 2026-12-04
question: ¿Cuánto cuestan por usuario Miro, Mural y FigJam frente a los USD 8 del salto a Max? ¿Zoom y Google integraron colaboración en vivo y eso movió sus planes superiores? ¿Qué explica en fuentes públicas la baja adopción de Whiteboard? ¿IT consolida herramientas de colaboración duplicadas?
opportunity: sesiones-de-trabajo-fuera-de-teams
---

# Research: el mercado de la colaboración en vivo durante las reuniones

Tres hallazgos cambian decisiones:

1. **La creencia de viabilidad depende de cómo se reparte el gasto.**
   - Medido por licencia de quien convoca, el gasto externo supera los USD 8: Miro Business cuesta USD 20 y Mural Business USD 17,99 (precio de lista, pago anual).
   - Medido por usuario de toda la cuenta, solo los iguala si entre el 40% y el 45% de la cuenta tiene asiento de Miro o Mural. Para el segmento, ese porcentaje es desconocido.
   - Miro y Mural cobran por miembro, y los visitantes editan gratis. Eso favorece que solo quien convoca tenga asiento. Por eso el argumento de consolidación cierra de forma natural con **Max solo para quienes convocan**: la idea comercial que estaba aparcada pasa a ser condición de viabilidad.
   - En el agregado de SaaS, el gasto lo controlan sobre todo las áreas de negocio, no IT.
2. **Ningún competidor muestra que la colaboración en vivo haya movido upgrades.**
   - Zoom, Google y Slack atribuyen en público sus upgrades y subidas de precio a la IA.
   - Zoom es el único que usa la pizarra como palanca para vender planes superiores y se presenta como alternativa para consolidar Miro, Mural y Lucid.
   - Google retiró Jamboard en 2024 y delegó la pizarra en socios.
   - Microsoft retiró las apps independientes de Whiteboard el 16-oct-2026.
3. **La arquitectura de Whiteboard explica parte de la brecha sin que falte capacidad.**
   - La pizarra vive en el OneDrive de quien la crea.
   - Los participantes externos pierden el acceso al terminar la reunión.
   - Loop está deshabilitado entre organizaciones distintas (tenants federados).
   - Miro, Mural, FigJam y Lucidspark ya funcionan *dentro* de la reunión de Teams como apps.
   - Esto suma una hipótesis rival a la creencia #2: los invitados externos. Y abre una pregunta para los datos propios: ¿qué mide exactamente el 38%?

> **Método.** Búsqueda web con cuatro agentes en paralelo, uno por pregunta, con 59 a 88 consultas cada uno. **Fecha de consulta de todas las fuentes: 2026-12-04.**
>
> Etiquetas:
> - `[verificado: URL]`: página leída.
> - `[verificado, extracto: URL]`: solo el fragmento que mostró el buscador, porque la página bloqueó el acceso.
> - `[conocimiento del modelo — verificar]`: sale de la memoria del modelo.
> - `[cálculo propio]`: aritmética sobre datos verificados.
>
> Límites:
> - G2, Capterra, Reddit y Vendr no se pudieron leer completos.
> - Casi todas las fuentes de gasto SaaS son empresas que venden gestión de SaaS y tienen interés en que el desperdicio parezca grande.
> - **Ninguna fuente cubre el segmento del caso** (tecnología, Business Premium, 100 o más licencias, 3 o más países).

> **Caso frente a mercado real.**
> - Business Max solo existe en el caso. Lo más parecido en el mercado real es el complemento **Teams Premium, a USD 10 por usuario al mes**.
> - En el mercado real, **Microsoft 365 Business Premium tiene un tope de 300 usuarios** `[verificado, extracto: https://www.microsoft.com/microsoft-365/business]`. Cuentas como las del segmento (169 licencias de promedio, algunas de más de 1.000) estarían en E3 o E5.
> - Los veredictos de este archivo usan los USD 8 del caso. Estas diferencias no los cambian, pero importan si las soluciones se contrastan con productos reales.

## Preguntas

1. ¿Cuánto cuestan por usuario al mes Miro, Mural y FigJam, y se paga por editor o por todos? (creencia #5)
2. ¿Zoom y Google integraron pizarra o edición en vivo en la reunión? ¿En qué plan? ¿Movió sus planes superiores? (#5, #4)
3. ¿Qué ofrece hoy Microsoft y qué dicen las fuentes públicas sobre por qué no se adopta Whiteboard: falta de capacidad, de descubrimiento, o el trabajo ya vive afuera? (#2)
4. ¿IT consolida herramientas de colaboración duplicadas? ¿Cuánto pesa el gasto fuera de su control? (#5)

---

## 1. Precios y modelo de licenciamiento

### Precios de lista (USD por usuario al mes)

| Herramienta | Plan | Pago anual (pago mensual) | Unidad de cobro | Qué pueden hacer gratis invitados y visitantes | Procedencia |
|---|---|---|---|---|---|
| Miro | Starter | 8 (≈10) | Miembro | Los visitantes editan tableros públicos sin iniciar sesión | `[verificado: https://miro.com/pricing/]`; precio mensual `[verificado: https://pricingsaas.com/companies/miro/diffs/2026W09]` |
| Miro | Business | 20 (25) | Miembro | Visitantes en tableros públicos; invitados ilimitados con capacidades limitadas | ídem |
| Miro | Enterprise | A medida, "desde 30 miembros" | Asiento; créditos de IA compartidos por la organización | Visitantes e invitados incluidos | `[verificado: https://miro.com/pricing/]` |
| Mural | Team+ | 9,99 (12) | Miembro | Visitantes ilimitados con permiso de edición | `[verificado: https://www.mural.co/pricing]` |
| Mural | Business | 17,99 (solo anual) | Miembro | Invitados ilimitados; no detalla qué pueden hacer los visitantes | ídem |
| Mural | Enterprise | Por cotización | Miembros activados por mes | Los invitados no consumen licencia | `[verificado: https://www.usagepricing.com/blueprint/activity/mural-2024-12-19-member-pricing-billing-migration]` |
| FigJam | Professional, asiento Collab | 3 (≈5) | Asiento Collab (incluye FigJam y Slides) | El asiento View es gratis (ver y comentar); las "open sessions" permiten editar sin cuenta durante 24 h | `[verificado: https://www.figma.com/pricing/]`, `[verificado: https://help.figma.com/hc/en-us/articles/4410786053911]`; precio mensual `[verificado, extracto: userjot.com / activepieces.com]` |
| FigJam | Organization / Enterprise, asiento Collab | 5 (solo anual) | Asiento Collab | ídem | `[verificado: https://www.figma.com/pricing/]` |
| Lucidspark | Individual / Team | 9 / 10; desde junio de 2026, "Team Bundle" a 15 | Usuario | desconocido | `[verificado: https://pricingsaas.com/companies/lucid]` |
| Lucidspark | Enterprise | desconocido | desconocido | desconocido | — |

Miro advierte que compartir un tablero privado de forma directa puede sumar a la persona invitada como miembro pagado `[verificado, extracto: help.miro.com]`.

### Referencia Microsoft (mercado real)

| Producto | Precio | Procedencia |
|---|---|---|
| Teams Premium (complemento) | USD 10 por usuario al mes, pago anual. Exige una licencia de Teams de pago | `[verificado, extracto: https://www.microsoft.com/en-us/microsoft-teams/premium]` |
| M365 Business Premium | USD 22 con Teams y 18,79 sin Teams. No cambió el 1-jul-2026. Tope de 300 usuarios | `[verificado: https://www.microsoft.com/en-us/licensing/news/2026-M365-Packaging-Pricing-Updates]` |
| M365 E3 / E5 | E3 pasó de 36 a 39 y E5 de 57 a 60, desde la renovación posterior al 1-jul-2026 | ídem |
| Whiteboard | Viene activado por defecto en los tenants de M365; Microsoft no publica un precio aparte | `[verificado: https://learn.microsoft.com/en-us/microsoft-365/whiteboard/manage-whiteboard-access-organizations]`; que no tenga costo extra `[conocimiento del modelo — verificar]` |
| Loop | Requiere licencia de OneDrive o SharePoint, sin precio aparte. Copilot en Loop requiere licencia de Copilot | `[verificado: https://learn.microsoft.com/en-us/microsoft-365/loop/loop-requirements]` |

### Cuánto se paga en contratos reales (benchmarks, no precios de lista)

- **Miro:**
  - Mediana de contrato anual entre USD 16.520 (497 compras) y 17.400 `[verificado, extracto: https://vendr.com/buyer-guides/miro]`.
  - Otra fuente da USD 17.325 (555 compras) y un ahorro negociado promedio del 15% `[verificado: https://costbench.com/software/design/miro/]`.
  - Spendhound da un promedio de USD 7.644 en pymes y 116.307 en enterprise, con una metodología poco clara `[verificado: https://www.spendhound.com/marketplace/miro-pricing]`.
  - Dos negociaciones sueltas citadas por Vendr: unos USD 18 y 23 por asiento al mes.
- **Mural:**
  - Mediana de USD 36.000 al año (25 a 38 compras), con un rango de 2.472 a 148.553 `[verificado, extracto: https://vendr.com/marketplace/mural]`.
  - Más de 500 usuarios: entre USD 12 y 16 por usuario al mes. Entre 25 y 100 usuarios: entre 16 y 18 `[verificado, extracto: https://vendr.com/buyer-guides/mural]`.
- **Figma:** mediana de USD 27.000 al año, sin un dato propio de FigJam `[verificado, extracto: https://www.vendr.com/marketplace/figma]`.
- **Miro como empresa:** unos USD 600M de ARR, más de 4M de usuarios de pago y más de 750 clientes que pagan más de USD 100k al año `[verificado: https://techcrunch.com/2026/09/10/bending-spoons-to-buy-collaboration-tools-maker-miro-for-1-36b-90-less-than-its-2022-valuation/]`.

### Cambios de precio o de modelo, 2024–2026

- **Lucid, tercer trimestre de 2024:** suben los planes Individual y Team. En junio de 2026 llegan los paquetes (Team Bundle a USD 15).
- **Mural, alrededor del 19-12-2024:** Enterprise pasa a cobrar por miembros activados cada mes. Los precios de lista no cambian entre 2024 y 2026 `[verificado: https://pricingsaas.com/companies/mural]`.
- **Figma, desde el 11-03-2025:** asientos Full, Dev y Collab, más el View gratuito. Collab cuesta lo mismo que el antiguo asiento de FigJam `[verificado, extracto: https://help.figma.com/hc/en-us/articles/27468498501527]`.
- **Figma, 18-03-2026:** límites de créditos de IA, con 500 al mes por asiento Collab `[verificado: https://www.figma.com/pricing-faq/]`.
- **Miro, febrero de 2026:** Business sube de USD 16 a 20 en pago anual (+25%) `[verificado: https://pricingsaas.com/companies/miro/diffs/2026W09]`.
- **Miro, 17-08-2026:** los planes Enterprise cambian de nombre a Collaborate y Accelerate, "sin cambios comerciales" `[verificado: https://miro.com/blog/enterprise-pricing-miro]`.
- **Miro, 10-09-2026:** Bending Spoons acuerda comprarla por USD 1.355M. La compra se cierra alrededor del 26-10-2026 `[verificado: https://thenextweb.com/news/bending-spoons-completes-miro-deal]`.

### Comparación con USD 8 por usuario al mes `[cálculo propio]`

- **Por asiento:**
  - Miro Business (20) cuesta 2,5 veces 8 y Mural Business (17,99) 2,25 veces.
  - Mural Team+ (9,99) queda apenas por encima y Miro Starter (8) iguala.
  - FigJam Collab (3 a 5) queda por debajo aunque toda la empresa tuviera asiento.
- **Por usuario de toda la cuenta:** gasto por usuario = % de la cuenta con asiento × precio del asiento. Para igualar USD 8 por usuario, la cobertura tiene que llegar a:
  - Miro Business: 40%. Con un 15% de cobertura, el gasto es USD 3.
  - Mural Business: 44,5%.
  - Mural Enterprise (12 a 16): entre 50% y 67%.
  - Miro con los precios negociados (≈18 a 23): entre 35% y 44%.
- **Las medianas de contrato no se pueden dividir por el tamaño de cuenta del caso.** Vienen de compradores de tamaño desconocido.
  - Ejemplos con 1.000 empleados: Miro sale a USD 1,44 por empleado al mes y Mural a 3. Con 500 empleados: 2,89 y 6.
  - El ejemplo de 1.000 no es la cuenta típica del segmento (169 licencias de promedio).
  - Aplicar la mediana de Mural a una cuenta de 169 implicaría que casi toda la cuenta tiene asiento, lo cual no es creíble.
  - El dato que importa es la **cobertura**, y es desconocida para el segmento.
- **Si solo quien convoca tiene asiento:** en una reunión de 6 personas en que el resto entra como visitante, Miro Business sale a USD 3,33 por asistente al mes. Comparado con lo que IT paga por cada persona que convoca, la licencia (20) supera los USD 8.
- **Promedio de Miro por usuario de pago:** USD 600M / 4M = USD 150 al año, unos 12,5 al mes. Mezcla todos los planes y descuentos, no es un precio.

**Qué prueba y qué no.** Prueba que el gasto existe y que, por asiento, supera los USD 8 (salvo en FigJam). No prueba qué porcentaje de una cuenta del segmento tiene asiento, ni quién lo paga.

---

## 2. Competidores de plataforma de reuniones: cómo empaquetan la colaboración en vivo

| Plataforma | Función | Plan(es) | USD por usuario al mes (anual) | ¿Viene en el plan base, en un plan superior o como complemento? | Procedencia |
|---|---|---|---|---|---|
| Zoom | Whiteboard Basic: 3 pizarras editables a la vez | Basic (gratis) y Pro | Pro 14,16 (16,99 mensual) | Plan base, con límite | `[verificado: https://zoom.us/pricing ; https://zoom.us/pricing/whiteboard]` |
| Zoom | Pizarras ilimitadas | Business en adelante, o como complemento | Business 18,33 (21,99). Complemento: 5,83 (7,00) según la página de precios; "desde 2,07" en una comparativa de abr-2025 (contradicción) | Plan superior o complemento | `[verificado: https://zoom.us/pricing/whiteboard ; https://library.zoom.com/zoom-workplace/zoom-whiteboard/zoom-whiteboard-licensing]` |
| Zoom | Canvas (antes Zoom Docs) y Notes | Todos los planes; la IA está limitada en el plan gratis | Incluido | Plan base | `[verificado: https://www.zoom.com/en/products/collaborative-docs/]` |
| Zoom | AI Companion; ZoomMate (reemplaza a Custom AI Companion desde el 1-jun-2026) | AI Companion en planes pagos; ZoomMate como complemento | ZoomMate desde 20 | Plan base de pago / complemento | `[verificado: https://www.zoom.com/en/compare/ ; https://nojitter.com/digital-workplace/how-zoommate-succeeds-zoom-s-custom-ai-companion]` |
| Google | Coeditar Docs, Sheets y Slides en Meet; compartir el enlace del archivo presentado (nov-2026) | Enlace: todo Workspace. Coedición: ediciones desconocidas | Starter 7, Standard 14, Plus 22 | Plan base | `[verificado: https://support.google.com/docs/answer/10540294 ; https://workspaceupdates.googleblog.com/2026/11/seamlessly-share-presented-file-links-with-viewers-in-Google-Meet.html]` |
| Google | Gemini "Take notes for me"; encuestas, Q&A, salas para grupos | Business Standard en adelante | desde 14 | Plan superior a Starter | `[verificado: https://support.google.com/a/answer/15071792 ; https://knowledge.workspace.google.com/admin/meet/compare-meet-features-across-google-workspace-editions]` |
| Google | Pizarra | No tiene pizarra propia: complementos de FigJam, Miro y Lucidspark dentro de Meet | Precio de cada proveedor | Externo | `[verificado: https://workspaceupdates.googleblog.com/2026/05/whiteboarding-add-ons-meet-hardware-android.html]` |
| Slack | Huddles grupales, canvas independientes, Lists, notas con IA | Pro en adelante | Pro 7,25; Business+ 15 | Planes pagos | `[verificado: https://slack.com/pricing]` |
| Webex | Whiteboard ilimitado | Desde el plan gratis | 0; Meet 12; Suite 22,50 | Plan base | `[verificado: https://pricing.webex.com/us/en/hybrid-work/meetings/all-features]` |

En Zoom, el complemento de pizarra (5,83) cuesta más que la diferencia entre Pro y Business (4,17). Con ese esquema, subir a Business sale más barato que comprar el complemento `[cálculo propio]`.

### Jamboard: cronología

- **28-09-2023:** Google anuncia el cierre y dice que se concentrará en la colaboración de Docs, Sheets y Slides, dejando la pizarra a sus socios.
- **01-10-2024:** la app pasa a solo lectura.
- **31-12-2024:** fin de vida de la app.
- **Hacia dónde derivó:** FigJam, Lucidspark y Miro, con importadores y complementos dentro de Meet. Desde el 15-05-2026 esos complementos también funcionan en el hardware de Meet con Android.
- Fuentes: `[verificado: https://workspaceupdates.googleblog.com/2023/09/the-next-phase-of-digital-whiteboarding-for-google-workspace.html ; https://support.google.com/jamboard/answer/14084927]`.

### Evidencia sobre upgrades

- **Zoom:**
  - **Único vínculo público entre colaboración y expansión.** En la llamada de resultados del Q3 FY27 (nov-2026), el CEO citó a Meeting Summaries y Canvas entre los factores que llevaron a una empresa estadounidense de tecnología a ampliar Zoom Workplace. La ampliación sumó USD 2M de ARR y abarcó reuniones, telefonía, salas y webinars. Es un solo caso, declarado por la empresa, y no aísla el efecto de Canvas `[verificado: https://www.webull.com/news/15979490931074048]`.
  - En el Q1 FY27, MongoDB pasó a Enterprise Plus por la IA (Custom AI Companion); la pizarra no aparece `[verificado: https://fool.com/earnings/call-transcripts/2026/05/21/zoom-zm-q1-2027-earnings-call-transcript/]`.
  - La CFO asocia el uso de My Notes, que son notas con IA y no pizarra, con un 50% menos de churn en el segmento online. Es una correlación.
  - El 10-K habla de upgrades solo de forma genérica `[verificado: https://www.boardroomalpha.com/sec/zm-10-k-2026-02-27-0001585521-26-000030]`.
- **Google:**
  - Atribuye la subida de precios de 2025 a Gemini.
  - En el Q4 2025, Workspace crece por más ingreso por asiento y más asientos, sin separar el efecto del precio y sin mencionar Meet `[verificado: https://s206.q4cdn.com/479360582/files/doc_events/2026/Feb/04/2025_Q4_Earnings_Transcript.pdf]`.
  - En el Q3 2026 no menciona Meet ni Docs `[verificado: https://singjupost.com/alphabet-googl-q3-2026-earnings-call-transcript/]`.
- **Slack:**
  - La subida de Business+ (de 12,50 a 15) se atribuye a la IA `[verificado: https://slack.com/blog/news/june-2025-pricing-and-packaging-announcement]`.
  - Salesforce dice que los upgrades a ediciones premium de Slack se triplicaron desde que lanzó Slackbot; huddles y canvas no aparecen `[verificado: https://s205.q4cdn.com/626266368/files/doc_financials/2027/q2/Salesforce-Q2-FY27-Earnings-Transcript.pdf]`.
- **Webex:** no se encontró evidencia.

**Hallazgo: no hay evidencia pública que atribuya upgrades de forma causal a la colaboración en vivo** (pizarra, coedición o votación). Lo que el mercado muestra como palanca de planes superiores en 2026 es la IA.

### Posicionamiento como "consolidador"

- **Zoom** es el único que se posiciona de forma explícita contra Miro, Mural y Lucid. Su página comparativa propone consolidar costos en una sola plataforma y dejar de pagar acceso de editor en Miro `[verificado: https://www.zoom.com/en/compare/zoom-whiteboard-vs-miro-mural-lucid/]`. En el Q3 FY27, el CEO describió la consolidación de proveedores como un factor de compra en cuentas grandes.
- **Google** hizo lo contrario: delegó la pizarra.
- **Webex** presenta Miro, Mural y su propia pizarra como opciones lado a lado.

**Qué prueba y qué no.**
- Prueba que la pizarra se puede usar como límite para empujar a un plan superior (Zoom) y que dos de los cuatro competidores la tratan como algo básico o la delegan.
- No prueba que la colaboración no venda: nadie publica qué funciones impulsan los upgrades.
- Que Google abandonara Jamboard es *consistente* con que la pizarra no le parecía una palanca diferencial. Es una inferencia, no un dato.

---

## 3. La oferta de Microsoft y la adopción de Whiteboard (alternativas y no-consumo)

Códigos de esta sección: **[Vn]** = página leída; **[Sn]** = extracto del buscador o página bloqueada (señal); **[CM]** = conocimiento del modelo, hay que verificarlo. Las URL están al final de la sección.

### Lo que ofrece Microsoft dentro de la reunión (estado en 2026)

| Capacidad | Qué hace | Licencia | Estado | Fuente |
|---|---|---|---|---|
| Whiteboard en la reunión | En escritorio está en Compartir → sección Whiteboard. Se guarda en el OneDrive de quien la crea y no entra en la grabación | Planes comerciales de M365 [CM] | GA. Las apps independientes se retiraron el 16-oct-2026 y las pizarras antiguas no migradas se borraron. Sigue disponible en Teams y en la web | V1–V4, V6–V8 |
| Anotación colaborativa | Anotar sobre la pantalla compartida y guardarla como pizarra | [CM] | Preview desde 2022; GA desconocido | S6, S7 |
| Loop / notas colaborativas | Componentes editables, guardados en el OneDrive de quien los crea | Cuentas de trabajo o escuela | Deshabilitados en la mayoría de entornos federados | V13, V14 |
| Facilitator | Notas con IA que todos editan, Q&A | Microsoft 365 Copilot | Ya no genera archivos Loop desde el 31-jul-2026. No funciona en reuniones externas | V12 |
| Intelligent recap | Notas y tareas con IA, capítulos | Teams Premium o Copilot | GA | V10, V11 |
| Teams Premium | Recap, traducción, marca de agua, cifrado de extremo a extremo | Complemento | Desde el 1-abr-2026, town halls y webinars pasaron a Teams Enterprise | V10, V11 |
| Live Share | SDK para que apps de terceros funcionen dentro de la reunión | — | GA [CM]; no funciona en Teams Rooms | S14 |

El blog de Teams del 11-ago-2026 presenta la reunión con Copilot, Facilitator, recap e Interpreter, **sin mencionar pizarra ni colaboración visual** [V15].

No se encontró ningún anuncio que integre Whiteboard en Loop o en Copilot Pages. Lo que sí aparece en el Message Center es una superficie que se achica:
- Retiro de las pizarras antiguas (MC1441775) [V6].
- Retiro de las apps independientes (MC1469557) [V7].
- Guardar en SharePoint las pizarras de canal (MC1253753), **cancelado en oct-2026** [V9].

### Apps de terceros dentro de Teams

| Integración | Qué permite en la reunión | ¿Requiere licencia del tercero? | Fuente |
|---|---|---|---|
| Miro | Abrir un tablero nuevo o existente y compartirlo en el stage (votación, temporizador). Adjuntar el tablero a la invitación. Pestañas | Sí; sirve también con el plan gratuito. El admin puede tener que habilitarla | V17 |
| Mural | Compartir en el stage, app personal, agente para M365 Copilot | Sí. Necesita habilitación del admin de Microsoft y del de Mural | S10 |
| FigJam | Pestaña en reuniones programadas; compartir en el stage desde escritorio | Sí (Starter o superior). Un FigJam sin cuenta se borra a las 24 h si nadie lo reclama | V19 |
| Lucidspark | Panel lateral y stage. Los demás deben iniciar sesión en Lucid | Sí | V20 |

En septiembre de 2021, Microsoft presentó Miro y Mural en el stage de las reuniones [V21]. Mural fue Partner of the Year 2022 en apps para Teams [S10]. Una alianza formal Microsoft–Miro: desconocida.

### Quejas sobre Whiteboard, por hipótesis

- **(a) Capacidad.**
  - 4 fuentes de reseñas (G2, Capterra) y 2 páginas comparativas de proveedores [S1, S2, V26, V27]. Ejemplo: pocas formas y plantillas, y falta de integración con Jira.
  - **Ojo:** G2 tiene 48 reseñas de Whiteboard frente a unas 13.000 de Miro.
- **(b) Descubrimiento.**
  - 5 hilos de foro (2020–2026) [S4, V22, V23].
  - En casi todos, la opción no aparece por la **política que configuró el admin**, no porque el usuario no encuentre el botón.
- **(c) Persistencia.**
  - 5 fuentes, casi todas documentación, no testimonios:
    - La pizarra vive en el OneDrive de quien la crea [V3, V25].
    - Los externos pierden el acceso al terminar la reunión [V4, V5].
    - Se canceló guardar en SharePoint [V9].
    - No entra en la grabación [V1].
  - No se encontraron testimonios del tipo "nuestro trabajo vive en Miro".
- **(d) Otras.**
  - Invitados externos: 5 fuentes [V1, V3, V5, V24, S12].
  - Rendimiento: 3 [S3, S2].
  - Ciclo de vida del almacenamiento: 3 [V25, V6, V3].
  - Móvil: 1 [S4].

### Invitados externos y reuniones entre organizaciones

- **Whiteboard:**
  - Los externos (invitados y federados) colaboran solo durante la reunión. No reciben el archivo ni pueden iniciar una pizarra.
  - Necesita que el admin active `AllowAnonymousMeetingParticipantsToAccessWhiteboards`; sin eso, no ven nada [V3].
  - Después de la reunión, los externos no tienen acceso [V5].
  - Una página de soporte dice que los externos "aún no" están soportados [V1], en contradicción con [V3].
- **Loop:** deshabilitado en la mayoría de entornos federados [V13].
- **Facilitator:** no funciona en reuniones externas [V12].
- **Apps de terceros:** los invitados pueden usar las apps que agregó alguien de la organización [V16], pero además necesitan cuenta del tercero [V17, V20]. Miro dice lo contrario: que los invitados no pueden usar apps [S13].

### Cómo se posicionan Miro y Mural frente a Microsoft

- **Miro** lanzó el "AI Innovation Workspace" (oct-2025) [S11]. Presenta a Whiteboard como básico y encerrado en el ecosistema de Microsoft, y a sí mismo como "AI-first", con más de 160 integraciones [V26].
- **Mural** sostiene que le gana a Whiteboard incluso dentro del ecosistema de Microsoft. Destaca su control sobre colaboradores externos y su método de facilitación [V27].

### Hacia qué hipótesis inclina la evidencia pública

- **(a) Capacidad:** las quejas son consistentes pero escasas. El relato de Microsoft para la reunión de 2026 es la IA, no el lienzo.
- **(b) Descubrimiento:** Whiteboard está un nivel adentro de la bandeja de compartir, pero los casos de "no aparece" se deben sobre todo a políticas del admin.
- **(c) Persistencia:** la apoya la arquitectura (OneDrive personal, sin SharePoint de equipo, externos sin acceso posterior) y el diseño de Miro y Mural para antes y después de la reunión. No hay testimonios directos.
- **(d) Invitados externos (nueva hipótesis rival):** Whiteboard, Loop y Facilitator tienen límites fuertes con externos. Podría explicar parte del 38% en reuniones con invitados de otras empresas, y también entre tenants de una misma multinacional. Esto último es una inferencia: no hay dato de cuántas cuentas del segmento operan más de un tenant.
- **Lo que no puede decir la evidencia pública:**
  - Cuánto del 38% corresponde a cada causa.
  - Si los tableros existían antes de la reunión.
  - Qué proporción de las reuniones tiene invitados externos.
  - Por qué la mitad de las aperturas de Whiteboard se cierra antes de 2 minutos.

**Fuentes de esta sección**
V1 https://support.microsoft.com/en-us/office/7a6e7218-e9dc-4ccc-89aa-b1a0bb9c31ee ·
V2 https://support.microsoft.com/topic/c6b40ba4-52ff-408d-868e-6fc6ebccc5dc ·
V3 https://learn.microsoft.com/en-us/microsoft-365/whiteboard/manage-sharing-organizations ·
V4 https://support.microsoft.com/en-US/whiteboard/continue-working-on-a-whiteboard-after-a-meeting ·
V5 https://support.microsoft.com/en-us/whiteboard/collaborate-with-external-participants-in-a-teams-meeting ·
V6 https://mc.merill.net/message/MC1441775 ·
V7 https://mc.merill.net/message/MC1469557 ·
V8 https://support.microsoft.com/en-us/whiteboard/retirement-standalone-microsoft-whiteboard-apps ·
V9 https://mc.merill.net/message/MC1253753 ·
V10 https://learn.microsoft.com/en-us/microsoftteams/teams-add-on-licensing/licensing-enhance-teams ·
V11 https://techcommunity.microsoft.com/blog/microsoftteamsblog/licensing-updates-extend-access-to-advanced-capabilities-in-microsoft-teams-and-/4488312 ·
V12 https://learn.microsoft.com/en-us/microsoftteams/facilitator-teams ·
V13 https://learn.microsoft.com/en-us/microsoftteams/loop-components-in-teams ·
V14 https://support.microsoft.com/office/loop-access-via-microsoft-365-subscriptions-92915461-4b14-49a4-9cd4-d1c259292afa ·
V15 https://techcommunity.microsoft.com/t5/microsoft-teams-blog/turn-meetings-into-momentum-with-microsoft-365-copilot/ba-p/4545675 ·
V16 https://learn.microsoft.com/en-us/microsoftteams/apps-external-users ·
V17 https://miro.com/marketplace/microsoft-teams/ ·
V19 https://help.figma.com/hc/en-us/articles/7405452518423 ·
V20 https://help.lucid.co/hc/en-us/articles/15997078015124 ·
V21 https://techcommunity.microsoft.com/t5/microsoft-teams-blog/beyond-sharing-your-screen-interactive-collaboration-with-apps/ba-p/2709595 ·
V22 https://techcommunity.microsoft.com/discussions/microsoftteams/whiteboard-not-available-in-meeting-share-tray/3815555 ·
V23 https://learn.microsoft.com/en-us/answers/questions/5777387/how-to-use-my-whiteboard ·
V24 https://techcommunity.microsoft.com/discussions/microsoftteams/guests-cant-share--create-whiteboard/3812702 ·
V25 https://techcommunity.microsoft.com/discussions/microsoft365apps/what-happens-with-whiteboards-after-employees-leave-the-company/2873286 ·
V26 https://miro.com/compare/miro-vs-microsoft-whiteboard ·
V27 https://mural.co/compare/mural-vs-microsoft-whiteboard ·
S1 https://g2.com/compare/microsoft-whiteboard-vs-miro ; https://g2.com/products/microsoft-whiteboard/reviews ·
S2 https://capterra.com/p/203470/Microsoft-Whiteboard/reviews/ ·
S3 https://techcommunity.microsoft.com/discussions/microsoft-365/whiteboard-works-extremely-slow/376269 ·
S4 https://techcommunity.microsoft.com/discussions/microsoftteams/whiteboard-option-is-not-showing-on-ms-teams/1598124 ·
S6 https://mc.merill.net/message/MC775345 ·
S7 https://techcommunity.microsoft.com/discussions/microsoftteamspublicpreview/now-in-public-preview-collaborative-annotation/3458032 ·
S10 https://mural.co/press-releases/msft-teams ; https://mural.co/microsoft ·
S11 https://miro.com/blog/ai-innovation-workspace-launch/ ·
S12 https://techcommunity.microsoft.com/discussions/microsoftteams/issues-with-meeting-notes-when-externals-in-group/4418569 ·
S13 https://help.miro.com/hc/articles/4411292563602 ·
S14 https://learn.microsoft.com/microsoftteams/platform/apps-in-teams-meetings/teams-live-share-overview

---

## 4. Consolidación de SaaS, shadow IT y dirección del mercado (tendencias)

### Datos

| Dato | Valor | Fuente (quién publica, año, muestra) | Procedencia |
|---|---|---|---|
| Quién controla el gasto SaaS | Las unidades de negocio controlan el 81%; IT gestiona directamente el 15% | Zylo SMI 2026 (vendedor de gestión de SaaS; 40M licencias) | `[verificado: https://zylo.com/news/2026-saas-management-index]` |
| Gasto con reembolso o tarjeta | 3,7% del gasto, pero 45% de las apps | Zylo 2026 | `[verificado: https://zylo.com/blog/top-expensed-saas-applications]` |
| Apps más reembolsadas | ChatGPT, Canva, Slack… **Miro, Zoom, Notion, Mural y Figma no están en el top 15** | Zylo 2026, por número de transacciones | ídem |
| Redundancia en colaboración | Promedio de 10 apps duplicadas de colaboración de equipo; sin desglose de pizarras | Zylo SMI 2024 | `[verificado: https://zylo.com/news/2024-saas-management-index]` |
| Uso de licencias | 54% de utilización | Zylo SMI 2026 | `[verificado: https://zylo.com/blog/saas-statistics]` |
| Inflación de precios SaaS | 16,4% anual en junio de 2026, el máximo registrado por Vertice; 14,3% en septiembre (preliminar) | Vertice (vendedor de compras de software) | `[verificado: https://www.vertice.one/blog/the-cost-of-software-crisis-how-inflation-is-affecting-saas-prices]` |
| Shadow IT por número de apps | 61,3% de las apps son shadow; Diseño, Productividad, Desarrollo y Ventas suman cerca del 70% | Torii 2026 (vendedor; muestra no publicada) | `[verificado: https://www.toriihq.com/reports/saas-benchmark-annual-report-2026]` |
| Empresas que consolidaron apps redundantes | 26% en 2026, frente a 33% en 2025 | BetterCloud 2026 (n=525, sin país ni tamaño) | `[verificado: https://www.bettercloud.com/monitor/saas-statistics/]` |
| Colaboración visual | Las organizaciones probaron varios proveedores y ahora buscan consolidar; las barreras son seguridad, costo e interoperabilidad. Gartner lo llama "mercado maduro" | Gartner Market Guide (oct-2025), citada por Lucid | `[verificado, extracto: https://www.gartner.com/en/documents/5588459]`, `[verificado: https://www.lucid.co/blog/takeaways-gartner-market-guide-for-visual-collaboration]` |

Los conteos de apps no son comparables entre fuentes porque cada una usa otro método (encuesta, gasto o detección).

### Casos de consolidación en colaboración visual

- **No se encontró ningún caso público que nombre un reemplazo de Miro o Mural por Microsoft.**
- Los casos que existen los publica un vendedor y van en otra dirección:
  - Reddit pasó a las pizarras de Confluence (Atlassian, feb-2025) `[verificado: https://www.atlassian.com/blog/confluence/the-hidden-cost-of-standalone-digital-whiteboards]`.
  - Workday y Lightspeed pasaron de Lucid a Miro `[verificado: https://miro.com/blog/how-miro-helps-organizations-consolidate-to-great/]`.
  - Lucid publica casos anónimos.
  - Ford consolidó en Teams 3 plataformas que no nombra, sin mencionar pizarras `[verificado: https://www.microsoft.com/en/customers/story/25715-ford-motor-company-microsoft-teams]`.
  - El TEI de Teams Premium (Forrester, encargado por Microsoft, 2023) cuantifica licencias de terceros evitadas en video, cifrado y webinars, no en pizarras `[verificado, extracto: https://tei.forrester.com/go/microsoft/teamspremium/]`.
- **En sentido contrario, las suites ceden el espacio:**
  - Google retiró Jamboard.
  - Microsoft achica Whiteboard.
  - Miro se presenta como complemento *dentro* de Teams (reuniones, canales, Copilot, Entra, Purview) `[verificado: https://miro.com/blog/miro-and-microsoft-ai-innovation/]`.

### Restricciones regulatorias

- **UE (caso AT.40721):**
  - Cronología:
    - Julio de 2020: denuncia de Slack.
    - Julio de 2023: se abre la investigación formal.
    - Abril de 2024: Microsoft separa Teams de sus suites en todo el mundo.
    - 12-09-2025: la Comisión hace vinculantes los compromisos, sin declarar infracción.
  - Qué exige:
    - **Microsoft no puede dar descuentos mayores en Teams, o en las suites que lo incluyen, que en las suites sin Teams.**
    - Tiene que abrir la interoperabilidad a sus rivales: que puedan integrarse de forma destacada en las apps de Microsoft.
    - Tiene que permitir la portabilidad de los mensajes de Teams.
  - Duración: 7 años, y 10 para interoperabilidad y portabilidad (aproximadamente hasta 2032 y 2035).
  - Alcance: aplica a compras en el EEE, aunque Microsoft alineó su oferta en todo el mundo.
  - `[verificado: https://app.1848.nl/document/item/579717 ; verificado, extracto: https://techcrunch.com/2024/04/01/microsoft-to-unbundle-office-and-teams-globally-following-years-long-criticism]`
- **EE. UU.:** la FTC investiga el empaquetado de Microsoft (Office, seguridad, IA, identidad). Teams no figura como foco `[verificado: https://www.cio.com/article/4132371/ftc-digs-deeper-into-microsofts-bundling-and-licensing-practices.html]`.

### Hacia dónde va el mercado de colaboración visual (dirección, sin TAM)

- **Miro:**
  - Bending Spoons la compró por unos USD 1.355M, unas 2,3 veces su ARR, frente a USD 17.500M de valoración en 2021–22. Según TechCrunch, Miro perdió terreno a medida que las empresas se movieron a suites `[verificado: https://techcrunch.com/2026/09/10/bending-spoons-to-buy-collaboration-tools-maker-miro-for-1-36b-90-less-than-its-2022-valuation/]`.
  - Bending Spoons tiene historial de recortar personal y subir precios después de comprar `[verificado: https://www.reworked.co/collaboration-productivity/bending-spoons-acquires-miro-for-136b/]`. Al 23-nov-2026 no se reportaban cambios en Miro.
- **Mural:** ARR estimado en unos USD 125M en 2024 (+9%), según un tercero `[verificado, extracto: https://sacra.com/research/mural]`.
- **Figma:**
  - Ingresos de 2025: USD 1.056M (+41%).
  - El 76% de sus clientes usa 2 productos o más.
  - FigJam no tiene cifras propias `[verificado: https://www.sec.gov/Archives/edgar/data/1579878/000162828025033742/figma-sx1.htm]`.
- **Dirección:** mercado maduro que se consolida. Las empresas independientes pierden valor y se venden, y la pizarra pasa a ser una función dentro de suites (Figma, Atlassian, Canva, Microsoft).

### Trabajo duplicado después de las reuniones (solo contexto)

- **Microsoft Work Trend Index (jun-2025):** no trae datos sobre el seguimiento de decisiones después de la reunión `[verificado: https://microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday]`.
- **Atlassian:** cerca del 25% del tiempo se va en buscar información `[verificado, extracto: https://www.atlassian.com/blog/state-of-teams-2025]`.
- **Asana:** 60% del tiempo en "trabajo sobre el trabajo" `[verificado, extracto: https://asana.com/resources/why-work-about-work-is-bad]`.
- Todas las fuentes venden herramientas de productividad, y ninguna mide el traspaso de decisiones a un archivo oficial.

**Qué prueba y qué no.**
- Prueba que hay presión de costos (inflación SaaS de 14–16%, licencias sin usar) y redundancia en colaboración, lo que da motivos para consolidar.
- No prueba que estas herramientas se paguen con tarjeta: ese canal es chico y las pizarras no están entre las más reembolsadas.
- No prueba que IT controle ese gasto.
- No prueba que IT cancele a favor de Microsoft: no hay casos públicos.
- La consolidación está perdiendo impulso (33% → 26%).

---

## Impacto en creencias

Fuente de las creencias: `docs/product/overview.md`. Este archivo **no anota** el overview. El mercado no verifica creencias sobre los usuarios; si alguna contradicción merece `weakened`, lo decide `/review-evidence` con este archivo como evidencia.

| Creencia (de overview.md) | Veredicto | Evidencia |
|---|---|---|
| **#5** [opportunity: sesiones-de-trabajo-fuera-de-teams] [viability], parte 1: *IT paga hoy herramientas externas de colaboración en vivo para quienes convocan (con contrato o sin él)* | **Apoya** que el gasto existe. **Contradice, en el agregado de SaaS**, que lo controle IT. **Contradice** que el canal "sin contrato" sea relevante. No hay dato del segmento | Miro tiene más de 4M usuarios de pago y más de 750 clientes que pagan más de USD 100k al año; medianas de contrato de USD 17k (Miro) y 36k (Mural) `[verificado]`. Las unidades de negocio controlan el 81% del gasto SaaS. El gasto con tarjeta es el 3,7%, y Miro, Mural y Figma no están entre las 15 apps más reembolsadas (Zylo 2026) `[verificado]`. Las 140 suscripciones fuera de contrato de la persona Ricardo son sintéticas, y el mercado no muestra ese patrón como típico |
| **#5**, parte 2: *…por un monto comparable o mayor a los USD 8 por usuario al mes* | **Veredicto partido (decisión del 2026-12-04: se registran las dos lecturas).** Por licencia de quien convoca: **apoya** (Miro 20, Mural 17,99), salvo FigJam (3 a 5). Por usuario de toda la cuenta: **contradice**, salvo que la cobertura llegue al 40–45%, un dato desconocido para el segmento. La creencia necesita elegir el denominador | Precios de lista `[verificado]`; umbrales de cobertura `[cálculo propio]`. Los visitantes editan gratis en Miro, Mural y FigJam, lo que favorece que solo quien convoca tenga asiento `[verificado]`. Lectura cruzada: la idea "Max solo para quienes convocan" es lo que hace comparables ambos gastos |
| **#5**, parte 3: *…y cancelaría ese gasto si la construcción en vivo ocurriera dentro de Teams* | **No dice nada** (señales mixtas) | No hay casos públicos de Miro o Mural reemplazados por Microsoft; los casos de consolidación van hacia Atlassian, Lucid o Miro. Las empresas que consolidaron bajaron del 33% al 26%. Gartner dice que los compradores buscan consolidar proveedores de colaboración visual. Zoom usa la consolidación como argumento de venta. La subida de Miro (+25% en feb-2026) y su compra por Bending Spoons pueden abrir una ventana en las renovaciones de 2027 (inferencia) |
| **#2** [product] [value]: *los equipos sacan la colaboración afuera porque las herramientas nativas no alcanzan; con mejores nativas, colaborarían dentro de Teams* | **No dice nada concluyente.** Suma una hipótesis rival: **los invitados externos y las reuniones entre organizaciones** | (a) Capacidad: quejas consistentes pero escasas (48 reseñas de Whiteboard en G2). (b) Descubrimiento: casi siempre es la política del admin. (c) Persistencia: la apoya la arquitectura, sin testimonios. (d) Externos: Whiteboard, Loop y Facilitator tienen límites documentados. Además, Miro, Mural, FigJam y Lucidspark ya funcionan *dentro* de la reunión de Teams, así que "colaborar dentro de Teams" ya ocurre con terceros `[verificado]` |
| **#4** [product] [viability]: *el upgrade es bajo porque IT no ve un retorno medible, no por el precio* | **No dice nada directo.** El contexto la tensiona | Ningún competidor atribuye upgrades a la colaboración; todos los atribuyen a la IA. Microsoft encargó un TEI de Teams Premium, consistente con que el retorno se usa como argumento de venta. Con una inflación SaaS del 14–16% y licencias usadas al 54%, el precio pesa más en 2026 `[verificado]` |
| **#3** [opportunity: sesiones-de-trabajo-fuera-de-teams] [value]: *al menos la mitad de quienes convocan construye fuera de Teams cada semana y dedica 30 minutos o más al traspaso* | **No dice nada** | El mercado no puede contar a tus usuarios. Los estudios de "trabajo sobre el trabajo" (Asana, Atlassian) son genéricos y de vendedores |
| **#1** [product] [value]: *quienes convocan prefieren Teams por su integración con Office* | **No dice nada** | Señal lateral: Miro y Mural invierten en funcionar *dentro* de Teams, lo que sugiere que la reunión vive ahí. No dice nada sobre la preferencia |
| **#6, #7** | No tocadas | — |

## Para `/explore-solutions`: restricciones y contexto de mercado

- **La IA es la palanca de upgrade que el mercado muestra en 2026.** No hay precedente público de que un lienzo, por sí solo, haya movido planes superiores.
- **Ya hay apps de terceros dentro de la reunión de Teams** (Miro, Mural, FigJam, Lucidspark). Una solución nativa compite con ellas *dentro* de Teams, no solo afuera.
- **Restricciones de Whiteboard que una solución tendría que resolver:** dónde vive el artefacto (OneDrive personal frente al equipo), acceso de externos antes, durante y después de la reunión, y funcionamiento entre tenants.
- **Compromisos con la UE (vinculantes hasta ~2032–2035):** Microsoft no puede dar descuentos mayores en las suites con Teams que en las suites sin Teams, y tiene que abrir la integración a sus rivales. Una estrategia comercial de "consolidar y desplazar a Miro" queda bajo esa vigilancia. Hay que validarlo con el área legal; esto no es asesoría legal.
- **Mercado real frente al caso:** Teams Premium cuesta USD 10 (más que los 8 de Max). Business Premium real tiene un tope de 300 usuarios.

## Qué sigue necesitando research primario

**Datos propios** (en la agenda del brief, para el 2026-12-18; van antes que la encuesta):
- Separar el 38% según quién comparte (convocante con licencia o invitado), como ya estaba previsto.
- Separar además las reuniones **con participantes externos o de otro tenant** de las internas. Es la nueva hipótesis rival.
- Confirmar si la telemetría cuenta como "enlace externo" el uso de las apps de Miro o Mural dentro de la reunión, o si ese uso queda afuera del 38%.
- Ver si las aperturas de Whiteboard que se cierran antes de 2 minutos son accidentales: duración, si se dibujó algo, si se abrió desde el botón de compartir.

**Encuesta** (`/design-survey`, a quienes convocan, para el 2027-01-15). Lo que se puede contar:
- Frecuencia de las sesiones fuera de Teams y minutos de traspaso (#3).
- Qué parte de esas sesiones tiene invitados externos (#2, hipótesis d).
- Si el tablero se creó para la reunión o ya existía (#2, hipótesis c).
- Quién paga el asiento propio de Miro, Mural o FigJam: IT, el área, tarjeta, o nadie porque entra como visitante (#5, parte 1).

**Entrevistas** (`/design-interview`, para el 2027-01-29). Lo que solo se puede explicar:
- **A quienes convocan:** por qué salen de Teams, qué pasó cuando probaron Whiteboard, qué vive en el tablero antes y después de la reunión (#2).
- **A IT, perfil Ricardo:**
  - Quién es dueño del presupuesto de Miro y Mural.
  - Qué porcentaje de la cuenta tiene asiento: es el denominador de #5.
  - Si cancelaría ese gasto.
  - Si llevaría al comité un Max solo para quienes convocan.
  - Si hoy pesa más el precio o la falta de retorno medible (#4).
- El porcentaje de la cuenta con asiento también se podría *contar* con una encuesta corta a IT del segmento, si las entrevistas muestran que es la variable decisiva.

## Desconocido (consolidado)

- Qué porcentaje de los empleados tiene asiento de Miro, Mural o FigJam en empresas de tecnología grandes.
- Quién paga ese gasto en el segmento.
- Mediana negociada por asiento de Miro Enterprise y FigJam Enterprise.
- Precios de Lucidspark Enterprise y reglas para sus invitados.
- Métricas de uso o MAU de Whiteboard.
- Cualquier métrica de upgrade atribuida a pizarra, coedición o votación en vivo, en cualquier competidor.
- Casos públicos de Miro o Mural reemplazados por Microsoft.
- Alcance geográfico de los compromisos de interoperabilidad con la UE, y si cubren funciones de pizarra.
- Si un invitado sin cuenta de Miro puede editar un tablero compartido en el stage de Teams.
- Si Bending Spoons cambiará los precios de Miro.
