# Punto 2 — Respuestas de entrevista

Resolver las preguntas de `entrevistas/preguntas-arquitecto-junior.md`.

### 1. Elegir un principio SOLID, explicar en qué consiste, describir un caso en el que se viola y cómo corregirlo.

**Principio elegido:** **Principio de Responsabilidad Única (SRP — *Single Responsibility Principle*)**, aunque también se relaciona estrechamente con el **Principio de Inversión de Dependencias (DIP)**.

- **¿En qué consiste el SRP?**  
  Formulado por Robert C. Martin, establece que un módulo, clase o componente debe tener **una única razón para cambiar**, lo que significa que debe responder a un solo actor o responsabilidad cohesiva dentro del sistema. Cuando una misma clase mezcla lógica de reglas de negocio, consultas SQL y envío de correos electrónicos, cualquier cambio técnico en uno de esos aspectos obliga a modificar y volver a probar toda la clase.

- **Caso en el que se viola (aplicado a un sistema como InvestigaPB):**  
  Supongamos que en el backend creamos una única clase llamada `PropuestaService` cuyo método `avalarPropuesta(idPropuesta, idDirector)` hace todo al mismo tiempo:
  1. Valida la regla de negocio (verificar que la propuesta esté en estado `EN_AVAL` y que quien avala sea el director del grupo).
  2. Abre una conexión JDBC y escribe directamente la sentencia SQL `UPDATE propuestas SET estado = 'EN_EVALUACION' WHERE id = ?`.
  3. Configura los parámetros del servidor SMTP institucional (host, puerto, credenciales), arma una plantilla HTML y envía el correo de notificación al Comité de Investigación.

  **¿Por qué viola SRP?** Porque esa clase tiene **tres razones distintas para cambiar**: (1) si el comité académico modifica las reglas o estados de transición de una propuesta, (2) si el equipo de base de datos cambia el esquema de tablas o el motor SQL, y (3) si el área de TI de la universidad cambia el servidor de correo SMTP por una API REST de mensajería. Además, un error formateando el correo puede romper o retrasar la transacción de negocio, y resulta muy difícil escribir pruebas unitarias de la regla de aval sin conectarse a una base de datos real y disparar correos reales.

- **¿Cómo corregirlo?**  
  Separando cada responsabilidad en componentes cohesivos que se comunican mediante interfaces claras (tal como se modeló en el diagrama de componentes UML de InvestigaPB):
  1. **`MotorReglasYEstados` (o `AvalarPropuestaUseCase`):** Contiene únicamente la regla de negocio de transición (`EN_AVAL` → `EN_EVALUACION` o devolución a `BORRADOR`).
  2. **`RepositorioPropuestas` (implementa `IPersistenciaPropuestas`):** Se encarga exclusivamente de guardar y consultar la propuesta en la base de datos relacional.
  3. **`AdaptadorCorreo` (implementa `INotificacionCorreo`):** Encapsula los detalles técnicos del envío de correo institucional.

  De esta manera, cada clase tiene una sola razón para cambiar, el código es desacoplado y se puede probar la lógica del aval en milisegundos usando objetos simulados (*mocks*) para la base de datos y el correo.

---

### 2. ¿Qué es la inyección de dependencias (Dependency Injection)? ¿En qué escenarios usarla?

- **¿Qué es la Inyección de Dependencias (DI)?**  
  Es un patrón de diseño y una forma concreta de aplicar la **Inversión de Control (IoC)** y el **Principio de Inversión de Dependencias (DIP)**. Consiste en que una clase **no instancia por sí misma** los objetos de los que depende para trabajar (no hace `new ConexionPostgres()` ni `new ClienteSmtpCorreo()` dentro de su código), sino que **los recibe desde el exterior** (a través de su constructor, de un método *setter* o de un contenedor/framework como Spring, .NET DI o FastAPI) referenciados preferiblemente mediante una abstracción o interfaz.

  Por ejemplo, en lugar de escribir:
  ```java
  public class GestorPropuestas {
      private final SmtpCorreoClient correo = new SmtpCorreoClient("smtp.pascualbravo.edu.co", 587);
  }
  ```
  Se declara la dependencia sobre una interfaz y se inyecta por constructor:
  ```java
  public class GestorPropuestas {
      private final INotificacionCorreo notificador;

      public GestorPropuestas(INotificacionCorreo notificador) {
          this.notificador = notificador;
      }
  }
  ```

