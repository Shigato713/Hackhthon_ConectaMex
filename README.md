# Hackhthon_ConectaMex
proyecto para el hackathon 2026UVM


# ConectaMEX

**Equipo:** Error Capa 8  
**Campus:** Villahermosa  

---

## 1. Resumen ejecutivo

**ConectaMEX** es una aplicación móvil diseñada para eliminar las barreras lingüísticas, digitales y burocráticas al realizar trámites esenciales en México (actas, CURP, becas, citas médicas y servicios cotidianos)[cite: 3, 4]. Ayuda a ciudadanos en situación de vulnerabilidad —con énfasis en comunidades hablantes de náhuatl y maya, adultos mayores y personas con dificultades de lectoescritura— a gestionar sus solicitudes sin rechazos ni traslados innecesarios. Su propuesta innovadora integra un chatbot impulsado por inteligencia artificial (**MarIA**) que guía paso a paso por voz y texto, traduce tecnicismos a lectura fácil o lenguas indígenas, valida documentos mediante fotografías y ubica oficinas gubernamentales cercanas en un mapa interactivo[cite: 4, 5].

---

## 2. Boceto y concepto

### El problema
En México, millones de ciudadanos enfrentan barreras lingüísticas, analfabetismo digital y convocatorias saturadas de tecnicismos al intentar realizar trámites esenciales (como actas, CURP, becas o citas médicas). Esta falta de accesibilidad ocasiona el rechazo de solicitudes por documentación incompleta, pérdida de tiempo y gastos por traslados innecesarios hacia oficinas gubernamentales.

### Propuesta de solución
ConectaMEX funciona como un acompañante accesible que traduce la complejidad administrativa a un formato claro, visual y auditivo. A través de una interfaz organizada por categorías de trámites, el usuario recibe orientación en su propia lengua (náhuatl, maya o español de lectura fácil) mediante la asistente **MarIA**, verifica con la cámara de su dispositivo que sus documentos estén completos y legibles antes de salir de casa, y localiza en un mapa las oficinas gubernamentales o centros de atención más cercanos[cite: 3, 4, 5].

### Alineación con los Objetivos de Desarrollo Sostenible (ODS)
* **ODS 10 (Reducción de las desigualdades):** Promueve la inclusión social y la igualdad de oportunidades al derribar barreras idiomáticas (náhuatl y maya) y de lectoescritura, garantizando que las poblaciones vulnerables ejerzan sus derechos en igualdad de condiciones frente a las instituciones.
* **ODS 11 (Ciudades y comunidades sostenibles):** Facilita el acceso equitativo a servicios públicos básicos y optimiza la movilidad al evitar traslados innecesarios hacia dependencias gubernamentales mediante la verificación previa de requisitos y la geolocalización de oficinas cercanas[cite: 5].

### Bocetos de interfaz (Flujo de pantallas)
De acuerdo con el prototipo visual de la aplicación (`conectamex.pdf`), el diseño contempla las siguientes pantallas principales:
* **Pantalla 1 (Inicio de sesión):** Acceso mediante campos de usuario y contraseña, con opción directa para crear un usuario nuevo[cite: 1].
* **Pantalla 1.1 (Creación de usuario):** Formulario de registro con nombre, apellido, contraseña, número de teléfono y correo electrónico[cite: 2].
* **Pantalla 2 y 2.1 (Página de inicio):** Saludo personalizado y menú categorizado en **Trámites de identidad** (INE, CURP, Acta de nacimiento), **Trámites de salud** (Número de Seguridad Social [NSS], Control de Cartilla de Vacunación) y **Trámites cotidianos** (Pago de luz, Pago de agua, Levantar reporte de falla), además de un botón de acceso a **Centros de atención cercanos** y el acceso directo a la asistente **MarIA** (*"¿Ocupas ayuda? Consulta con MarIA"*)[cite: 3, 4].
* **Pantalla 3 (Mapa de oficinas):** Visualización cartográfica interactiva con marcadores de oficinas gubernamentales y centros de atención cercanos al usuario[cite: 5].

---

## 3. Documentación funcional

