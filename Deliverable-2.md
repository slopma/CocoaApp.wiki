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
> > > Fuentes Utilizadas:
> > > - Datos de la Federación Nacional de Cacaoteros (Fedecacao)
> > > - Estudios del Ministerio de Agricultura de Colombia
> > > - Investigaciones de la Universidad Eafit (Encuestas demográficas realizadas en el SISE)
> > > - Entrevistas con productores locales durante el desarrollo del proyecto (Finca Yariguíes)

> > > Hallazgos Principales:
> > > - Tamaño del Mercado:
> > > > - Antioquia cuenta con aproximadamente 25,000 productores de cacao
> > > > - El 80% son pequeños productores (menos de 5 hectáreas)
> > > > - Área total cultivada: ~50,000 hectáreas en la región
> > > > - Producción anual promedio: 15,000 toneladas
> > > - Problemas Identificados:
> > > > - 30-40% de pérdidas anuales por enfermedades no detectadas a tiempo
> > > > - Subjetividad en evaluación de maduración causa variaciones de calidad del 25%
> > > > - Acceso limitado a tecnología especializada en el 90% de las fincas
> > > > - Falta de información técnica actualizada reportada por el 75% de productores

> > - **Segmentación del Mercado:**
> > > Se divide el mercado en 3 segmentos: 

> > > - Segmento Primario: Pequeños Productores Tecnificados (60% del mercado objetivo)
> > > > - Características: Fincas de 1-5 hectáreas, propietarios de 35-55 años
> > > > - Necesidades: Herramientas simples para mejorar productividad y calidad
> > > > - Capacidad de pago: COP $200,000 - $500,000 anuales en tecnología
> > > > - Comportamiento: Abiertos a adoptar tecnología si demuestran ROI claro

> > > - Segmento Secundario: Medianos Productores (25% del mercado objetivo)
> > > > - Características: Fincas de 5-20 hectáreas, operaciones semi-industriales
> > > > - Necesidades: Sistemas integrados de monitoreo y gestión
> > > > - Capacidad de pago: COP $1,000,000 - $3,000,000 anuales en tecnología
> > > > - Comportamiento: Requieren validación técnica y soporte especializado

> > > - Segmento Terciario: Asesores y Cooperativas (15% del mercado objetivo)
> > > > - Características: Ingenieros agrónomos, cooperativas regionales
> > > > - Necesidades: Herramientas para brindar mejor servicio a sus asociados
> > > > - Capacidad de pago: Modelos B2B con precios diferenciados
> > > > - Comportamiento: Influenciadores en decisiones de adopción tecnológica


> > - **Clientes Objetivo:**
> > > Identificamos 2 prototipos de compradores (buyer) o clientes principales: 

> > > - Buyer Persona Principal: "Don Elías - El Pequeño Productor Tecnificado"
> > > > - Demografía: 45 años, masculino, propietario de 3 hectáreas
> > > > - Ingresos: COP 15-25 millones anuales (variable según cosecha)
> > > > - Ubicación: Zona rural de municipios como Urrao, Andes, Jardín
> > > > - Motivaciones: Aumentar productividad, mejorar calidad, reducir pérdidas
> > > > - Comportamiento digital: Usa WhatsApp, consulta Facebook, asiste a capacitaciones
> > > > - Puntos de dolor: Pérdidas por enfermedades no detectadas, dificultad para timing de cosecha
> > > > - Objeciones: Costo de suscripción, facilidad de uso, confiabilidad de la tecnología

> > > - Buyer Persona Secundaria: "Sofía Vargas - Ingeniera Agrónoma Consultora"
> > > > - Demografía: 32 años, femenina, consultora independiente
> > > > - Ingresos: COP 30-50 millones anuales
> > > > - Ubicación: Medellín con visitas frecuentes a fincas
> > > > - Motivaciones: Ofrecer servicios más precisos, diferenciarse de competencia
> > > > - Comportamiento digital: LinkedIn, revistas científicas, congresos profesionales
> > > > - Puntos de dolor: Diagnósticos imprecisos, tiempo de desplazamiento, actualización constante
> > > > - Objeciones: Costo adicional de herramientas, curva de aprendizaje, integración con workflows