- **¿En qué escenarios usarla?**
  1. **Integración con infraestructura y servicios externos:** Cuando la lógica de negocio necesita interactuar con bases de datos relacionales, proveedores de correo institucional, pasarelas de pago o APIs externas. Inyectar estas dependencias permite cambiar la tecnología subyacente (por ejemplo, pasar de un cliente SMTP a un servicio cloud de correo) sin modificar la clase de negocio.
  2. **Automatización de pruebas unitarias y de integración (*Testing*):** Es el escenario más frecuente. Permite inyectar un `FakeNotificacionCorreo` o un *mock* durante las pruebas unitarias para verificar que al cambiar una propuesta a `APROBADO` se invoca el envío de correo, sin necesidad de enviar correos reales durante la ejecución de los tests.
  3. **Comportamientos intercambiables según el entorno o configuración:** Cuando en el entorno de desarrollo local (`dev`) queremos usar un servicio que solo imprime las notificaciones en consola o guarda datos en memoria, mientras que en producción (`prod`) se inyecta la implementación real conectada al servidor de la universidad.
  4. **Aplicaciones empresariales mantenibles por equipos:** Donde distintas capas (controladores REST, servicios de dominio, repositorios) deben mantenerse desacopladas y gestionadas en su ciclo de vida (por ejemplo, instancias *Singleton* o por petición HTTP *Request-scoped*).

---

### 3. ¿Cuál es la diferencia entre complejidad esencial y complejidad accidental? Dar un ejemplo de complejidad accidental introducida por una mala decisión de diseño.

Esta distinción fue introducida por Fred Brooks en su ensayo *"No Silver Bullet"* (1986):

- **Complejidad esencial (inherente al problema de negocio):**  
  Es la dificultad propia e inevitable del dominio que estamos resolviendo. No importa qué lenguaje de programación, framework o arquitectura elijamos: esa complejidad seguirá existiendo porque forma parte de las reglas de la realidad.  
  *En InvestigaPB, la complejidad esencial incluye:* que una propuesta deba pasar por los estados `BORRADOR` → `EN_AVAL` → `EN_EVALUACION` → `APROBADO | RECHAZADO`, que sin el aval del director nunca pueda llegar al comité, que una propuesta devuelta pueda corregirse y reenviarse, y que deba notificarse cada cambio de estado relevante. Eliminar cualquiera de esas reglas no "simplifica el código", sino que deja el problema sin resolver.

- **Complejidad accidental (introducida por la solución técnica o por nosotros):**  
  Es toda la dificultad adicional que no proviene del problema del usuario, sino de las herramientas, tecnologías, estructuras de código o decisiones arquitectónicas que elegimos al construir el software. A diferencia de la esencial, la complejidad accidental **sí se puede y se debe reducir** con un buen diseño.

- **Ejemplo de complejidad accidental por una mala decisión de diseño:**  
  Imaginemos que para desarrollar **InvestigaPB** —que es un sistema interno universitario con un flujo transaccional claro de registro, aval y evaluación en comité, usado por investigadores y un comité académico— el equipo toma la mala decisión de **sobre-ingeniería (*over-engineering*)** de dividirlo desde el primer día en **12 microservicios independientes** (un microservicio para usuarios, otro para borradores, otro para avales, otro para comité, otro para auditoría), cada uno con su propia base de datos NoSQL, sincronizados mediante un clúster de Apache Kafka y desplegados en Kubernetes.  
  
  **¿Qué complejidad accidental introduce esa decisión?**
  - Una regla que en una API modular con base de datos relacional se garantiza con una simple restricción y transacción ACID (`sin aval del director la propuesta no pasa al comité`), ahora exige manejar consistencia eventual, transacciones distribuidas (patrón Saga), colas de mensajes duplicados, latencia de red entre servicios y sincronización de esquemas.
  - El equipo terminará dedicando el 80 % de su tiempo a depurar problemas de infraestructura y mensajería distribuida que el negocio jamás necesitó, en lugar de entregar el flujo web que pide la universidad.

---

### 4. Explicar el modelo de vistas 4+1 de Kruchten. ¿Para qué sirve cada vista?

El **modelo de vistas 4+1**, propuesto por Philippe Kruchten (1995), plantea que la arquitectura de un sistema de software no se puede representar en un único diagrama gigante porque distintos interesados (*stakeholders*: usuarios, desarrolladores, arquitectos, ingenieros de infraestructura) necesitan observar preocupaciones diferentes. Por ello organiza la arquitectura en **cuatro vistas concurrentes articuladas alrededor de una quinta vista (+1) de escenarios**:

1. **Vista Lógica (*Logical View*):**  
   - **¿Para qué sirve?** Describe la estructura funcional del sistema: cómo se descompone el dominio en abstracciones clave (clases, módulos, paquetes, entidades y estados) para satisfacer los requisitos funcionales.  
   - **Interesados principales:** Analistas de dominio, arquitectos y desarrolladores.  
   - **Diagramas típicos / Ejemplo en InvestigaPB:** Diagramas de clases y de estados UML (por ejemplo, la entidad `Propuesta` y su ciclo de estados `BORRADOR`, `EN_AVAL`, `EN_EVALUACION`, `APROBADO`, `RECHAZADO`).

2. **Vista de Procesos (*Process View*):**  
   - **¿Para qué sirve?** Muestra el comportamiento dinámico del sistema en tiempo de ejecución: flujos de trabajo, concurrencia, hilos, comunicación síncrona o asíncrona entre procesos y manejo de transacciones. Evalúa atributos de calidad como rendimiento, disponibilidad e integridad.  
   - **Interesados principales:** Arquitectos e integradores de sistemas.  
   - **Diagramas típicos / Ejemplo en InvestigaPB:** Diagramas de secuencia o actividad UML y modelos BPMN que muestran cómo fluye la solicitud desde que el investigador envía la propuesta hasta que la API actualiza el estado y dispara la notificación al correo institucional.

3. **Vista de Desarrollo o Implementación (*Development / Implementation View*):**  
   - **¿Para qué sirve?** Describe cómo se organiza estáticamente el software en el entorno de desarrollo: componentes, capas, librerías, subsistemas, interfaces provistas/requeridas y dependencias de compilación.  
   - **Interesados principales:** Programadores y líderes técnicos (para organizar el repositorio y dividir tareas).  
   - **Diagramas típicos / Ejemplo en InvestigaPB:** El Diagrama de Componentes UML (`Portal Web`, `API InvestigaPB` con sus módulos internos, `Base de Datos Relacional` y `AdaptadorCorreo`).

4. **Vista Física o de Despliegue (*Physical / Deployment View*):**  
   - **¿Para qué sirve?** Muestra cómo se mapean los componentes de software sobre la infraestructura física o virtual: servidores, nodos de red, motores de base de datos, contenedores y protocolos de comunicación entre máquinas. Evalúa escalabilidad, seguridad física y topología.  
   - **Interesados principales:** Ingenieros de infraestructura, DevOps y administradores de servidores.  
   - **Diagramas típicos / Ejemplo en InvestigaPB:** Diagrama de despliegue UML o la Capa de Tecnología en ArchiMate (el **Servidor de la Universidad**, el **Motor de Base de Datos Relacional** y el **Servidor de Correo Institucional**).

5. **Vista +1: Vista de Escenarios o Casos de Uso (*Scenarios / Use Case View*):**  
   - **¿Para qué sirve?** Es el punto de unión y validación de las cuatro vistas anteriores. Toma los casos de uso o flujos críticos del negocio (por ejemplo: *"El investigador envía una propuesta, el director la avala y el comité la aprueba"*) y verifica que los elementos lógicos, los procesos en ejecución, los componentes de código y los servidores físicos trabajen juntos de forma coherente sin dejar vacíos arquitectónicos.

---

### 5. Explicar el patrón Strategy. ¿Cuándo usarlo y qué ventaja tiene frente a muchos `if/else` o `switch`?

- **¿Qué es el patrón Strategy?**  
  Es un patrón de diseño de comportamiento (GoF) que permite **definir una familia de algoritmos o reglas de negocio, encapsular cada uno en su propia clase separada y hacerlos intercambiables en tiempo de ejecución** a través de una interfaz común. La clase principal (*Contexto*) no implementa los algoritmos directamente, sino que mantiene una referencia a la interfaz `Strategy` y delega en ella la ejecución.

- **¿Cuándo usarlo?**
  1. Cuando un mismo proceso tiene múltiples variantes de un algoritmo o regla de validación/cálculo que cambian según el tipo de solicitud, el rol o el contexto (por ejemplo, en un módulo de evaluación de proyectos donde los criterios de puntaje cambien según si la propuesta es de *Investigación Aplicada*, *Innovación Tecnológica* o *Semillero Estudiantil*, o cuando existen distintos canales de notificación como Correo, SMS o Push).
  2. Cuando tenemos bloques extensos de condicionales (`if / else if / else` o `switch`) que seleccionan qué comportamiento ejecutar y ese bloque se modifica cada vez que aparece una nueva variante.
  3. Cuando queremos aislar la lógica compleja de cada algoritmo para poder probarla de forma unitaria e independiente.