1. **Gestión de Acceso y Registro de Usuarios:** Permite a los ciudadanos crear una cuenta personal (registrando nombre, apellido, contraseña, teléfono y correo electrónico) e iniciar sesión de forma sencilla[cite: 1, 2].
2. **Catálogo Categorizado de Trámites:** Organiza los servicios más frecuentes en bloques claros para facilitar su búsqueda: identidad (INE, CURP, Acta de nacimiento), salud (NSS, Cartilla de Vacunación) y servicios cotidianos (pago de luz, agua y reportes de fallas)[cite: 3, 4].
3. **Traducción y Simplificación Dinámica:** Traduce convocatorias, requisitos y formularios del español técnico al náhuatl, maya o a un español de lectura fácil adaptado al nivel de comprensión del usuario.
4. **Asistente Conversacional y por Voz (MarIA):** Chatbot integrado en la pantalla principal que guía paso a paso mediante interacciones de voz y texto a personas que no saben leer o escribir, resolviendo dudas sobre qué trámite necesitan y dónde realizarlo[cite: 4].
5. **Revisión Inteligente de Documentos (Visión):** Analiza fotografías de documentos previos del usuario (como actas o identificaciones) para verificar que sean legibles, detectar errores de datos y confirmar que su expediente esté completo antes de acudir a la oficina.
6. **Localización de Oficinas Gubernamentales:** Muestra en un mapa interactivo los centros de atención y oficinas gubernamentales cercanas a la ubicación del usuario[cite: 4, 5].

---

## 4. Documentación técnica

### Arquitectura general
ConectaMEX sigue una arquitectura cliente-servidor móvil:
* **Frontend (Cliente móvil):** Aplicación nativa desarrollada en Android Studio que gestiona la interfaz de usuario accesible, la captura de audio/voz, la toma de fotografías de documentos y la renderización de mapas[cite: 1, 2, 3, 4, 5].
* **Backend y Base de Datos:** Gestionado mediante **Supabase** para la autenticación de usuarios y almacenamiento de datos[cite: 1, 2].
* **Servicios Cognitivos y Geoespaciales:** Consumo de servicios externos mediante APIs REST/SDK para procesamiento de lenguaje natural, traducción, visión artificial y geolocalización.

### Stack tecnológico
* **Entorno de desarrollo móvil:** Android Studio (Lenguaje: `[PENDIENTE: Especificar Kotlin o Java]`)
* **Backend as a Service (BaaS):** Supabase (Autenticación y base de datos `[PENDIENTE: Especificar tablas o almacenamiento]`)
* **Inteligencia Artificial:** API de Gemini
* **Geolocalización y Mapas:** API de Google Maps

### Integración de Gemini en el flujo de la app
La **API de Gemini** opera como el motor central de inteligencia detrás de la asistente **MarIA** dentro del flujo de la aplicación[cite: 4]:
1. **Interacción en Chatbot (Texto y Voz):** Cuando el usuario selecciona el botón de consulta con **MarIA** en la pantalla principal, sus preguntas (ingresadas por voz o texto) se envían a la API de Gemini[cite: 4]. El modelo interpreta la intención del ciudadano y responde con una guía paso a paso adaptada al trámite específico que desea realizar.
2. **Traducción y Adaptación Lingüística:** Gemini procesa los textos administrativos y requisitos en español técnico para traducirlos dinámicamente al **náhuatl**, al **maya** o a un **español simplificado (lectura fácil)** según la necesidad del usuario.
3. **Análisis Multimodal (Visión):** `[PENDIENTE: Detallar el flujo técnico exacto de envío de imágenes a Gemini y los criterios de validación de legibilidad/errores]`.

---

## 5. Manual de usuario

¡Bienvenido a **ConectaMEX**! Esta guía te ayudará a usar la aplicación por primera vez de manera rápida y sencilla.

