# Lisandro Gómez | Analista Programador Universitario
**Analista Funcional IT · Analista de Sistemas Jr.**  
FACENA – Universidad Nacional del Nordeste (UNNE) · Argentina

**Analista Programador Universitario (UNNE)** y estudiante avanzado de la **Licenciatura en Sistemas de Información**, orientado al **análisis funcional, relevamiento de requerimientos, diseño de arquitectura de software y mejora de procesos** con soluciones desplegadas en producción. Combino formación formal en Ingeniería de Software (ERS IEEE 830, UML, DER en 3FN, Scrum) con capacidad práctica para llevar un sistema completo de punta a punta: desde el relevamiento de reglas de negocio y prototipado en Figma hasta el backend, las pruebas automatizadas y el despliegue en la nube.

---

## 🧠 Enfoque en Análisis Funcional e Ingeniería de Sistemas

- **Análisis Funcional y Diseño:** Relevamiento en dominio real, ERS (IEEE 830), reglas de negocio, historias de usuario, casos de uso, diagramación **UML** (Casos de Uso, Clases, Secuencia, Estados), prototipado UX/UI en **Figma** y **Draw.io**.
- **Datos y SQL:** Modelado relacional en **3FN (DER)**, **PostgreSQL** (Supabase), MySQL, SQL Server, índices parciales, integridad transaccional ACID, migraciones con **Flyway** / **Prisma** y diseño de **KPIs** operativos y financieros.
- **Arquitectura y Backend:** Clean Architecture y **Arquitectura Hexagonal**, Patrones GoF (**State**, **Strategy**, **Facade**, **Adapter**, **Factory Method**), **Java 21 / Spring Boot 3**, **Node.js / TypeScript / Fastify**, Zod, APIs REST, integración de pagos (**Mercado Pago**) e IA aplicada con confirmación humana (**Gemini Structured Outputs**).
- **Calidad, Testing y Operación:** Planes de prueba funcionales (caja negra), **Vitest** (tests unitarios e integración HTTP), **JUnit 5 / Mockito**, **OpenAPI / Swagger**, **Postman**, **Docker**, **Vercel Services**, **Sentry** y metodología **Scrum**.

---

## 🛠️ Competencias Funcionales y Técnicas

| Área | Herramientas y Conocimientos |
| :--- | :--- |
| **Análisis Funcional** | Relevamiento de requerimientos, ERS (IEEE 830), Reglas de negocio, Historias de usuario, Casos de uso, UML, Figma, Draw.io |
| **Gestión y Metodologías** | Scrum, Kanban (GitHub Projects), Trazabilidad de entregas (Milestones/Issues), Documentación funcional y técnica |
| **Datos y SQL** | PostgreSQL, MySQL, SQL Server, Modelado relacional 3FN (DER), Flyway, Prisma ORM, Consultas SQL, KPIs |
| **Testing y QA Funcional** | Planes de prueba caja negra, Vitest, JUnit 5, Mockito, OpenAPI / Swagger, Postman, Sentry |
| **Base Técnica Full-Stack** | Java 21, Spring Boot 3, Node.js, TypeScript, Fastify, React, Tailwind CSS, Mercado Pago API, Gemini API, Docker, Git/GitHub |

---

## 📌 Proyectos Destacados de Análisis y Desarrollo de Sistemas

### 1. Sistema de Arqueo y Cierre de Caja Inteligente (Multi-Caja + Copiloto IA)
*Relevamiento real en comercio, ERS completa, Arquitectura Hexagonal en 2 Capas y 71 tests automatizados*

- **Relevamiento y reglas de negocio (`RN-01`–`RN-10`):** Diseñé y validé contra operatoria real de supermercado mayorista un sistema multi-caja con doble unicidad en BD, libro diario inmutable por anulación lógica, precisión monetaria exacta (`decimal.js` + `BigInt` + `DECIMAL(12,2)`, cero `float`) y control mensual de tolerancia por cajero (*anti robo hormiga*).
- **Arquitectura en 2 Capas y GoF:** Separé el núcleo contable determinístico (**Facade**, **State**, **Strategy**) de un **Copiloto IA 24/7** (**Adapter** sobre Gemini con *Structured Outputs* + Zod + confirmación humana obligatoria) para carga por voz/texto, lectura de comprobantes y partes de incidencia.
- **Documentación y verificación end-to-end:** 4 documentos técnicos en `/docs` (ERS, DER 9 tablas 3FN, Arquitectura + 4 Secuencias UML, Flujo UX/UI en Figma), **23 suites · 71 tests pasando en Vitest** y despliegue unificado en **Vercel Services + Supabase + Sentry**.

