<div align="center">

[English](README.md) · [Português](README.pt.md) · **🌐 Español**

<img src="assets/banner-es.svg" alt="Agentes en Muse AI — Matheus Mello" width="100%">

*Skills de agente que diseñé y ejecuto en producción con Muse: playbooks reutilizables que convierten flujos recurrentes y propensos a error en automatizaciones con gates y auditables — el agente prepara todo, y yo mantengo el control de cada paso consecuente.*

<a href="https://www.linkedin.com/in/matheusmello00/"><img src="https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:m.mello00@outlook.com"><img src="https://img.shields.io/badge/Email-Hola-6D1A36?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>
<a href="https://wa.me/351920102358"><img src="https://img.shields.io/badge/WhatsApp-Chat-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>

<img src="https://img.shields.io/github/stars/matheusmello00/Agents-in-muse-ai?label=Stars&style=flat-square&color=6B7B3A" alt="Stars">

</div>

---

## 🧭 Empieza por la automatización que necesitas

Estas skills alimentan automatizaciones reales en mi día a día: construcción de red profesional en LinkedIn, candidaturas a vacantes con CV adaptados y monitoreo de precios para compras. Nacieron de fallos reales — enlaces de perfil inválidos, un mensaje enviado con texto inventado, una "oferta" que no era comprable — y cada una codifica la corrección como regla permanente.

| Skill | Qué hace | App |
| --- | --- | --- |
| [`gated_network_outreach`](skills/gated_network_outreach/SKILL.md) | Outreach recurrente en red profesional con enlaces verificados, vista previa antes del envío y autorizaciones permanentes de lote | LinkedIn |
| [`linkedin_network_growth`](skills/linkedin_network_growth/SKILL.md) | Haz crecer tu red en LinkedIn: barridos de aceptaciones con clasificación basada en evidencia, vista previa obligatoria, revalidación al enviar | LinkedIn |
| [`job_application_tailored_cv`](skills/job_application_tailored_cv/SKILL.md) | Candidaturas por correo: evaluación reclutador+ATS, adaptación honesta del CV, dos gates de aprobación antes del envío | Correo |
| [`price_stock_buyability_gate`](skills/price_stock_buyability_gate/SKILL.md) | Gate de verificación de precio/stock: comprable, alcance de stock, variante exacta y total real antes de llamar algo oferta | Muse |

Cada carpeta de skill contiene un `SKILL.md` (el playbook que sigue el agente) y un `skill.yaml` (metadatos: nombre, título, descripción, categoría).

## 🧱 Principios de diseño

Toda skill de este repositorio sigue los mismos principios:

1. **Gates humanos en acciones consecuentes.** Nada se envía, se postula ni se compra sin mi aprobación registrada del contenido exacto.
2. **Un registro es la máquina de estados.** Cada persona, candidatura o producto tiene un estado explícito, movido solo cuando la acción definitoria realmente ocurrió, con evidencia y timestamp.
3. **Verificar, después persistir.** Un hecho comprobado pero no guardado cuenta como no verificado. Las URLs finales, precios y clasificaciones se guardan con su fuente y hora de verificación.
4. **Ejecución literal.** Las plantillas aprobadas se envían carácter por carácter, solo con las sustituciones que el script nombra. Los casos ambiguos se señalan, nunca se deciden en silencio.
5. **Parar limpio.** Límites de plataforma, avisos o bloqueos de inicio de sesión detienen la ejecución de inmediato y producen un informe parcial exacto — nunca un rodeo.
6. **Enviar una vez, confirmar visiblemente.** Los resultados inciertos se reconcilian contra la conversación/registro antes de cualquier reenvío, para que nadie reciba un duplicado.

## 🛠️ Las skills en detalle

### 1. Gated Network Outreach

Ejecuta barridos recurrentes de outreach en redes profesionales (LinkedIn) sin enviar nunca el mensaje equivocado a la persona equivocada.

**Flujo**