### Paso 1: Instalación y registro
1. Descarga e instala la aplicación **ConectaMEX** en tu teléfono Android (`[PENDIENTE: Agregar enlace de descarga o tienda de aplicaciones]`).
2. Al abrir la aplicación por primera vez, verás la pantalla de inicio[cite: 1]. Si aún no tienes cuenta, toca el texto rojo que dice **"Crear usuario"**[cite: 1].
3. Llena los espacios con tus datos: **Nombre**, **Apellido**, una **Contraseña** que recuerdes fácilmente, tu **Número de teléfono** y tu **Correo electrónico**[cite: 2].
4. Presiona el botón rojo **"Crear Usuario"** para guardar tu registro[cite: 2].

### Paso 2: Iniciar sesión
1. En la pantalla principal, escribe tu **usuario** y tu **contraseña** en los recuadros verdes[cite: 1].
2. Ingresa para ver tu menú principal con tu nombre en la parte superior[cite: 3].

### Paso 3: Elegir un trámite
En la pantalla de inicio encontrarás tus trámites ordenados por grupos para que sea fácil encontrarlos:
* **Trámites de identidad:** Para sacar o revisar tu INE, CURP o Acta de nacimiento[cite: 3].
* **Trámites de salud:** Para consultar tu Número de Seguridad Social (NSS) o tu Cartilla de Vacunación[cite: 3].
* **Trámites cotidianos:** Desliza la pantalla hacia abajo para ver opciones como Pago de luz, Pago de agua o Levantar un reporte de falla[cite: 4].

### Paso 4: Pedir ayuda a MarIA (Por voz o texto)
Si tienes dudas, no sabes qué papeles llevar o prefieres que te expliquen en **náhuatl**, **maya** o con palabras más sencillas:
1. Desliza la pantalla hacia abajo hasta encontrar el círculo rosa con las letras **"MA"** que dice *"¿Ocupas ayuda? Consulta con MarIA"*[cite: 4].
2. Tócalo para abrir el chat[cite: 4].
3. Puedes hablarle usando el micrófono de tu teléfono o escribir tu pregunta. **MarIA** te explicará paso a paso qué hacer y traducirá los requisitos a tu idioma.

### Paso 5: Revisar tus documentos con la cámara
Antes de salir de casa, asegúrate de que tus papeles estén bien:
1. `[PENDIENTE: Indicar el botón o pantalla exacta desde donde se abre la cámara para revisar documentos]`.
2. Toma una foto clara de tu acta, identificación o comprobante.
3. La aplicación revisará que la foto no esté borrosa, que los datos se lean bien y te avisará si te falta algún papel.

### Paso 6: Encontrar oficinas cercanas
Cuando tengas tus documentos listos y sepas a dónde ir:
1. En la pantalla de inicio, toca el botón que tiene un ícono de ubicación naranja y dice **"Centros de atención Cercanos"**[cite: 4].
2. Se abrirá un mapa donde verás marcadas las oficinas de gobierno más cercanas a donde te encuentras[cite: 5]. Toca cualquiera de los puntos en el mapa para ver su ubicación[cite: 5].

---

## 6. Accesibilidad e impacto

### ¿Qué hace inclusiva a ConectaMEX?
* **Inclusión lingüística:** Rompe la barrera del idioma para comunidades indígenas al ofrecer traducciones y explicaciones en **náhuatl** y **maya**, además de español de lectura fácil.
* **Diseño para personas con dificultades de lectoescritura y adultos mayores:** Elimina la dependencia exclusiva de la lectura mediante el asistente por voz **MarIA** y una interfaz visual limpia, con botones grandes, colores diferenciados por categoría y textos directos[cite: 3, 4].
* **Acompañamiento preventivo:** La revisión previa de documentos mediante fotografía evita que las personas sean rechazadas en ventanilla por errores técnicos o papeles ilegibles.

### Impacto esperado
ConectaMEX busca reducir la brecha digital y administrativa en México, empoderando a ciudadanos en situación de vulnerabilidad para que ejerzan plenamente sus derechos de identidad, salud y servicios básicos[cite: 3, 4]. Al evitar vueltas innecesarias y rechazos de trámites, la aplicación genera un ahorro directo de tiempo y dinero en transporte para las familias, dignificando la relación entre la ciudadanía y las instituciones públicas.
