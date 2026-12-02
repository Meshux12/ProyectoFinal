# Proyecto final: Sistema Integral de Administración de Fraccionamientos

**Asignatura:** Ingeniería / Gestión de proyectos de software  
**Nombre del proyecto:** Sistema Integral de Administración de Fraccionamientos  
**Tipo de producto:** Aplicación web y móvil (Android y iOS)  
**Versión del documento:** 1.0

---

## 1. Sistema y modelo de ciclo de vida

### 1.1 Descripción del sistema

El Sistema Integral de Administración de Fraccionamientos será una plataforma digital disponible en versión web y móvil que permitirá centralizar la comunicación, los servicios y algunos procesos administrativos de un fraccionamiento. Sus usuarios principales serán los residentes y los integrantes de la administración o mesa directiva.

El sistema busca resolver problemas como la dispersión de avisos, la dificultad para consultar pagos de mantenimiento, la falta de seguimiento de reportes, la comunicación tardía ante emergencias y la ausencia de un espacio único para consultar información del fraccionamiento.

Entre sus funciones se encuentran el control de acceso, consulta de cuotas, comunicados y eventos, reportes de incidencias, botón de emergencia, votaciones vecinales, directorio de servicios, mapa interno e información de la mesa directiva.

### 1.2 Usuarios del sistema

- **Residente:** consulta información, revisa sus cuotas, recibe comunicados, registra incidencias, participa en votaciones y utiliza el botón de emergencia.
- **Administrador / mesa directiva:** administra residentes y accesos, publica comunicados, gestiona cuotas, revisa incidencias, organiza votaciones y mantiene actualizada la información del fraccionamiento.

### 1.3 Modelo de ciclo de vida elegido: Incremental

Se eligió el modelo incremental porque el sistema está compuesto por módulos que pueden construirse y entregarse por etapas. No es necesario terminar todas las funciones para que los usuarios comiencen a utilizar una primera versión.

Cada incremento agrega un conjunto de funciones probado e integrado con lo anterior. Esto permite recibir comentarios de residentes y administradores, detectar problemas temprano y ajustar los siguientes incrementos.

**Propuesta de incrementos:**

1. **Incremento 1 – Base del sistema:** inicio de sesión, roles, perfiles y administración de residentes.
2. **Incremento 2 – Administración:** cuotas de mantenimiento y comunicados/eventos.
3. **Incremento 3 – Atención a residentes:** reportes e incidencias y directorio de servicios.
4. **Incremento 4 – Participación y seguridad:** votaciones, botón de emergencia y mapa interno.
5. **Incremento 5 – Cierre:** información de mesa directiva, pruebas integrales, correcciones y publicación.

**Justificación:** el enfoque incremental reduce el riesgo de construir todo el sistema sin validarlo. Además, permite priorizar primero las funciones esenciales y ampliar el producto de acuerdo con la retroalimentación recibida.

---

## 2. Requerimientos

Los siguientes requerimientos se plantean para una primera versión del producto. Los criterios de aceptación permiten comprobar objetivamente si cada requerimiento se cumple.

### 2.1 Requerimientos funcionales

| ID | Requerimiento | Criterio de aceptación verificable |
|---|---|---|
| RF-01 | El sistema permitirá iniciar sesión con correo electrónico y contraseña. | Dado un usuario registrado y activo, al ingresar credenciales correctas el sistema abre su sesión; con una contraseña incorrecta muestra un mensaje de error y no permite el acceso. |
| RF-02 | El administrador podrá registrar, editar, consultar y desactivar residentes. | Al guardar un residente con los campos obligatorios completos, aparece en el listado; al desactivarlo, ya no puede iniciar sesión. |
| RF-03 | El residente podrá consultar sus cuotas de mantenimiento y su estado de pago. | Al seleccionar el apartado de cuotas, se muestran los periodos registrados para su vivienda con importe, fecha límite y estado. |
| RF-04 | El administrador podrá publicar comunicados y eventos para los residentes. | Al publicar un comunicado, este aparece en el apartado de avisos de las cuentas residentes activas. |
| RF-05 | El residente podrá registrar un reporte o incidencia. | Al enviar un reporte con descripción y categoría obligatorias, el sistema genera un folio único y lo muestra al residente. |
| RF-06 | El residente podrá emitir una alerta mediante el botón de emergencia. | Al confirmar la acción, el sistema registra fecha, hora, usuario y vivienda asociada, y muestra confirmación de envío. |
| RF-07 | El administrador podrá crear votaciones y consultar sus resultados. | Una votación publicada acepta un solo voto por residente autorizado; al cerrar la votación, el administrador puede consultar el total por opción. |
| RF-08 | El sistema mostrará un directorio de servicios y un mapa interno del fraccionamiento. | El residente puede abrir el directorio y visualizar los datos de contacto publicados; el mapa muestra las ubicaciones cargadas por el administrador. |

