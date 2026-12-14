# Lisandro Gómez | AI Engineer Jr.
**Agentes de IA & LLMs en Producción · Backend Python (FastAPI) · Analista Programador Universitario (UNNE)**  
FACENA – Universidad Nacional del Nordeste (UNNE) · Corrientes, Argentina

**Analista Programador Universitario (UNNE)** y estudiante avanzado de la **Licenciatura en Sistemas de Información**, enfocado en **AI Engineering**: diseño, desarrollo y despliegue en producción de agentes conversacionales, sistemas multi-agente y backends en **Python** integrados con APIs reales. Combino ingeniería de software y análisis de sistemas para llevar LLMs a producción con reglas de negocio claras, guardrails con confirmación humana (**HITL**), control de costos/latencia, persistencia relacional y evaluaciones automatizadas.

---

## 🧠 Enfoque en AI Engineering

- **Sistemas Multi-Agente & LLMs:** Diseño de orquestadores jerárquicos y agentes especializados con **Google GenAI / Gemini API**, *Structured Outputs* (JSON), Prompt Engineering y aislamiento contra Prompt Injection.
- **Confiabilidad, Guardrails y Costos:** Implementación de **Circuit Breaker** con degradación automática a lógica determinística ante fallos del LLM, tareas críticas en **0 tokens**, máquinas de estados y confirmación humana obligatoria (**HITL**).
- **Backend, APIs & Mensajería:** **Python 3.12**, **FastAPI**, **SQLAlchemy (Async)**, Arquitectura Hexagonal (Puertos y Adaptadores), **Meta WhatsApp Business Cloud API** (webhooks verificados con HMAC-SHA256, deduplicación, mensajes interactivos y notas de voz).
- **Calidad, Evaluaciones y Observabilidad:** Suite de pruebas automatizadas y **Evals multi-agente** con **Pytest**, trazabilidad en vivo por agente (modelo, latencia, tokens y costo en USD), **PostgreSQL (Supabase)**, **Next.js (TypeScript)**, Docker, Vercel y Render.

---

## 🛠️ Stack Técnico

| Área | Tecnologías y Herramientas |
| :--- | :--- |
| **IA & Agentes** | Python, Google GenAI / Gemini API, Sistemas Multi-Agente, Prompt Engineering, Structured Outputs (JSON), Guardrails (HITL), Circuit Breaker, Evals, Observabilidad de Tokens/Latencia |
| **Backend & APIs** | FastAPI, SQLAlchemy (Async), APIs REST, Webhooks (HMAC-SHA256), Meta WhatsApp Cloud API, OpenAPI / Swagger, Pytest |
| **Datos & Frontend** | PostgreSQL (Supabase), MySQL, SQL Server, Modelado 3FN, Next.js, TypeScript, React, Tailwind CSS |
| **DevOps & Metodologías** | Git / GitHub, Docker, Vercel, Render, Scrum, Kanban |

---

## 📌 Proyecto Destacado en Producción

### Max — Sistema Multi-Agente para WhatsApp y Gestión Operativa Territorial
*Orquestación de 4 agentes especializados en Python/FastAPI, Meta WhatsApp Cloud API, Gemini Flash y 69 pruebas/evals automatizadas*

- **Orquestación Multi-Agente (Arquitectura Hexagonal):** Backend en **Python + FastAPI** con 4 agentes especializados (enrutamiento de intenciones, planificación de rutas, consulta de expedientes y gestión de cierres) y Unidad de Trabajo transaccional sobre **PostgreSQL (Supabase)**.
- **Integración oficial con Meta WhatsApp Business Cloud API:** Webhook verificado, validación de firma **HMAC-SHA256**, deduplicación por `wamid`, procesamiento en background, botones/listas interactivas nativas y transcripción de notas de voz con **Gemini Flash**.
- **Confiabilidad, Guardrails y Control de Costos:** **Circuit Breaker** con degradación automática a respuestas determinísticas ante fallos de IA, ruteo territorial determinístico en **0 tokens** y máquina de estados con confirmación humana obligatoria (**HITL**) antes de cerrar casos.
- **Observabilidad en Vivo y Calidad:** Frontend en **Next.js (TypeScript)** con Dashboard Ejecutivo, **Simulador WhatsApp** interactivo y panel de trazas en vivo (latencia, tokens y costo USD por turno), respaldado por **69 pruebas automatizadas** (Pytest + evaluaciones multi-agente).

🔗 **Repositorio:** [LisandroGomez-Dev/Max-Bienestar-Animal](https://github.com/LisandroGomez-Dev/Max-Bienestar-Animal) · 🌐 **Demo en Vivo:** [max-bienestar-animal.vercel.app](https://max-bienestar-animal.vercel.app) *(Ingresá con el botón **Usar clave demo** · `bienestar1429` → menú **Simulador WhatsApp**)*  
<sub>Nota: El backend demo en Render (tier gratuito) puede demorar ~30–50s en despertar en la primera petición si estaba en reposo.</sub>

---

## 🎓 Educación e Idiomas

- **Analista Programador Universitario** *(Título Intermedio Finalizado)* — FACENA, Universidad Nacional del Nordeste (UNNE) · *2023 – 2026*
- **Licenciatura en Sistemas de Información** *(En curso — estudiante avanzado)* — FACENA, Universidad Nacional del Nordeste (UNNE) · *2023 – Actualidad*
- **Idiomas:** Español (Nativo) · Inglés (**Full Professional**)

---

## 📬 Contacto y Disponibilidad

- **LinkedIn:** [linkedin.com/in/lisandrogomez-dev](https://www.linkedin.com/in/lisandrogomez-dev/)
- **Email:** lisandroygomezhertler.99@gmail.com
- **Disponibilidad:** Full-time · Remoto, híbrido o presencial (AI Engineer Jr. / Python & LLM Developer)