🔗 **Repositorio:** [LisandroGomez-Dev/sistema-arqueo-caja](https://github.com/LisandroGomez-Dev/sistema-arqueo-caja) · 🌐 **Demo en Vivo:** [sistema-arqueo-caja-dusky.vercel.app](https://sistema-arqueo-caja-dusky.vercel.app) *(Demo 1 clic · Cajero `1234` / Encargado `5678`)* · 🎨 **Figma:** [Flujo de Pantallas](https://www.figma.com/design/4zI3UPcfyBMwTlqohPu7vF)

---

### 2. Sistema de Turnos Online, Agenda y Control de Caja (SaaS)
*Especificación IEEE 830 (44 págs.), Clean Architecture en Java 21 / Spring Boot 3 y pagos con Mercado Pago*

- **Problemática operativa (*no-show*) y reglas de negocio:** Analicé el ausentismo en comercios de servicios y diseñé el flujo de reserva pública por `slug` con seña previa obligatoria, liberación automática a los 10 minutos (`@Scheduled`) y motor de disponibilidad sin tiempos muertos.
- **Concurrencia, pagos y ciclo de vida:** Modelé la máquina de estados finita de 7 estados (**Patrón State**), liquidación polimórfica de saldos en mostrador (**Patrón Strategy**), bloqueo optimista (`@Version` → `HTTP 409 Conflict` RFC 7807) y webhooks de **Mercado Pago** verificados con **HMAC-SHA256** e idempotencia.
- **Documentación formal y KPIs:** Incluye especificación ERS completa de 44 páginas (18 RF, 10 RNF, 8 HUs, 7 diagramas UML/DER y 21 casos de prueba), contrato **Swagger/OpenAPI** y tablero gerencial de caja (ingresos reales, dinero protegido en ausencias, tasa de ausentismo y rankings).

🔗 **Repositorio:** [LisandroGomez-Dev/Saas-Turnos](https://github.com/LisandroGomez-Dev/Saas-Turnos) · 🌐 **Demo en Vivo:** [saas-turnos-six.vercel.app](https://saas-turnos-six.vercel.app) *(PIN Admin: `1234`)* · 📄 **Swagger API:** [saas-turnos-backend.onrender.com/swagger-ui.html](https://saas-turnos-backend.onrender.com/swagger-ui.html)  
<sub>Nota: El backend demo de SaaS Turnos en Render (tier gratuito) puede demorar ~30–50s en la primera petición si estaba en reposo.</sub>

---

### 3. Motor de Gestión de Inventario y Control de Stock Concurrente
*Análisis de concurrencia e integridad de datos*

- **Escenarios críticos y reglas transaccionales:** Identifiqué escenarios de sobreventa concurrente (*race conditions*) y diseñé control por bloqueo optimista (`@Version`) con traducción clara a `HTTP 409 Conflict`.
- **Integridad de datos y validación:** Modelé el esquema en **PostgreSQL** con migraciones Flyway y restricciones `CHECK`, acompañado de un simulador web en React para validar colisiones simultáneas en tiempo real.

🔗 **Repositorio:** [LisandroGomez-Dev/motor-gestion-inventario-bloqueo-optimista](https://github.com/LisandroGomez-Dev/motor-gestion-inventario-bloqueo-optimista)

---

## 🎓 Educación

- **Analista Programador Universitario** *(Título Intermedio Finalizado)* — FACENA, Universidad Nacional del Nordeste (UNNE) · *2023 – 2026*
- **Licenciatura en Sistemas de Información** *(En curso — estudiante avanzado)* — FACENA, Universidad Nacional del Nordeste (UNNE) · *2023 – Actualidad*

---

## 📬 Contacto y Disponibilidad

- **LinkedIn:** [linkedin.com/in/lisandrogomez-af](https://www.linkedin.com/in/lisandrogomez-af/)
- **Email:** lisandroygomezhertler.99@gmail.com
- **Disponibilidad:** Full-time · Presencial, híbrido o remoto (disponibilidad inmediata para relocalización)