> > - **Análisis y Competencia:**
> > > Competidores Directos:
> > > -  Agrosmart (Brasil - con posible expansión)
> > > > - Fortalezas: Experiencia en agricultura digital, tecnología madura, casos de éxito
> > > > - Debilidades: No específico para cacao, enfoque en grandes cultivos, precio alto
> > > > - Estrategia: Demostraciones de ROI, webinars técnicos
> > > > - Participación de mercado: ~5% en Colombia

> > > - Tecnologías Aplicadas S.A.S. (Local)
> > > > - Fortalezas: Conocimiento del mercado local, relaciones establecidas
> > > > - Debilidades: Soluciones genéricas, menor capacidad tecnológica
> > > > - Estrategia: Relación directa con agricultores, personalización
> > > > - Participación de mercado: ~8% en Antioquia

> > > Competidores Indirectos:
> > > -  Proveedores de Servicios con Drones
> > > > - Fortalezas: Tecnología visual avanzada, capacidad de mapeo
> > > > - Debilidades: Costo alto, no específico para enfermedades del cacao
> > > > - Participación de mercado: ~3% del mercado agrícola

> > > - Cooperativas Tradicionales
> > > > - Fortalezas: Confianza establecida, red de contactos
> > > > - Debilidades: Métodos manuales, limitaciones técnicas
> > > > - Participación de mercado: ~40% de los productores son miembros

> > > Ventajas Competitivas de CocoApp:
> > > - Especialización: Única solución específicamente diseñada para cacao
> > > - Integración: Combina sensores físicos con software inteligente
> > > - Accesibilidad: Interfaz diseñada para pequeños productores
> > > - Mapas comunitarios: Funcionalidad colaborativa única en el mercado
> > > - Precio: Modelo de suscripción accesible para el mercado objetivo

> ### 1.4 Producto o Servicio
> > - **Descripción del Producto / Servicio:**
> > > CocoApp es una aplicación web integral que combina hardware especializado (sensores capacitivos) con software inteligente para ofrecer una solución completa de monitoreo y diagnóstico para cultivos de cacao.

> > > Componentes del Sistema:
> > > - Hardware - Sensores Capacitivos:
> > > > - Dispositivo: Sensores desarrollados en el SISE de EAFIT
> > > > - Conectividad: Microcontrolador ESP32 con Bluetooth y WiFi
> > > > - Función: Mide capacitancia del fruto para determinar estado interno
> > > > - Precisión: Detección en nanofaradios (nF) con alta precisión
> > > > - Alimentación: Batería recargable con autonomía de 8 horas de uso continuo

> > > - Software - Aplicación Web:
> > > > - Módulo de Usuario:
> > > > > - Registro y autenticación mediante email y contraseña
> > > > > - Recuperación y cambio de contraseñas
> > > > > - Gestión de perfiles con datos del cultivo
> > > > > - Cierre de sesión seguro

> > > > - Módulo de Análisis de Cacao:
> > > > > - Captura de datos: Estado del fruto (sano, maduro, enfermo)
> > > > > - Documentación: Comentarios opcionales del agricultor
> > > > > - Evidencia visual: Fotografías codificadas en base64
> > > > > - Medición técnica: Valores automáticos en nanofaradios
> > > > > - Geolocalización: Ubicación automática en formato GeoJSON
> > > > > - Asociación: Vinculación con usuario, lote, cultivo y timestamp

> > > > - Módulo de Mapas Interactivos:
> > > > > - Plataforma base: OpenStreetMap para visualización
> > > > > - Representación: Puntos geoetiquetados para cada análisis
> > > > > - Interactividad: Paneles emergentes con detalles completos
> > > > > - Información mostrada: Foto, comentario, medición nF, estado, etiquetas

> > > > - Módulo de Alertas Inteligentes:
> > > > > - Algoritmo: Cálculo automático de umbrales por zona geográfica
> > > > > - Activación: Generación de alertas cuando se superan límites críticos
> > > > > - Notificación: Push notifications a usuarios en zonas afectadas
> > > > > - Escalamiento: Diferentes niveles de alerta según severidad

