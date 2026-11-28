<div align="center">

# Hola, soy Lisandro Gómez 👋

### Desarrollador Full-Stack / Backend Jr. · Analista Funcional IT
**Analista Programador Universitario (UNNE) · Estudiante avanzado de Lic. en Sistemas de Información**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Lisandro_Gómez-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lisandrogomez-af/)
[![Email](https://img.shields.io/badge/Email-lisandroygomezhertler.99%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:lisandroygomezhertler.99@gmail.com)
[![Disponibilidad](https://img.shields.io/badge/Disponibilidad-Inmediata_·_Remoto_%2F_Híbrido_%2F_Relocalización-059669?style=for-the-badge)](#)

</div>

---

Me apasiona construir software que resuelva **problemas operativos reales de punta a punta**: disfruto tanto sentarme a entender cómo trabaja un negocio, detectar cuellos de botella y modelar sus reglas e invariantes de datos, como escribir código limpio, testeado y desplegarlo a producción.

Vengo formándome con constancia entre el **Análisis Funcional** y la **Ingeniería de Software**, buscando mi primera oportunidad profesional en un equipo de desarrollo donde pueda aportar criterio técnico, compromiso real, ganas de aprender todos los días y foco en la calidad.

---

## 🚀 Proyectos Destacados en Producción
> 💡 *Ambos sistemas están desplegados en la nube y listos para probarse en 1 clic desde el navegador, sin clonar ni instalar nada.*

### 1. 🧾 Sistema de Arqueo y Cierre de Caja Inteligente · POS Multi-Caja + Copiloto IA
**`TypeScript` · `Node.js` · `Fastify` · `React 19` · `PostgreSQL (Supabase)` · `Prisma` · `Google Gemini API` · `Vitest`**

Aplicación Full-Stack diseñada para eliminar errores manuales en el cierre de caja comercial, conciliar medios digitales y efectivo en 1 clic y asistir al operador en cualquier turno sin comprometer la exactitud contable.

- **Arquitectura Hexagonal + 4 Patrones GoF (`Facade`, `State`, `Strategy`, `Adapter`):** dominio contable puro desacoplado de frameworks, con precisión monetaria estricta (`decimal.js` + `DECIMAL(12,2)`, cero `float`).
- **Integridad Contable y Multi-Caja:** inmutabilidad de movimientos mediante anulación lógica auditada por rol (`CAJERO` / `ENCARGADO`), doble índice único parcial en PostgreSQL y motor determinístico de tolerancia en efectivo con control mensual por cajero.
- **Copiloto IA Operativo 24/7 (`gemini-3.5-flash-lite` + fallback `3.1-flash-lite`):** enfoque *human-in-the-loop* (la IA sugiere con *Structured Outputs* + Zod; el núcleo determinístico calcula subtotales multi-ítem y pagos mixtos). Incluye dictado por voz, lectura multimodal de tickets/transferencias (`Ctrl+V` o foto), partes de incidencia y *rate-limiting* por IP.
- **Calidad y Trazabilidad:** **71 tests automatizados** en Vitest (dominio, casos de uso, adaptador IA e integración HTTP) + documentación completa de ERS, DER 3FN (9 tablas) y secuencias UML.

<p>
  <a href="https://sistema-arqueo-caja-dusky.vercel.app">
    <img src="https://img.shields.io/badge/🌐_Probar_Demo_en_Vivo-Acceso_en_1_Clic-4F46E5?style=flat-square" alt="Demo Arqueo de Caja" />
  </a>
  <a href="https://github.com/LisandroGomez-Dev/sistema-arqueo-caja">
    <img src="https://img.shields.io/badge/📦_Repositorio_y_Arquitectura-GitHub-0F172A?style=flat-square&logo=github" alt="Repo Arqueo de Caja" />
  </a>
</p>

<sub>🔑 <b>Acceso directo en la Demo:</b> botones de ingreso en 1 clic en el login · Cajero: <code>1234</code> / <code>4321</code> · Encargado: <code>5678</code>.</sub>

---

### 2. 🗓️ SaaS de Turnos Online, Agenda y Control de Caja
**`Java 21` · `Spring Boot 3` · `Spring Data JPA` · `PostgreSQL` · `Flyway` · `React` · `TypeScript` · `Mercado Pago` · `JUnit 5`**

Plataforma multi-negocio para gestión de reservas online con cobro de seña obligatoria, reducción de ausentismo (*no-show*) y liquidación financiera en tiempo real.

- **Reglas de Negocio y Concurrencia:** modelado del ciclo de vida completo del turno (7 estados y transiciones válidas), disponibilidad dinámica sin tiempos muertos, expiración automática de reservas impagas a los 10 minutos y prevención de doble reserva con **bloqueo optimista (`@Version`)**.
- **Pagos Reales y Seguridad:** integración con **Mercado Pago Checkout Pro**, webhooks idempotentes y verificación criptográfica de firma (`HMAC-SHA256`), más autenticación JWT y segregación de permisos.
- **Tablero de Gestión y QA:** panel financiero con KPIs operativos (tasa de ausentismo, ingresos reales, dinero protegido y rendimiento por profesional), migraciones versionadas con **Flyway**, documentación **OpenAPI / Swagger** y suite de tests con **JUnit 5 + Mockito**.

<p>
  <a href="https://saas-turnos-six.vercel.app">
    <img src="https://img.shields.io/badge/🌐_Probar_Demo_en_Vivo-SaaS_Turnos-059669?style=flat-square" alt="Demo SaaS Turnos" />
  </a>
  <a href="https://saas-turnos-backend.onrender.com/swagger-ui.html">
    <img src="https://img.shields.io/badge/📄_API_Docs-Swagger_UI-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="Swagger UI" />
  </a>
  <a href="https://github.com/LisandroGomez-Dev/Saas-Turnos">
    <img src="https://img.shields.io/badge/📦_Repositorio_y_Documentación-GitHub-0F172A?style=flat-square&logo=github" alt="Repo SaaS Turnos" />
  </a>
</p>

<sub>🔑 <b>Acceso Demo:</b> PIN Admin <code>1234</code> · <i>Nota: el backend en Render Free puede demorar ~30s en despertar en la primera petición.</i></sub>

---

## 🛠️ Stack Técnico e Ingeniería de Software

| Área | Tecnologías y Prácticas |
| :--- | :--- |
| **Backend & Arquitectura** | `Java 21` · `Spring Boot 3` · `Node.js` · `TypeScript` · `Fastify` · `Arquitectura Hexagonal` · `Patrones GoF` · `REST APIs` · `Zod` · `JWT` |
| **Frontend & UI** | `React` · `TypeScript` · `Vite` · `Tailwind CSS` · Diseño *Desktop-First* & *Responsive* |
| **Datos & Persistencia** | `PostgreSQL` · `Prisma ORM` · `Spring Data JPA / Hibernate` · `Flyway` · Modelado 3FN (DER) · Transacciones ACID · Bloqueo Optimista |
| **IA & Integraciones** | `Google Gemini API` (*Structured Outputs* & Multimodal) · `Mercado Pago API` (Webhooks `HMAC-SHA256`) |
| **Testing, Calidad & DevOps** | `Vitest` · `JUnit 5` · `Mockito` · `OpenAPI / Swagger` · `Postman` · `Sentry` · `Docker` · `Vercel` · `Render` · `Supabase` · `Git / GitHub` |
| **Análisis Funcional** | Relevamiento de requerimientos · Historias de usuario · Casos de uso · Reglas de negocio · Diagramación `UML` · Metodología `Scrum` |

---

## 💎 Qué aporto a un equipo de desarrollo

- **Puente entre negocio y código:** gracias a mi base en Análisis Funcional, entiendo rápido el *"por qué"* detrás de cada requerimiento, detecto casos borde antes de programar y documento decisiones con trazabilidad clara.
- **Cuidado por la integridad de los datos:** priorizo transacciones atómicas, control de concurrencia, validaciones estrictas de entrada y cálculos monetarios exactos.
- **Integración responsable de IA:** aplico modelos generativos donde agregan velocidad real al usuario, manteniendo siempre las reglas críticas de negocio y los cálculos bajo código determinístico y testeado.
- **Mentalidad de aprendizaje continuo:** disfruto recibir *code reviews*, iterar sobre el feedback del equipo y asumir responsabilidad sobre lo que construyo.

---

## 🎓 Educación

- **Analista Programador Universitario** *(Título intermedio finalizado — en trámite)*  
  FACENA · Universidad Nacional del Nordeste (UNNE) · *2023 – 2026*
- **Licenciatura en Sistemas de Información** *(En curso)*  
  FACENA · Universidad Nacional del Nordeste (UNNE) · *2023 – Actualidad*

---

## 📬 ¿Hablamos?

Estoy en búsqueda activa de mi primera experiencia profesional como **Desarrollador Backend / Full-Stack Jr.** o **Analista Funcional Técnico**. Si te interesó alguno de mis proyectos o querés conversar, escribime con total confianza:

- 💼 **LinkedIn:** [linkedin.com/in/lisandrogomez-af](https://www.linkedin.com/in/lisandrogomez-af/)
- ✉️ **Email:** [lisandroygomezhertler.99@gmail.com](mailto:lisandroygomezhertler.99@gmail.com)
- 📍 **Ubicación:** Argentina · Disponibilidad **Full-Time** (remoto, híbrido o presencial con relocalización inmediata)
