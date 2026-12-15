# ExtraObra

**Aplicación móvil para registrar, valorizar, documentar y obtener la aprobación de trabajos adicionales en obras de construcción y remodelación.**

> **Propuesta de valor:** ayudar a pequeñas empresas contratistas a dejar constancia de los trabajos solicitados fuera del alcance original, presentar su valor al cliente y conservar evidencia de su aprobación y cobro.

**Estado:** definición y construcción del MVP.  
**Mercado inicial:** Chile.  
**Plataforma principal:** Android.  
**Idioma inicial:** español.  
**Modelo previsto:** SaaS B2B por suscripción.

---

## 1. Descripción del producto

ExtraObra es una aplicación Android dirigida a contratistas independientes y pequeñas empresas de construcción, remodelación e instalaciones especializadas.

Permite registrar una obra, documentar un trabajo adicional solicitado por el cliente, desglosar sus costos, adjuntar fotografías, generar una solicitud y compartir un enlace para que el cliente pueda aprobarla o rechazarla desde un navegador, sin instalar la aplicación.

También conserva un historial de versiones y permite registrar si el trabajo fue ejecutado y cobrado.

### 1.1 Problema que aborda

Durante una obra pueden aparecer solicitudes que no estaban incluidas en el presupuesto o alcance inicial. Si se coordinan únicamente mediante conversaciones, llamadas, fotografías y planillas separadas, puede resultar difícil demostrar:

- Qué trabajo adicional se solicitó.
- Quién lo solicitó y a qué obra corresponde.
- Qué materiales y mano de obra se consideraron.
- Qué valor se comunicó al cliente.
- Qué versión del presupuesto fue aprobada.
- Si el trabajo fue ejecutado y si se registró su cobro.

ExtraObra centraliza estos antecedentes en un flujo de trabajo trazable.

### 1.2 Público objetivo

- Contratistas de remodelación y ampliación.
- Empresas de instalaciones eléctricas y sanitarias.
- Empresas de gasfitería, pintura y terminaciones.
- Carpinterías y empresas de muebles a medida.
- Contratistas de techumbres y especialidades.
- Pequeñas empresas que administran varias obras.

**Comprador principal:** propietario o administrador de la empresa contratista.  
**Usuario operativo:** propietario, supervisor o colaborador autorizado.  
**Usuario externo:** cliente que revisa y responde una solicitud mediante un enlace web.

---

## 2. Objetivos del MVP

1. Registrar empresas, usuarios, clientes y obras.
2. Crear solicitudes de trabajos adicionales desde Android.
3. Calcular importes a partir de partidas de mano de obra, materiales y otros conceptos.
4. Adjuntar fotografías y antecedentes.
5. Generar un documento PDF de la solicitud.
6. Compartir una solicitud mediante un enlace seguro.
7. Permitir que el cliente apruebe o rechace la versión presentada.
8. Conservar un historial de versiones y decisiones.
9. Registrar manualmente la ejecución y el cobro.
10. Permitir crear y editar borradores sin conexión y sincronizarlos cuando vuelva internet.

El MVP se enfocará en un flujo completo y confiable. No pretende reemplazar un ERP, un sistema contable ni un software integral de planificación de obras.

---

## 3. Arquitectura del sistema

### 3.1 Vista general

ExtraObra utilizará una arquitectura cliente-servidor con una aplicación Android offline-first, una API central, una base de datos relacional, almacenamiento privado de archivos y un portal web liviano para la aprobación de solicitudes.

~~~mermaid
flowchart TD
    A["Aplicación Android<br/>Kotlin + Jetpack Compose"] --> B["Persistencia local<br/>Room"]
    A --> C["API REST<br/>Kotlin + Ktor"]
    B --> D["Sincronización<br/>WorkManager"]
    D --> C
    C --> E[("PostgreSQL")]
    C --> F[("Almacenamiento privado<br/>de fotografías y PDF")]
    G["Portal web de aprobación<br/>React + TypeScript"] --> C
    H["Cliente externo"] --> G
    C --> I["Registro de auditoría"]
~~~

### 3.2 Aplicación Android

**Tecnologías:** Kotlin, Jetpack Compose, Coroutines, StateFlow, Room, WorkManager y CameraX.