> > > > - Módulo de Historial y Análisis:
> > > > > - Consulta: Interfaz filtrable por múltiples criterios
> > > > > - Filtros disponibles: Fecha, lote, estado del fruto, zona geográfica
> > > > > - Exportación: Reportes en formato PDF y Excel
> > > > > - Análisis temporal: Gráficos de tendencias y patrones estacionales

> > - **Propuesta de Valor:**
> > > Para Pequeños Productores: "CocoApp te permite detectar enfermedades de tu cacao 15 días antes de que sean visibles, aumentando tu producción hasta un 30% y reduciendo pérdidas por timing incorrecto de cosecha."

> > > Beneficios Clave:
> > > - Detección Temprana Automatizada:
> > > > - Identifica Moniliasis hasta 2 semanas antes que métodos visuales
> > > > - Reduce pérdidas por enfermedades del 30% al 8%
> > > > - Algoritmos entrenados específicamente con cacao antioqueño

> > > - Optimización del Momento de Cosecha:
> > > > - Determina el punto exacto de maduración óptima
> > > > - Mejora la calidad del grano en un 25%
> > > > - Aumenta precios de venta por mejor calidad

> > > - Inteligencia Comunitaria:
> > > > - Mapas compartidos muestran patrones regionales
> > > > - Alertas tempranas para toda la comunidad
> > > > - Aprendizaje colectivo sobre mejores prácticas

> > > - Facilidad de Uso:
> > > > - Interfaz diseñada para agricultores con mínima experiencia digital
> > > > - Solo requiere smartphone y sensor
> > > > - Soporte técnico en español colombiano

> > > - Accesibilidad Económica:
> > > > - Costo 70% menor que contratar agrónomo mensual
> > > > - Modelo de suscripción flexible según tamaño de finca

> > - **Ciclo de Vida del Producto:**
> > > - Fase 1: Introducción (Meses 1-12) Objetivo: Validación del mercado y primeros adoptadores Estrategias:
> > > > - Programa piloto con 50 fincas seleccionadas
> > > > - Pruebas gratuitas de 3 meses para validar efectividad
> > > > - Recolección intensiva de feedback para mejoras
> > > > - Desarrollo de casos de éxito documentados Métricas clave: 500 usuarios registrados, 95% satisfacción, validación técnica

> > > - Fase 2: Crecimiento (Meses 13-36) Objetivo: Escalamiento y penetración de mercado Estrategias:
> > > > - Marketing digital agresivo en redes sociales rurales
> > > > - Alianzas con cooperativas y asociaciones
> > > > - Programa de referidos con incentivos
> > > > - Expansión a municipios vecinos Métricas clave: 2,500 usuarios activos, 20% market share en zonas piloto

> > > - Fase 3: Madurez (Años 4-7) Objetivo: Dominancia del mercado y diversificación Estrategias:
> > > > - Desarrollo de funcionalidades premium
> > > > - Integración con otros sistemas agrícolas
> > > > - Servicios de consultoría especializada
> > > > - Expansión a otros cultivos (café, aguacate) Métricas clave: 8,000 usuarios, liderazgo en Antioquia, expansión nacional

> > > - Fase 4: Evolución (Años 8+) Objetivo: Innovación continua y expansión internacional Estrategias:
> > > > - Tecnologías emergentes (IoT, AI avanzada)
> > > > - Mercados internacionales (Ecuador, Perú, Venezuela)
> > > > - Plataforma integral de agricultura digital
> > > > - Servicios financieros para agricultores

> ### 1.5 Implementación 
> > - **Cronograma:**

> > - **Hitos Clave:**
> > > - Hitos Técnicos:
> > > > - Mes 2: MVP completamente funcional y probado
> > > > - Mes 4: Validación técnica por expertos externos
> > > > - Mes 6: Precisión de detección >90% en pruebas piloto
> > > > - Mes 12: Tiempo de respuesta <2 segundos consistente
> > > > - Mes 18: Integración completa con sistemas terceros