### 2.2 Requerimientos no funcionales

| ID | Tipo | Requerimiento | Criterio de aceptación verificable |
|---|---|---|---|
| RNF-01 | Seguridad | Las contraseñas se almacenarán utilizando un algoritmo de hash seguro y nunca en texto plano. | En la base de datos, el valor almacenado no coincide con la contraseña original y se verifica mediante el mecanismo de autenticación. |
| RNF-02 | Rendimiento | Las pantallas principales deberán cargar en un máximo de 3 segundos bajo una conexión estable y una carga de hasta 100 usuarios concurrentes en el entorno de prueba. | En una prueba de rendimiento de 100 usuarios concurrentes, al menos el 95 % de las solicitudes de las pantallas principales responde en 3 segundos o menos. |
| RNF-03 | Disponibilidad | El servicio deberá mantener una disponibilidad mensual mínima del 99 %, excluyendo mantenimientos programados comunicados previamente. | El reporte mensual de monitoreo registra al menos 99 % de disponibilidad durante el periodo medido. |
| RNF-04 | Compatibilidad | La aplicación móvil deberá funcionar en Android e iOS dentro de las versiones mínimas que se definan antes de publicar la primera versión. | Las pruebas de aceptación se completan sin errores bloqueantes en al menos un dispositivo físico compatible de Android y uno de iOS. |

**RNF de seguridad destacado:** RNF-01 protege las credenciales de los residentes. Como medidas complementarias, el sistema deberá manejar permisos por rol, validar las entradas y utilizar conexiones HTTPS cuando se publique.

---

## 3. Diseño del sistema

### 3.1 Diagrama de casos de uso

**Actores:**
- Residente.
- Administrador / mesa directiva.

**Casos de uso principales:**
- Iniciar sesión.
- Consultar cuotas.
- Consultar comunicados y eventos.
- Registrar incidencia.
- Enviar alerta de emergencia.
- Participar en votación.
- Consultar directorio y mapa.
- Gestionar residentes.
- Gestionar cuotas.
- Publicar comunicados.
- Gestionar incidencias y votaciones.

El diagrama correspondiente se encuentra en Casos de uso

### 3.2 Diagrama de clases

El modelo inicial considera las siguientes clases:

| Clase | Responsabilidad | Atributos principales | Métodos principales |
|---|---|---|---|
| Usuario | Datos de acceso y rol. | id, nombre, correo, hashContrasena, rol, activo | iniciarSesion(), cerrarSesion(), actualizarPerfil() |
| Vivienda | Identifica una unidad del fraccionamiento. | id, numero, calle, estado | actualizarDatos(), asignarResidente() |
| Cuota | Registra cargos de mantenimiento. | id, periodo, importe, fechaLimite, estado | calcularSaldo(), actualizarEstado() |
| Pago | Registra un pago asociado a una cuota. | id, fecha, importe, referencia, metodo | registrar(), validar() |
| Comunicado | Avisos y eventos publicados. | id, titulo, contenido, fechaPublicacion, tipo | publicar(), editar(), archivar() |
| Incidencia | Reportes enviados por residentes. | id, folio, categoria, descripcion, fecha, estado | crear(), asignar(), cambiarEstado() |
| Votacion | Consulta vecinal con opciones. | id, pregunta, fechaInicio, fechaFin, estado | publicar(), cerrar(), obtenerResultados() |
| Voto | Respuesta de un residente a una votación. | id, fecha, opcionSeleccionada | emitir(), validarUnicidad() |
| AlertaEmergencia | Registro de una alerta enviada. | id, fechaHora, tipo, estado | enviar(), confirmarRecepcion() |
| Servicio | Elemento del directorio de servicios. | id, nombre, categoria, telefono, ubicacion | consultar(), actualizar() |