La aplicación seguirá una separación por capas y funcionalidades:

- **Presentación:** pantallas, componentes visuales y estado de interfaz.
- **Dominio:** entidades, reglas de negocio y casos de uso.
- **Datos:** repositorios, fuentes locales y comunicación con la API.
- **Persistencia local:** Room para almacenar datos necesarios para operar sin conexión.
- **Sincronización:** WorkManager para enviar operaciones pendientes al backend.
- **Cámara y archivos:** CameraX para capturar fotografías y componentes de almacenamiento para adjuntar evidencia.

Se utilizará MVVM para separar la interfaz de la lógica de presentación. Las reglas de negocio no deben quedar implementadas directamente dentro de las pantallas.

### 3.3 Backend

**Tecnologías:** Kotlin, Ktor, PostgreSQL y Flyway.

El backend expondrá una API REST para:

- Autenticación y autorización.
- Administración de empresas y usuarios.
- Gestión de clientes y obras.
- Creación y versionamiento de trabajos adicionales.
- Cálculo y validación de importes.
- Gestión de archivos y documentos.
- Aprobación y rechazo mediante enlaces seguros.
- Registro de ejecución, cobro y auditoría.

El backend será modular por dominio. Se evitará crear microservicios durante el MVP: una aplicación modular única reduce la complejidad operativa y facilita el mantenimiento individual.

### 3.4 Portal web de aprobación

**Tecnologías previstas:** React y TypeScript.

El portal será una interfaz web adaptable a teléfonos y computadores. Permitirá que el cliente:

1. Abra un enlace de aprobación.
2. Consulte la obra y la descripción del trabajo adicional.
3. Revise partidas, importes y evidencia adjunta.
4. Apruebe o rechace la versión presentada.
5. Registre su identificación y, si corresponde, el motivo del rechazo.
6. Consulte una confirmación de su respuesta.

El cliente no necesitará instalar ExtraObra ni crear una cuenta para responder a una solicitud compartida.

### 3.5 Base de datos y archivos

**PostgreSQL** almacenará los datos estructurados. Las fotografías y los PDF se guardarán en almacenamiento privado de objetos, no como archivos binarios dentro de las tablas principales.

Las referencias a archivos, sus metadatos y sus relaciones con las solicitudes se almacenarán en PostgreSQL.

Los enlaces de descarga serán temporales y estarán sujetos a autorización.

### 3.6 Operación sin conexión

La aplicación Android permitirá crear y editar borradores sin internet.

- Room conservará los cambios locales.
- WorkManager programará la sincronización.
- Cada operación sincronizable tendrá un identificador único para evitar duplicados.
- El backend validará permisos y reglas de negocio antes de aceptar los cambios.
- Los errores temporales se reintentarán con una política controlada.
- Las aprobaciones externas y el envío de solicitudes requerirán conexión.

Si se detecta un conflicto entre versiones, la aplicación deberá informar al usuario y evitar sobrescribir silenciosamente información aprobada.

---

## 4. Stack tecnológico

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Lenguaje Android | Kotlin | Desarrollo de la aplicación móvil |
| Interfaz Android | Jetpack Compose | Interfaz declarativa |
| Arquitectura Android | MVVM + separación por capas | Organización y mantenibilidad |
| Concurrencia | Coroutines + StateFlow | Operaciones asíncronas y estado |
| Base local | Room | Persistencia offline |
| Sincronización | WorkManager | Sincronización en segundo plano |
| Cámara | CameraX | Captura de fotografías |
| Backend | Kotlin + Ktor | API REST y reglas de negocio |
| Base de datos central | PostgreSQL | Persistencia relacional |
| Migraciones | Flyway | Versionamiento del esquema |
| Portal de aprobación | React + TypeScript | Interfaz web para clientes |
| Archivos | Almacenamiento privado compatible con S3 | Fotografías y PDF |
| Compilación | Gradle | Construcción de proyectos Kotlin |
| Control de versiones | Git + GitHub | Historial y colaboración |
| CI | GitHub Actions | Compilación y pruebas automatizadas |
| Entorno de desarrollo | GitHub Codespaces | Desarrollo remoto |