> > > - Hitos Comerciales:
> > > > - Mes 6: 50 usuarios piloto activos
> > > > - Mes 9: 200 suscriptores pagando
> > > > - Mes 12: 500 usuarios activos, break-even operativo
> > > > - Mes 15: 1,000 usuarios, rentabilidad sostenible
> > > > - Mes 18: 2,000 usuarios, liderazgo regional

> > > - Hitos de Calidad:
> > > > - Mes 3: Satisfacción de usuarios >85%
> > > > - Mes 6: NPS (Net Promoter Score) >50
> > > > - Mes 12: Tasa de retención >80%
> > > > - Mes 18: Satisfacción >95%, NPS >70

> > - **Recursos Necesarios:**
> > > - Recursos Humanos: 
> > > > - Equipo Inicial (5 personas):
> > > > > - CEO/Product Manager: Gestión general, estrategia, relaciones con stakeholders
> > > > > - CTO/Desarrollador Principal: Arquitectura técnica, desarrollo backend, integración sensores
> > > > > - Frontend Developer: Desarrollo de interfaz, experiencia de usuario, testing
> > > > > - Agrónomo Especialista: Validación técnica, soporte a usuarios, desarrollo de contenido

> > > > - Expansión Mes 6 (+2 personas):
> > > > > - Marketing Digital Specialist: Campañas, redes sociales, generación de leads
> > > > > - Customer Success Manager: Soporte técnico, capacitación, retención de clientes

> > > > - Expansión Mes 12 (+3 personas):
> > > > > - Sales Representative: Ventas directas, alianzas comerciales
> > > > > - Data Analyst: Análisis de uso, optimización de algoritmos, reportes
> > > > > - QA Tester: Aseguramiento de calidad, testing sistemático

> > > - Recursos Tecnológicos:
> > > > - Infraestructura Cloud (Meses 1-18):
> > > > > - Hosting: AWS/Google Cloud 
> > > > > - Base de datos: Firebase/Supabase 
> > > > > - Servicios de mapas: OpenStreetMap 

> > > > - Hardware y Desarrollo:
> > > > > - Sensores capacitivos: $50 USD/unidad 
> > > > > - Equipos de desarrollo: Laptops, testing devices 
> > > > > - Herramientas de software: Licencias, IDE, servicios 

> > > Justificación de Recursos: Cada recurso está dimensionado para soportar el crecimiento proyectado mientras mantiene alta calidad de servicio. La inversión en talento técnico especializado es crítica para diferenciarnos de competidores, mientras que la inversión en marketing es necesaria para superar las barreras de adopción tecnológica en el sector agrícola tradicional.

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
> > Estándar Adoptado: JavaScript Standard Style + React Native Best Practices
> > - Justificación: Seleccionamos JavaScript Standard Style porque es ampliamente adoptado por la comunidad de desarrollo React Native, no requiere configuración adicional, y está respaldado por empresas como GitHub, MongoDB y Zendesk. Para React Native específicamente, seguimos las convenciones establecidas en la documentación oficial de Facebook.