**Relaciones y multiplicidades principales:**
- Una Vivienda puede tener cero o varios Usuarios residentes; cada Usuario residente se asocia con una Vivienda.
- Una Vivienda puede tener muchas Cuotas; cada Cuota pertenece a una Vivienda.
- Una Cuota puede tener cero o muchos Pagos; cada Pago corresponde a una Cuota.
- Un Usuario administrador puede publicar muchos Comunicados.
- Un Usuario residente puede registrar muchas Incidencias.
- Un Usuario administrador puede crear muchas Votaciones.
- Una Votacion contiene muchas opciones de Voto; un Usuario puede emitir como máximo un Voto por Votacion.
- Un Usuario residente puede generar muchas AlertasEmergencia.

El diagrama de clases esta en Diagrama_de_clases.jpeg

### 3.3 Diagrama de secuencia: registro de una incidencia

Se eligió el flujo de registro de una incidencia porque representa una interacción importante entre el residente y el sistema.

**Flujo:**
1. El residente inicia sesión.
2. Abre el módulo de incidencias.
3. Captura categoría y descripción.
4. Envía el reporte.
5. El sistema valida los datos.
6. El sistema guarda la incidencia y genera un folio.
7. El sistema muestra la confirmación al residente.
8. El administrador consulta la incidencia para darle seguimiento.


---

## 4. Planificación

### 4.1 WBS – Estructura de desglose del trabajo

| Código | Paquete de trabajo | Entregable |
|---|---|---|
| 1.0 | Gestión del proyecto | Plan general y seguimiento |
| 1.1 | Definición del alcance | Alcance y objetivos aprobados |
| 1.2 | Levantamiento de requerimientos | Lista de requerimientos y criterios |
| 1.3 | Diseño UX/UI | Prototipos de pantallas |
| 1.4 | Diseño de arquitectura y base de datos | Arquitectura y modelo de datos |
| 1.5 | Desarrollo de autenticación y usuarios | Inicio de sesión y roles |
| 1.6 | Desarrollo de módulos administrativos | Cuotas y comunicados |
| 1.7 | Desarrollo de módulos de atención | Incidencias y directorio |
| 1.8 | Desarrollo de módulos de participación y seguridad | Votaciones, emergencias y mapa |
| 1.9 | Integración web y móvil | Aplicaciones conectadas al backend |
| 1.10 | Pruebas y correcciones | Evidencias y reporte de pruebas |
| 1.11 | Despliegue y documentación | Versión de entrega y manual básico |

### 4.2 Cronograma

Se propone una planeación de 12 semanas. Las semanas son estimaciones para un proyecto académico y pueden ajustarse según el tamaño del equipo.

| ID | Tarea | Duración | Semana | Dependencia |
|---|---|---:|---|---|
| T1 | Definición del alcance | 1 semana | 1 | Ninguna |
| T2 | Levantamiento de requerimientos | 1 semana | 2 | T1 |
| T3 | Diseño UX/UI | 1 semana | 3 | T2 |
| T4 | Arquitectura y base de datos | 1 semana | 4 | T2 |
| T5 | Autenticación y usuarios | 1 semana | 5 | T3, T4 |
| T6 | Cuotas y comunicados | 1 semana | 6 | T5 |
| T7 | Incidencias y directorio | 1 semana | 7 | T5 |
| T8 | Votaciones, emergencias y mapa | 1 semana | 8 | T5 |
| T9 | Integración web y móvil | 1 semana | 9 | T6, T7, T8 |
| T10 | Pruebas funcionales y seguridad | 1 semana | 10 | T9 |
| T11 | Correcciones y aceptación | 1 semana | 11 | T10 |
| T12 | Despliegue y documentación | 1 semana | 12 | T11 |