1. **Verificar y guardar cada enlace** — abrir el perfil, confirmar nombre/rol mostrados, copiar la URL final de la barra de direcciones tras las redirecciones, reabrirla para confirmar a la misma persona y guardarla con fuente y timestamp. Los hrefs de resultados de búsqueda sin abrir y los slugs adivinados nunca se usan.
2. **Registro como máquina de estados** — una fila por persona (`candidate → verified → awaiting approval → approved → sent / blocked`). La ausencia de un marcador de enviado nunca significa "enviable".
3. **Vista previa antes del envío** — los barridos programados verifican, componen los mensajes exactos desde el script aprobado e informan ejemplos para aprobación. Los lotes de invitaciones pueden ejecutarse bajo una *autorización permanente registrada* que nombra criterios, tamaño del lote y política de nota.
4. **Enviar exactamente una vez** — comparar contra el script carácter por carácter, contar pendientes antes/después, parar de inmediato ante cualquier límite de la plataforma e informar enviados / en espera / bloqueados por separado.

```mermaid
flowchart TD
    A[Encontrar candidato] --> B[Abrir perfil y verificar nombre + rol]
    B --> C[Copiar URL final, reabrir para confirmar]
    C --> D[Guardar en el registro con evidencia]
    D --> E{¿La autorización permanente de lote cubre a esta persona?}
    E -->|Sí, lote de invitaciones| F[Enviar invitación durante la visita de verificación]
    E -->|No, envío de mensaje| G[Componer mensaje literal, añadir a la lista de espera de aprobación]
    G --> H[Vista previa con ejemplos]
    H --> I{¿Aprobación registrada?}
    I -->|Sí| J[Revalidar y enviar una vez]
    I -->|No| K[Dejar intacto para la próxima ejecución]
    F --> L[Actualizar registro + informar conteos]
    J --> L
```

### 2. LinkedIn Network Growth — Aceptaciones y Agradecimientos

Haz crecer tu red en LinkedIn de forma controlada, para cualquier mercado o región objetivo: detecta quién aceptó una invitación, clasifícalo desde su perfil abierto y envía el mensaje de agradecimiento aprobado — solo tras una vista previa obligatoria. Tú defines la audiencia (reclutadores, pares de tu campo, consultorías, personas en tu ciudad objetivo); la skill impone los gates.

**Flujo**

1. **Verificar aceptaciones** — confirmar conexiones de 1er grado contra el registro; abrir cada perfil nuevo y guardar URL final, titular, rol, empresa y hora de verificación. Las personas fuera del registro se señalan, nunca reciben mensajes automáticamente.
2. **Clasificar solo desde el perfil abierto** — Reclutador (rol claro de reclutamiento), Par (producto/agilidad/entrega) o Ambiguo (dirección de consultoría, RR. HH. poco claro, nombres compuestos). Sin perfil abierto no hay clasificación ni idioma asignado.
3. **Vista previa obligatoria** — componer cada mensaje carácter por carácter desde el script aprobado (solo la sustitución del nombre), mostrar ejemplos, la lista completa de destinatarios con evidencia de clasificación y señalar los casos ambiguos.
4. **Enviar con revalidación** — tras la aprobación registrada, reabrir cada perfil y volver a comprobar la clasificación contra el titular mostrado; las divergencias se retienen, no se envían. Componer con saltos de línea Shift+Enter, comparar contra la plantilla, enviar una vez, confirmar visiblemente.
5. **Registrar, sincronizar, informar** — actualizar estados, sincronizar el panel e informar exactamente qué se envió, se retuvo o quedó esperando aprobación. Mensualmente: retirar invitaciones pendientes por más de 4 semanas.

```mermaid
flowchart TD
    A[Barrido: comprobar invitaciones] --> B{¿Aceptado y en el registro?}
    B -->|No| C[Señalar para decisión del usuario, no enviar nada]
    B -->|Sí| D[Abrir perfil, guardar evidencia]
    D --> E{¿Perfil abierto?}
    E -->|No| F[Ambiguo en espera, sin idioma]
    E -->|Sí| G[Clasificar: Reclutador / Par / Ambiguo]
    G --> H[Componer mensaje literal desde el script]
    H --> I[Vista previa: ejemplos + evidencia + señalamientos]
    I --> J{¿Aprobación registrada?}
    J -->|No| K[La lista de espera de aprobación pasa a la próxima ejecución]
    J -->|Sí| L[Reabrir perfil, revalidar clasificación]
    L --> M{¿La clasificación sigue coincidiendo?}
    M -->|No| N[Retener persona, informar divergencia]
    M -->|Sí| O[Enviar una vez, confirmar en la conversación]
    O --> P[Actualizar registro, sincronizar panel, informar]
```