> > - Referencias:
> > > - [JavaScript Standard Style](https://standardjs.com/)
> > > - [React Native Style Guide](https://github.com/facebook/react-native)
> > > - [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) (referencia complementaria)

> > - Convenciones Implementadas:
> > > - Nombres de Archivos:
> > > > - Componentes React: PascalCase (ej. AnalysisForm.js, UserProfile.js)
> > > > - Servicios y utilidades: camelCase (ej. authService.js, geoLocation.js)
> > > > - Constantes: UPPER_SNAKE_CASE (ej. API_ENDPOINTS.js)
> > > > - Carpetas: kebab-case (ej. user-management/, analysis-module/)

> > > - Nombres de Variables y Funciones:
> > > > - Variables: camelCase (ej. userName, analysisData)
> > > > - Funciones: camelCase con verbos descriptivos (ej. getUserData(), validateAnalysis())
> > > > - Constantes: UPPER_SNAKE_CASE (ej. MAX_UPLOAD_SIZE, DEFAULT_LOCATION)
> > > > - Componentes React: PascalCase (ej. <AnalysisForm />, <MapView />)

> > > - Nombres de CSS/Estilos:
> > > > - Clases de estilo: camelCase (ej. container, primaryButton)
> > > > - IDs: camelCase (ej. mainContent, navigationBar)

> > > - Base de Datos (Firebase):
> > > > - Colecciones: snake_case (ej. user_profiles, cacao_analysis)
> > > > - Campos de documentos: camelCase (ej. createdAt, userId)

> ### 4.2 Análisis estático de código
> > Herramientas Implementadas:
> > - ESLint - Análisis Estático Principal
> > > - Versión: ESLint 8.0+
> > > - Configuración: Estándar con reglas específicas para React Native
> > > - Integración: Pre-commit hooks + CI/CD pipeline

> > - Prettier - Formateador de Código Automático
> > > - Versión: Prettier 2.8+
> > > - Integración: Auto-formateo en save + pre-commit hooks
> > > - Configuración: Compatible con ESLint para evitar conflictos

> > - React Native específico - Metro
> > > - Integración: Análisis de bundle size y optimización
> > > - Configuración: Detección de imports no utilizados y tree-shaking

> > Justificación de Selección:
> > - ESLint: Estándar de la industria, extensible, amplio soporte de reglas
> > - Prettier: Elimina debates sobre formato, ahorra tiempo en code reviews
> > - Integración: Automatización completa reduce errores humanos

> ###  4.3 Extras Implementados
> > Estrategia de Branching - GitHub Flow
> > - Estrategia Implementada: GitHub Flow (simplificado)
> > > - Rama principal: main (código en producción)
> > > - Ramas de feature: feature/nombre-funcionalidad
> > > - Ramas de bugfix: bugfix/nombre-error
> > > - Ramas de hotfix: hotfix/correcion-urgente

> > - Flujo de Trabajo:
> > > - Crear rama desde main: git checkout -b feature/user-authentication
> > > - Desarrollar funcionalidad con commits descriptivos
> > > - Push de rama y creación de Pull Request
> > > - Code review obligatorio por al menos 1 desarrollador
> > > - Tests
> > > - Merge a main solo con aprobación
> > > - Deploy automático desde main

> > - Mejoras Planificadas para Sprint 2:
> > > - Implementar SonarQube para análisis de código más profundo
> > > - Añadir tests de seguridad automatizados
> > > - Integrar análisis de performance
> > > - Implementar conventional commits para mejor trazabilidad

### 5. Evidencias de ceremonias 
> ### 5.1 Sprint Planning
> > Resumen reuniones semanales: 
> > - Reunión 1: 
> > > - Establecer Sprint Goal: "Implementar funcionalidades básicas de autenticación y registro de análisis"
> > > - Seleccionar historias de usuario del Product Backlog
> > > - Estimar complejidad usando Planning Poker
> > > - Asignar responsabilidades por historia

> > - Reunión 2: 
> > > - Implementación de navegación entre pantallas
> > > - Configuración geoJSON
> > > - Visualización Básica de Análisis

> > - Reunión 3: 
> > > - Setup de herramientas de calidad de código
> > > - Mapa Interactivo con Puntos de Análisis
> > > - Sistema de Alertas Básico

> > - Reunión 4: 
> > > - Validación de criterios de aceptación
> > > - Estimaciones preliminares realizadas

> ### 5.2 Evidencias
> > Adjuntamos algunas imágenes de la evidencia del trabajo realizado: 
> > > - <img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/a9f49bb5-d425-4f25-81f3-8e7ff7349024" />
> > > - <img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/d64e4b1d-e8a7-4af6-9d48-41a92553bef8" />
> > > - <img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/90bcccd8-91c8-4999-a753-8b8a04d18ac8" />

> ### 5.3 Backlog actualizado
> > Adjuntamos el backlog actualizado (hasta ahora): 
> > - <img width="872" height="546" alt="image" src="https://github.com/user-attachments/assets/386a5bef-9d18-41bb-9369-aa8b615954dc" />

> ### 5.4 Sustentación
> > La sustentación del sprint 1 se realizó en la clase del 10/09/25 donde empleamos la siguiente presentación: _https://www.canva.com/design/DAGu3OVkqWU/tbxqAmvHQXSFzLXdTOSS6w/edit?utm_content=DAGu3OVkqWU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton_