### 4.3 Gestión de riesgos

Escala utilizada: probabilidad e impacto **Bajo, Medio o Alto**.

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|---|
| R1 | Cambios frecuentes en los requerimientos. | Alta | Medio | Validar el alcance con representantes de residentes y administración al inicio de cada incremento; registrar cambios y evaluar su impacto. |
| R2 | Acceso no autorizado a información de residentes. | Media | Alto | Aplicar roles y permisos, hash de contraseñas, HTTPS, validación de entradas y pruebas de seguridad. |
| R3 | Pérdida o corrupción de información. | Media | Alto | Programar respaldos, probar restauraciones y restringir operaciones críticas a usuarios autorizados. |
| R4 | Retrasos en el desarrollo por falta de experiencia o estimaciones incorrectas. | Alta | Medio | Dividir tareas, priorizar funciones esenciales, revisar avances semanalmente y dejar margen para correcciones. |
| R5 | Fallas en el envío o recepción de alertas de emergencia. | Media | Alto | Probar el flujo de extremo a extremo, mostrar claramente el estado de envío y definir un procedimiento alterno de contacto. |

---

## 5. Scrum

### 5.1 Product Goal

Crear una plataforma web y móvil que centralice la administración y comunicación de un fraccionamiento, permitiendo a residentes y administradores realizar consultas, gestionar servicios y dar seguimiento a actividades de forma organizada y controlada.

### 5.2 Product Backlog: historias de usuario

#### HU-01 – Inicio de sesión
**Historia:** Como usuario registrado, quiero iniciar sesión con mi correo y contraseña para acceder de manera controlada a las funciones correspondientes a mi rol.

**Criterios de aceptación:**
- Con credenciales correctas, el sistema permite el acceso.
- Con credenciales incorrectas, el sistema muestra un mensaje y no inicia sesión.
- Un usuario desactivado no puede acceder.
- El menú muestra únicamente las funciones permitidas para su rol.

**INVEST:** Independiente del desarrollo de módulos de negocio, Negociable en detalles de interfaz, Valiosa por proteger el acceso, Estimable, Small para un primer incremento y Testeable con pruebas de credenciales y roles.

#### HU-02 – Consulta de cuotas
**Historia:** Como residente, quiero consultar las cuotas de mantenimiento de mi vivienda para conocer los importes y su estado de pago.

**Criterios de aceptación:**
- Se muestran los periodos registrados para la vivienda del residente.
- Cada registro presenta importe, fecha límite y estado.
- El residente no puede consultar cuotas de otra vivienda.

**INVEST:** Puede desarrollarse después de autenticación, su interfaz es negociable, aporta valor administrativo, puede estimarse, se limita a consulta y se verifica comparando los registros mostrados.

#### HU-03 – Publicación de comunicados
**Historia:** Como administrador, quiero publicar comunicados y eventos para informar a los residentes sobre asuntos del fraccionamiento.

**Criterios de aceptación:**
- El administrador puede capturar título y contenido.
- El sistema no permite publicar si falta el título o el contenido.
- Un comunicado publicado aparece en el listado de residentes.
- El residente puede consultar el contenido y la fecha de publicación.

**INVEST:** Es separable de otros módulos, los detalles de presentación pueden negociarse, comunica información útil, se estima, tiene alcance acotado y sus resultados se prueban mediante publicación y consulta.

#### HU-04 – Registro de incidencias
**Historia:** Como residente, quiero registrar una incidencia para informar a la administración sobre un problema dentro del fraccionamiento.

**Criterios de aceptación:**
- El formulario solicita categoría y descripción.
- Al enviar información válida, se genera un folio único.
- El residente puede consultar el folio y el estado de su reporte.
- El sistema conserva la fecha de registro.