- **¿Qué ventajas tiene frente a muchos `if/else` o `switch`?**
  1. **Cumplimiento del Principio Abierto/Cerrado (OCP — *Open/Closed Principle*):** Con un bloque `if/else` o `switch`, cada vez que la universidad agrega una nueva modalidad de evaluación o un nuevo canal de notificación hay que abrir y modificar la clase central, arriesgándose a introducir errores en las ramas que ya funcionaban. Con **Strategy**, el contexto queda *cerrado a modificación* y *abierto a extensión*: basta con crear una nueva clase que implemente la interfaz (ej. `EvaluacionInnovacionStrategy`) sin tocar las demás.
  2. **Reducción de la complejidad ciclomática y mayor legibilidad:** Elimina métodos gigantescos de cientos de líneas con condicionales anidados; cada estrategia es una clase pequeña, cohesiva y fácil de leer.
  3. **Facilidad de pruebas unitarias (*Testability*):** Se puede escribir un test específico para cada estrategia por separado, e inyectar una estrategia simulada (*mock*) al probar la clase de contexto.
  4. **Intercambio dinámico en tiempo de ejecución:** Permite cambiar el comportamiento del objeto en caliente inyectando otra estrategia sin necesidad de reescribir el flujo de control.

---

### 6. Diferenciar Adapter y Facade. Si hubiera que integrar un proveedor externo (pagos, correo, identity provider), ¿cuál elegir y por qué?

Ambos son patrones estructurales (GoF) que actúan como envoltorios (*wrappers*), pero resuelven problemas distintos:

| Criterio | Patrón **Adapter** (Adaptador) | Patrón **Facade** (Fachada) |
|---|---|---|
| **Intención principal** | **Hacer compatibles dos interfaces incompatibles.** Traduce las llamadas de una interfaz que nuestro dominio espera hacia la interfaz específica que ofrece un tercero o clase existente. | **Simplificar el uso de un subsistema complejo.** Ofrece una interfaz única, sencilla y de alto nivel sobre un conjunto amplio de clases, librerías o pasos internos. |
| **Enfoque sobre la interfaz** | Se ajusta a un **contrato ya definido** por nuestro sistema (por ejemplo, implementa la interfaz `INotificacionCorreo` de nuestro dominio). | Define una **nueva interfaz simplificada** para ocultar la complejidad interna de varias clases que ya colaboran entre sí. |
| **Motivo de uso** | Desacoplar el núcleo del sistema respecto a la API particular de un proveedor externo o componente legado. | Reducir el acoplamiento entre un cliente y decenas de objetos internos de una librería o módulo complejo. |

- **Si hubiera que integrar un proveedor externo (pagos, correo institucional o *identity provider*), ¿cuál elegir y por qué?**

  **Elegiría el patrón Adapter** (apoyado en el principio de Inversión de Dependencias, tal como se hace en la arquitectura Ports & Adapters / Hexagonal).

  **¿Por qué?**
  1. **Protección del dominio frente a cambios de proveedor:** Cuando integramos un servicio externo —como el **Correo Institucional** en InvestigaPB, una pasarela de pagos (Stripe, Wompi, PayU) o un *Identity Provider* (Azure AD, Google Workspace, Keycloak)—, nuestro núcleo de negocio (`MotorReglasYEstados`) **no debe conocer** las clases, estructuras JSON, códigos de error ni librerías propias de ese proveedor. Nuestro dominio define su propia interfaz según lo que necesita el negocio (por ejemplo, `INotificacionCorreo.notificarCambioEstado(destinatario, codigoPropuesta, nuevoEstado)`).
  2. **Traducción e intercambiabilidad:** Luego construimos un **Adapter** concreto (por ejemplo, `SmtpInstitucionalCorreoAdapter` o `SendGridCorreoAdapter`) que implementa `INotificacionCorreo` y traduce nuestra llamada de dominio al protocolo exacto que exige el proveedor externo (armar el comando SMTP o la petición HTTP con sus cabeceras y autenticación). Si mañana la universidad cambia su plataforma de correo o de pagos, el núcleo de la aplicación no sufre ningún cambio: únicamente se escribe o ajusta el nuevo **Adapter**.

  *(Nota complementaria: Si el SDK del proveedor externo fuera internamente muy enredado —por ejemplo, si obligara a instanciar diez objetos distintos de sesión, certificados MIME, colas de transporte y plantillas—, dentro de la implementación de nuestro **Adapter** podemos apoyarnos en una **Facade** interna para agrupar esos pasos, pero de cara a nuestra arquitectura el patrón que integra y desacopla al proveedor externo es **Adapter**).*
