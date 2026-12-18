# Oliver Castelblanco Martínez

**Orquestador de IA y Arquitecto Principal de Soluciones | Sistemas de IA agéntica y FinOps**

Bogotá, Colombia · [ocastelblanco.com](https://ocastelblanco.com) · [LinkedIn](https://www.linkedin.com/in/ocastelblanco/)

---
🇬🇧 [Read in English](README.md)

## Acerca de

Arquitecto de soluciones de software y especialista en integración de IA, con más de 20 años de experiencia en plataformas de EdTech, gobierno y sector cultural. Diseño y pongo en producción sistemas de punta a punta, desde los requisitos hasta el despliegue, usando la orquestación de agentes de IA como método principal de entrega. Cada tarea se instrumenta y se mide, no se estima.

Me enfoco en arquitectura serverless, FinOps (infraestructura que funciona por cerca de USD 0 al mes) y en IA aplicada que se evalúa y no se da por supuesta: RAG con calidad medida, automatización con revisión humana y flujos con LLM locales o soberanos para entornos donde la privacidad de los datos no es negociable.

## Stack

`Angular (v21–22)` `TypeScript` `Node.js` `PHP` `AWS Lambda` `DynamoDB` `S3` `CloudFront` `API Gateway` `Terraform` `Firebase (Firestore / Auth)` `Docker` `Gemini API` `RAG` `n8n` `Supabase` `Ollama / LLM locales`

## Lo más reciente: IA aplicada en producción

Ambos sistemas funcionan en [Le Tiende](https://letiende.co), el espacio cultural de Bogotá (librería, teatro y café) que cofundé en 2023.

**[Melquíades](https://github.com/ocastelblanco/babel-letiende)** — Asistente de IA que recomienda libros del inventario real de Le Tiende. Se le pregunta en lenguaje natural y sugiere de 3 a 5 títulos con precio y ubicación en el estante, o responde «no tengo nada así» cuando nada encaja. RAG híbrido con uso de herramientas sobre 2.541 libros indexados (Gemini, AWS Lambda, DynamoDB, Angular 22). Evaluado, no supuesto: suite de 67 casos × 3 repeticiones; el prompt v9 alcanza 95,9 % de aprobación, con 0 libros inventados y 0 inyecciones de prompt exitosas, y revisé a mano 46 respuestas reales (43 bien, 3 mal, 0 inventadas). Se opera con seguridad: panel de administración con interruptor de apagado, tope de gasto diario y cola de revisión manual.
**Estado:** en producción y abierto al público desde el 2 de diciembre de 2026 ([pruébalo](https://babel.letiende.co)). Está construido sobre Babel, más abajo.

**[SGCD](https://github.com/ocastelblanco/letiende-sgcd)** — Sistema de Gestión de Contenidos Digitales. Una persona del equipo manda una foto a un bot de Telegram; el sistema extrae su contenido con visión (Gemini), redacta un caption de Instagram en español colombiano, lo valida con reglas deterministas (longitud, hashtags permitidos, datos obligatorios) y lo propone con botones de aprobar, editar, regenerar y objetar en el grupo del equipo. 10 workflows de n8n, Supabase como base de datos y registro de auditoría, autoalojado en una VM gratuita de Oracle Cloud por cerca de USD 0 al mes. Medido: 20 de 20 corridas de punta a punta en producción (mediana de 18,2 s) y 23 de 25 piezas revisadas aprobadas por el equipo (56,5 % sin edición).
**Estado:** en uso diario por el equipo de Le Tiende, fase 4 de 7. La publicación automática todavía no está construida.

## Proyectos destacados

Cada uno es un sistema real en producción con métricas de entrega medidas, no estimadas.

**[Babel](https://github.com/ocastelblanco/babel-letiende)** — Sistema de inventario y punto de venta de la librería de Le Tiende (Bogotá). Escaneo de ISBN con enriquecimiento automático de metadatos, ubicación física en 3 niveles y ventas para un inventario de más de 3.000 libros. Puesto en producción en 19 días calendario: 43 h 11 min de esfuerzo medido en 149 tareas registradas, 79,2 % ejecutado por agentes de IA bajo dirección arquitectónica humana. Costo de infraestructura inferior a USD 1 al mes. [En vivo](https://babel.letiende.co).

**[Comandante](https://github.com/ocastelblanco/comandante-letiende)** — Sistema de pedidos en tiempo real para el café bar de Le Tiende. Cuatro roles dinámicos, sincronización en tiempo real con Firestore y cálculo automático de la separación de propina e impuesto para el datáfono. En producción en 6 días calendario y a USD 0 al mes en el nivel gratuito de Firebase; la autorización se aplica en el servidor, en las reglas de seguridad de Firestore, y no solo en el cliente.

**[Ágora](https://github.com/ocastelblanco/agora-letiende)** — Plataforma de boletería para el teatro de Le Tiende. Flujo de punta a punta sin sobreventa: reserva temporal de sillas, boletas digitales con QR, validación por escaneo en la puerta y pagos con tarjeta y PSE. Serverless en AWS Lambda, DynamoDB y SES, por menos de USD 1 al mes. En producción desde agosto de 2026 ([en vivo](https://agora.letiende.co)).

**[ConectaTech](https://github.com/ocastelblanco/conectatech.co)** — Plataforma EdTech B2B sobre Moodle 5.2 para colegios colombianos. Infraestructura en AWS (EC2, RDS, CloudFront) gestionada con Terraform, más un panel de administración en Angular y PHP para árboles curriculares, importación masiva de contenido, pines de activación y matrícula: la capa que Moodle no trae de forma nativa. Cuesta entre USD 34 y 89 al mes.

**[ocastelblanco.com](https://github.com/ocastelblanco/www.olivercastelblanco.com)** — Este sitio. Angular 22 zoneless con SSR en AWS Lambda, CloudFront y S3, con una arquitectura de contenido de doble velocidad: JSON tipado y versionado para los casos de estudio largos y Google Sheets → API → S3 para el microblog. CI/CD basado en PR con despliegues de vista previa automáticos y cabeceras de producción reforzadas según OWASP.

**[ia-orchestration-skills](https://github.com/ocastelblanco/ia-orchestration-skills)** — Agent Skills de código abierto que empaquetan mi ciclo de desarrollo asistido por IA: arranque de la documentación del proyecto, registro del esfuerzo por tarea y un backlog just-in-time limitado.

## Experiencia

Arquitecté el pipeline de extracción documental con LLM local (Ollama / Gemma) para la Escuela Superior de Administración Pública (ESAP) de Colombia: extracción estructurada y validación para el registro nacional de docentes, ejecutado por completo en las instalaciones de la entidad para garantizar la soberanía de los datos. Antes lideré la automatización y la arquitectura de contenidos de la plataforma *aulaPlaneta* de Planeta Innovación (España, 2019–2025, en remoto) y fui durante varios años coordinador de educación digital y enlace técnico en Grupo Planeta Colombia. Cofundador y Director de Desarrollo de Mediateca (2010–2023), un estudio de EdTech que construyó campus virtuales que siguen en operación.

## Contacto

[LinkedIn](https://www.linkedin.com/in/ocastelblanco/) · [ocastelblanco.com](https://ocastelblanco.com) · ocastelblanco@gmail.com