**INVEST:** Puede desarrollarse como módulo independiente, los campos secundarios son negociables, aporta valor, es estimable, tiene alcance limitado y se comprueba enviando un reporte válido.

#### HU-05 – Botón de emergencia
**Historia:** Como residente, quiero enviar una alerta de emergencia desde la aplicación para avisar a los responsables definidos por el fraccionamiento cuando necesite ayuda.

**Criterios de aceptación:**
- El sistema solicita confirmación antes de enviar la alerta.
- Al confirmar, registra usuario, vivienda, fecha y hora.
- La aplicación muestra si la solicitud fue registrada correctamente.
- Si ocurre un error de envío, muestra que la alerta no pudo confirmarse y presenta el procedimiento alternativo definido.

**INVEST:** Puede implementarse como función separada, los detalles de notificación pueden negociarse, tiene alto valor, se estima con alcance definido, se divide en una primera versión de registro y se prueba simulando envío correcto y error.

#### HU-06 – Votaciones vecinales
**Historia:** Como residente, quiero participar en las votaciones disponibles para expresar mi opinión sobre decisiones del fraccionamiento.

**Criterios de aceptación:**
- El residente puede consultar las votaciones abiertas.
- El sistema muestra la pregunta y las opciones disponibles.
- El sistema registra como máximo un voto por residente en cada votación.
- Una votación cerrada no acepta nuevos votos.

**INVEST:** Puede construirse sin depender del directorio, los detalles de consulta son negociables, facilita participación, es estimable, su alcance está limitado a votar y consultar y se prueba con intentos de voto repetido y votación cerrada.

### 5.3 Sprint Goal del primer sprint

**Sprint 1 (duración propuesta: 2 semanas):** construir la base de acceso al sistema para que un usuario registrado pueda iniciar sesión y visualizar únicamente las opciones correspondientes a su rol.

**Historias incluidas:**
- HU-01 – Inicio de sesión.
- Parte inicial de HU-02 – Preparación de la asociación entre residente y vivienda, como trabajo técnico habilitador; la consulta de cuotas se realizará en un sprint posterior.

**Resultado esperado del Sprint:** una versión ejecutable con inicio y cierre de sesión, validación de credenciales, roles de residente y administrador y pruebas básicas de acceso.

---

## 6. Git y GitHub

### 6.1 Organización sugerida del repositorio

```text
sistema-fraccionamiento/
├── README.md
├── proyecto-final.md
├── diagramas/
│   ├── diagramas.drawio
│   ├── diagrama-casos-uso.png
│   ├── diagrama-clases.png
│   ├── diagrama-secuencia.png
│   ├── diagrama-wbs.png
│   └── cronograma-gantt.png
└── evidencias/
    └── pruebas/
```

### 6.2 Flujo de trabajo solicitado

1. Crear el repositorio en GitHub.
2. Crear y cambiar a la rama `proyecto-final`.
3. Agregar el documento y los diagramas por partes.
4. Realizar commits pequeños que describan cada avance.
5. Subir la rama al repositorio remoto.
6. Abrir un Pull Request desde `proyecto-final` hacia `main`.
7. Dejar el Pull Request abierto para revisión; **no realizar el merge**, porque la instrucción del profesor indica que no se debe fusionar.

### 6.3 Ejemplo de comandos

```bash
git checkout -b proyecto-final

git add proyecto-final.md
git commit -m "docs: agrega descripcion y modelo de ciclo de vida"

git add diagramas/
git commit -m "docs: agrega diagramas del sistema"

git add proyecto-final.md
git commit -m "docs: completa requerimientos y planificacion"

git push -u origin proyecto-final
```

Después, en GitHub, seleccionar **Compare & pull request**, verificar que la rama base sea `main` y la rama de comparación sea `proyecto-final`, y crear el Pull Request sin presionar **Merge pull request**.

---

## 7. Preparación para la defensa oral (5 a 8 minutos)

### Guion sugerido

**1. Presentación (30–45 segundos)**  
Mi proyecto es un Sistema Integral de Administración de Fraccionamientos. Consiste en una aplicación web y móvil para centralizar procesos administrativos y mejorar la comunicación entre los residentes y la mesa directiva.

