# Plan de Negocio
### 1. Plan de Negocio
> ### 1.1 Resumen Ejecutivo
> > - **Descripción del Negocio:**
> > > CocoApp es una solución tecnológica innovadora diseñada específicamente para revolucionar el cultivo de cacao en la región de Antioquia, Colombia. La aplicación web integra tecnología de sensores capacitivos desarrollados en el SISE (Semillero de Sistemas Embebidos) de EAFIT con algoritmos de inteligencia artificial para abordar dos problemas críticos que afectan a los cacaoteros:
> > > -  Detección tardía e imprecisa de enfermedades del cacao (especialmente la Moniliasis)
> > > - Dificultad para determinar el momento óptimo de cosecha

> > > La aplicación funciona como un "SIATA agrícola", creando un mapa interactivo en tiempo real que visualiza focos de enfermedad y estados de maduración del cacao en diferentes zonas de cultivo. Los agricultores utilizan sensores capacitivos conectados a microcontroladores ESP32 que, junto con la geolocalización GPS, permiten:
> > > - Identificar automáticamente el estado del fruto (inmaduro, maduro, enfermo)
> > > - Crear alertas comunitarias sobre zonas afectadas
> > > - Generar mapas de calor para visualizar patrones de enfermedades
> > > - Mantener un historial detallado de análisis por zona y fecha


> > - **Fundadores / Equipo de Gestión:**
> > > El equipo de CocoApp está conformado por estudiantes de Ingeniería de Sistemas de la Universidad EAFIT con habilidades complementarias y experiencia relevante:
> > > - Experiencia en desarrollo de software: Manejo de tecnologías web (React Native), bases de datos (Firebase/Supabase), y sistemas embebidos (ESP32)
> > > - Conocimiento del contexto local: Comprensión profunda de los desafíos agrícolas en Antioquia
> > > - Capacidades técnicas diversas: Frontend, backend, manejo de sensores, análisis de datos
> > > - Enfoque multidisciplinario: Combinación de ingeniería de sistemas con conocimientos agroindustriales

> > > Adicionalmente, contamos con el apoyo del Semillero de Sistemas Embebidos de la universidad, que cuenta con estudiantes de Ingeniería Física e Ingeniería Agronómica y profesores de la que conocen completamente estas áreas. 
> > > El equipo de trabajo es: 

> > > <img width="551" height="325" alt="image" src="https://github.com/user-attachments/assets/b56ebd35-14dd-4bd5-bb96-0d33d0b44f76" />


> > - **Productos / Servicios:** 
> > > Producto Principal: Aplicación web que incluye:

> > > - Módulo de Análisis de Cacao:
> > > > - Registro de análisis con estado del fruto, comentarios, fotos codificadas en base64
> > > > - Medición automática en nanofaradios (nF) mediante sensores capacitivos
> > > > - Captura automática de ubicación geográfica (GeoJSON)

> > > - Módulo de Mapas Interactivos:
> > > > - Visualización en OpenStreetMap de todos los análisis registrados
> > > > - Puntos geoetiquetados con información detallada
> > > > - Paneles emergentes con fotos, comentarios, mediciones y estado del fruto

> > > - Módulo de Alertas Inteligentes:
> > > > - Cálculo automático de umbrales de frutos enfermos por zona
> > > > - Generación de alertas cuando se superan los umbrales críticos
> > > > - Notificaciones push a usuarios afectados

> > > - Módulo de Gestión de Usuario:
> > > > - Registro y autenticación segura
> > > > - Gestión de perfiles y cultivos
> > > > - Recuperación de contraseñas

> > > - Módulo de Historial:
> > > > - Consulta filtrable de análisis históricos
> > > > - Filtros por fecha, lote, estado, zona
> > > > - Análisis de tendencias y patrones


> > - **Mercado Objetivo:** 
> > > Nuestro mercado objetivo principal son los pequeños y medianos productores de cacao en Antioquia, que representan una parte significativa de la industria cacaotera de la región. También nos dirigimos a cooperativas agrícolas, asociaciones de productores y empresas procesadoras de cacao que buscan mejorar la eficiencia y la calidad de su cadena de suministro.

> > > - Mercado Primario: Pequeños y medianos productores de cacao en Antioquia
> > > > - Tamaño estimado: Aproximadamente 25,000 productores en la región
> > > > - Características: Fincas familiares de 1-10 hectáreas
> > > > - Perfil: Productores con acceso limitado a tecnología especializada para diagnóstico de cultivos

> > > - Mercado Secundario:
> > > > - Asociaciones agrícolas: Cooperativas y federaciones de cacaoteros
> > > > - Investigadores agroindustriales: Para análisis de patrones y comportamientos
> > > > - Empresas exportadoras de cacao: Interesadas en trazabilidad y calidad
> > > > - Ingenieros agrónomos consultores: Que brindan asesoría a productores


> > - **Competencia:** 
> > > Diferenciadores clave de CocoApp:

> > > - Frente a Plantix:
> > > > - CocoApp incluye mapas comunitarios y visualización de zonas críticas
> > > > -Integración con sensores físicos para mayor precisión
> > > > - Enfoque específico en cacao antioqueño

> > > - Frente a AgroSmart:
> > > > - Diseñado para pequeños agricultores (no solo grandes cultivos)
> > > > - Interfaz simple y accesible
> > > > - Precios competitivos para el mercado local

> > > - Frente a CropIn:
> > > > - Permite entrada manual y automática de datos
> > > > - Mapas comunitarios colaborativos
> > > > - No requiere análisis satelital costoso

> > - **Objetivos a Corto y Largo Plazo:** 

> ### 1.2 Descripción del Negocio
> > - **Historia y Antecedentes:**
> > - **Misión y Visión:**
> > - **Valores:**

> ### 1.3 Análisis del Mercado
> > - **Investigación del Mercado:**
> > - **Segmentación del Mercado:**
> > - **Clientes Objetivo:**
> > - **Análisis y Competencia:**

> ### 1.4 Producto o Servicio
> > - **Descripción delProducto / Servicio:**
> > - **Propuesta de Valor:**
> > - **Ciclo de Vida del Producto:**

> ### 1.5 Implementación 
> > - **Cronograma:**
> > - **Hitos Clave:**
> > - **Recursos Necesarios:**

### 2.  Desarrollo de código
> ### 2.1 Desarrollo Sprint1
> > - **Cumplimiento funcional:**
> > - **Gestión técnica del desarrollo:**

### 3. Diseño de casos de Pruebas Funcionales
> ### 3.1 Casos de pruebas:
> ### 3.2 Ejecución de pruebas y errores:
> ### 3.3 Conexión HU-CP-Errores:
 
### 4. Checklist Calidad del Software 
> ### 4.1 Estándares de nombramiento
> ### 4.2 Análisis estático de código
 