### 3. Candidatura por Correo con CV Adaptado

Candidaturas por correo con un flujo de aprobación en dos gates: el agente evalúa y adapta, yo apruebo el CV, luego apruebo el correo exacto, y solo entonces se envía algo.

**Flujo**

1. **Leer la vacante** — extraer empresa, rol, requisitos, idioma, plazo y el correo de candidatura. Nunca adivinar requisitos ni destinatarios; si no se muestra ningún correo, preguntar.
2. **Evaluar como reclutador + ATS** — primero los filtros eliminatorios (elegibilidad, idioma, experiencia, certificaciones obligatorias), después una puntuación de 100 puntos con tabla requisito→evidencia y brechas clasificadas como fatales / salvables / cosméticas. Por debajo de 50 o un eliminatorio fallido detiene el flujo.
3. **Adaptar con honestidad** — adaptar el CV base correcto usando solo evidencia real; reflejar los términos de la vacante con sinónimos veraces; nunca inventar métricas, herramientas ni fechas. Generar un PDF seguro para ATS (una columna, encabezados estándar, ≤2 páginas) y ejecutar una prueba de extracción de texto.
4. **Gate 1 — aprobación del CV** — presentar el PDF con puntuaciones antes/después, cambios, brechas y riesgos. El PDF aprobado se sube a tu almacenamiento en la nube (p. ej., Google Drive) y se verifica por listado.
5. **Gate 2 — aprobación del correo** — redactar un correo corto (~120 palabras) con el título de la vacante en el asunto, 2–3 puntos de evidencia y enlaces de firma como URLs completas. Mostrar el correo completo; cualquier cambio tras la aprobación requiere reaprobación.
6. **Enviar y registrar** — primero comprobación de duplicados, enviar mediante tu proveedor de correo solo tras el Gate 2, registrar el envío, sincronizar el panel de candidaturas y confirmar con honestidad (la confirmación de envío prueba el despacho, no la entrega).

```mermaid
flowchart TD
    A[Vacante: foto, texto o enlace] --> B[Leer completa, extraer requisitos + correo]
    B --> C[Evaluación reclutador + ATS]
    C --> D{¿Eliminatorio fallido o puntuación < 50?}
    D -->|Sí| E[Parar e informar]
    D -->|No| F[Adaptar CV solo con evidencia real]
    F --> G[Generar PDF + prueba de extracción ATS]
    G --> H[Gate 1: el usuario aprueba el CV]
    H --> I[Subir PDF aprobado a la nube, verificar]
    I --> J[Redactar correo ~120 palabras]
    J --> K[Gate 2: el usuario aprueba el correo exacto]
    K --> L[Comprobación de duplicados, luego enviar por correo]
    L --> M[Registrar envío + sincronizar panel + confirmar]
```

### 4. Gate de Comprable — Precio y Stock

Un gate de verificación para investigación de compras y monitoreo de precios: un precio anunciado o una etiqueta "en stock" es un lead, no una oferta, hasta que cada comprobación pase en la misma pasada.

**Flujo**