**2. Problema y solución (45–60 segundos)**  
Actualmente, los avisos, pagos, reportes y solicitudes pueden manejarse por diferentes medios. El sistema busca reunir esas actividades en una sola plataforma, con acceso según el tipo de usuario.

**3. Funciones principales (45–60 segundos)**  
Incluye control de acceso, cuotas de mantenimiento, comunicados y eventos, reportes, emergencias, votaciones, directorio, mapa e información de la mesa directiva.

**4. Modelo de ciclo de vida (45–60 segundos)**  
Elegí el modelo incremental porque permite entregar el sistema por módulos. Primero se desarrolla la base de usuarios y acceso, después las funciones administrativas y finalmente los módulos de participación y seguridad. Así se pueden probar los incrementos y recibir retroalimentación.

**5. Requerimientos y diseño (60–90 segundos)**  
Los requerimientos funcionales describen las acciones que permite el sistema y los no funcionales establecen condiciones medibles, como seguridad, rendimiento, disponibilidad y compatibilidad. Los diagramas muestran cómo interactúan los actores, cómo se organizan las clases y cómo ocurre el registro de una incidencia.

**6. Planificación y Scrum (60–90 segundos)**  
El trabajo se dividió en paquetes mediante el WBS y se organizó en un cronograma de 12 semanas. Se identificaron riesgos como cambios de requerimientos, accesos no autorizados y fallas en alertas. Para Scrum se definió un Product Goal y seis historias de usuario. El primer Sprint se enfoca en el acceso y los roles.

**7. Cierre (15–30 segundos)**  
Con este proyecto se busca ofrecer una herramienta organizada, segura y ampliable que facilite la administración del fraccionamiento y la participación de sus residentes.

### Preguntas probables del profesor

**¿Por qué elegiste el modelo incremental?**  
Porque el sistema tiene varios módulos que pueden desarrollarse y probarse por etapas. Así se entrega primero una versión básica y después se agregan funciones sin esperar a que todo esté terminado.

**Si cambia un requisito, ¿qué partes del documento tendrías que corregir?**  
Primero actualizaría la sección de requerimientos. Después revisaría los casos de uso, clases o secuencias relacionadas, las historias de usuario, el WBS, el cronograma y los riesgos si el cambio afecta tiempos o alcance.

**¿Cuál es tu riesgo más importante y qué harías para reducirlo?**  
Considero que uno de los más importantes es el acceso no autorizado a la información de los residentes. Lo reduciría mediante contraseñas protegidas con hash, permisos por rol, conexiones HTTPS, validación de datos y pruebas de seguridad.

**Elige una historia y explica por qué cumple INVEST.**  
La historia de inicio de sesión cumple INVEST porque puede desarrollarse de manera independiente, sus detalles de interfaz pueden negociarse, aporta valor al proteger el sistema, se puede estimar, tiene un alcance pequeño y se puede probar con credenciales correctas e incorrectas.

**¿Por qué se necesitan requerimientos no funcionales?**  
Porque no basta con que el sistema tenga funciones; también debe cumplir condiciones de calidad medibles, como proteger contraseñas, responder dentro de un tiempo definido y funcionar en los dispositivos establecidos.

---

## 8. Conclusión

El Sistema Integral de Administración de Fraccionamientos propone centralizar en una sola plataforma los procesos de comunicación, administración y participación vecinal. La aplicación permitirá que los residentes consulten información y realicen solicitudes, mientras que la mesa directiva podrá administrar los datos y dar seguimiento a las actividades.

El modelo incremental facilita construir el producto por etapas, validar cada entrega y reducir riesgos. Los requerimientos verificables, diagramas, WBS, cronograma, análisis de riesgos e historias de usuario proporcionan una guía para organizar el desarrollo y evaluar sus resultados.

**Nota de alcance:** este documento representa una propuesta académica de planificación y diseño. Las integraciones reales de pagos, notificaciones externas, servicios de emergencia y mapas deberán definirse y validarse antes de una implementación productiva.