Las versiones concretas de dependencias se fijarán en los archivos de configuración del proyecto y se actualizarán de forma controlada.

---

## 5. Requerimientos funcionales

Los requerimientos funcionales describen las operaciones que el sistema debe permitir. La prioridad **MVP** indica que la funcionalidad forma parte de la primera versión comercial prevista.

| ID | Requerimiento | Prioridad |
|---|---|---|
| RF-001 | El sistema debe permitir registrar una cuenta de usuario e iniciar y cerrar sesión. | MVP |
| RF-002 | El sistema debe permitir crear y configurar una empresa. | MVP |
| RF-003 | El sistema debe asociar usuarios a una empresa y controlar sus permisos. | MVP |
| RF-004 | El sistema debe permitir registrar, consultar, editar y desactivar clientes. | MVP |
| RF-005 | El sistema debe permitir crear y administrar obras asociadas a clientes. | MVP |
| RF-006 | El sistema debe permitir crear una solicitud de trabajo adicional vinculada a una obra. | MVP |
| RF-007 | Cada solicitud debe incluir descripción, fecha, partidas, cantidades, unidades y valores unitarios. | MVP |
| RF-008 | El sistema debe permitir clasificar partidas como mano de obra, materiales u otros conceptos. | MVP |
| RF-009 | El sistema debe calcular subtotales y total de la solicitud a partir de sus partidas. | MVP |
| RF-010 | El usuario debe poder guardar una solicitud como borrador y continuar editándola. | MVP |
| RF-011 | El usuario debe poder adjuntar fotografías y antecedentes a una solicitud. | MVP |
| RF-012 | El sistema debe generar una vista previa y un documento PDF de la solicitud. | MVP |
| RF-013 | El usuario debe poder compartir un enlace seguro para que el cliente revise la solicitud. | MVP |
| RF-014 | El cliente debe poder consultar la información y evidencia de la versión recibida. | MVP |
| RF-015 | El cliente debe poder aprobar o rechazar una solicitud desde el portal web. | MVP |
| RF-016 | El sistema debe registrar la decisión, la versión, la fecha y la identificación declarada por quien responde. | MVP |
| RF-017 | El sistema debe permitir consultar el historial de versiones y decisiones de una solicitud. | MVP |
| RF-018 | El sistema debe permitir registrar manualmente si el trabajo fue ejecutado. | MVP |
| RF-019 | El sistema debe permitir registrar manualmente el estado de cobro, fecha, importe y referencia. | MVP |
| RF-020 | El sistema debe permitir buscar y filtrar solicitudes por obra, cliente, fecha y estado. | MVP |
| RF-021 | La aplicación debe permitir crear y editar borradores sin conexión. | MVP |
| RF-022 | La aplicación debe sincronizar los cambios locales pendientes cuando exista conexión. | MVP |
| RF-023 | El sistema debe presentar un resumen de solicitudes por estado y sus importes. | MVP |
| RF-024 | El sistema debe permitir exportar o descargar los antecedentes de una solicitud. | MVP |
| RF-025 | El sistema debe permitir invitar colaboradores y administrar sus roles. | Evolutivo |
| RF-026 | El sistema debe enviar notificaciones automáticas por correo o push ante cambios de estado. | Evolutivo |

### 5.1 Criterios de aceptación funcionales esenciales

- No se puede enviar una solicitud sin obra, descripción y al menos una partida válida.
- El total debe coincidir con la suma de las partidas.
- Una solicitud enviada debe conservar la versión exacta que recibió el cliente.
- Una modificación posterior a una solicitud enviada debe generar una nueva versión y requerir una nueva aprobación.
- Una aprobación debe quedar asociada a una versión concreta.
- Un usuario de una empresa no puede consultar los registros privados de otra empresa.
- Un borrador creado sin conexión debe permanecer disponible al cerrar y volver a abrir la aplicación.
- Una operación sincronizada no debe duplicarse por reintentos de red.
- El registro de cobro es informativo y no ejecuta una transacción bancaria.

---

## 6. Requerimientos no funcionales

Los requerimientos no funcionales establecen las condiciones de calidad, seguridad, rendimiento y operación del producto.

