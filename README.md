# SPA Plataforma EEMS - Evaluaciones y Cursos

Plataforma web para crear, aplicar y gestionar evaluaciones, cursos, encuestas, prácticas clínicas y control escolar. Es una aplicación de un solo archivo (`index.html`, con HTML, CSS y JavaScript embebidos) respaldada por Firebase.

## Características principales

* **Roles:**
  * **Instructores:** acceso con correo y contraseña.
  * **Alumnos:** acceso con nombre, correo y *Código de Clase*.
* **Módulos de actividad:**
  * **Exámenes:** temporizador, orden aleatorio, calificación automática y retroalimentación por tema.
  * **Cursos:** módulos en video, material descargable y progreso guardado; certificado al terminar.
  * **Encuestas:** reactivos abiertos, de opción múltiple y escalas con promedios.
  * **Práctica clínica:** simulador con signos vitales y ritmos ECG, intervenciones y registro de acciones.
  * **Rúbricas:** evaluación práctica que llena el instructor mientras observa al alumno.
* **Control escolar (instructor):** generaciones, alumnos, adeudos, faltas, calificaciones de tareas y mensajes.
* **Materiales y tienda:** PDF/imágenes por clase, y catálogo de artículos con inventario y costos.
* **Entorno seguro en exámenes:** orden aleatorio, detección de pérdida de foco, restricciones configurables y anulación por infracciones, con cuatro niveles de seguridad (básico, medio, avanzado y certificación).
* **Marca blanca:** colores, logotipo, favicon, pie de página y redes sociales por instructor, con restauración de fábrica.
* **Compartir:** enlace directo y QR por actividad, y posibilidad de compartir un examen con otros instructores por correo.
* **Certificados:** diplomas en HTML5 Canvas (1600x1200 px) descargables en PNG/JPG.
* **Reportes:** resultados por actividad, exportación a CSV y PDF, y tabulación de encuestas.

## Estructura y tecnologías

* **Aplicación:** `index.html` (un solo archivo).
* **Reglas de base de datos:** `firestore.rules`.
* **Backend:** Firebase (Firestore y Authentication).
* **Librerías por CDN:** jsPDF, jsPDF-AutoTable y qrcodejs.
* **Gráficos y certificados:** HTML5 Canvas API.
* **UI:** Flaticon (Solid Straight y Brands).

## Instalación y despliegue

1. Crea un proyecto en Firebase y registra una app web.
2. Coloca tu configuración de Firebase en `DEFAULT_FIREBASE_CONFIG` dentro de `index.html`.
3. En **Authentication**, habilita los métodos de acceso indicados en la guía de despliegue y agrega tu dominio a los dominios autorizados.
4. Crea las cuentas de los instructores desde la consola de Firebase.
5. En **Firestore > Reglas**, publica el contenido de `firestore.rules`.
6. Sirve el archivo desde cualquier hosting estático (GitHub Pages, Firebase Hosting, Netlify) o en local con `python -m http.server`.

## Formatos de carga (JSON)

Para crear actividades, la plataforma requiere subir un archivo `.json` con la estructura del tipo de actividad seleccionado.

### 1. Evaluaciones (Exámenes)

Requiere la pregunta, un arreglo de opciones, el índice de la respuesta correcta (iniciando en 0) y el tema a evaluar.

```json
[
  {
    "q": "¿Cuál es la capital de Francia?",
    "opts": ["Madrid", "París", "Berlín", "Roma"],
    "ans": 1,
    "topic": "Geografía Europea"
  },
  {
    "q": "¿En qué año llegó el hombre a la luna?",
    "opts": ["1965", "1969", "1972", "1980"],
    "ans": 1,
    "topic": "Historia Universal"
  }
]
```

### 2. Encuestas

Soporta tres tipos de reactivos: `scale` (escala 1-10), `open` (texto libre) y `multiple` (opción múltiple).

```json
[
  {
    "q": "Del 1 al 10, ¿qué tan útil te pareció la sesión de hoy?",
    "type": "scale"
  },
  {
    "q": "¿Qué temas te gustaría que abordáramos en el futuro?",
    "type": "open"
  },
  {
    "q": "¿Cómo calificarías el desempeño del instructor?",
    "type": "multiple",
    "opts": ["Excelente", "Bueno", "Regular", "Necesita mejorar"]
  }
]
```

### 3. Cursos

Cada bloque representa un módulo secuencial. Incluye el título, el enlace de YouTube y un arreglo opcional de archivos adjuntos.

```json
[
  {
    "title": "Introducción al Soporte Vital",
    "video": "https://www.youtube.com/watch?v=EjemploID",
    "attachments": [
      {
        "name": "Guía de Estudio PDF",
        "url": "https://enlace-a-tu-archivo.com/guia.pdf"
      }
    ]
  },
  {
    "title": "Uso del Desfibrilador (DEA)",
    "video": "https://www.youtube.com/watch?v=EjemploID2",
    "attachments": []
  }
]
```
