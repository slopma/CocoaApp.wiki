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

> > > - Corto Plazo (Año 1):
> > > > - Alcanzar 300 usuarios activos
> > > > - Consolidar presencia en el mercado antioqueño
> > > > - Lograr rentabilidad operativa
> > > > - Validar y refinar algoritmos de detección

> > > - Largo Plazo (+5 años):
> > > > - Expandir a otras regiones productoras de cacao en Colombia
> > > > - Alcanzar +3,000 usuarios registrados
> > > > - Desarrollar funcionalidades adicionales (predicción de cosechas, gestión de cadena de suministro)
> > > > - Explorar internacionalización a países vecinos (Ecuador, Perú)
> > > > - Establecer alianzas con empresas internacionales del sector cacaotero


> ### 1.2 Descripción del Negocio
> > - **Historia y Antecedentes:**

> > > - Historia y Antecedentes
> > > > - CocoApp surge como respuesta a una problemática identificada durante investigaciones realizadas en el marco académico del Semillero de Sistemas Embebidos SISE en la Universidad EAFIT. El equipo desarrollador identificó que en Colombia, particularmente en Antioquia, las enfermedades del cacao (especialmente la Moniliasis) causan pérdidas significativas en la productividad y calidad del fruto. Se establece que para Proyecto Integrador 2 CocoApp es una gran propuesta para desarrollar con los estudiantes de Sistemas.

> > > - Contexto del Problema:
> > > > - Colombia es reconocida mundialmente por producir cacao fino de aroma
> > > > - Antioquia contribuye significativamente a esta reputación
> > > > - Los métodos tradicionales de detección de enfermedades son tardíos y poco precisos
> > > > - Los agricultores dependen del criterio visual, lo que puede causar pérdidas del 30-40% anual
> > > > - La determinación manual del estado de maduración es subjetiva e inconsistente
> > > - Hitos Importantes:
> > > > - 2024-1: Identificación del problema mediante investigación de campo
> > > > - 2024-2: Planteamiento de la solución (electrónica) del problema
> > > > - 2025-1: Publicación paper investigativo 
> > > > - 2025-2/Sprint 0: Definición de arquitectura y requisitos funcionales (software)
> > > > - 2025-2/Sprint 1: Desarrollo del MVP con funcionalidades básicas (software)

> > - **Misión y Visión:**
> > > Misión: 
> > > - Potenciar el sector cacaotero de Antioquia mediante herramientas tecnológicas innovadoras y accesibles que permitan a los agricultores optimizar sus cultivos, detectar enfermedades tempranamente, y asegurar la calidad y maduración óptima del cacao. Transformamos la producción de cacao haciéndola más eficiente, sostenible y rentable, contribuyendo al bienestar de los agricultores y al desarrollo económico de la región.

> > > Visión: 
> > > - Ser la plataforma líder en soluciones tecnológicas para la optimización del cultivo de cacao en Colombia y Latinoamérica para el año 2029, reconocida por contribuir significativamente a la mejora de la productividad, la sostenibilidad del sector cacaotero, y la calidad de vida de miles de productores rurales.

> > - **Valores:**
> > > - Accesibilidad: Desarrollamos tecnología que esté al alcance de pequeños y medianos productores, con interfaces intuitivas y precios justos.
> > > - Precisión: Nos comprometemos con la exactitud de nuestros diagnósticos y recomendaciones, validando constantemente nuestros algoritmos con expertos y datos reales.
> > > - Sostenibilidad: Promovemos prácticas agrícolas que protejan el medio ambiente y sean sostenibles a largo plazo.
> > > - Innovación: Mantenemos un enfoque constante en la mejora y actualización de nuestra tecnología para ofrecer siempre las mejores soluciones.
> > > - Comunidad: Fomentamos la colaboración entre productores mediante mapas compartidos y alertas comunitarias.
> > > - Transparencia: Operamos con honestidad en todas nuestras relaciones comerciales y técnicas.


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
 