1. **Verificar si es comprable** — confirmar una ruta de compra activa (añadir al carrito, comprar en línea, reservar, ruta nombrada en tienda física). Un botón "avísame" significa *no comprable en línea*.
2. **Declarar el alcance de stock exactamente** — en línea, entrega y cada tienda física nombrada se informan por separado; el stock en una tienda nunca se generaliza.
3. **Confirmar la variante exacta** — modelo, condición, contenido de la caja y requisitos de mercado (SO incluido, distribución de teclado, compatibilidad) contra cada requisito decisivo.
4. **Calcular el total real** — precio más cualquier artículo obligatorio fuera de la caja (cargador, adaptador) y envío/tasas; comparar contra el presupuesto mostrando precio de vitrina y total real.
5. **Presentar verificado vs. no confirmado por separado** — lenguaje de "oferta verificada" solo cuando comprable, alcance de stock, precio, variante y total real se confirmaron juntos, con el timestamp de la comprobación. Todo lo que carezca de un elemento del gate se etiqueta como lead con el siguiente paso concreto. Las correcciones posteriores se envían pronto, nombrando la afirmación anterior.

```mermaid
flowchart TD
    A[Lead de precio o stock] --> B{¿Ruta de compra activa?}
    B -->|No| C[Solo lead: no comprable en línea]
    B -->|Sí| D[Declarar alcance exacto de stock]
    D --> E{¿Variante exacta + requisitos de mercado confirmados?}
    E -->|No| F[No confirmado: nombrar la comprobación faltante]
    E -->|Sí| G[Calcular total real incl. artículos faltantes]
    G --> H{¿Total real dentro del presupuesto?}
    H -->|No| I[Informar total real, no es oferta]
    H -->|Sí| J[Oferta verificada: precio, alcance, total, hora de comprobación]
```

## 🔌 Funciona con

[Muse](https://muse.ai), el agente personal de IA de Meta. Cada skill se ejecuta con las conexiones que su flujo necesita — por ejemplo, tu proveedor de correo para candidaturas, o tu sesión de LinkedIn iniciada en el navegador de Muse para crecimiento de red. Las skills son playbooks en Markdown puro: no se necesita clave de API ni servicio externo para leerlas.

## 📦 Usa estas skills en tu propio Muse

Cada skill es una carpeta autocontenida (`SKILL.md` + `skill.yaml`). Instalar una toma un par de minutos:

1. **Clona este repositorio**
   ```bash
   git clone https://github.com/matheusmello00/Agents-in-muse-ai.git
   ```
2. **Añade la carpeta de la skill a tu Muse.** Copia la carpeta en tu directorio de skills personalizadas de Muse (`~/workspace/custom-skills/<skill-name>/`), o simplemente envía a tu Muse el enlace al `SKILL.md` de la skill y pide: *"Guarda esto como una skill personalizada para mí."* Muse lo almacenará y lo cargará cuando comience una tarea coincidente.
3. **Crea tus propios archivos de trabajo.** Las skills hacen referencia a un registro (una fila por persona/candidatura/producto, con estados explícitos) y, donde aplica, a un script de mensaje aprobado. Pide a tu Muse que cree ambos desde la descripción de la skill, con tu audiencia, tus plantillas y tus reglas de aprobación.
4. **Conecta lo que la skill necesita** — por ejemplo, tu proveedor de correo para candidaturas, o tu sesión de LinkedIn iniciada en el navegador de Muse para crecimiento de red.
5. **Ejecútala con los gates activados.** Empieza con un lote piloto pequeño, revisa la vista previa, aprueba explícitamente y solo entonces deja que envíe. Las ejecuciones programadas (barridos diarios, lotes semanales, monitoreo de precios) hacen referencia a la misma skill, así que cada ejecución sigue los mismos gates y el registro lleva el estado entre ejecuciones.

Los patrones — verificación de enlaces, vista previa antes del envío, aprobaciones en dos gates, comprobaciones de comprable — se transfieren a cualquier automatización de agente que toque a otras personas o dinero. Adapta audiencia, plantillas y umbrales a tu contexto; mantén los gates.

## 👤 Autor

Hecho por [Matheus Mello](https://github.com/matheusmello00) — Senior Product Manager & Agile Coach, 19+ años en producto, transformación ágil y entrega de TI (pagos, adopción de IA, gobernanza ágil a gran escala).

- LinkedIn: [linkedin.com/in/matheusmello00](https://www.linkedin.com/in/matheusmello00)
- Portafolio: [matheusmello.lovable.app](https://matheusmello.lovable.app)
- GitHub: [@matheusmello00](https://github.com/matheusmello00)