| ID | Categoría | Requerimiento |
|---|---|---|
| RNF-001 | Seguridad | La API debe exigir autenticación para las operaciones privadas. |
| RNF-002 | Autorización | El backend debe validar los permisos y la pertenencia de cada registro a la empresa correspondiente. |
| RNF-003 | Transporte | Las comunicaciones de producción deben utilizar HTTPS/TLS. |
| RNF-004 | Archivos | Las fotografías y documentos deben almacenarse de forma privada y entregarse mediante acceso autorizado o enlaces temporales. |
| RNF-005 | Auditoría | Las decisiones, cambios de estado y modificaciones relevantes deben conservar fecha, actor y versión relacionada. |
| RNF-006 | Integridad | Los importes monetarios deben manejarse con precisión decimal, nunca mediante aritmética de punto flotante binario. |
| RNF-007 | Disponibilidad offline | La aplicación debe permitir consultar los datos almacenados localmente y crear o editar borradores sin conexión. |
| RNF-008 | Sincronización | La sincronización debe tolerar reintentos, evitar duplicados y comunicar conflictos al usuario. |
| RNF-009 | Rendimiento | Las operaciones habituales de consulta de la API deben tener como objetivo un tiempo de respuesta p95 inferior a 2 segundos bajo la carga prevista para el MVP, excluyendo transferencias de archivos. |
| RNF-010 | Usabilidad | Los flujos principales deben poder completarse desde un teléfono, con formularios claros y validaciones comprensibles. |
| RNF-011 | Accesibilidad | La interfaz debe contemplar etiquetas para lectores de pantalla, contraste suficiente y áreas táctiles adecuadas. |
| RNF-012 | Compatibilidad | La aplicación debe definir una versión mínima de Android y probarse en dispositivos físicos compatibles antes de cada publicación. |
| RNF-013 | Mantenibilidad | La lógica de negocio debe estar separada de la interfaz, la persistencia y los servicios externos. |
| RNF-014 | Calidad | Las reglas de negocio deben contar con pruebas unitarias y los flujos críticos con pruebas de integración y UI. |
| RNF-015 | Respaldo | La base de datos y los archivos deben contar con una política de respaldo y restauración probada antes de operar con clientes. |
| RNF-016 | Privacidad | Se deben recopilar únicamente los datos necesarios, proteger la información personal y definir políticas de conservación y eliminación. |
| RNF-017 | Escalabilidad | El backend debe mantener separación lógica por empresa y permitir aumentar recursos sin rediseñar el dominio. |
| RNF-018 | Observabilidad | Los errores técnicos deben generar registros útiles para diagnóstico, sin exponer contraseñas, tokens ni datos sensibles. |
| RNF-019 | Localización | La primera versión debe utilizar español y pesos chilenos, manteniendo la presentación de moneda separada de las reglas de cálculo. |
| RNF-020 | Integridad documental | Una aprobación debe conservar el contenido y la versión exacta que el cliente revisó. |

Los objetivos cuantitativos de rendimiento, disponibilidad y recuperación deberán verificarse mediante pruebas y monitoreo. No se consideran garantías hasta contar con mediciones en producción.

---

## 7. Reglas de negocio

### 7.1 Cálculo de importes

Cada partida contendrá:

- Descripción.
- Tipo de concepto.
- Cantidad.
- Unidad de medida.
- Valor unitario.
- Importe calculado.

El importe de una partida será:

`importe = cantidad × valor_unitario`

El total de la solicitud será la suma de los importes de sus partidas.

Los cálculos monetarios se realizarán con tipos decimales y reglas explícitas de redondeo. La primera configuración comercial utilizará CLP.

El PDF generado por ExtraObra será un documento de respaldo y aprobación comercial. No será una factura ni un documento tributario electrónico.

### 7.2 Estados de una solicitud

~~~mermaid
stateDiagram-v2
    [*] --> BORRADOR
    BORRADOR --> ENVIADO
    ENVIADO --> APROBADO
    ENVIADO --> RECHAZADO
    RECHAZADO --> BORRADOR: Crear nueva versión
    APROBADO --> EJECUTADO
    EJECUTADO --> COBRADO
~~~

Reglas:

- Una solicitud en borrador puede modificarse.
- Una solicitud enviada conserva una versión inmutable para revisión.
- Una solicitud rechazada puede corregirse mediante una nueva versión.
- Una versión aprobada no puede modificarse silenciosamente.
- Si cambia el contenido o el importe de una solicitud aprobada, se debe crear una nueva versión y solicitar nuevamente la aprobación cuando corresponda.
- El estado cobrado se registra manualmente y no implica que ExtraObra procese pagos.

### 7.3 Aprobación externa

El enlace de aprobación debe:

- Utilizar un token aleatorio, seguro, revocable y con vencimiento.
- Estar asociado a una solicitud y versión específicas.
- No exponer identificadores internos predecibles como mecanismo de autorización.
- Permitir invalidar el enlace.
- Evitar que una misma solicitud reciba decisiones contradictorias por envíos repetidos.
- Registrar la decisión y la información declarada por el usuario externo.

El registro de aceptación sirve como evidencia digital del proceso. No se debe afirmar que constituye automáticamente una firma electrónica avanzada ni que garantiza por sí solo la exigibilidad jurídica del cobro.

---

## 8. Modelo de datos inicial

El siguiente modelo representa las entidades principales. Se ajustará durante el diseño físico de PostgreSQL.

~~~mermaid
erDiagram
    COMPANY ||--o{ MEMBERSHIP : tiene
    USER ||--o{ MEMBERSHIP : participa
    COMPANY ||--o{ CLIENT : registra
    COMPANY ||--o{ PROJECT : administra
    CLIENT ||--o{ PROJECT : contrata
    PROJECT ||--o{ CHANGE_ORDER : contiene
    CHANGE_ORDER ||--o{ CHANGE_ORDER_ITEM : incluye
    CHANGE_ORDER ||--o{ CHANGE_ORDER_VERSION : versiona
    CHANGE_ORDER_VERSION ||--o{ APPROVAL : recibe
    CHANGE_ORDER ||--o{ ATTACHMENT : adjunta
    COMPANY ||--o{ AUDIT_EVENT : registra
    CHANGE_ORDER ||--o{ PAYMENT_RECORD : documenta
~~~

Entidades previstas:

- `company`: empresa propietaria de los datos.
- `user`: cuenta de usuario.
- `membership`: relación entre usuario, empresa y rol.
- `client`: cliente de la empresa contratista.
- `project`: obra o proyecto.
- `change_order`: solicitud de trabajo adicional.
- `change_order_item`: partida de mano de obra, materiales u otros.
- `change_order_version`: versión presentada al cliente.
- `approval`: decisión asociada a una versión.
- `attachment`: referencia a fotografía o documento.
- `audit_event`: registro de actividad relevante.
- `payment_record`: registro manual de cobros o pagos recibidos.

Las tablas que contienen información de una empresa deberán incluir una referencia de pertenencia que permita aplicar autorización y aislamiento multiempresa en el backend.

---

## 9. Estructura prevista del repositorio

~~~text
ExtraObra/
├── .devcontainer/
│   ├── devcontainer.json
│   └── Dockerfile
│
├── .github/
│   └── workflows/
│       ├── android-ci.yml
│       ├── backend-ci.yml
│       └── security.yml
│
├── android/
│   ├── app/
│   ├── core/
│   │   ├── model/
│   │   ├── domain/
│   │   ├── data/
│   │   ├── database/
│   │   └── ui/
│   └── feature/
│       ├── dashboard/
│       ├── clients/
│       ├── projects/
│       └── changeorders/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   └── test/
│   └── build.gradle.kts
│
├── approval-web/
│   ├── src/
│   └── package.json
│
├── database/
│   └── migrations/
│
├── docs/
│   ├── market-research/
│   ├── requirements/
│   ├── architecture/
│   └── testing/
│
├── README.md
└── .gitignore
~~~

La estructura es la organización objetivo. Los directorios y módulos se incorporarán gradualmente, a medida que se implementen.

---

## 10. Estrategia de calidad y pruebas

Se aplicará una estrategia de pruebas por capas:

| Nivel | Qué se probará |
|---|---|
| Unitarias Android | Cálculos, validaciones, casos de uso y estados |
| Unitarias backend | Reglas de negocio, permisos y transiciones |
| Base de datos | Repositorios, consultas y migraciones |
| Integración API | Autenticación, empresas, obras y solicitudes |
| Sincronización | Reintentos, duplicados y conflictos |
| UI Android | Formularios, navegación y flujos principales |
| Portal web | Visualización y respuesta a solicitudes |
| Seguridad | Aislamiento multiempresa, tokens y acceso a archivos |
| E2E | Crear solicitud, compartir, aprobar, ejecutar y registrar cobro |

Los flujos críticos deberán contar con pruebas automatizadas antes de considerarse terminados.

---

## 11. Alcance excluido del MVP

Para mantener el producto desarrollable y mantenible por una sola persona, las siguientes funcionalidades no se incluirán inicialmente:

- ERP y contabilidad.
- Facturación electrónica e integración tributaria.
- Procesamiento de pagos bancarios o con tarjetas.
- Firma electrónica avanzada.
- Nómina y control de asistencia.
- Inventario completo de materiales.
- Planificación Gantt y gestión integral de proyectos.
- Inteligencia artificial para presupuestos.
- Detección automática de daños o fotografías mediante IA.
- Integraciones con sistemas externos de constructoras.
- Aplicaciones nativas para iOS.

Estas funcionalidades podrán evaluarse después de validar el uso y la viabilidad comercial del MVP.

---

## 12. Desarrollo y control de versiones

Todo el desarrollo se realizará utilizando GitHub y GitHub Codespaces.

### Flujo de trabajo

1. Crear una rama específica para cada funcionalidad o corrección.
2. Implementar cambios pequeños y verificables.
3. Ejecutar compilaciones y pruebas en Codespaces.
4. Ejecutar GitHub Actions para validar los cambios.
5. Abrir Pull Requests para revisión.
6. Integrar a `main` únicamente los cambios revisados y aprobados.

### Convención de ramas

- `feature/nombre-funcionalidad`
- `fix/nombre-correccion`
- `docs/nombre-documentacion`
- `test/nombre-pruebas`

### Convención de commits

- `feat: agregar registro de clientes`
- `fix: corregir cálculo de partidas`
- `test: agregar pruebas de importes`
- `docs: documentar arquitectura y requisitos`

---

## 13. Decisiones y principios del proyecto

1. **Mobile-first:** el flujo principal se diseñará para utilizarse desde un teléfono Android.
2. **Kotlin como lenguaje principal:** se utilizará en Android y backend.
3. **Offline-first:** los borradores deben seguir disponibles sin conexión.
4. **Simplicidad operativa:** se priorizará un backend modular único para el MVP.
5. **Trazabilidad:** las decisiones y versiones aprobadas deben conservarse.
6. **Seguridad desde el diseño:** los datos de cada empresa deben estar aislados.
7. **Sin funcionalidades decorativas:** cada función debe responder a una necesidad del flujo de trabajos adicionales.
8. **Desarrollo incremental:** no se incorporarán módulos completos antes de validar su necesidad.
9. **Independencia tecnológica:** se priorizarán tecnologías conocidas, mantenibles y de costo controlado.
10. **Transparencia documental:** el sistema no debe presentar sus informes como documentos tributarios ni atribuirles efectos legales que no se hayan verificado.

---

## 14. Estado del proyecto

| Área | Estado |
|---|---|
| Investigación de mercado | Realizada inicialmente |
| Definición del producto | Definida para el MVP |
| Arquitectura lógica | Definida |
| Requerimientos funcionales | Documentados |
| Requerimientos no funcionales | Documentados |
| Modelo de datos conceptual | Definido |
| Configuración Android | Pendiente |
| Backend Ktor | Pendiente |
| Base de datos PostgreSQL | Pendiente |
| Portal de aprobación | Pendiente |
| Pruebas automatizadas | Pendiente |
| Validación comercial | Pendiente |

**Próximo hito:** configurar el entorno Kotlin/Gradle y desarrollar el primer módulo de dominio para representar y calcular un trabajo adicional.

---

*Documento de referencia del proyecto ExtraObra. Las decisiones técnicas podrán evolucionar mediante cambios documentados a medida que avance la implementación del MVP.*
