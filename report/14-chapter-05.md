Capítulo V: Product Implementation, Validation & Deployment



## 5.1. Software Configuration Management.

En esta sección se describen las decisiones, convenciones y principios adoptados por el equipo de **Market-Labs** para garantizar la coherencia, trazabilidad y control de versiones durante el ciclo de vida del desarrollo de la solución **MarketGo**. Se establecen los lineamientos para la configuración del entorno de desarrollo, gestión del código fuente, convenciones de estilo y configuración de despliegue orientada a la nube.


### 5.1.1. Software Development Environment Configuration.

Se especifican los productos de software utilizados durante el ciclo de vida del proyecto, organizados por disciplinas técnicas para asegurar la estandarización del entorno entre los desarrolladores de MarketGo.


#### Project Management
* **Jira:** Empleado para la organización visual del flujo de trabajo diario y la priorización rápida de tareas durante el desarrollo de los módulos de inventario y pedidos (Atlassian, s. f.).
  * **Ruta:** [https://trello.com/invite/b/6aaf23b3497a9f7b08a946ed/ATTIc6df49d5561e92016f5670f633077371DA4CB5DA/marketgo](https://trello.com/invite/b/6aaf23b3497a9f7b08a946ed/ATTIc6df49d5561e92016f5670f633077371DA4CB5DA/marketgo)
 

#### Product UX/UI Design
1. **LucidChart:** Pizarra colaborativa usada para el Design-Level EventStorming de MarketGo y la identificación de eventos de inventario y abastecimiento.
2. **Figma:** Herramienta principal para el diseño de la landing page y la plataforma web de gestión, incluyendo el diseño del sistema de diseño (Design System).
3. **Structurizr:** Utilizado para el modelado de la arquitectura de software mediante diagramas C4 y diagramas de base de datos relacional.


#### Software Development
1. **GitHub:** Hosting de repositorios bajo la organización Market-Labs. Implementación de GitFlow para separar las funcionalidades de inventario, compras y reportes (GitHub, s. f.).
2. **WebStorm:** IDE especializado para el desarrollo del Frontend de MarketGo, optimizando la codificación con Vue.js y la gestión de estilos.
3. **JetBrains Rider:** IDE principal para el desarrollo del Backend robusto basado en .NET/C#, facilitando la integración con servicios de base de datos y lógica de negocio.
4. **Vue.js Framework:** Framework de JavaScript elegido para construir la interfaz de la aplicación web de MarketGo (Vue.js, s. f.-a).
5. **ASP.NET Core / C# sobre .NET 10:** Tecnología de backend para garantizar la escalabilidad, seguridad transaccional en las órdenes de pedido y alto rendimiento.


#### Software Testing
* **Lenguaje Gherkin:** Utilizado para definir los criterios de aceptación en formato Given-When-Then de pedidos e inventario (Cucumber, s. f.).


#### Software Documentation
* **Swagger / OpenAPI:** Generación de documentación interactiva para que el equipo de Frontend pueda consumir los servicios de pedidos y proveedores de forma eficiente.

---

### 5.1.2. Source Code Management.

Se establecen los repositorios oficiales de la solución MarketGo para garantizar la integridad del código fuente.


#### Repositorios del Proyecto
<table>
  <thead>
    <tr>
      <th>Producto</th>
      <th>URL del Repositorio</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Organización Market-Labs</td>
      <td><a href="https://github.com/Market-Labs">https://github.com/Market-Labs</a></td>
    </tr>
    <tr>
      <td>Landing Page</td>
      <td><a href="https://github.com/Market-Labs/landign-page">https://github.com/Market-Labs/landign-page</a></td>
    </tr>
    <tr>
      <td>Frontend Web Application</td>
      <td><a href="https://github.com/Market-Labs/front-end">https://github.com/Market-Labs/front-end</a></td>
    </tr>
    <tr>
      <td>Backend Web Services</td>
      <td><a href="https://github.com/Market-Labs/backend.git">https://github.com/Market-Labs/backend.git</a></td>
    </tr>
  </tbody>
</table>


#### GitFlow Workflow and Collaboration Strategy

Para asegurar una colaboración organizada, evitar conflictos en el código y mantener una integración continua clara, el equipo de **MarketLab** aplica **GitFlow** como flujo de trabajo de ramificación para el desarrollo de la landing page de **MarketGo**.

La estrategia de colaboración se define de la siguiente manera:


- **main:** Rama que contiene la versión estable y lista para producción de la landing page. Solo recibe integraciones finales desde `develop` cuando los cambios han sido revisados, probados y aprobados.

- **develop:** Rama principal de integración. En esta rama se unifican las funcionalidades terminadas antes de ser promovidas a `main`.

- **feature/<section>:** Ramas temporales creadas a partir de `develop` para aislar el desarrollo de cada sección o mejora de la landing page.  
  Ejemplos:
  - `feature/home-section`
  - `feature/product-information-section`
  - `feature/video-section`
  - `feature/pricing-section`
  - `feature/contact-section`

- **hotfix/<issue>:** Ramas creadas desde `main` para corregir errores críticos detectados en la versión estable de la landing page.

El flujo de trabajo establece que cada rama `feature` debe integrarse a `develop` mediante **Pull Request (PR)** en GitHub, permitiendo revisión de código antes de aprobar la integración.

Cada commit debe seguir la convención de **Conventional Commits**, permitiendo una trazabilidad clara de los cambios realizados en el proyecto.

Ejemplos:

- `feat(home): implement hero section`
- `feat(contact): complete contact landing section`
- `fix(contact): polish mobile section layout`
- `refactor(landing): align Vue sections with mockups`
- `docs(readme): update GitFlow workflow`


### 5.1.3. Source Code Style Guide & Conventions.

En esta sección se establecen las convenciones de estilo y nomenclatura adoptadas para los lenguajes utilizados en el proyecto MarketGo: HTML, CSS, JavaScript, TypeScript (Vue.js), C# (.NET 10) y Gherkin. Se aplica nomenclatura en inglés para todos los elementos del código, siguiendo el Ubiquitous Language definido para el dominio de inventario y abastecimiento.


#### Referencias de Guías de Estilo Adoptadas


| Lenguaje/Tecnología | Guía de Estilo |
| :--- | :--- |
| HTML/CSS | [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html) (Google, s. f.-a) |
| JavaScript | [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html) (Google, s. f.-b) |
| TypeScript / Vue.js | [Vue.js Priority A Guide](https://vuejs.org/style-guide/rules-essential.html) (Vue.js, s. f.-b) |
| C# / .NET | [Microsoft C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) (Microsoft, s. f.) |
| Gherkin | [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/) (Cucumber, s. f.) |

Se utiliza nomenclatura en inglés relacionada con las entidades del dominio de la landing page y la plataforma MarketGo, manteniendo nombres claros, consistentes y alineados al producto.

| Elemento                     | Convención             | Ejemplo                                             |
| :--------------------------- | :--------------------- | :-------------------------------------------------- |
| Componentes Vue              | PascalCase             | `HomeSection.vue`, `PricingSection.vue`             |
| Archivos de estilos CSS      | kebab-case             | `home-section.css`, `pricing-section.css`           |
| Variables / Métodos TS       | camelCase              | `activeSection`, `scrollToSection()`                |
| Constantes                   | SCREAMING_SNAKE_CASE   | `DEFAULT_LOCALE`, `CONTACT_EMAIL`                   |
| Rutas / IDs de secciones     | kebab-case             | `product-information`, `contact-section`            |
| Claves de i18n               | camelCase / dot.case   | `home.title`, `pricing.professionalPlan`            |
| Ramas Git feature            | kebab-case             | `feature/home-section`, `feature/contact-section`   |
| Commits                      | Conventional Commits   | `feat(home): implement hero section`                |


#### Sangría y Formato
* Se aplica una indentación de dos espacios para archivos web (HTML, CSS, TS) y de cuatro espacios para C# (estándar de Rider/Visual Studio).
* Las llaves de apertura en C# se colocan en una nueva línea (Estilo Allman), mientras que en TS/JS van en la misma línea (Estilo K&R).

---

### 5.1.4. Software Deployment Configuration.

Los componentes publicados de MarketGo se distribuyen entre Vercel y Enzonic Databases:

#### Landing Page - Vercel
* **URL:** https://landing-page-tawny-gamma-97.vercel.app/

#### Frontend Web Application - Vercel
* **URL:** https://front-end-tan-kappa-94.vercel.app/
* **Evidencia:** dashboard del administrador en la ruta `/home`, incluido en 5.2.3.5.

#### Backend Web Services - Vercel
* **URL:** https://marketgo-backend.vercel.app/
* **Evidencia:** panel de despliegue de producción de Vercel incluido en 5.2.3.7.

#### Base de datos - Enzonic Databases
* **Servicio:** instancia `marketgo-sql` de MySQL 8.4.
* **Evidencia:** panel de la instancia incluido en 5.2.3.7.

## 5.2. Landing Page, Services & Applications Implementation.


### 5.2.1. Sprint 1.


#### 5.2.1.1. Sprint Planning 1.

F

| **Sprint Planning Sprint 1** |  |
|---|---|
| **Sprint Planning Background** |  |
| Date | 05/04/2026 |
| Time | 10:00 p.m. |
| Location | Discord / WhatsApp |
| Prepared By | Albino Florencio Cáceres Pizarro |
| Attendees | Albino Florencio Cáceres Pizarro<br>Matias Daniel Huaranga Romero<br>Winnie Lisbeth Merino Ordinola<br>Andre Sebastian Quispe Almonacid<br>Alexis Calin Torres Huaman |
| **Sprint Goal & User Stories** |  |
| **Sprint 1 Goal** | Our focus is on delivering the first marketing landing page of MarketGo, a product by MarketLab, that clearly communicates the value proposition regarding inventory management, batch tracking, product conservation alerts, and supplier-minimarket coordination.<br><br>We believe it delivers a clear, professional first impression for minimarket owners, administrators, and organic product providers, helping them understand how MarketGo centralizes daily inventory operations and improves operational traceability.<br><br>This will be confirmed when users can navigate through all core sections of the landing page, including Home, Product Description, Videos, Plans, and Contact, and can seamlessly request more information or contact the MarketLab team. |
| Sprint 1 Velocity | 14 Story Points |

<p>
  <strong>Repositorio:</strong>
  <a href="https://github.com/Market-Labs/landign-page">
    https://github.com/Market-Labs/landign-page
  </a>
</p>


#### 5.2.1.2. Aspect Leaders and Collaborators.

<p>
Esta matriz <strong>LACX</strong> identifica los aspectos principales del sprint y asigna responsabilidades de Líder (L) y Colaborador (C) para organizar al equipo de <strong>MarketLab</strong> durante el desarrollo de la landing page de <strong>MarketGo</strong>.
</p>

<table border="1" cellpadding="4" cellspacing="0" align="center">
  <thead>
    <tr>
      <th>Team Member</th>
      <th>Aspect: UI/UX & Visual Design</th>
      <th>Aspect: Vue Structure & Components</th>
      <th>Aspect: Content & i18n</th>
      <th>Aspect: GitFlow & Deployment</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Cáceres Pizarro, Albino Florencio</td>
      <td>L</td>
      <td>C</td>
      <td>C</td>
      <td>L</td>
    </tr>
    <tr>
      <td>Huaranga Romero, Matias Daniel</td>
      <td>C</td>
      <td>L</td>
      <td>C</td>
      <td>C</td>
    </tr>
    <tr>
      <td>Merino Ordinola, Winnie Lisbeth</td>
      <td>C</td>
      <td>C</td>
      <td>L</td>
      <td>C</td>
    </tr>
    <tr>
      <td>Quispe Almonacid, Andre Sebastian</td>
      <td>C</td>
      <td>C</td>
      <td>C</td>
      <td>C</td>
    </tr>
    <tr>
      <td>Torres Huaman, Alexis Calin</td>
      <td>C</td>
      <td>C</td>
      <td>C</td>
      <td>C</td>
    </tr>
  </tbody>
</table>


#### 5.2.1.3. Sprint Backlog 1.

El Sprint Backlog agrupa las tareas iniciales correspondientes al diseño, desarrollo y documentación de la landing page de **MarketGo**, producto de **MarketLab** orientado a la gestión de inventario, lotes, conservación y abastecimiento de productos orgánicos para minimarkets.

<div align="center">
    <img src="assets/chapter-05/sprintb1.png" alt="Sprint 1 Board Screenshot" width="100%">
  <p><em>Figura: Tablero del Sprint 1 en Jira Software (Proyecto MarketGo)</em></p>
</div>


| <small>User Story Id</small> | <small>Title</small> | <small>Task Id</small> | <small>Title</small> | <small>Description</small> | <small>Estimation (Hours)</small> | <small>Assigned To</small> | <small>Status</small> |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| <small>**US00**</small> | <small>Landing Page Base</small> | <small>T001</small> | <small>Implementación de Home Section</small> | <small>Desarrollo de la sección principal de la landing page en Vue, presentando la propuesta de valor de MarketGo para minimarkets.</small> | <small>4h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>Done</small> |
| <small>**US00**</small> | <small>Product Information</small> | <small>T002</small> | <small>Maquetación de descripción del producto</small> | <small>Implementación de la sección informativa sobre inventario, lotes, alertas de conservación, pedidos y accesos por rol.</small> | <small>4h</small> | <small>Huaranga Romero, Matias Daniel</small> | <small>Done</small> |
| <small>**US00**</small> | <small>Videos Section</small> | <small>T003</small> | <small>Implementación de sección de videos</small> | <small>Desarrollo del apartado visual para presentar al equipo y mostrar el funcionamiento general de MarketGo.</small> | <small>3h</small> | <small>Merino Ordinola, Winnie Lisbeth</small> | <small>Done</small> |
| <small>**US00**</small> | <small>Pricing Section</small> | <small>T004</small> | <small>Implementación de planes</small> | <small>Maquetación de los planes Básico, Profesional y Empresarial, incluyendo precios, beneficios y llamadas a la acción.</small> | <small>3h</small> | <small>Quispe Almonacid, Andre Sebastian</small> | <small>Done</small> |
| <small>**US00**</small> | <small>Contact Section</small> | <small>T005</small> | <small>Implementación del formulario de contacto</small> | <small>Desarrollo de la sección de contacto con datos del equipo, formulario para minimarkets y aceptación de política de privacidad.</small> | <small>4h</small> | <small>Torres Huaman, Alexis Calin</small> | <small>Done</small> |
| <small>**US00**</small> | <small>Landing Page Architecture</small> | <small>T006</small> | <small>Organización DDD y estructura Vue</small> | <small>Refactorización de carpetas siguiendo una arquitectura orientada por secciones, separando componentes, estilos, assets e internacionalización.</small> | <small>5h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>Done</small> |
| <small>**US00**</small> | <small>GitFlow Setup</small> | <small>T007</small> | <small>Configuración de ramas y commits</small> | <small>Organización de ramas feature, integración en develop y actualización de main aplicando Conventional Commits.</small> | <small>3h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>Done</small> |


#### 5.2.1.4. Development Evidence for Sprint Review.

<p>
  Resumen de los commits más relevantes en el repositorio de la Landing Page de <strong>MarketGo</strong>, producto desarrollado por <strong>MarketLab</strong>.
</p>

<table border="1" cellpadding="4" cellspacing="0">
  <thead>
    <tr>
      <th>Branch</th>
      <th>Commit Id</th>
      <th>Commit Message</th>
      <th>Committed on</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>feature/marketgo-landing-page</td>
      <td><code>d49b631</code></td>
      <td>refactor(landing): align Vue sections with mockups</td>
      <td>19-09-2026</td>
    </tr>
    <tr>
      <td>feature/contact-section</td>
      <td><code>a6446e1</code></td>
      <td>feat(contact): complete contact landing section</td>
      <td>19-09-2026</td>
    </tr>
    <tr>
      <td>feature/contact-section</td>
      <td><code>fbf450a</code></td>
      <td>fix(contact): render email outside i18n parser</td>
      <td>19-09-2026</td>
    </tr>
    <tr>
      <td>develop</td>
      <td><code>1f850de</code></td>
      <td>fix(contact): polish mobile section layout</td>
      <td>19-09-2026</td>
    </tr>
    <tr>
      <td>main</td>
      <td><code>1f850de</code></td>
      <td>fix(contact): polish mobile section layout</td>
      <td>19-09-2026</td>
    </tr>
  </tbody>
</table>


#### 5.2.1.5. Execution Evidence for Sprint Review.

Durante el Sprint 1, el equipo logró implementar con éxito el diseño, maquetación y despliegue de la Landing Page estática de **MarketGo**. A continuación, se presentan las evidencias visuales de la ejecución del producto de software, demostrando el cumplimiento de los Criterios de Aceptación de las Historias de Usuario planificadas:

**Evidencia 1: Home Section y Propuesta de Valor**

Se desarrolló la pantalla de inicio principal destacando la propuesta de valor de **MarketGo**: controlar el inventario antes de que sea tarde mediante alertas de vencimiento, condiciones de conservación y pedidos de abastecimiento para minimarkets orgánicos. La navegación superior permite acceder a las secciones principales de la landing page y el diseño respeta los lineamientos *responsive* para dispositivos móviles.

<div align="center">
  <img src="assets/chapter-05/execution-home.png" loading="lazy" alt="Home Section Evidence" width="90%">
  <p><em>Figura: Vista principal de MarketGo desplegada en la Landing Page.</em></p>
</div>

**Evidencia 2: Sección de Descripción del Producto**

Se maquetó la sección informativa donde se presentan las principales capacidades de **MarketGo**, incluyendo inventario centralizado, control de lotes, alertas inteligentes, pedidos de abastecimiento y accesos por rol. Esta sección permite comunicar de forma clara cómo la plataforma ayuda a centralizar la operación diaria de un minimarket orgánico.

<div align="center">
  <img src="assets/chapter-05/execution-product-information.png" loading="lazy" alt="Product Information Section Evidence" width="90%">
  <p><em>Figura: Sección de descripción del producto y funcionalidades principales.</em></p>
</div>

**Evidencia 3: Sección de Videos**

Se implementó una sección dedicada a presentar al equipo y mostrar el funcionamiento general de **MarketGo** mediante contenido audiovisual. Esta sección permite reforzar la confianza del usuario y explicar visualmente el propósito de la solución.

<div align="center">
  <img src="assets/chapter-05/execution-videos.png" loading="lazy" alt="Videos Section Evidence" width="90%">
  <p><em>Figura: Sección de videos para presentación del equipo y demostración del producto.</em></p>
</div>

**Evidencia 4: Sección de Planes**

Se desarrolló la sección de planes comerciales, presentando las alternativas **Básico**, **Profesional** y **Empresarial**. Cada plan comunica de manera ordenada sus beneficios principales, permitiendo que los minimarkets identifiquen la opción más adecuada según su tamaño y necesidades operativas.

<div align="center">
  <img src="assets/chapter-05/execution-pricing.png" loading="lazy" alt="Pricing Section Evidence" width="90%">
  <p><em>Figura: Sección de planes disponibles para los usuarios de MarketGo.</em></p>
</div>

**Evidencia 5: Sección de Contacto**

Se implementó la sección de contacto, incluyendo información de correo, WhatsApp, horario de atención y un formulario para que los minimarkets interesados puedan solicitar más información o agendar una demostración. Esta sección cumple el objetivo de facilitar la comunicación directa con el equipo de **MarketLab**.

<div align="center">
  <img src="assets/chapter-05/execution-contact.png" loading="lazy" alt="Contact Section Evidence" width="90%">
  <p><em>Figura: Sección de contacto para solicitar información sobre MarketGo.</em></p>
</div>


#### 5.2.1.6. Services Documentation Evidence for Sprint Review.

<p>
  Dado que el Sprint 1 abarca únicamente contenido estático correspondiente a la Landing Page de marketing de <strong>MarketGo</strong>, la implementación y consumo de servicios backend para la gestión de inventario, lotes, conservación, pedidos y proveedores será abordada en sprints posteriores orientados al desarrollo de la plataforma web.
</p>


#### 5.2.1.7. Software Deployment Evidence for Sprint Review.

<p>
  <strong>URL vigente de producción:</strong>
  <a href="https://landing-page-tawny-gamma-97.vercel.app/">
    https://landing-page-tawny-gamma-97.vercel.app/
  </a>
</p>


#### 5.2.1.8. Team Collaboration Insights during Sprint.

<p>
  Durante este primer sprint, el esfuerzo principal del equipo de <strong>MarketLab</strong> se centró en la estructuración del proyecto, el diseño UX/UI, la implementación de la landing page, la organización de ramas mediante GitFlow y la documentación inicial del producto <strong>MarketGo</strong>. Por lo tanto, las evidencias de colaboración presentadas a continuación corresponden al trabajo realizado para construir la presencia digital inicial del producto.
</p>

<p>
  En primer lugar, el <strong>Historial de Commits</strong> del repositorio demuestra que el trabajo fue organizado mediante ramas feature y commits siguiendo la convención de <strong>Conventional Commits</strong>. Durante el sprint se realizaron cambios incrementales relacionados con la maquetación de secciones, la adaptación visual basada en los mockups, la internacionalización de contenido y la corrección de detalles responsive.
</p>

<div align="center">
  <img src="assets/chapter-05/commit-history-sprint1.png" loading="lazy" alt="Commit History Evidence" width="90%">
  <p><em>Figura: Historial de commits demostrando el avance incremental de la landing page de MarketGo.</em></p>
</div>

<p>
  En segundo lugar, el gráfico de <strong>Visitors (Traffic)</strong> proporcionado por los Insights de GitHub permite evidenciar la actividad de consulta del repositorio. Las visitas y usuarios únicos reflejan que el equipo revisó recurrentemente el avance del proyecto, validando la estructura visual, el contenido de las secciones y la coherencia general de la landing page antes del despliegue.
</p>

<div align="center">
  <img src="assets/chapter-05/visitors-sprint1.png" loading="lazy" alt="Traffic Visitors Graph" width="90%">
  <p><em>Figura: Gráfica de visitantes mostrando la revisión constante del repositorio por parte del equipo MarketLab.</em></p>
</div>


### 5.2.2. Sprint 2


#### 5.2.2.1. Sprint Planning 2.

La planificación del Sprint 2 se centró en definir el primer incremento del frontend web de MarketGo y el resultado que el equipo presentará en la revisión del sprint.

| **Sprint Planning Sprint 2** |  |
|---|---|
| **Sprint Planning Background** |  |
| Date | 2026-09-26 |
| Time | 10:00 p.m. |
| Location | Discord / WhatsApp |
| Prepared By | Albino Florencio Cáceres Pizarro |
| Attendees | Albino Florencio Cáceres Pizarro<br>Matias Daniel Huaranga Romero<br>Winnie Lisbeth Merino Ordinola<br>Andre Sebastian Quispe Almonacid<br>Alexis Calin Torres Huaman |
| Sprint 1 Review Summary | En el Sprint 1 se implementó y desplegó la primera versión de la landing page de MarketGo, con las secciones Home, información del producto, videos, planes y contacto. La entrega permitió presentar la propuesta de valor y comprobar la navegación inicial y la adaptación a distintos tamaños de pantalla. Este resultado sirve como punto de partida para construir el frontend de la aplicación web durante el Sprint 2. La evidencia disponible no registra comentarios específicos del Product Owner. |
| Sprint 1 Retrospective Summary | La documentación del Sprint 1 muestra trabajo incremental mediante ramas feature, commits convencionales y colaboración en diseño, contenido y despliegue. Para el Sprint 2 se propone reforzar la coordinación entre quienes implementan las pantallas, la navegación por roles y la integración visual, y revisar temprano la experiencia responsive antes de la Sprint Review. |
| **Sprint Goal & User Stories** |  |
| **Sprint 2 Goal** | Our focus is on developing and deploying the first navigable version of the MarketGo frontend web application for minimarket administrators and organic product suppliers. The sprint will translate the approved UX/UI designs into responsive screens, clear navigation for each role, and representative flows for the platform's core operations.<br><br>We believe this will give both user groups a concrete interface for exploring MarketGo's daily workflows and will let the team validate the usability and consistency of the frontend before expanding its integration with services.<br><br>This will be confirmed when the first frontend version is accessible in a deployed environment, its principal screens work on desktop and mobile, and the planned navigation and interaction flows can be demonstrated during the Sprint Review. |
| User Stories del tablero con puntos definidos | US-026 Registrar usuario (3 SP); US-027 Inicio de sesión (3 SP); US-028 Gestionar permisos por rol (5 SP); US-029 Controlar acceso según operación (5 SP); US-030 Dashboard general (5 SP). |
| Velocidad de referencia (Sprint 1) | 14 Story Points; se usa como antecedente, no como velocidad lograda en Sprint 2. |
| Sum of Story Points | 21 Story Points (3 + 3 + 5 + 5 + 5) para las cinco historias del tablero con estimación en el capítulo 3. |

**Repositorio Landing Page:** https://github.com/Market-Labs/landign-page.git

**Repositorio Frontend:** https://github.com/Market-Labs/front-end.git


#### 5.2.2.2. Aspect Leaders and Collaborators.

Para el Sprint 2 se identificaron aspectos funcionales que corresponden a los bounded contexts implementados en el frontend, más un aspecto transversal de configuración del proyecto (Vue 3, Vite, Pinia e i18n). La siguiente matriz LACX recoge la asignación documentada para el Sprint 2. La matriz registra las responsabilidades del sprint junto con el tablero de Trello y el historial de desarrollo documentado.

| <small>Team Member</small> | <small>IAM & Project Setup</small> | <small>Requisition & Procurement</small> | <small>Suppliers & Products</small> | <small>Inventory & Conservation</small> | <small>Dashboard & Profiles</small> | <small>Communication</small> | <small>Analytics</small> |
|---|---|---|---|---|---|---|---|
| <small>Cáceres Pizarro, Albino Florencio</small> | <small>L</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>L</small> | <small>C</small> | <small>C</small> |
| <small>Huaranga Romero, Matias Daniel</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> |
| <small>Merino Ordinola, Winnie Lisbeth</small> | <small>C</small> | <small>L</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> |
| <small>Quispe Almonacid, Andre Sebastian</small> | <small>C</small> | <small>L</small> | <small>C</small> | <small>L</small> | <small>C</small> | <small>C</small> | <small>C</small> |
| <small>Torres Huaman, Alexis Calin</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>L</small> | <small>L</small> | <small>C</small> |


#### 5.2.2.3. Sprint Backlog 2.

El Sprint Backlog 2 agrupa los User Stories priorizados del Product Backlog que corresponden al primer release navegable del Frontend Web Application, organizados por bounded context. Se utilizó Trello Software como herramienta de control de estado.


<div align="center">
  <img src="assets/chapter-05/sprint-backlog-2.png" alt="Tablero Sprint Backlog 2 de MarketGo en Trello" width="100%">
  <p><strong>Figura: Tablero del Sprint 2 en Trello (Proyecto MarketGo)</strong><br><em>Nota. Elaboración propia.</em></p>
</div>

| <small>User Story Id</small> | <small>Title</small> | <small>Task Id</small> | <small>Title</small> | <small>Description</small> | <small>Estimation (Hours)</small> | <small>Assigned To</small> | <small>Status</small> |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| <small>**US-026**</small> | <small>Registrar usuario</small> | <small>T008</small> | <small>Implementar registro de usuarios</small> | <small>Implementación del formulario de registro de usuarios y validación de los datos ingresados para permitir el acceso controlado a MarketGo.</small> | <small>4h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>To-Do</small> |
| <small>**US-027**</small> | <small>Inicio de sesión</small> | <small>T009</small> | <small>Implementar inicio de sesión</small> | <small>Desarrollo de la interfaz de autenticación y validación de credenciales para permitir el acceso según el rol del usuario.</small> | <small>4h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>To-Do</small> |
| <small>**US-026**</small> | <small>Registrar usuario</small> | <small>T010</small> | <small>Crear perfil asociado al usuario</small> | <small>Implementación de la creación de un perfil vinculado a cada usuario registrado en MarketGo.</small> | <small>3h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>To-Do</small> |
| <small>**US-028**</small> | <small>Gestionar permisos por rol</small> | <small>T011</small> | <small>Configurar roles y permisos</small> | <small>Configuración de los roles del administrador de minimarket y proveedor, estableciendo los permisos correspondientes.</small> | <small>4h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>To-Do</small> |
| <small>**US-029**</small> | <small>Controlar acceso según operación</small> | <small>T012</small> | <small>Aplicar control de acceso por operación</small> | <small>Implementación de restricciones de acceso a las funcionalidades de pedidos, órdenes de envío e inventario según el rol del usuario.</small> | <small>4h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>In-Progress</small> |
| <small>**US-030**</small> | <small>Dashboard general</small> | <small>T013</small> | <small>Maquetar dashboard por rol</small> | <small>Diseño y desarrollo de la estructura visual del dashboard con información diferenciada para administradores y proveedores.</small> | <small>4h</small> | <small>Torres Huaman, Alexis Calin</small> | <small>To-Do</small> |
| <small>**US-030**</small> | <small>Dashboard general</small> | <small>T014</small> | <small>Definir indicadores iniciales del dashboard</small> | <small>Definición de indicadores operativos para visualizar información relevante sobre inventario, abastecimiento y operaciones según el rol.</small> | <small>3h</small> | <small>Torres Huaman, Alexis Calin</small> | <small>In-Progress</small> |
| <small>**US-028**</small> | <small>Gestionar permisos por rol</small> | <small>T016</small> | <small>Validar criterios de aceptación IAM</small> | <small>Verificación de los criterios de aceptación relacionados con registro, autenticación, roles y permisos de usuarios.</small> | <small>3h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>To-Review</small> |
| <small>**US-030**</small> | <small>Dashboard general</small> | <small>T017</small> | <small>Validar visualización de dashboard por rol</small> | <small>Validación de la información e indicadores mostrados en el dashboard según los permisos del administrador y proveedor.</small> | <small>3h</small> | <small>Torres Huaman, Alexis Calin</small> | <small>To-Review</small> |
| <small>**US-033**</small> | <small>Solicitar información o demo</small> | <small>T018</small> | <small>Documentar flujo de solicitud de demo</small> | <small>Documentación del proceso de solicitud de información o demostración mediante el formulario de contacto de la landing page.</small> | <small>2h</small> | <small>Huaranga Romero, Matias Daniel</small> | <small>To-Fix</small> |
| <small>**US-026**</small> | <small>Registrar usuario</small> | <small>—</small> | <small>Definir historia de registro de usuario</small> | <small>Definición de la funcionalidad de registro de usuarios y sus criterios de aceptación para el Sprint 2.</small> | <small>2h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>Stories</small> |
| <small>**US-027**</small> | <small>Inicio de sesión</small> | <small>—</small> | <small>Definir historia de inicio de sesión</small> | <small>Definición de los requisitos de autenticación y acceso a MarketGo según el rol del usuario.</small> | <small>2h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>Stories</small> |
| <small>**US-028**</small> | <small>Gestionar permisos por rol</small> | <small>—</small> | <small>Definir historia de gestión de permisos</small> | <small>Definición de los permisos correspondientes a los diferentes roles del sistema.</small> | <small>2h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>Stories</small> |
| <small>**US-029**</small> | <small>Controlar acceso según operación</small> | <small>—</small> | <small>Definir historia de control de acceso</small> | <small>Definición de restricciones de operaciones según los permisos asociados a cada rol.</small> | <small>2h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>Stories</small> |
| <small>**US-030**</small> | <small>Dashboard general</small> | <small>—</small> | <small>Definir historia del dashboard general</small> | <small>Definición de la visualización de información y los indicadores correspondientes a cada rol.</small> | <small>2h</small> | <small>Torres Huaman, Alexis Calin</small> | <small>Stories</small> |
| <small>**US-033**</small> | <small>Solicitar información o demo</small> | <small>—</small> | <small>Definir historia de solicitud de demo</small> | <small>Definición de los requisitos del formulario de contacto para solicitar información sobre MarketGo.</small> | <small>2h</small> | <small>Huaranga Romero, Matias Daniel</small> | <small>Stories</small> |
| <small>**Tech**</small> | <small>Requisition Bounded Context</small> | <small>BC-001</small> | <small>Definir Bounded Context de Requisition</small> | <small>Documentación y delimitación del contexto de pedidos de abastecimiento, sus responsabilidades y relaciones con los demás contextos del sistema.</small> | <small>3h</small> | <small>Merino Ordinola, Winnie Lisbeth</small> | <small>Done</small> |
| <small>**Tech**</small> | <small>Procurements Bounded Context</small> | <small>BC-002</small> | <small>Definir Bounded Context de Procurements</small> | <small>Documentación del contexto de gestión de abastecimiento y órdenes de envío, identificando sus responsabilidades y procesos.</small> | <small>3h</small> | <small>Quispe Almonacid, Andre Sebastian</small> | <small>Done</small> |
| <small>**Tech**</small> | <small>Conservation Bounded Context</small> | <small>BC-003</small> | <small>Definir Bounded Context de Conservation</small> | <small>Definición del contexto encargado del monitoreo de condiciones de almacenamiento, temperatura, humedad y alertas de conservación.</small> | <small>3h</small> | <small>Quispe Almonacid, Andre Sebastian</small> | <small>Done</small> |
| <small>**Tech**</small> | <small>Sales Bounded Context</small> | <small>BC-004</small> | <small>Definir Bounded Context de Sales</small> | <small>Documentación del contexto relacionado con las ofertas de productos y las operaciones comerciales de MarketGo.</small> | <small>3h</small> | <small>Torres Huaman, Alexis Calin</small> | <small>Done</small> |
| <small>**Tech**</small> | <small>Dashboard Bounded Context</small> | <small>BC-005</small> | <small>Definir Bounded Context de Dashboard</small> | <small>Identificación de las responsabilidades e indicadores del dashboard general para administradores y proveedores.</small> | <small>3h</small> | <small>Torres Huaman, Alexis Calin</small> | <small>Done</small> |
| <small>**Tech**</small> | <small>Profiles Bounded Context</small> | <small>BC-006</small> | <small>Definir Bounded Context de Profiles</small> | <small>Documentación del contexto de perfiles de usuario y su relación con IAM y los demás contextos de MarketGo.</small> | <small>3h</small> | <small>Cáceres Pizarro, Albino Florencio</small> | <small>Done</small> |
| <small>**Tech**</small> | <small>Communication Bounded Context</small> | <small>BC-007</small> | <small>Definir Bounded Context de Communication</small> | <small>Definición del contexto de comunicación, notificaciones y alertas relacionadas con las operaciones del sistema.</small> | <small>3h</small> | <small>Torres Huaman, Alexis Calin</small> | <small>Done</small> |

<p><em>Nota de trazabilidad.</em> El tablero de Trello incluye US-033, pero el Product Backlog documentado en el capítulo 3 termina en US-030. Las estimaciones en horas y los responsables de esta tabla requieren contrastarse con el detalle de cada tarjeta; la captura general solo muestra títulos y columnas.</p>



#### 5.2.2.4. Development Evidence for Sprint Review.

El siguiente cuadro reúne los 26 commits de <code>Market-Labs/front-end</code> presentes en <code>origin/main</code> desde la planificación del Sprint 2 (26-09-2026) hasta el 09-10-2026. Se usan la fecha y hora de <em>commit</em> registradas por Git, convertidas a la zona horaria de Lima (UTC-5). La columna <code>main</code> indica la rama en la que se verificaron; Git no conserva la rama original en el objeto commit.

| Repositorio | Rama verificada | Commit Id | Commit Message | Fecha y hora (Lima, UTC-5) |
|---|---|---|---|---|
| front-end | main | [f5e9d4c](https://github.com/Market-Labs/front-end/commit/f5e9d4cae6213bbae9164b6a0d0d289564ba3c6e) | Refactor alert center for i18n and styling updates | 09-10-2026 18:57 |
| front-end | main | [da1b357](https://github.com/Market-Labs/front-end/commit/da1b357e892ba7d713eff11644b51d127a11eaa1) | Refactor communication routes with Pinia store | 09-10-2026 18:54 |
| front-end | main | [fdc4c7a](https://github.com/Market-Labs/front-end/commit/fdc4c7aff65d2e8fca3b9a48354e43b835a019ed) | Refactor MessageAssembler to handle default values | 09-10-2026 18:53 |
| front-end | main | [b0f1dc4](https://github.com/Market-Labs/front-end/commit/b0f1dc4c60849f8f880342ade104e3c5a19e64ca) | Modify getNotifications to handle supplier alerts | 09-10-2026 18:52 |
| front-end | main | [6ff080f](https://github.com/Market-Labs/front-end/commit/6ff080f6c64d90d2c7b4d2d7cdda4aeefcdca56b) | Refactor communication store to handle Firebase mode | 09-10-2026 18:51 |
| front-end | main | [ac5d708](https://github.com/Market-Labs/front-end/commit/ac5d7086332a647849dd1813ce5ea44b04ab0ad3) | Add files via upload | 09-10-2026 18:43 |
| front-end | main | [2726351](https://github.com/Market-Labs/front-end/commit/27263515c7285c1f86d2ff02ec8f6734f9254034) | docs(iam): add jsdoc comments to access role model | 09-10-2026 18:33 |
| front-end | main | [095849b](https://github.com/Market-Labs/front-end/commit/095849b03e20098caca93f14ba05d1c243a2c7fe) | fix(procurements): open shipping order form from accepted request | 09-10-2026 08:08 |
| front-end | main | [cc66031](https://github.com/Market-Labs/front-end/commit/cc66031b67df19746a79b3726f2172f4a63ec7bd) | fix(requisition): create Firestore documents without denied reads | 09-10-2026 06:51 |
| front-end | main | [1d2cc47](https://github.com/Market-Labs/front-end/commit/1d2cc47dd47779ae993c72bb2a26f13e75312177) | fix(iam): wait for initial route before mounting app | 09-10-2026 05:24 |
| front-end | main | [04953dd](https://github.com/Market-Labs/front-end/commit/04953dd1450bb59a595f0cfaa6a66ebc9816a263) | fix(shared): use MarketGo logo as favicon | 09-10-2026 05:16 |
| front-end | main | [f5d8415](https://github.com/Market-Labs/front-end/commit/f5d841505bbbcd72f1a9560d5f70296f400b747b) | feat(inventory): track lot expiration and offers | 09-10-2026 01:39 |
| front-end | main | [51e6052](https://github.com/Market-Labs/front-end/commit/51e6052b856fba45e5b3d4347a170a15c9e9b84d) | fix(iam): count available organization roles | 09-10-2026 01:00 |
| front-end | main | [39ef675](https://github.com/Market-Labs/front-end/commit/39ef675dd1f5eb2190841aa01d7c23ae4803cd54) | feat(iam): add administrator and collaborator roles | 09-10-2026 00:57 |
| front-end | main | [5ae76e1](https://github.com/Market-Labs/front-end/commit/5ae76e12ffdc3c4e7001209c9ad303df51de5236) | fix(iam): validate signup email and explain failures | 08-10-2026 23:51 |
| front-end | main | [d8e8683](https://github.com/Market-Labs/front-end/commit/d8e868361c5d8e82e03aaefe326da7961e01abaf) | feat(iam): add tenant-scoped Firebase sign-up | 08-10-2026 23:37 |
| front-end | main | [c08ef33](https://github.com/Market-Labs/front-end/commit/c08ef3329db18501287da641569284718d1fd1df) | feat(suppliers): add sequential IDs and soft removal | 08-10-2026 23:03 |
| front-end | main | [56f891d](https://github.com/Market-Labs/front-end/commit/56f891dd4385497be6da3db01fcb2efbe33ec393) | feat(frontend): align inventory outputs and supply navigation | 08-10-2026 22:40 |
| front-end | main | [db37db8](https://github.com/Market-Labs/front-end/commit/db37db8174455672f3ad67d4f624ee7592ae59df) | Update README.md | 05-10-2026 13:27 |
| front-end | main | [df41d89](https://github.com/Market-Labs/front-end/commit/df41d8981060aeb8448d3702efeaf42f437d0336) | chore: edit frontend contract coverage | 05-10-2026 12:30 |
| front-end | main | [b91254a](https://github.com/Market-Labs/front-end/commit/b91254a50380098a97657d7aab1a0316f5300429) | chore : add news frontend contract Coverage | 05-10-2026 12:29 |
| front-end | main | [dff02e6](https://github.com/Market-Labs/front-end/commit/dff02e64ad4ca232f99a05b82538f7cd945dae43) | feat(firebase): persist MarketGo data and provision role-scoped users | 05-10-2026 11:53 |
| front-end | main | [890f87b](https://github.com/Market-Labs/front-end/commit/890f87bbce5c8810a18471b7781f7c5c9c7a0d19) | feat(shared): add read-only Azure demo mode | 03-10-2026 00:15 |
| front-end | main | [9705a3d](https://github.com/Market-Labs/front-end/commit/9705a3dc7f0635fb33da9c9c45553b0ba181ea9b) | chore(release): merge develop for Azure deployment | 02-10-2026 23:41 |
| front-end | main | [46e7f93](https://github.com/Market-Labs/front-end/commit/46e7f939815a71c47dc28dedf02d67fdc3fbd8d2) | docs(server): describe demo API and report endpoints | 02-10-2026 23:36 |
| front-end | main | [5f67499](https://github.com/Market-Labs/front-end/commit/5f6749987235358371810ed28b12e5b877ed788d) | feat(frontend): complete role-based workflows and reports | 02-10-2026 23:36 |

Las correcciones de la landing page fechadas el 19-09-2026 preceden a la planificación del Sprint 2; se documentan como antecedente y no como commits de este sprint.


#### 5.2.2.5. Execution Evidence for Sprint Review.

<p>
  Durante el Sprint 2, el equipo de MarketLab documentó los avances
  funcionales del Frontend Web Application de <strong>MarketGo</strong>,
  una plataforma orientada a la gestión de inventarios, productos,
  abastecimiento y conservación de productos orgánicos en minimarkets.
  La aplicación fue desarrollada con Vue 3, Vite y Pinia, y organizada
  mediante componentes, servicios y bounded contexts, con interfaces
  diferenciadas para los roles de Administrador de Minimarket y
  Proveedor. El repositorio organiza 12 módulos: 11 áreas
  funcionales y <strong>Shared</strong> como soporte transversal.
  El alcance documentado comprende:
</p>

<ul>
  <li>
    <strong>IAM (Identity and Access Management):</strong>
    Registro de usuarios, inicio de sesión, configuración de roles
    y permisos, y control de acceso a las operaciones del sistema
    según el tipo de usuario.
  </li>
  <li>
    <strong>Requisition:</strong>
    Gestión de pedidos de abastecimiento realizados por los
    administradores de minimarkets, permitiendo crear y consultar
    solicitudes de productos dirigidas a proveedores.
  </li>
  <li>
    <strong>Suppliers:</strong>
    Gestión y consulta del directorio de proveedores orgánicos,
    incluyendo información de contacto y productos disponibles
    para el abastecimiento de los minimarkets.
  </li>
  <li>
    <strong>Products:</strong>
    Catálogo de productos orgánicos con datos de nombre, precio,
    disponibilidad y características para las operaciones comerciales.
  </li>
  <li>
    <strong>Procurements:</strong>
    Gestión de pedidos y órdenes de envío, permitiendo que los
    proveedores acepten o rechacen solicitudes y que los
    administradores confirmen o rechacen la recepción de productos.
  </li>
  <li>
    <strong>Conservation:</strong>
    Consulta y monitoreo de las condiciones de conservación de
    productos mediante indicadores de temperatura y humedad,
    así como alertas relacionadas con condiciones de almacenamiento.
  </li>
  <li>
    <strong>Inventory:</strong>
    Visualización y administración del inventario de los
    minimarkets, incluyendo registro de productos, control
    de lotes, fechas de vencimiento y actualización de existencias.
  </li>
  <li>
    <strong>Dashboard:</strong>
    Panel general con indicadores operativos adaptados al rol
    del usuario, permitiendo visualizar información relevante
    sobre inventario, abastecimiento, productos y alertas.
  </li>
  <li>
    <strong>Analytics:</strong>
    Indicadores operativos y generación de reportes sobre inventario,
    abastecimiento, mermas, conservación y proveedores.
  </li>
  <li>
    <strong>Profiles:</strong>
    Gestión de perfiles de usuario asociados a las cuentas
    registradas, incluyendo información personal y datos
    correspondientes al administrador o proveedor.
  </li>
  <li>
    <strong>Communication:</strong>
    Visualización de mensajes, notificaciones y alertas
    relacionadas con las operaciones de abastecimiento,
    conservación e inventario.
  </li>
  <li>
    <strong>Shared:</strong>
    Infraestructura transversal para el layout, rutas, componentes
    reutilizables, internacionalización y adaptadores de datos.
  </li>
</ul>

<p>
  La aplicación contempla soporte de internacionalización
  <strong>i18n</strong> (español e inglés), una interfaz basada
  en Vue 3 y navegación mediante Vue Router. Asimismo,
  se trabajó en la validación de criterios de aceptación de IAM,
  la visualización del dashboard por rol y las mejoras de la
  Landing Page solicitadas por el docente, incluyendo la
  adaptación de las Historias de Usuario al rol
  <strong>Visitante (Visitor)</strong> y la incorporación de
  enlaces interactivos a LinkedIn, X y Facebook.
  A continuación, se incluyen las capturas representativas
  del Sprint Review.
</p>

<div align="center">
  <img src="assets/chapter-05/sprint2-signin.png" alt="Sign-In View" width="90%">
  <p><strong>Figura: Vista de inicio de sesión de MarketGo.</strong><br><em>Nota. Elaboración propia.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint2-requisitions.png" alt="Supply Requests View" width="90%">
  <p><strong>Figura: Solicitudes de abastecimiento de MarketGo.</strong><br><em>Nota. Elaboración propia.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint2-suppliers.png" alt="Supplier Directory" width="90%">
  <p><strong>Figura: Directorio de proveedores orgánicos de MarketGo.</strong><br><em>Nota. Elaboración propia.</em></p>
</div>

<p><em>La vista de órdenes de envío se observa en la captura de la entrevista de validación con Anita Gamboa en 5.3.2.</em></p>

<div align="center">
  <img src="assets/chapter-05/sprint2-inventory.png" alt="Inventory Management" width="90%">
  <p><strong>Figura: Inventario de MarketGo con productos, lotes, existencias y vencimientos.</strong><br><em>Nota. Elaboración propia.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint2-dashboard.png" alt="MarketGo Dashboard" width="90%">
  <p><strong>Figura: Dashboard general de MarketGo con indicadores de inventario, abastecimiento y envíos.</strong><br><em>Nota. Elaboración propia.</em></p>
</div>

<h4>Product Navigation Video Evidence</h4>

<p>
  En esta sección se presenta el video demostrativo de navegación
  de la plataforma <strong>MarketGo</strong>, desarrollado por
  <strong>MarketLab</strong> como evidencia del Sprint 2.
  El propósito de este material audiovisual es mostrar los
  principales flujos del Frontend Web Application, incluyendo
  el registro e inicio de sesión, la gestión de perfiles,
  el acceso diferenciado según el rol, la administración
  del inventario, la consulta de proveedores, la gestión
  de pedidos de abastecimiento y órdenes de envío,
  así como la visualización de indicadores en el dashboard.
  Asimismo, se busca evidenciar la interacción entre los
  bounded contexts y la navegación general del sistema
  para los roles de Administrador de Minimarket y Proveedor.
  El material audiovisual puede alojarse en la plataforma
  institucional <strong>Microsoft Stream</strong>.
</p>

<strong>Nombre del archivo de video:</strong>
<code>marketgo-productnavigation-sprint-2.mp4</code>

<div align="center">
  <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u201923820_upc_edu_pe/IQADWTad-EyvSqVDDT4XLbUfARe43Rpcn6uBFHpgZRcl68I?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=GlflNR" target="_blank">
    <img src="assets/chapter-05/tutorial-marketgo.png" alt="Video Demostrativo MarketGo en Microsoft Stream" width="90%" style="border: 1px solid #ccc; border-radius: 8px;">
  </a>
  <p><strong>Figura: Vista del video demostrativo de navegación de MarketGo.</strong><br><em>Nota. Elaboración propia.</em></p>
</div>

Enlace directo: https://upcedupe-my.sharepoint.com/:v:/g/personal/u201923820_upc_edu_pe/IQADWTad-EyvSqVDDT4XLbUfARe43Rpcn6uBFHpgZRcl68I?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=GlflNR



#### 5.2.2.6. Services Documentation Evidence for Sprint Review.

El frontend de MarketGo está desarrollado con Vue 3, Vite y Pinia. El repositorio <code>Market-Labs/front-end</code> documenta dos fuentes de datos para validar los flujos de IAM, proveedores, inventario, abastecimiento, órdenes de envío y dashboard:

**Local (interfaz web):** http://localhost:5173/. Con <code>npm run dev:firebase</code> la interfaz utiliza Firebase; con <code>npm run dev:mock</code> utiliza la fake API de <code>json-server</code> en <code>http://localhost:3000</code>. Los dos puertos corresponden a procesos distintos.

| Entorno | Servicio de datos | Evidencia en el repositorio |
|---|---|---|
| Desarrollo local | <code>json-server</code> expone una fake API HTTP en <code>http://localhost:3000</code> al ejecutar <code>npm run dev:mock</code>. | <code>server/db.json</code>, <code>server/routes.json</code> y <code>server/README.md</code>. |
| Frontend publicado en Vercel | Firebase Authentication gestiona el inicio de sesión y Cloud Firestore almacena los datos de demostración. La app se compila con <code>VITE_DATA_SOURCE=firebase</code> y usa el SDK de Firebase y un adaptador de Firestore. | <code>firebase.json</code>, <code>src/shared/infrastructure/firebase-client.js</code>, adaptadores de los bounded contexts. |

La siguiente tabla resume rutas comprobables de la fake API <strong>local</strong>. Son rutas del servidor de prueba; Firebase no publica estas rutas HTTP. Los contratos futuros de ASP.NET Core/C# descritos en el capítulo 3 no constituyen evidencia de un backend desplegado en este sprint.

| Funcionalidad | Ruta de la fake API local | Uso en MarketGo |
|---|---|---|
| Autenticación | <code>/api/v1/auth/*</code> | Simular las operaciones de acceso en desarrollo local. |
| Usuarios | <code>/api/v1/minimarkets/:minimarketId/users</code> | Consultar y administrar usuarios del minimarket. |
| Productos | <code>/api/v1/products</code> | Consultar y actualizar el catálogo. |
| Proveedores | <code>/api/v1/suppliers</code> | Consultar el directorio de proveedores. |
| Inventario | <code>/api/v1/minimarkets/:minimarketId/inventory</code> | Consultar y registrar existencias y lotes. |
| Solicitudes de abastecimiento | <code>/api/v1/minimarkets/:minimarketId/requisitions</code> | Crear y consultar solicitudes. |
| Órdenes de envío | <code>/api/v1/minimarkets/:minimarketId/purchase-orders</code> | Consultar y gestionar envíos. |
| Dashboard | <code>/api/v1/minimarkets/:minimarketId/dashboard</code> | Obtener indicadores para el administrador. |

En el entorno publicado, las operaciones equivalentes se realizan mediante Firebase Authentication y Firestore. El proyecto Firebase configurado en el cliente es <code>marketgo-d9c75</code>; no existe una URL pública de API REST de MarketGo que corresponda a la tabla local. La documentación de OpenAPI/Swagger pertenece al backend ASP.NET Core/C# planificado y no se presenta como servicio implementado en Sprint 2.

#### 5.2.2.7. Software Deployment Evidence for Sprint Review.

El Frontend Web Application de MarketGo se aloja actualmente en Vercel y utiliza Firebase Authentication y Cloud Firestore como servicios de datos de demostración. La aplicación es una SPA de Vue 3, Vite, Pinia y Vue Router. La fake API de <code>json-server</code> se ejecuta solo en desarrollo local; no es el servicio publicado en Vercel ni un servidor alojado en Firebase.

| Componente | Configuración comprobada | Propósito |
|---|---|---|
| Frontend | URL pública vigente proporcionada por el equipo: <code>https://front-end-tan-kappa-94.vercel.app/</code>. | Alojar la interfaz web de MarketGo en Vercel. |
| Datos de demostración | El cliente utiliza <code>VITE_DATA_SOURCE=firebase</code> e inicializa Firebase Authentication y Cloud Firestore para el proyecto <code>marketgo-d9c75</code>. | Autenticar usuarios y persistir los datos mostrados por el frontend desplegado. |
| Frontend local | <code>npm run dev</code> o <code>npm run dev:firebase</code> sirven la interfaz con Vite en <code>http://localhost:5173/</code>. | Revisar la aplicación desde el navegador durante el desarrollo. |
| Fake API local | <code>npm run dev:mock</code> inicia Vite en <code>http://localhost:5173/</code> y <code>json-server</code> en <code>http://localhost:3000</code>. | Probar la interfaz y los contratos HTTP sin el entorno publicado. |

El repositorio contiene además reglas de Firestore en <code>firestore.rules</code> y la configuración <code>firebase.json</code>. El despliegue anterior en Azure utilizaba un secreto de GitHub; esta referencia se conserva como antecedente del Sprint 2 y no describe el alojamiento vigente.

**URLs públicas vigentes proporcionadas por el equipo el 15-11-2026:**

- **Frontend Web Application:** https://front-end-tan-kappa-94.vercel.app/
- **Landing page:** https://landing-page-tawny-gamma-97.vercel.app/

La landing page incluye botones de acceso y demostración. El dominio vigente del frontend en Vercel y su ruta <code>/home</code> aparecen en la captura del dashboard incluida en 5.2.3.5.


#### 5.2.2.8. Team Collaboration Insights during Sprint.

<p>
  Durante el Sprint 2, el equipo de <strong>MarketLab</strong>
  utilizó <strong>Trello</strong> para organizar y supervisar
  las actividades del desarrollo de MarketGo. El tablero permitió
  clasificar las tareas en columnas como <em>To-Do</em>,
  <em>In-Progress</em>, <em>To-Review</em>,
  <em>To-Fix</em> y <em>Done</em>,
  facilitando la identificación del estado de cada actividad,
  el seguimiento del avance y la coordinación entre los integrantes.
  Esta organización permitió mantener una visión general de
  las responsabilidades asociadas al Sprint Backlog.
</p>

<p>
  El trabajo se organizó por <em>bounded contexts</em>,
  distribuyendo las responsabilidades entre los cinco integrantes:
  <strong>Cáceres Pizarro, Albino Florencio</strong>,
  como líder general del equipo;
  <strong>Huaranga Romero, Matias Daniel</strong>;
  <strong>Merino Ordinola, Winnie Lisbeth</strong>;
  <strong>Quispe Almonacid, Andre Sebastian</strong>;
  y <strong>Torres Huaman, Alexis Calin</strong>.
  Esta distribución permitió trabajar en las funcionalidades
  y la documentación de IAM, Profiles, Requisition,
  Procurements, Suppliers, Products, Inventory,
  Conservation, Dashboard y Communication.
  La coordinación del equipo comprendió la asignación
  de tareas en Trello, el seguimiento de los avances,
  la integración de cambios en GitHub y la revisión
  de los entregables correspondientes al Sprint 2.
</p>

<p>Como evidencia de colaboración, la vista <em>Pulse</em> de GitHub Insights del repositorio <code>Market-Labs/front-end</code> muestra el periodo del 2 al 9 de octubre de 2026. En esa ventana, cuatro autores registraron 26 commits en <code>main</code> y 46 commits en todas las ramas, excluidos los merges. GitHub también registra 100 archivos modificados en <code>main</code>, con 8&nbsp;663 adiciones y 807 eliminaciones, además de una versión publicada. La captura indica cero pull requests fusionados o abiertos y cero issues nuevos o cerrados durante ese periodo. Los cuatro autores con commits no representan necesariamente a todos los cinco integrantes que participaron en el Sprint 2; la colaboración en tareas y documentación se registra por separado en Trello y en la matriz LACX.</p>

<div align="center">
  <img src="assets/chapter-05/sprint2-collaboration-insights.png" alt="GitHub Insights Pulse del repositorio front-end entre el 2 y el 9 de octubre de 2026" width="90%">
  <p><strong>Figura: Actividad de colaboración y commits del repositorio front-end durante el Sprint 2.</strong><br><em>Nota. Captura de GitHub Insights / Pulse del repositorio Market-Labs/front-end.</em></p>
</div>

<p>La vista <em>Traffic</em> del mismo repositorio muestra, para la ventana de 14 días indicada en la captura, 76 clonaciones realizadas por 40 clonadores únicos y 27 visualizaciones del repositorio por cuatro visitantes únicos. Estas métricas describen el acceso al repositorio de GitHub; no miden usuarios de MarketGo ni visitas a la aplicación o a la landing page. Tampoco permiten calcular Story Points completados.</p>

<div align="center">
  <img src="assets/chapter-05/sprint2-repository-traffic.png" alt="GitHub Insights Traffic con clonaciones y visitas del repositorio front-end" width="90%">
  <p><strong>Figura: Tráfico del repositorio front-end, con clonaciones y visualizaciones registradas por GitHub.</strong><br><em>Nota. Captura de GitHub Insights / Traffic del repositorio Market-Labs/front-end.</em></p>
</div>

<p><strong>Aciertos del Sprint:</strong></p>
<ul>
  <li>
    La organización del frontend por <em>bounded contexts</em>
    (<code>iam</code>, <code>profiles</code>,
    <code>products</code>, <code>suppliers</code>,
    <code>inventory</code>, <code>requisition</code>,
    <code>procurements</code>, <code>conservation</code>,
    <code>dashboard</code> y <code>communication</code>)
    permitió distribuir las responsabilidades entre
    los integrantes y mantener una separación clara
    de las funcionalidades del sistema.
  </li>
  <li>
    La organización de los adaptadores de datos facilitó el uso
    de Firebase Authentication y Firestore en el frontend publicado,
    junto con la fake API HTTP de desarrollo local,
    manteniendo la coherencia entre las operaciones
    de inventario, proveedores y abastecimiento.
  </li>
  <li>
    El uso de Vue 3, Vite y Pinia permitió establecer
    una arquitectura frontend basada en componentes
    reutilizables y gestión centralizada del estado.
    Asimismo, se consideró la internacionalización
    mediante <strong>i18n</strong> para ofrecer soporte
    en español e inglés.
  </li>
</ul>

<p><strong>Oportunidades de mejora identificadas:</strong></p>
<ul>
  <li>
    Reforzar la validación de formularios y los criterios
    de aceptación de IAM, especialmente en el registro
    de usuarios, inicio de sesión y asignación de permisos,
    para garantizar un comportamiento consistente
    según el rol.
  </li>
  <li>
    Mejorar la documentación de los componentes,
    stores de Pinia y adaptadores de Firebase y de la fake API local,
    estableciendo convenciones de nombres y
    responsabilidades claras entre los bounded contexts
    para facilitar el mantenimiento del código.
  </li>
  <li>
    Incrementar la cobertura de pruebas funcionales
    y de integración, principalmente en los flujos
    de pedidos de abastecimiento, órdenes de envío,
    actualización del inventario y visualización del
    dashboard según el rol del usuario.
  </li>
</ul>


### 5.2.3. Sprint 3


#### 5.2.3.1. Spring Planning 3.

La reunión de planificación del Sprint 3 se realizó el 7 de noviembre de 2026 a las 9:00 p. m. El equipo tomó como punto de partida la aplicación web del Sprint 2 y la base compartida del repositorio `Market-Labs/backend`. Se acordó desarrollar Web Services para los módulos de negocio de MarketGo, organizar el trabajo por bounded contexts y comprobar las operaciones desde la documentación OpenAPI en Scalar. Las secciones 5.2.3.4 a 5.2.3.7 presentan el avance posterior a la reunión: commits de implementación, respuestas locales `200 OK` del control de salud, inicio de sesión IAM y consulta autenticada de productos, además de las evidencias de despliegue del backend y de la instancia MySQL.

| **Sprint Planning Sprint 3** |  |
|---|---|
| **Sprint Planning Background** |  |
| Date | 7 de noviembre de 2026 |
| Time | 9:00 p. m. (hora de Lima) |
| Location | Videollamada |
| Prepared By | Albino Florencio Cáceres Pizarro, team leader |
| Equipo considerado para la planificación | Albino Florencio Cáceres Pizarro<br>Matias Daniel Huaranga Romero<br>Winnie Lisbeth Merino Ordinola<br>Andre Sebastian Quispe Almonacid<br>Alexis Calin Torres Huaman |
| Sprint 2 Review Summary | El Sprint 2 dejó una aplicación frontend navegable para administradores de minimarkets y proveedores. El frontend se publicó en Azure Static Web Apps y utiliza Firebase Authentication y Firestore para el acceso y los datos de demostración. La fake API de `json-server` se utilizó en desarrollo local. El Sprint 2 no entregó Web Services propios de MarketGo. |
| Sprint 2 Retrospective Summary | Para integrar el frontend con servicios propios será necesario acordar contratos de datos, responsabilidades por bounded context y criterios de aceptación verificables antes de reemplazar los adaptadores de demostración. |
| **Sprint Goal & Technical Stories** |  |
| **Sprint 3 Goal** | Desarrollar sobre la base compartida del backend los Web Services de inventario, catálogo y productos de proveedores, pedidos de abastecimiento, órdenes de envío y recepción, conservación, alertas y ofertas. El incremento se verificará mediante endpoints implementados, persistencia, pruebas y evidencia de integración con el frontend. |
| Technical Stories seleccionadas | TS-INV-001, TS-PROD-001, TS-SUP-002, TS-ORD-001, TS-ORD-003, TS-ORD-004, TS-CON-001, TS-CON-002 y TS-MER-001 del Product Backlog del capítulo III. El tablero Sprint Backlog 3 agrupa nueve tarjetas en Stories; la estimación de tres puntos por historia se contrasta con el Product Backlog. |
| Story Points de Technical Stories | **27 Story Points** (nueve historias de 3 puntos cada una), según el Product Backlog del capítulo III. Es una estimación técnica planificada, no un total completado ni el total de todas las tarjetas del tablero. |

La base compartida aportó `Result`, contratos de repositorio y unidad de trabajo, `AppDbContext`, repositorios base, auditoría automática, configuración CORS y OpenAPI/Scalar. Durante el Sprint 3 se integraron en `main` del backend los bounded contexts de Suppliers, Products, Inventory, Requisition, Procurements, Conservation, Communication, Dashboard y Analytics, además de la migración inicial de MySQL y la configuración de despliegue. Scalar en `localhost:5262` registró respuestas `200 OK` para el control de salud, el inicio de sesión IAM y la consulta autenticada de productos. El panel de Vercel muestra el backend de producción en estado `Ready`, y el panel de Enzonic muestra la instancia `marketgo-sql` activa. Los commits y capturas correspondientes se detallan en 5.2.3.4 a 5.2.3.7.



#### 5.2.3.2. Aspect Leaders and Collaborators.

Albino Florencio Cáceres Pizarro coordina el Sprint 3 como team leader y preparó la base compartida del backend. La siguiente matriz registra la distribución de responsabilidades por bounded context. `L` identifica al líder asignado y `C` a un colaborador. La implementación integrada se documenta mediante commits y capturas en 5.2.3.4 y 5.2.3.5.

| <small>Team Member</small> | <small>Shared / API</small> | <small>Iam</small> | <small>Organizations</small> | <small>Catalog<wbr>Inventory</small> | <small>Conservation<wbr>Quality</small> | <small>Procurement<wbr>Orders</small> | <small>Alerts<wbr>Notifications</small> | <small>Commercial<wbr>Contact</small> |
|---|---|---|---|---|---|---|---|---|
| <small>Cáceres Pizarro, Albino Florencio</small> | <small>L</small> | <small>L</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> |
| <small>Huaranga Romero, Matias Daniel</small> | <small>C</small> | <small>C</small> | <small>L</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>L</small> |
| <small>Merino Ordinola, Winnie Lisbeth</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>L</small> | <small>C</small> | <small>C</small> |
| <small>Quispe Almonacid, Andre Sebastian</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>L</small> | <small>L</small> | <small>C</small> | <small>C</small> | <small>C</small> |
| <small>Torres Huaman, Alexis Calin</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>L</small> | <small>C</small> |


#### 5.2.3.3. Sprint Backlog 3.

La captura muestra la meta «Sprint 3 Goal | Módulos de negocio de MarketGo», nueve tarjetas en Stories y tareas técnicas en Done. Las Technical Stories `TS-*` del Product Backlog del capítulo III se detallan en la tabla siguiente; sus puntos se suman una sola vez. Las responsabilidades por bounded context se describen en 5.2.3.2.

<div align="center">
  <img src="assets/chapter-05/sprint3-trello-technical-stories.png" alt="Tablero Trello Sprint Backlog 3 con nueve Technical Stories y tareas completadas" width="100%">
  <p><strong>Figura: Tablero Sprint Backlog 3 con la meta de módulos de negocio, nueve Technical Stories y tareas completadas.</strong></p>
</div>

| Technical Story | Story Points | Alcance técnico planificado | Responsable(s) propuesto(s) según matriz LACX |
|---|---:|---|---|
| TS-INV-001 | 3 | Listar y registrar productos en el inventario del minimarket. | Andre Sebastian Quispe Almonacid |
| TS-PROD-001 | 3 | Consultar y gestionar el catálogo de productos orgánicos. | Andre Sebastian Quispe Almonacid |
| TS-SUP-002 | 3 | Consultar los productos ofrecidos por los proveedores. | Matias Daniel Huaranga Romero; Andre Sebastian Quispe Almonacid |
| TS-ORD-001 | 3 | Listar y crear pedidos de abastecimiento. | Winnie Lisbeth Merino Ordinola |
| TS-ORD-003 | 3 | Listar y crear órdenes de envío vinculadas a pedidos aceptados. | Winnie Lisbeth Merino Ordinola |
| TS-ORD-004 | 3 | Procesar la recepción de órdenes de envío y actualizar el inventario cuando corresponda. | Winnie Lisbeth Merino Ordinola; Andre Sebastian Quispe Almonacid |
| TS-CON-001 | 3 | Consultar registros de temperatura y humedad para monitorear la conservación. | Andre Sebastian Quispe Almonacid |
| TS-CON-002 | 3 | Exponer alertas por condiciones de conservación riesgosas. | Andre Sebastian Quispe Almonacid; Alexis Calin Torres Huaman |
| TS-MER-001 | 3 | Registrar mermas y gestionar información de productos en oferta. | Andre Sebastian Quispe Almonacid |
| **Total de Technical Stories** | **27** | **Nueve historias técnicas del Product Backlog del capítulo III.** | **Responsables propuestos según la matriz LACX de 5.2.3.2.** |



#### 5.2.3.4. Development Evidence for Sprint Review.

La tabla registra los 16 commits sin merge del repositorio `Market-Labs/backend` fechados el 14 de noviembre de 2026 y verificados en `origin/main`. Las horas corresponden al registro de commit de Git en Lima (UTC-5). Se omiten los commits de merge para no duplicar la evidencia de las funcionalidades integradas.

| <small>Repositorio</small> | <small>Rama verificada</small> | <small>Commit Id</small> | <small>Commit Message</small> | <small>Fecha y hora (Lima, UTC-5)</small> | <small>Funcionalidad evidenciada</small> |
|---|---|---|---|---|---|
| <small>backend</small> | <small>`origin/main`</small> | <small>[7bd5c1c](https://github.com/Market-Labs/backend/commit/7bd5c1c537467466dc0152bde726f81ea21d6737)</small> | <small>feat(backend): complete inventory receipts and organization messaging</small> | <small>14-11-2026 09:42:46</small> | <small>Recepción de inventario y mensajería entre organizaciones.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[71b0531](https://github.com/Market-Labs/backend/commit/71b05317229c1ab369f2f4213db3f31a9d76d7ad)</small> | <small>fix(security): align supplier identity and tenant-safe catalog</small> | <small>14-11-2026 06:55:59</small> | <small>Seguridad de identidad del proveedor y aislamiento del catálogo por organización.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[7cf81bd](https://github.com/Market-Labs/backend/commit/7cf81bda10aba5305312bc28dfeb53c461d33382)</small> | <small>chore(deploy): add Vercel container Dockerfile</small> | <small>14-11-2026 04:26:32</small> | <small>Dockerfile para preparar un contenedor de despliegue en Vercel.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[67f6608](https://github.com/Market-Labs/backend/commit/67f66080503d0cb080e3e70ca0243e500a6a3f53)</small> | <small>docs: record local migration and signup verification</small> | <small>14-11-2026 04:23:27</small> | <small>Documentación de la migración local y de la verificación de registro.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[1a9872d](https://github.com/Market-Labs/backend/commit/1a9872d142fc50f7ca27c4786482a0c40613a2bb)</small> | <small>chore(config): add production settings template</small> | <small>14-11-2026 03:29:27</small> | <small>Plantilla de configuración para producción.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[a1e7713](https://github.com/Market-Labs/backend/commit/a1e7713d3c793af601c5b8e06af85f7f159b6ffc)</small> | <small>feat(database): add initial MySQL migration</small> | <small>14-11-2026 03:26:25</small> | <small>Migración inicial de EF Core para MySQL.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[3b84f87](https://github.com/Market-Labs/backend/commit/3b84f872c04c7cf06a96377d3da1b3ce11979c20)</small> | <small>docs: describe business contexts and add smoke coverage</small> | <small>14-11-2026 03:18:09</small> | <small>Documentación de contextos de negocio y pruebas de humo.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[064b658](https://github.com/Market-Labs/backend/commit/064b6587f71e9123761975044b0efb21bf243b69)</small> | <small>feat(analytics): add business reporting bounded context</small> | <small>14-11-2026 03:18:09</small> | <small>Bounded context Analytics para reportes de negocio.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[772d962](https://github.com/Market-Labs/backend/commit/772d9621a748a2966060ee8e9320a2c2c84b2a3a)</small> | <small>feat(dashboard): add operational dashboard bounded context</small> | <small>14-11-2026 03:18:08</small> | <small>Bounded context Dashboard para el panel operativo.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[1867b3c](https://github.com/Market-Labs/backend/commit/1867b3ce89cba7bee8c0b1b11d0d2a912afc86c8)</small> | <small>feat(communication): add alerts and messages bounded context</small> | <small>14-11-2026 03:18:07</small> | <small>Bounded context Communication para alertas y mensajes.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[33b2aad](https://github.com/Market-Labs/backend/commit/33b2aad8dd00d697bf913e59b171ca2ce3355326)</small> | <small>feat(conservation): add condition monitoring bounded context</small> | <small>14-11-2026 03:18:06</small> | <small>Bounded context Conservation para el monitoreo de condiciones.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[f9d584a](https://github.com/Market-Labs/backend/commit/f9d584a05c5b5b4cb97528fbf3454b378a30e45d)</small> | <small>feat(procurements): add purchase order bounded context</small> | <small>14-11-2026 03:18:04</small> | <small>Bounded context Procurements para órdenes de compra.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[283583c](https://github.com/Market-Labs/backend/commit/283583c501141a2ef74a0e01521f5dd643fa12e8)</small> | <small>feat(requisition): add supply request bounded context</small> | <small>14-11-2026 03:18:03</small> | <small>Bounded context Requisition para solicitudes de abastecimiento.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[0e3120f](https://github.com/Market-Labs/backend/commit/0e3120fb9a9d19737d769d48025b96b4179b952a)</small> | <small>feat(inventory): add stock management bounded context</small> | <small>14-11-2026 03:18:02</small> | <small>Bounded context Inventory para gestión de existencias.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[c964c09](https://github.com/Market-Labs/backend/commit/c964c098a12efef4c40b026c3dbdb0c40a1bcc53)</small> | <small>feat(products): add product catalog bounded context</small> | <small>14-11-2026 03:18:01</small> | <small>Bounded context Products para el catálogo.</small> |
| <small>backend</small> | <small>`origin/main`</small> | <small>[a8ae420](https://github.com/Market-Labs/backend/commit/a8ae42055f1dcc98e97ef725ee9de2a8aeec26d6)</small> | <small>feat(suppliers): add supplier directory bounded context</small> | <small>14-11-2026 03:18:00</small> | <small>Bounded context Suppliers para el directorio de proveedores.</small> |

La identidad de autor configurada en estos commits es `Lil Doggy`; el historial no permite atribuir cada cambio a un integrante distinto. Los commits documentan la implementación de los bounded contexts, la migración inicial de MySQL y la preparación del contenedor del backend.



#### 5.2.3.5. Execution Evidence for Sprint Review.

Las capturas de Scalar en `http://localhost:5262/scalar/v1` muestran la documentación de MarketGo API v1 y tres pruebas locales: `GET /api/v1/health`, `POST /api/v1/auth/sign-in` y `GET /api/v1/products`. Las tres solicitudes respondieron `200 OK`. La consulta de productos se realizó con autenticación Bearer y devolvió registros del catálogo. También se muestra el dashboard del administrador de minimarket en el frontend alojado en Vercel, con indicadores de inventario, abastecimiento y envíos.

| Escenario | Resultado esperado | Resultado observado | Evidencia |
|---|---|---|---|
| Inicio de la API y `GET /api/v1/health` | El servicio responde al control de salud. | `200 OK` con `status: Healthy` y `service: MarketGo API`. | Captura de Scalar incluida debajo |
| Documentación OpenAPI/Scalar | Scalar presenta MarketGo API v1 y las rutas de la API local. | Se observa el catálogo de endpoints y el servidor `localhost:5262`. | Captura de introducción incluida debajo |
| Inicio de sesión IAM | `POST /api/v1/auth/sign-in` autentica al usuario. | `200 OK` con los datos del administrador de minimarket y un token. | Capturas antes y después del envío incluidas debajo |
| Endpoint de negocio (Products) | `GET /api/v1/products` consulta el catálogo con autenticación. | `200 OK` con una lista de productos, entre ellos avena y brócoli orgánicos. | Captura de la consulta incluida debajo |
| Integración con el frontend | El dashboard presenta los datos de la cuenta de minimarket. | El dashboard muestra 401 unidades disponibles, 7 solicitudes de abastecimiento y 1 envío pendiente de recepción. | Captura del dashboard incluida debajo |

<div align="center">
  <img src="assets/chapter-05/sprint3-scalar-introduction.png" alt="Introducción de Scalar con MarketGo API v1 y servidor local" width="90%">
  <p><strong>Figura: Documentación de MarketGo API v1 en Scalar.</strong><br><em>Se observa el servidor local y el catálogo de servicios.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint3-scalar-health-200.png" alt="Respuesta 200 OK del control de salud en Scalar" width="90%">
  <p><strong>Figura: Control de salud de la API.</strong><br><em>GET /api/v1/health responde 200 OK con estado Healthy.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint3-scalar-signin-request.png" alt="Formulario vacío de inicio de sesión en Scalar" width="90%">
  <p><strong>Figura: Solicitud de inicio de sesión antes de completar los datos.</strong><br><em>Scalar muestra los campos email y password de POST /api/v1/auth/sign-in.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint3-scalar-signin-200.png" alt="Respuesta 200 OK del inicio de sesión del administrador en Scalar" width="90%">
  <p><strong>Figura: Inicio de sesión del administrador de minimarket.</strong><br><em>La API responde 200 OK y muestra los datos de la cuenta autenticada.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint3-scalar-products-200.png" alt="Respuesta 200 OK de productos con autenticación Bearer en Scalar" width="90%">
  <p><strong>Figura: Consulta autenticada del catálogo de productos.</strong><br><em>GET /api/v1/products responde 200 OK y devuelve productos orgánicos.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint3-frontend-dashboard-vercel.png" alt="Dashboard del administrador de MarketGo en el frontend de Vercel con indicadores de inventario, abastecimiento y envíos" width="90%">
  <p><strong>Figura: Dashboard del administrador de MarketGo desplegado en Vercel con 401 unidades disponibles, 7 solicitudes de abastecimiento y 1 envío pendiente.</strong></p>
</div>


#### 5.2.3.6. Services Documentation Evidence for Sprint Review.

El documento del capítulo III describe los contratos previstos. Scalar presenta las rutas de la API local. Las capturas muestran respuestas `200 OK` para el control de salud, el inicio de sesión y la consulta autenticada del catálogo de productos.

| Servicio documentado | Método y ruta visibles | Autorización y datos | Respuesta y error verificados | Enlace o captura de documentación |
|---|---|---|---|---|
| Control de salud de la base API | `GET /api/v1/health` ejecutado en Scalar | Público; no requiere datos de negocio | `200 OK` con `Healthy` y `MarketGo API` | Captura de respuesta en 5.2.3.5 |
| IAM: inicio de sesión | `POST /api/v1/auth/sign-in` ejecutado en Scalar | Correo y contraseña de un administrador de minimarket | `200 OK` con datos del usuario y token | Capturas de solicitud y respuesta en 5.2.3.5 |
| Products | `GET /api/v1/products` ejecutado en Scalar | Autenticación Bearer | `200 OK` con productos del catálogo | Captura de respuesta en 5.2.3.5 |
| Servicio de integración frontend | Implementado en el frontend: `POST /api/v1/auth/sign-up` para registrar la cuenta y `GET /api/v1/minimarkets/{organizationId}/dashboard` para consultar los indicadores. | Se creó un usuario nuevo con rol de administrador de minimarket. El registro envía nombre, correo, contraseña, organización, tipo de cuenta `minimarket` y aceptación de términos; la consulta del dashboard usa su sesión autenticada. | El dashboard del administrador muestra 401 unidades disponibles, 7 solicitudes y 1 envío pendiente de recepción. Mensaje definido en el frontend ante un fallo de registro: “Could not create your account. Please try again.” | Captura del dashboard del administrador en Vercel en 5.2.3.5; implementación en `IamApi.signUp` y `DashboardOverviewApi.getOverview`. |


#### 5.2.3.7. Software Deployment Evidence for Sprint Review.

El frontend, la landing page y el backend cuentan con despliegues en Vercel. El panel del backend muestra el despliegue de producción en estado `Ready`, el dominio `marketgo-backend.vercel.app` y el commit `7bd5c1c` de la rama `main`. Las capturas de Enzonic muestran la instancia `marketgo-sql` de MySQL 8.4 primero en estado «Durmiendo» y luego «Activa». El panel marca como completados los pasos de conexión de una app y primera consulta. Las pruebas de control de salud, inicio de sesión y consulta de productos se realizaron en la API local `localhost:5262` mediante Scalar.

| Componente | Plataforma | URL / configuración de Sprint 3 | Evidencia de publicación | Estado verificado |
|---|---|---|---|---|
| Landing page | Vercel | https://landing-page-tawny-gamma-97.vercel.app/ | Captura de la sección de videos en 5.4 y URL pública de la landing page | Página de MarketGo presentada en la captura de 5.4 |
| Frontend Web Application | Vercel | https://front-end-tan-kappa-94.vercel.app/ | Captura del dashboard en 5.2.3.5 con la URL `/home` visible | Dashboard del administrador con datos de inventario, abastecimiento y envíos |
| Backend Web Services | Vercel; ejecución local con Kestrel | https://marketgo-backend.vercel.app/; `http://localhost:5262/` | [Panel de producción en Vercel](https://vercel.com/acme-758f/marketgo-backend) y capturas locales de Scalar con respuestas `200 OK` en 5.2.3.5 | Despliegue de producción `Ready` desde `main` (`7bd5c1c`) |
| Base de datos de los Web Services | Enzonic Databases (MySQL 8.4) | Instancia `marketgo-sql` visible en el panel | [Panel de la base de datos en Enzonic](https://databases.enzonic.com/databases/01m7cr20728r84jnh69x8t32nr) y capturas de estados «Durmiendo» y «Activa» | Instancia `marketgo-sql` activa en la nueva captura |

<div align="center">
  <img src="assets/chapter-05/sprint3-mysql-enzonic.png" alt="Panel de Enzonic Databases con instancia marketgo-sql de MySQL 8.4" width="90%">
  <p><strong>Figura: Instancia MySQL de MarketGo en Enzonic Databases.</strong><br><em>Nota. Captura proporcionada por el equipo. El panel muestra el estado anterior «Durmiendo» de `marketgo-sql`.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint3-mysql-enzonic-active.png" alt="Panel de Enzonic Databases con la instancia marketgo-sql activa" width="90%">
  <p><strong>Figura: Instancia MySQL de MarketGo activa en Enzonic Databases.</strong><br><em>Nota. Captura proporcionada por el equipo. El panel muestra `marketgo-sql` en estado «Activa».</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint3-backend-vercel-deployment.png" alt="Panel de despliegue de producción del backend MarketGo en Vercel" width="90%">
  <p><strong>Figura: Despliegue de producción del backend MarketGo en Vercel.</strong><br><em>El panel muestra el estado Ready, el dominio marketgo-backend.vercel.app y el origen en main, commit 7bd5c1c.</em></p>
</div>



#### 5.2.3.8. Team Collaboration Insights during Sprint.

<div align="center">
  <img src="assets/chapter-05/sprint3-github-insights.png" alt="GitHub Insights del repositorio backend entre el 26 de octubre y el 26 de noviembre de 2026" width="90%">
  <p><strong>Figura: Insights del repositorio backend, del 26 de octubre al 26 de noviembre de 2026.</strong></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint3-github-contributors.png" alt="GitHub Contributors del repositorio backend durante los últimos tres meses" width="90%">
  <p><strong>Figura: Contribuciones al repositorio backend durante los últimos tres meses.</strong></p>
</div>



### 5.2.4. Sprint 4

#### 5.2.4.1. Spring Planning 4.

La reunión de planificación del Sprint 4 está programada para el 29 de noviembre de 2026 a las 9:00 p. m. por videollamada. El sprint se centra en las correcciones recientes del backend y frontend y en las pruebas de funcionamiento realizadas durante esta semana. Se conserva la estructura de seguimiento del Sprint 3.

| **Sprint Planning Sprint 4** |  |
|---|---|
| **Sprint Planning Background** |  |
| Date | 29 de noviembre de 2026 |
| Time | 9:00 p. m. (hora de Lima) |
| Location | Videollamada |
| Prepared By | Albino Florencio Cáceres Pizarro, team leader |
| Equipo considerado para la planificación | Albino Florencio Cáceres Pizarro<br>Matias Daniel Huaranga Romero<br>Winnie Lisbeth Merino Ordinola<br>Andre Sebastian Quispe Almonacid<br>Alexis Calin Torres Huaman |
| Sprint 3 Review Summary | El Sprint 3 integró los bounded contexts del backend y documentó en Scalar respuestas `200 OK` de salud, inicio de sesión y consulta de productos. También se registraron el frontend en Vercel y la instancia MySQL de Enzonic. |
| Sprint 3 Retrospective Summary | Los cambios del 27 y 28 de noviembre se concentraron en usuarios y roles, contactos de clientes, catálogo, alertas, fechas de vencimiento y presentación de reportes. |
| **Sprint Goal & Technical Stories** |  |
| **Sprint 4 Goal** | Consolidar las correcciones finales del backend y frontend y documentar las pruebas de funcionamiento realizadas durante la semana. |
| Technical Stories seleccionadas | Se continúa el trabajo sobre los módulos del Sprint 3; las correcciones registradas no se presentan como nuevas historias `TS-*`. |
| Sprint 4 Velocity | 15 Story Points completados en las seis tareas de corrección y pruebas de funcionamiento. |
| Sum of Story Points | 15 Story Points (T032–T037). Corresponden solo al trabajo de Sprint 4 y no duplican los 27 puntos de las Technical Stories del Sprint 3. |

#### 5.2.4.2. Aspect Leaders and Collaborators.

Se conserva la matriz de responsables por bounded context empleada en Sprint 3 para organizar la revisión de las correcciones. `L` identifica al líder del aspecto y `C` a un colaborador.

| <small>Team Member</small> | <small>Shared / API</small> | <small>Iam</small> | <small>Organizations</small> | <small>Catalog<wbr>Inventory</small> | <small>Conservation<wbr>Quality</small> | <small>Procurement<wbr>Orders</small> | <small>Alerts<wbr>Notifications</small> | <small>Commercial<wbr>Contact</small> |
|---|---|---|---|---|---|---|---|---|
| <small>Cáceres Pizarro, Albino Florencio</small> | <small>L</small> | <small>L</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> |
| <small>Huaranga Romero, Matias Daniel</small> | <small>C</small> | <small>C</small> | <small>L</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>L</small> |
| <small>Merino Ordinola, Winnie Lisbeth</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>L</small> | <small>C</small> | <small>C</small> |
| <small>Quispe Almonacid, Andre Sebastian</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>L</small> | <small>L</small> | <small>C</small> | <small>C</small> | <small>C</small> |
| <small>Torres Huaman, Alexis Calin</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>C</small> | <small>L</small> | <small>C</small> |

#### 5.2.4.3. Sprint Backlog 4.

La captura actualizada del tablero Sprint Backlog 4 muestra cero tarjetas en Stories, seis tareas en Done y las columnas To-Do, In-Process, To-Review y To-Fix sin tarjetas. El backlog reúne las correcciones finales y las pruebas de funcionamiento; se conserva el formato de la tabla del Sprint 3 sin duplicar sus puntos.

**Tablero de Trello (Sprint 4):** [https://trello.com/b/ZSzQLGXd](https://trello.com/b/ZSzQLGXd).

<div align="center">
  <img src="assets/chapter-05/sprint4-trello-backlog.png" alt="Tablero Trello Sprint Backlog 4 con Stories vacío y seis tareas en Done" width="100%">
  <p><strong>Figura: Tablero Sprint Backlog 4 de MarketGo.</strong><br><em>Se observan la meta del sprint, Stories vacío y seis tareas en Done.</em></p>
</div>

Las seis tarjetas de trabajo están en **Done** en el tablero público. No se crearon nuevas User Stories ni Technical Stories: cada tarea corresponde a un ajuste del alcance existente. Los Story Points y la estimación en horas del Sprint 4 se registran en la tabla siguiente.

| Story ID | Story Title / alcance | Task ID | Task Title | Task Description | Story Points | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---:|---:|---|---|
| Sin US/TS nueva | Ajuste IAM | [T032](https://trello.com/c/Ym6NzNpZ) | Corregir gestión de miembros y roles IAM | Gestionar miembros de la organización y mostrar el rol de acceso. | 3 | 6 h | Albino Florencio Cáceres Pizarro | Done |
| Sin US/TS nueva | Ajuste Profiles | [T033](https://trello.com/c/aV6NJD0s) | Corregir desactivación de contactos de clientes | Conservar el registro de contactos desactivados y ocultarlos en la vista principal. | 2 | 4 h | Matias Daniel Huaranga Romero | Done |
| Sin US/TS nueva | Ajuste CatalogInventory | [T034](https://trello.com/c/tRKSrJQK) | Corregir categorías, lotes y vencimientos | Mostrar códigos de categoría, distinguir lotes y presentar fechas de vencimiento. | 3 | 6 h | Andre Sebastian Quispe Almonacid | Done |
| Sin US/TS nueva | Ajuste AlertsNotifications | [T035](https://trello.com/c/9vv90SWF) | Mostrar alertas por vencimiento y stock | Presentar avisos de vencimiento y advertencias de stock en la interfaz. | 2 | 4 h | Alexis Calin Torres Huaman | Done |
| Sin US/TS nueva | Ajuste Analytics | [T036](https://trello.com/c/VAAC1g6U) | Evitar recorte de columnas en reporte PDF | Ajustar la presentación del reporte PDF para que sus columnas no se corten. | 2 | 4 h | Andre Sebastian Quispe Almonacid | Done |
| Sin US/TS nueva | Pruebas de funcionamiento | [T037](https://trello.com/c/MTgWCtND) | Documentar resultados de pruebas de funcionamiento | Registrar inicio de sesión, consultas del administrador y exportaciones PDF y Excel. | 3 | 6 h | Alexis Calin Torres Huaman | Done |
| **Total** | **Seis tareas del Sprint 4** | **T032–T037** |  |  | **15** | **30 h estimadas** |  | **6 Done** |

#### 5.2.4.4. Development Evidence for Sprint Review.

La tabla conserva las columnas del Sprint 3 y registra los commits recientes de los repositorios de backend y frontend relacionados con las correcciones finales. Las horas corresponden al registro local de Git en Lima (UTC-5).

| <small>Repositorio</small> | <small>Rama verificada</small> | <small>Commit Id</small> | <small>Commit Message</small> | <small>Fecha y hora (Lima, UTC-5)</small> | <small>Funcionalidad evidenciada</small> |
|---|---|---|---|---|---|
| <small>backend</small> | <small>`main`</small> | <small>[3a6fb11](https://github.com/Market-Labs/backend/commit/3a6fb1131912863985bb7c8e8db149b9386f7b26)</small> | <small>fix(profiles): preserve client contacts when deactivated</small> | <small>28-11-2026 01:19:20</small> | <small>Conservación de contactos desactivados y ajuste de su consulta.</small> |
| <small>backend</small> | <small>`main`</small> | <small>[b5c26b5](https://github.com/Market-Labs/backend/commit/b5c26b52a7336153e8b9d9467955008c4ec6d17c)</small> | <small>feat(iam): manage organization members and roles</small> | <small>27-11-2026 18:54:02</small> | <small>Gestión de miembros y roles de la organización.</small> |
| <small>front-end</small> | <small>`main`</small> | <small>[0dfc7a4](https://github.com/Market-Labs/front-end/commit/0dfc7a4f73317f78a0aff446693dd92c1115f990)</small> | <small>feat(products): show expiration dates on product cards</small> | <small>28-11-2026 02:40:09</small> | <small>Fechas de vencimiento en las tarjetas de productos.</small> |
| <small>front-end</small> | <small>`main`</small> | <small>[097f098](https://github.com/Market-Labs/front-end/commit/097f098f283ff19c58879795f3dcbb07d530c02f)</small> | <small>fix(alerts): show inventory expiration and stock warnings</small> | <small>28-11-2026 02:34:47</small> | <small>Alertas por vencimiento y advertencias de stock.</small> |
| <small>front-end</small> | <small>`main`</small> | <small>[4fe506c](https://github.com/Market-Labs/front-end/commit/4fe506c94793d3a01090d94d42cc0bdda60d7a93)</small> | <small>fix(catalog): display category codes and distinguish inventory lots</small> | <small>28-11-2026 02:16:24</small> | <small>Códigos de categoría y distinción de lotes.</small> |
| <small>front-end</small> | <small>`main`</small> | <small>[2cdf084](https://github.com/Market-Labs/front-end/commit/2cdf08413e6cfa9223d6ab7d3b1c899f9a237c21)</small> | <small>fix(analytics): prevent cropped PDF report columns</small> | <small>28-11-2026 01:28:39</small> | <small>Ajuste del ancho de columnas del reporte PDF.</small> |
| <small>front-end</small> | <small>`main`</small> | <small>[13205af](https://github.com/Market-Labs/front-end/commit/13205afdff5b19f6f2d6da0572edc414e592fd08)</small> | <small>fix: clarify deactivation and hide inactive clients</small> | <small>28-11-2026 01:19:09</small> | <small>Mensajes de desactivación y ocultamiento de clientes inactivos.</small> |
| <small>front-end</small> | <small>`main`</small> | <small>[3b0c6b3](https://github.com/Market-Labs/front-end/commit/3b0c6b3411e4526d1e57f2274e20b7854b88dab9)</small> | <small>fix(iam): show account access role in sidebar</small> | <small>27-11-2026 18:58:32</small> | <small>Visualización del rol de acceso en la barra lateral.</small> |
| <small>front-end</small> | <small>`main`</small> | <small>[2e046a7](https://github.com/Market-Labs/front-end/commit/2e046a7438ae0fe0721c7d4341b41024ba4aad1d)</small> | <small>feat(iam): enable organization user management</small> | <small>27-11-2026 18:54:05</small> | <small>Administración de usuarios de la organización desde la interfaz.</small> |

#### 5.2.4.5. Execution Evidence for Sprint Review.

La revisión de ejecución del Sprint 4 conserva las columnas del Sprint 3. En Scalar, el administrador inició sesión y consultó Dashboard, Inventory y Analytics; las cuatro solicitudes devolvieron `200 OK`. Se comprobó además la exportación de inventario a PDF y Excel. De acuerdo con las pruebas de funcionamiento realizadas por el equipo, la aplicación está completamente funcional.

| Escenario | Resultado esperado | Resultado observado | Evidencia |
|---|---|---|---|
| Gestión de usuarios y roles | Mostrar el rol de acceso y permitir administrar miembros de la organización. | Cambios registrados en backend y frontend el 27 de noviembre. | Commits de IAM en 5.2.4.4 |
| Contactos de clientes | Desactivar contactos sin perder su registro y ocultar los inactivos en la vista principal. | Cambios registrados en backend y frontend el 28 de noviembre. | Commits de Profiles y clientes en 5.2.4.4 |
| Catálogo, inventario y alertas | Mostrar categorías, lotes, vencimientos y advertencias de stock. | Correcciones registradas en el frontend el 28 de noviembre. | Commits de catálogo, productos y alertas en 5.2.4.4 |
| Reporte PDF | Presentar las columnas sin recortes. | Corrección registrada en el frontend el 28 de noviembre. | Commit de Analytics en 5.2.4.4 |
| Dashboard del administrador | Consultar los indicadores de la organización autenticada. | `GET /api/v1/minimarkets/{organizationId}/dashboard` respondió `200 OK`: score 100, stock disponible 401 y 7 requisiciones visibles. | Captura de Scalar incluida debajo |
| Inventario del administrador | Consultar lotes y existencias de la organización autenticada. | `GET /api/v1/minimarkets/{organizationId}/inventory` respondió `200 OK` con productos, stock, código de lote y vencimiento. | Captura de Scalar incluida debajo |
| Analytics del administrador | Consultar los indicadores de inventario, mermas y conservación. | `GET /api/v1/minimarkets/{organizationId}/analytics` respondió `200 OK`: inventario total 401, 1 merma registrada y score de conservación 100. | Captura de Scalar incluida debajo |
| Inicio de sesión IAM | Autenticar al administrador de minimarket. | `POST /api/v1/auth/sign-in` respondió `200 OK` con los datos de la cuenta. | Captura de Scalar incluida debajo |
| Exportación de inventario | Generar archivos PDF y Excel con los datos de inventario. | La captura muestra el reporte PDF y la hoja Excel con productos, categorías, lotes y stock. | Captura de ambas exportaciones incluida debajo |
| Pruebas de funcionamiento | Comprobar acceso, consultas del administrador y exportaciones. | Las solicitudes documentadas respondieron `200 OK` y se generaron los archivos PDF y Excel. | Capturas incluidas debajo |

**Video del recorrido por la aplicación:** [About the Product en YouTube](https://youtu.be/D0y_F9tcJrs) (2:17). Es el mismo video enlazado en 5.4; la siguiente captura muestra el Centro de alertas durante la navegación por el frontend.

<div align="center">
  <img src="assets/chapter-05/sprint4-about-product-alerts-video.png" alt="Fotograma del video About the Product con el Centro de alertas de MarketGo" width="90%">
  <p><strong>Figura: Recorrido por el Centro de alertas en About the Product.</strong><br><em>El fotograma muestra la vista de alertas de la aplicación web publicada.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint4-scalar-dashboard-admin.png" alt="Scalar: Dashboard de minimarket con respuesta 200 OK para la cuenta administradora" width="90%">
  <p><strong>Figura: Consulta autenticada del Dashboard.</strong><br><em>La respuesta muestra score 100, 401 unidades disponibles y 7 requisiciones.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint4-scalar-inventory-admin.png" alt="Scalar: Inventory de minimarket con respuesta 200 OK y lotes de productos" width="90%">
  <p><strong>Figura: Consulta autenticada del inventario.</strong><br><em>La respuesta incluye productos, stock, código de lote y fecha de vencimiento.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint4-scalar-analytics-admin.png" alt="Scalar: Analytics de minimarket con respuesta 200 OK e indicadores" width="90%">
  <p><strong>Figura: Consulta autenticada de Analytics.</strong><br><em>La respuesta muestra inventario total 401, una merma registrada y score de conservación 100.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint4-scalar-iam-signin-200.png" alt="Scalar: inicio de sesión IAM del administrador con respuesta 200 OK" width="90%">
  <p><strong>Figura: Inicio de sesión del administrador en Scalar.</strong><br><em>POST /api/v1/auth/sign-in responde 200 OK y presenta los datos de la cuenta autenticada.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint4-export-pdf-excel.png" alt="Exportación del inventario de MarketGo en PDF y Excel" width="90%">
  <p><strong>Figura: Exportaciones PDF y Excel del inventario.</strong><br><em>Ambos archivos muestran productos, categorías, lotes y existencias del inventario.</em></p>
</div>

#### 5.2.4.6. Services Documentation Evidence for Sprint Review.

Los cambios del backend amplían la gestión de usuarios de IAM y ajustan la desactivación de contactos en Profiles. Se conserva el formato de documentación de servicios del Sprint 3. Las capturas de Scalar documentan respuestas `200 OK` de inicio de sesión IAM, Dashboard, Inventory y Analytics para la cuenta administradora.

| Servicio documentado | Método y ruta visibles | Autorización y datos | Respuesta y error verificados | Enlace o captura de documentación |
|---|---|---|---|---|
| IAM: inicio de sesión | `POST /api/v1/auth/sign-in` | Correo y contraseña del administrador de minimarket | `200 OK` con usuario autenticado y token | Captura de Scalar en 5.2.4.5 |
| IAM: miembros | `POST /api/v1/users/members` y `PATCH /api/v1/users/members/{id}` | Solicitudes autenticadas; rol `owner` o `administrator`. Creación con nombre, correo, contraseña y nivel de acceso; actualización con nivel y estado. | En código: `201 Created` al crear, `200 OK` al actualizar; `403` sin rol autorizado. | Commits de IAM en 5.2.4.4 |
| Profiles: contactos | `GET /api/v1/suppliers/{organizationId}/clients` y `POST /api/v1/suppliers/{organizationId}/clients/{id}/deactivate` | Solicitudes autenticadas de la organización proveedora. | En código: `200 OK` al listar contactos activos y `204 No Content` al desactivar. | Commit de Profiles en 5.2.4.4 |
| Dashboard | `GET /api/v1/minimarkets/{organizationId}/dashboard` | Bearer de administrador y `organizationId` de su minimarket | `200 OK` con score e indicadores de stock y requisiciones | Captura de Scalar en 5.2.4.5 |
| Inventory | `GET /api/v1/minimarkets/{organizationId}/inventory` | Bearer de administrador y `organizationId` de su minimarket | `200 OK` con lotes, stock y fechas de vencimiento | Captura de Scalar en 5.2.4.5 |
| Analytics | `GET /api/v1/minimarkets/{organizationId}/analytics` | Bearer de administrador y `organizationId` de su minimarket | `200 OK` con indicadores de inventario, mermas y conservación | Captura de Scalar en 5.2.4.5 |
| Servicio de integración frontend | Gestión de usuarios, contactos, catálogo y alertas mediante la aplicación web. | Sesión y organización asociadas al usuario. | Los cambios de interfaz se registran en los commits del frontend. | Commits del frontend en 5.2.4.4 |

#### 5.2.4.7. Software Deployment Evidence for Sprint Review.

El Sprint 4 utiliza los entornos publicados de MarketGo. Las capturas de Enzonic muestran la instancia MySQL 8.4 `marketgo-sql` activa, las tablas de la base `main` y las gráficas de operación del panel. La tabla mantiene el formato del Sprint 3.

| Componente | Plataforma | URL / configuración de Sprint 4 | Evidencia de publicación | Estado verificado |
|---|---|---|---|---|
| Landing page | Vercel | https://landing-page-tawny-gamma-97.vercel.app/ | Captura y enlace en 5.4 | URL documentada en 5.1.4 |
| Frontend Web Application | Vercel | https://front-end-tan-kappa-94.vercel.app/ | Captura del dashboard en 5.2.3.5; commits de correcciones en 5.2.4.4 | Frontend publicado en Vercel |
| Backend Web Services | Vercel; ejecución local con Kestrel | https://marketgo-backend.vercel.app/; `http://localhost:5262/` | Panel de Vercel en 5.2.3.7; commits de IAM y Profiles en 5.2.4.4 | Backend publicado en Vercel |
| Base de datos de los Web Services | Enzonic Databases (MySQL 8.4) | Instancia `marketgo-sql`, base `main` | Capturas de conexión, tablas y métricas incluidas debajo | Instancia activa; el panel muestra datos almacenados y métricas de operación |

<div align="center">
  <img src="assets/chapter-05/sprint4-enzonic-instance.png" alt="Panel de Enzonic con la instancia marketgo-sql activa y parámetros de conexión" width="90%">
  <p><strong>Figura: Alojamiento de la base de datos en Enzonic.</strong><br><em>La instancia marketgo-sql aparece activa; se muestran MySQL 8.4 y la base main.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint4-enzonic-tables.png" alt="Tablas de la base main en Enzonic, incluidas products, inventory_items, supply_requests y users" width="90%">
  <p><strong>Figura: Tablas almacenadas en la base main.</strong><br><em>El panel muestra las tablas del sistema y el historial de migraciones de Entity Framework.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint4-enzonic-metrics.png" alt="Panel de métricas de Enzonic con consultas por segundo, almacenamiento y despertares" width="90%">
  <p><strong>Figura: Métricas de operación de marketgo-sql.</strong><br><em>Se observan las gráficas de consultas por segundo, almacenamiento y despertares; el punto seleccionado marca 1,49 consultas por segundo a las 02:00.</em></p>
</div>

#### 5.2.4.8. Team Collaboration Insights during Sprint.

Los commits de backend y frontend de 5.2.4.4 registran las correcciones del Sprint 4. Las capturas siguientes corresponden al repositorio **backend** de MarketLabs. GitHub Pulse muestra el periodo del 22 al 29 de noviembre de 2026: cuatro autores, 17 commits en `main`, nueve archivos modificados, 148 líneas añadidas y 58 eliminadas. La vista Contributors presenta la actividad semanal del repositorio en el intervalo de tres meses seleccionado; su gráfico no se limita exclusivamente a Sprint 4.

<div align="center">
  <img src="assets/chapter-05/sprint4-github-insights-backend.png" alt="GitHub Pulse del repositorio backend del 22 al 29 de noviembre de 2026: cuatro autores y 17 commits" width="90%">
  <p><strong>Figura: Insights del repositorio backend durante la semana del Sprint 4.</strong><br><em>Pulse registra cuatro autores y 17 commits en main.</em></p>
</div>

<div align="center">
  <img src="assets/chapter-05/sprint4-github-contributors-backend.png" alt="GitHub Contributors del repositorio backend con actividad semanal de los últimos tres meses" width="90%">
  <p><strong>Figura: Contributors del repositorio backend.</strong><br><em>La captura muestra contribuciones semanales a main durante los últimos tres meses.</em></p>
</div>

## 5.3. Validation Interviews.

Las entrevistas de validación permitieron recoger las opiniones de administradores de minimarkets y proveedores de productos orgánicos después de interactuar con la landing page y la aplicación web de MarketGo. Sus respuestas se resumen en 5.3.2. La evaluación heurística de la interfaz se documenta por separado en 5.3.3, con el formato indicado en el statement del proyecto.


### 5.3.1. Diseño de Entrevistas.

| Elemento | Diseño de la validación |
|---|---|
| Objetivo | Evaluar si la propuesta de valor de la landing page se entiende y si los flujos de la aplicación ofrecen información útil para inventario, abastecimiento y atención de pedidos. |
| Participantes | Tres administradores de minimarket y tres proveedores de productos orgánicos entrevistados previamente durante el Needfinding. |
| Modalidad | Interacción con la landing page y la aplicación web, seguida de preguntas sobre claridad, utilidad y facilidad de uso. |
| Duración | Entrevista N.° 1: 7:17 min; N.° 2: 7:25 min; N.° 3: 9:05 min; N.° 4: 3:20 min; N.° 5: 4:59 min; N.° 6: 6:46 min. |
| Instrumento | Guía de 12 preguntas por segmento, observación de acciones y dificultades, y registro de respuestas. |
| Evidencia | Respuestas resumidas, capturas y enlaces de grabación de las seis entrevistas en 5.3.2. |

**Recorrido para administradores:** explorar Inicio, información del producto, videos, planes y contacto de la landing; entrar en la aplicación con una cuenta de prueba de administrador; revisar dashboard, inventario, proveedores, solicitudes de abastecimiento y recepción.

**Preguntas para administradores de minimarkets**

1. Después de recorrer la landing page, ¿entendiste qué problema busca resolver MarketGo?
2. ¿La información del producto y los videos te ayudaron a comprender cómo podrías usarlo en tu minimarket?
3. Al revisar los planes, ¿te parece clara la información sobre sus costos y beneficios? ¿Qué explicarías mejor?
4. ¿Te resultó claro cómo pasar de la landing page al inicio de sesión de la aplicación?
5. Al entrar al dashboard, ¿entendiste qué representan los indicadores de inventario, solicitudes y envíos?
6. Al revisar el inventario, ¿pudiste identificar qué lotes tienen bajo stock o una fecha de vencimiento que requiere atención?
7. ¿La información de producto, lote, stock y vencimiento fue suficiente para decidir qué acción tomarías?
8. Al revisar la actividad reciente y las alertas, ¿pudiste reconocer qué situación atenderías primero?
9. ¿La información del directorio de proveedores te resultó útil para elegir a quién solicitar productos?
10. Después de crear una solicitud de abastecimiento, ¿quedó claro qué información se registró y cómo consultarías su estado?
11. Después de probar la aplicación, ¿qué tan fácil te resultó usarla para revisar inventario, proveedores y pedidos? ¿Qué partes fueron intuitivas y cuáles te generaron dudas?
12. Después de probar MarketGo, ¿la usarías para gestionar tu inventario y tus pedidos de abastecimiento? ¿Por qué?

**Recorrido para proveedores:** explorar la propuesta, videos, planes y contacto de la landing; entrar en la aplicación con una cuenta de prueba de proveedor; revisar dashboard, productos, inventario, solicitudes y órdenes de envío.

**Preguntas para proveedores de productos orgánicos**

1. Después de recorrer la landing page, ¿entendiste qué ofrece MarketGo a un proveedor?
2. ¿La información del producto y los videos explicaron con claridad cómo se relacionaría tu negocio con los minimarkets?
3. Al revisar los planes, ¿te parece clara la información sobre sus costos y beneficios? ¿Qué explicarías mejor?
4. ¿Te resultó claro cómo pasar de la landing page al registro o inicio de sesión de la aplicación?
5. Al entrar al dashboard, ¿entendiste qué información se muestra sobre solicitudes, órdenes y productos?
6. ¿La vista de productos te permitió comprender cómo consultar o mantener actualizado tu catálogo?
7. Al revisar el inventario, ¿la información de lotes y stock te ayudaría a confirmar la disponibilidad de un producto?
8. Al abrir una solicitud de abastecimiento, ¿contabas con la información necesaria para decidir si podías atenderla?
9. ¿Te resultaron claros los estados y las acciones para aceptar o rechazar una solicitud?
10. Al preparar una orden de envío, ¿la aplicación mostró los datos que necesitarías para coordinar el despacho?
11. Después de probar la aplicación, ¿qué tan fácil te resultó usarla? ¿Qué partes te parecieron intuitivas y cuáles te generaron dudas?
12. Después de probar MarketGo, ¿la usarías para gestionar las solicitudes y pedidos de tus clientes? ¿Por qué?


### 5.3.2. Registro de Entrevistas.

Se registran seis entrevistas de validación realizadas con participantes del Needfinding (apartado 2.2.2) el 9 de noviembre de 2026. Los resúmenes siguientes sintetizan sus respuestas. Los números originales de las entrevistas se mantienen para identificar las grabaciones y capturas correspondientes.

<table style="width:100%; border-collapse:collapse;" border="1">
  <tbody>
    <tr><td colspan="4" align="center"><strong>Entrevista N.° 1</strong></td></tr>
    <tr><td colspan="4" align="center"><img src="assets/chapter-05/validation-interview-01-rodrigo-guevara.png" alt="Captura de la entrevista de validación con Rodrigo Guevara" width="40%"></td></tr>
    <tr><td colspan="2" align="center"><strong>Información del entrevistado</strong></td><td colspan="2" align="center"><strong>Contexto de validación</strong></td></tr>
    <tr><td><strong>Nombre completo</strong></td><td>Rodrigo Guevara</td><td><strong>Segmento objetivo</strong></td><td>Administrador de minimarket</td></tr>
    <tr><td><strong>Edad</strong></td><td>26 años</td><td><strong>Producto validado</strong></td><td>Landing page y Frontend Web Application de MarketGo</td></tr>
    <tr><td><strong>Ubicación</strong></td><td>José Leonardo Ortiz, Chiclayo, Lambayeque</td><td><strong>Duración</strong></td><td>7 min 17 s (00:07:17)</td></tr>
    <tr><td><strong>Cargo</strong></td><td>Administrador general</td><td><strong>Fecha</strong></td><td>9 de noviembre de 2026</td></tr>
    <tr><td colspan="4"><strong>URL de grabación:</strong> <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241g152_upc_edu_pe/IQBMeKKBPStQTLnZa0tYsur2AVNLA_lj9zCQaGlynYErxkA?e=7EjUeM">Ver entrevista en SharePoint</a></td></tr>
    <tr><td colspan="4"><strong>Resumen de la entrevista</strong><br><br>Rodrigo comprendió la propuesta de centralizar inventario y pedidos y encontró claro el acceso desde la landing page. Los videos, el dashboard, la información de lotes y vencimientos, el directorio de proveedores y el seguimiento de solicitudes le resultaron útiles para reducir las revisiones manuales y la dispersión entre Excel, POS, libreta y WhatsApp. Señaló que convendría explicar mejor qué funciones incluye cada plan, mostrar cómo registrar un producto, añadir la fecha de ingreso de cada lote y ordenar las alertas por prioridad. También pidió acceso directo desde los indicadores, tiempos de entrega de proveedores y avisos cuando cambie el estado de una solicitud. Le tomó tiempo distinguir entre solicitudes y envíos; indicó que usaría la plataforma para gestionar inventario y abastecimiento.</td></tr>
  </tbody>
</table>

<table style="width:100%; border-collapse:collapse; table-layout:fixed;" border="1">
  <tbody>
    <tr><td colspan="4" align="center"><strong>Entrevista N.° 2</strong></td></tr>
    <tr><td colspan="4" align="center"> <img src="assets/chapter-05/interview_roly_.png" alt="Interview evidence" width="40%"></td></tr>
    <tr><td colspan="2" align="center"><strong>Información del entrevistado</strong></td><td colspan="2" align="center"><strong>Contexto de validación</strong></td></tr>
    <tr><td><strong>Nombre completo</strong></td><td>Roly Hans Luna</td><td><strong>Segmento objetivo</strong></td><td>Administrador de minimarket orgánico</td></tr>
    <tr><td><strong>Edad</strong></td><td>28 años</td><td><strong>Producto validado</strong></td><td>Landing page y Frontend Web Application de MarketGo</td></tr>
    <tr><td><strong>Ubicación</strong></td><td>San Isidro, Lima</td><td><strong>Duración</strong></td><td>7:25</td></tr>
    <tr><td><strong>Cargo</strong></td><td>Administrador de minimarket orgánico</td><td><strong>Fecha</strong></td><td>9 de noviembre de 2026</td></tr>
    <tr><td colspan="4" style="overflow-wrap:anywhere; word-break:break-all;"><strong>URL de grabación:</strong> https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231e504_upc_edu_pe/IQDZBOmLa_eIR4mQ4dPi7ROaAcEHAY0buLgJNTCoFkZAWvA?e=fQLSqG&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D</td></tr>
    <tr><td colspan="4"><strong>Resumen de la entrevista</strong><br><br>Roly identificó la utilidad de MarketGo para controlar productos perecibles, existencias y pedidos. Valoró la lectura rápida del dashboard, los lotes y vencimientos, las alertas y el estado de las solicitudes; consideró especialmente importante recibir avisos de conservación y vencimiento en el celular. Solicitó mayor claridad sobre los límites de cada plan y demostraciones de uso móvil. Propuso mostrar condiciones de conservación junto al lote, destacar productos próximos a vencer, informar precios, disponibilidad y tiempos de entrega de proveedores, y contemplar recepciones parciales y correcciones de cantidades. Consideraría usar la aplicación si mantiene una experiencia cómoda desde el teléfono y reduce el trabajo manual con Excel y WhatsApp.</td></tr>
  </tbody>
</table>

<table style="width:100%; border-collapse:collapse;" border="1">
  <tbody>
    <tr><td colspan="4" align="center"><strong>Entrevista N.° 3</strong></td></tr>
    <tr><td colspan="4" align="center"><img src="assets/chapter-05/validation-interview-03-pedro-gomes.png" alt="Captura de la entrevista de validación con Pedro Gomes" height="350"></td></tr>
    <tr><td colspan="2" align="center"><strong>Información del entrevistado</strong></td><td colspan="2" align="center"><strong>Contexto de validación</strong></td></tr>
    <tr><td><strong>Nombre completo</strong></td><td>Pedro Gomes</td><td><strong>Segmento objetivo</strong></td><td>Administrador de minimarket</td></tr>
    <tr><td><strong>Edad</strong></td><td>38 años</td><td><strong>Producto validado</strong></td><td>Landing page y Frontend Web Application de MarketGo</td></tr>
    <tr><td><strong>Ubicación</strong></td><td>Santiago de Surco, Lima</td><td><strong>Duración</strong></td><td>9:05</td></tr>
    <tr><td><strong>Cargo</strong></td><td>Administrador de minimarket</td><td><strong>Fecha</strong></td><td>9 de noviembre de 2026</td></tr>
    <tr><td><strong>Experiencia</strong></td><td colspan="3">7 años</td></tr>
    <tr><td colspan="4"><strong>URL de grabación:</strong> <a href="https://youtu.be/yIRWC9GHges">Ver entrevista en YouTube</a></td></tr>
    <tr><td colspan="4"><strong>Resumen de la entrevista</strong><br><br>Pedro comprendió que MarketGo permite centralizar la gestión de inventarios y pedidos de abastecimiento, actividades que actualmente realiza mediante Excel, WhatsApp y llamadas. Consideró claros el acceso a la aplicación, el dashboard, el inventario, el directorio de proveedores y el seguimiento de solicitudes. Destacó la utilidad del control de stock, lotes y fechas de vencimiento. Sugirió incorporar un video sobre el proceso completo de recepción de productos, detallar las funcionalidades y costos adicionales de cada plan, incluir explicaciones de los indicadores y permitir consultar el historial de movimientos de los lotes y pedidos por proveedor. Asimismo, recomendó diferenciar las alertas urgentes de las informativas y explicar las acciones disponibles según el estado de cada solicitud. Consideraría implementar MarketGo para mejorar la organización del negocio y el seguimiento de sus pedidos de abastecimiento.</td></tr>
  </tbody>
</table>

<table style="width:100%; border-collapse:collapse;" border="1">
  <tbody>
    <tr><td colspan="4" align="center"><strong>Entrevista N.° 4</strong></td></tr>
    <tr><td colspan="4" align="center"><img src="assets/chapter-05/validation-interview-04-alvaro-chojaga.png" alt="Captura de la entrevista de validación con Álvaro Chojaga" height="350"></td></tr>
    <tr><td colspan="2" align="center"><strong>Información del entrevistado</strong></td><td colspan="2" align="center"><strong>Contexto de validación</strong></td></tr>
    <tr><td><strong>Nombre completo</strong></td><td>Álvaro Chojaga</td><td><strong>Segmento objetivo</strong></td><td>Proveedor de productos orgánicos</td></tr>
    <tr><td><strong>Edad</strong></td><td>54 años</td><td><strong>Producto validado</strong></td><td>Landing page y Frontend Web Application de MarketGo</td></tr>
    <tr><td><strong>Ubicación</strong></td><td>Miraflores, Lima</td><td><strong>Duración</strong></td><td>3:20</td></tr>
    <tr><td><strong>Cargo</strong></td><td>Administrador / jefe de operaciones y ventas</td><td><strong>Fecha</strong></td><td>9 de noviembre de 2026</td></tr>
    <tr><td colspan="4"><strong>URL de grabación:</strong> <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410746_upc_edu_pe/IQBPvQdsBRwmSY7N9jPvpshZARxK5EWr7ILNoehd8psQcR8?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&amp;e=WJj9sa">Ver entrevista en SharePoint</a></td></tr>
    <tr><td colspan="4"><strong>Resumen de la entrevista</strong><br><br>Álvaro comprendió que MarketGo permite organizar el catálogo y coordinar solicitudes de minimarkets, funciones que hoy gestiona con Excel y WhatsApp. Le resultaron claros el acceso, el dashboard, el catálogo, la consulta de stock y las acciones principales de las solicitudes. Pidió un video del flujo completo, límites de productos y clientes por plan, actualización sencilla de precios y cantidades, y avisos cuando el stock no alcance. Para coordinar entregas sugirió registrar la fecha solicitada, el destino y observaciones de transporte. También pidió confirmar antes de rechazar, registrar el motivo del rechazo y explicar mejor la diferencia entre solicitud aceptada y orden de envío. Consideraría utilizar la plataforma para ordenar sus operaciones.</td></tr>
  </tbody>
</table>

<table style="width:100%; border-collapse:collapse;" border="1">
  <tbody>
    <tr><td colspan="4" align="center"><strong>Entrevista N.° 5</strong></td></tr>
    <tr><td colspan="4" align="center"><img src="assets/chapter-05/validation-interview-05-luz-rojas.png" alt="Captura de la entrevista de validación con Luz Rojas" height="350"></td></tr>
    <tr><td colspan="2" align="center"><strong>Información del entrevistado</strong></td><td colspan="2" align="center"><strong>Contexto de validación</strong></td></tr>
    <tr><td><strong>Nombre completo</strong></td><td>Luz Rojas</td><td><strong>Segmento objetivo</strong></td><td>Proveedora de productos orgánicos</td></tr>
    <tr><td><strong>Edad</strong></td><td>47 años</td><td><strong>Producto validado</strong></td><td>Landing page y Frontend Web Application de MarketGo</td></tr>
    <tr><td><strong>Ubicación</strong></td><td>Miraflores, Lima</td><td><strong>Duración</strong></td><td>4:59</td></tr>
    <tr><td><strong>Cargo</strong></td><td>Comerciante / mayorista de productos orgánicos</td><td><strong>Fecha</strong></td><td>9 de noviembre de 2026</td></tr>
    <tr><td colspan="4"><strong>URL de grabación:</strong> <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410746_upc_edu_pe/IQBFDwE7yqgaRo1_2JwWRSHjAYcQCjsYV4pH2C1fpAXihos?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&amp;e=hHAmCR">Ver entrevista en SharePoint</a></td></tr>
    <tr><td colspan="4"><strong>Resumen de la entrevista</strong><br><br>Luz entendió la utilidad de organizar productos y pedidos en MarketGo y valoró poder consultar solicitudes sin depender de conversaciones de WhatsApp. Consideró claros el acceso, el dashboard, el catálogo, el inventario y las acciones de aceptar o rechazar, especialmente para trabajar desde el teléfono. Solicitó ejemplos breves para explicar los planes, acceso móvil visible, identificación de pedidos recientes y edición rápida de precios. Propuso resumir cantidades antes de confirmar solicitudes, explicar el motivo de un rechazo y mostrar dirección y teléfono de contacto para el despacho. Tuvo dudas sobre cómo modificar una orden cuando cambia la cantidad pedida; indicó que usaría la aplicación si puede gestionar esas operaciones fácilmente desde el celular.</td></tr>
  </tbody>
</table>

<table style="width:100%; border-collapse:collapse;" border="1">
  <tbody>
    <tr><td colspan="4" align="center"><strong>Entrevista N.° 6</strong></td></tr>
    <tr><td colspan="4" align="center"><img src="assets/chapter-05/validation-interview-06-anita-gamboa.png" alt="Entrevista de validación con Anita Gamboa y vista de órdenes de envío de MarketGo" width="90%"><br><strong>Figura: Entrevista de validación con Anita Gamboa y vista de órdenes de envío de MarketGo.</strong></td></tr>
    <tr><td colspan="2" align="center"><strong>Información del entrevistado</strong></td><td colspan="2" align="center"><strong>Contexto de validación</strong></td></tr>
    <tr><td><strong>Nombre completo</strong></td><td>Anita Gamboa</td><td><strong>Segmento objetivo</strong></td><td>Proveedora de productos orgánicos</td></tr>
    <tr><td><strong>Edad</strong></td><td>32 años</td><td><strong>Producto validado</strong></td><td>Landing page y Frontend Web Application de MarketGo</td></tr>
    <tr><td><strong>Ubicación</strong></td><td>Cerro Colorado, Arequipa</td><td><strong>Duración</strong></td><td>6:46</td></tr>
    <tr><td><strong>Cargo</strong></td><td>Proveedora de productos orgánicos</td><td><strong>Fecha</strong></td><td>9 de noviembre de 2026</td></tr>
<tr><td colspan="4"><strong>URL de grabación:</strong> <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u201923820_upc_edu_pe/IQC4Lmw86yHuTJeJlgS-jSZ2AfCtarTQDivNuB4scpenoYE?e=5jklRg&amp;nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D">Ver entrevista en SharePoint</a> · <a href="https://youtu.be/L14E6LWej44">Ver entrevista en YouTube</a></td></tr>
    <tr><td colspan="4"><strong>Resumen de la entrevista</strong><br><br>Anita comprendió la propuesta de centralizar catálogo, disponibilidad y seguimiento de pedidos. Valoró los videos, el dashboard, el inventario y la vista de solicitudes para reducir verificaciones repetidas entre Excel y WhatsApp. Pidió aclarar las diferencias entre planes y los roles de registro, filtrar productos por disponibilidad y señalar cuando una solicitud supere el stock. También sugirió conservar el historial de cambios, mostrar pedidos pendientes de despacho y registrar destino y fecha de entrega en las órdenes. La sección de solicitudes le resultó intuitiva, aunque tuvo dudas sobre cambios posteriores a la aceptación. Consideró útil MarketGo para coordinar mejor los pedidos si mantiene actualizados sus datos.</td></tr>
  </tbody>
</table>

### 5.3.3. Evaluaciones según heurísticas.

**Evaluación de User Experience según heurísticas — MarketGo**

**UX Heuristics & Principles Evaluation**
**Usabilidad · Diseño inclusivo · Arquitectura de información**

| Dato | Valor |
|---|---|
| Carrera | Ingeniería de Software |
| Curso | Aplicaciones Web |
| Sección | 8130 |
| Profesores | Oscar Ivan Villafuerte Bazan |
| Auditor | Grupo 3 (MarketLabs) |
| Cliente(s) | Rodrigo Guevara, Roly Hans Luna y María Fernanda Rojas Castillo |
| Fecha de evaluación | 9 de noviembre de 2026 |


#### Sitio o aplicación a evaluar

**MarketGo**, sistema web para la gestión de productos orgánicos: [front-end-tan-kappa-94.vercel.app](https://front-end-tan-kappa-94.vercel.app/home). La revisión se realizó con una cuenta de administrador proporcionada para esta evaluación. No se incluyen credenciales en este informe.


#### Tareas a evaluar

El alcance de esta evaluación incluye la revisión exploratoria de las siguientes tareas:

1. Iniciar sesión y consultar el estado general del negocio en el panel principal.
2. Consultar existencias, lotes, fechas de vencimiento y estados del inventario.
3. Localizar productos y reconocer su categoría, precio y disponibilidad.
4. Consultar solicitudes de abastecimiento y abrir el formulario de nueva solicitud, sin enviarlo.
5. Consultar el listado y estado de las entregas.
6. Revisar registros de temperatura y humedad en Conservación.
7. Revisar las alertas y cambiar la interfaz al español.

No se incluyen en esta versión las siguientes tareas:

1. Crear, editar o eliminar productos, stock, proveedores, usuarios o roles.
2. Enviar solicitudes, aceptar o rechazar entregas, o marcar alertas como leídas.
3. Evaluar procesos con otros perfiles de usuario o validar la interfaz mediante sesiones observadas con participantes.

**Método y alcance.** Auditoría heurística exploratoria de la interfaz visible en escritorio, con navegación de lectura y capturas de pantalla. Los hallazgos describen lo observado el 9 de noviembre de 2026; no son resultados de pruebas con usuarios ni de una auditoría técnica completa de accesibilidad. Esta versión del informe presenta únicamente problemas de severidad 2, conforme al alcance solicitado.


#### Escala de severidad

| Nivel | Descripción |
|---|---|
| 1 | **Problema superficial.** Se supera con facilidad o aparece muy rara vez; puede corregirse cuando haya tiempo disponible. |
| 2 | **Problema menor.** Aparece con cierta frecuencia o requiere esfuerzo adicional; prioridad baja para la siguiente versión. |
| 3 | **Problema mayor.** Aparece con frecuencia o dificulta seriamente la tarea; prioridad alta de corrección. |
| 4 | **Problema muy grave.** Impide continuar utilizando la herramienta; debe corregirse antes del lanzamiento. |


#### Tabla resumen

| # | Problema | Escala de severidad | Heurística o principio vulnerado |
|---|---|---:|---|
| 1 | El brócoli aparece clasificado como fruta en el catálogo. | 2 | Arquitectura de información: ¿es encontrable? y ¿es comprensible? |
| 2 | El listado de abastecimiento utiliza identificadores largos y formatos distintos para la misma clase de solicitud. | 2 | Arquitectura de información: ¿es usable?; usabilidad: reconocimiento antes que recuerdo. |
| 3 | El indicador “87 % estado general” no explica qué mide ni cómo se calcula. | 2 | Usabilidad: visibilidad del estado del sistema; ayuda y documentación. |
| 4 | Los botones de estrella de Alertas no comunican su función mediante un nombre accesible. | 2 | Diseño inclusivo: proporcionar experiencias comparables. |
| 5 | Alertas combina formatos de fecha distintos para registros del mismo listado. | 2 | Usabilidad: consistencia y estándares. |


#### Descripción de problemas

**Problema #1: categoría incorrecta para el brócoli**

**Severidad:** 2
**Principio vulnerado:** Arquitectura de información — ¿es encontrable? y ¿es comprensible?

**Problema.** En [Productos](https://front-end-tan-kappa-94.vercel.app/products), el producto **“Brocoli”** con código **FRT-00003** aparece bajo la categoría **FRUTAS**, mientras **“Brocoli orgánico”** aparece en **VEGETALES**. Esta clasificación contradictoria dificulta localizar y comparar productos de la misma familia y puede inducir errores al organizar el catálogo.

**Captura:** catálogo de Productos.

<div align="center">
  <img src="assets/chapter-05/evidencias-heuristicas/03-productos.png" alt="Catálogo de productos orgánicos y clasificación del brócoli" width="55%">
  <p><strong>Figura: Catálogo de productos orgánicos y clasificación del brócoli.</strong><br><em>Nota. Captura de MarketGo; elaboración propia.</em></p>
</div>

**Recomendación.** Corregir la categoría del registro y validar la taxonomía al crear o editar productos. Revisar posibles duplicados semánticos antes de ofrecerlos en búsquedas o filtros.

**Problema #2: identificadores de solicitudes poco legibles e inconsistentes**

**Severidad:** 2
**Principio vulnerado:** Arquitectura de información — ¿es usable?; usabilidad — reconocimiento antes que recuerdo.

**Problema.** En [Abastecimiento](https://front-end-tan-kappa-94.vercel.app/requisition), la columna “Solicitud” mezcla identificadores breves como **req-1** con otros de longitud UUID, como **req-0ac09682-9dbd-4b9d-b0a0-52818478338e**. Los identificadores largos ocupan gran parte de la fila y son difíciles de recordar, comparar o comunicar verbalmente. La tabla no muestra una referencia corta equivalente para esas solicitudes.

**Captura:** tabla de Abastecimiento.

<div align="center">
  <img src="assets/chapter-05/evidencias-heuristicas/04-abastecimiento.png" alt="Listado de solicitudes de abastecimiento con identificadores de distintos formatos" width="80%">
  <p><strong>Figura: Listado de solicitudes de abastecimiento con identificadores de distintos formatos.</strong><br><em>Nota. Captura de MarketGo; elaboración propia.</em></p>
</div>

**Recomendación.** Mostrar un número de solicitud uniforme, corto y único como referencia principal. Conservar el identificador técnico en el detalle o como dato copiable, junto con fecha de creación y proveedor para facilitar la distinción entre solicitudes.

**Problema #3: porcentaje de estado general sin significado explícito**

**Severidad:** 2
**Heurística vulnerada:** Usabilidad — visibilidad del estado del sistema; ayuda y documentación.

**Problema.** El [Dashboard](https://front-end-tan-kappa-94.vercel.app/home) destaca **“87 % estado general”**, pero no indica qué dimensiones, período ni fórmula componen ese porcentaje. Un administrador no puede interpretar si representa inventario, abastecimiento, conservación o una combinación de ellos, ni entender qué acción lo mejoraría.

**Captura:** indicador de estado general.

<div align="center">
  <img src="assets/chapter-05/evidencias-heuristicas/01-dashboard.png" alt="Dashboard de MarketGo con indicador de estado general" width="80%">
  <p><strong>Figura: Dashboard de MarketGo con indicador de estado general.</strong><br><em>Nota. Captura de MarketGo; elaboración propia.</em></p>
</div>

**Recomendación.** Definir el indicador junto al valor, con un desglose de componentes y fecha de cálculo. Si no existe una métrica validada, evitar presentar un porcentaje que sugiera precisión sin contexto.

**Problema #4: botones de estrella sin nombre accesible**

**Severidad:** 2
**Principio vulnerado:** Diseño inclusivo — proporcionar experiencias comparables.

**Problema.** En el [Centro de alertas](https://front-end-tan-kappa-94.vercel.app/communication), cada tarjeta contiene un botón representado visualmente por una estrella. En el árbol de accesibilidad, estos botones se exponen solo con el glifo del icono, sin un nombre que indique la acción. Esto obliga a quien utiliza un lector de pantalla a adivinar la función de un control secundario. La captura ilustra la ubicación de los botones; la falta de nombre se verificó en la representación de accesibilidad del navegador.

**Captura:** botones de estrella de Alertas.

<div align="center">
  <img src="assets/chapter-05/evidencias-heuristicas/06-alertas.png" alt="Centro de alertas de MarketGo con botones de estrella y formatos de fecha" width="55%">
  <p><strong>Figura: Centro de alertas de MarketGo con botones de estrella y formatos de fecha.</strong><br><em>Nota. Captura de MarketGo; elaboración propia.</em></p>
</div>

**Recomendación.** Asignar a cada botón un nombre accesible que describa su función real y actualizarlo cuando cambie su estado. Comprobarlo con navegación por teclado y lector de pantalla.

**Problema #5: formatos de fecha mezclados en Alertas**

**Severidad:** 2
**Heurística vulnerada:** Usabilidad — consistencia y estándares.

**Problema.** En el mismo [Centro de alertas](https://front-end-tan-kappa-94.vercel.app/communication), las alertas antiguas muestran fechas como **2026-09-18 09:35**, mientras las de vencimiento muestran **9/11/2026, 12:46:40 p. m.**. La mezcla de formato ISO y fecha numérica local dificulta comparar la cronología y puede volver ambiguo el orden día/mes para lectores de distintas regiones.

**Captura:** fechas del Centro de alertas.

La figura del Centro de alertas incluida en el problema #4 también muestra los formatos de fecha descritos aquí.

**Recomendación.** Usar un formato único y localizado en todo el listado, por ejemplo “9 nov 2026, 12:46”, e incluir la zona horaria si las alertas pueden proceder de ubicaciones distintas.


#### Prioridad de corrección

1. Corregir la categoría del brócoli y normalizar las referencias de solicitudes.
2. Explicar el indicador de estado general, dar nombre accesible a los botones de estrella y unificar los formatos de fecha en Alertas.


## 5.4. Video About-the-Product.

La landing page de MarketGo presenta los videos **About the Team** y **About the Product**. Esta sección documenta el video del producto, que muestra el funcionamiento de la plataforma, incluido el inventario, los lotes, la conservación y el abastecimiento. El video del equipo se documenta en Conclusiones.

<div align="center"><img src="assets/chapter-05/about-the-product-and-team.png" alt="Sección de videos About the Team y About the Product en la landing page de MarketGo" width="90%"><br><em>Figura: Videos About the Team y About the Product publicados en la landing page de MarketGo.</em></div>

**About the Product**

<div align="center"><img src="assets/chapter-05/about-the-product-video.png" alt="Portada del video About the Product de MarketGo" width="75%"><br><em>Figura: Portada del video About the Product.</em></div>

<p style="overflow-wrap:anywhere;word-break:break-all;"><strong>Enlace en Microsoft Stream:</strong><br><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u201923820_upc_edu_pe/IQAnkuVYq3raQ7O2w6aiAtxpAcbgA0GyebgBZ3PAFG-iGjM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&amp;e=BmiGnH">https://upcedupe-my.sharepoint.com/:v:/g/personal/u201923820_upc_edu_pe/IQAnkuVYq3raQ7O2w6aiAtxpAcbgA0GyebgBZ3PAFG-iGjM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&amp;e=BmiGnH</a></p>

**Enlace en YouTube (landing page):** [https://youtu.be/D0y_F9tcJrs](https://youtu.be/D0y_F9tcJrs).

**Duración:** 2:17.

**Testimonio de validación (síntesis, no cita textual):** Anita Gamboa consideró útil MarketGo para coordinar pedidos y reducir las verificaciones repetidas entre Excel y WhatsApp, siempre que la información se mantenga actualizada (entrevista N.° 6, apartado 5.3.2).
