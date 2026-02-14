# 🧩 Actividad 1: Framework de Análisis Semiótico de Imágenes Comerciales Generadas por IA

Este repositorio contiene un formulario interactivo diseñado para realizar un análisis semiótico de tres imágenes publicitarias creadas con inteligencia artificial. La herramienta permite a los estudiantes registrar sus respuestas (preguntas cerradas y abiertas) y generar materiales de síntesis para su posterior procesamiento en **NotebookLM de Google**, con el fin de construir una infografía colaborativa.

---

## 🎯 Objetivo de la actividad

Analizar, mediante un formulario estructurado, tres imágenes comerciales generadas por prompts de IA, identificando:

- Público objetivo
- Signos visuales destacados
- Significados y narrativas de marca
- Coherencia con la identidad de la marca
- Propuestas de mejora

Las respuestas recopiladas se exportan a un resumen de texto que puede cargarse en **NotebookLM** para extraer tendencias, ideas fuerza y generar una infografía final.

---

## 🖼️ Imágenes analizadas

Cada bloque del formulario incluye la descripción y el enlace a la fuente original en X (Twitter):

| Marca       | Descripción breve                                                                 | Fuente |
|-------------|-----------------------------------------------------------------------------------|--------|
| **Starbucks** | Cafetería en forma de taza gigante, estilo chibi, personajes en miniatura, entorno urbano. | [x.com/dotey/status/1995190286775881780/photo/1](https://x.com/dotey/status/1995190286775881780/photo/1) |
| **Pizza Hut**  | Astronautas en miniatura trabajando sobre una porción gigante de pizza pepperoni, fondo espacial. | [x.com/YaseenK7212/status/1999836271829483573/photo/1](https://x.com/YaseenK7212/status/1999836271829483573/photo/1) |
| **McDonald's** | Vista cenital de una mesa con cuatro personas y comida, enmarcada como un post de Instagram. | [x.com/Arminn_Ai/status/2006439339312476487/photo/1](https://x.com/Arminn_Ai/status/2006439339312476487/photo/1) |

---

## ⚙️ Funcionalidades del formulario

- **Datos generales** (nombre, código, grupo/sección).
- **Preguntas cerradas** (opción múltiple y casillas de verificación) para cada imagen, organizadas en secciones:
  - Público
  - Signos visuales
  - Significado
  - Coherencia
  - Mejora
- **Pregunta abierta final** (síntesis comparativa).
- **Botón “Resumen para NotebookLM”**: genera un texto plano estructurado con todas las respuestas, listo para copiar y pegar en NotebookLM.
- **Botón “Generar PDF”**: descarga un archivo PDF con el contenido completo del formulario.
- **Botón “Enviar al docente”**: abre el cliente de correo predeterminado con la dirección `c12139@utp.edu.pe`, asunto prellenado e indicación de adjuntar el PDF.

---

## 📋 Cómo usar el formulario

1. **Abre el archivo `index.html`** en cualquier navegador moderno (se recomienda Chrome, Edge o Firefox).
2. **Completa los datos generales** (nombre, código y grupo).
3. **Responde todas las preguntas** de las tres imágenes. Puedes marcar una opción por cada pregunta de opción múltiple y varias casillas cuando se indique.
4. **Redacta la síntesis abierta** (pregunta 25) con tu análisis comparativo.
5. **Genera el resumen** para NotebookLM haciendo clic en el botón correspondiente. Copia el texto y pégalo como fuente en [NotebookLM](https://notebooklm.google.com).
6. **Descarga el PDF** si deseas guardar una copia de tus respuestas.
7. **Envía el PDF al docente** usando el botón de correo (recuerda adjuntar manualmente el archivo generado).

---

## 🛠️ Tecnologías utilizadas

- **HTML5** – Estructura semántica del formulario.
- **Tailwind CSS** – Estilos rápidos y responsivos (vía CDN).
- **JavaScript (vanilla)** – Lógica de recolección de datos y generación de resúmenes.
- **jsPDF** – Biblioteca para la creación de PDF en el cliente.

---

## 📦 Estructura del proyecto
