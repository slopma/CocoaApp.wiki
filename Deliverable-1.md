# Definición del Proyecto
### 1. Generalidades del Proyecto
> ### 1.1 Descripción del problema y su solución software
> > En Colombia, y particularmente en Antioquia, las enfermedades en el cacao (en este caso la Moniliasis) afectan gravemente la productividad y calidad del fruto. Actualmente, los métodos de detección son tardíos, poco precisos y dependen del criterio visual de los agricultores, lo cual puede causar pérdidas significativas.

> > La solución planteada es un sistema inteligente compuesto por sensores capacitivos (desarrollados en el SISE de EAFIT) conectados a una app móvil que determina el estado del fruto (inmaduro, maduro, enfermo). Además, la app contará con geolocalización, para mapear zonas de cultivo con presencia de enfermedades, creando alertas comunitarias y permitiendo a los agricultores tomar decisiones informadas.

> > Esta app funcionará como una especie de SIATA agrícola, identificando y visualizando focos de enfermedad en tiempo real sobre un mapa, con alertas y análisis históricos.

> ### 1.2 Personas y roles del proyecto
> > El proyecto está compuesto por: 

> > <img width="453" height="325" alt="image" src="https://github.com/user-attachments/assets/0b4ecac7-3e95-472e-8b47-9d3ec1fecd2b" />


> ### 1.3 Público objetivo y contexto
> > El sistema está dirigido a:
> > - Pequeños y medianos agricultores de cacao, ubicados en regiones rurales de Antioquia.
> > - Asociaciones agrícolas interesadas en el monitoreo de plagas y enfermedades.
> > - Investigadores agroindustriales, para análisis de patrones de comportamiento.

> > Contexto técnico:
> > - Dispositivo sensor capacitivo conectado a un microcontrolador ESP32.
> > - Transmisión de datos a una app móvil vía Bluetooth y WiFi.
> > - Procesamiento e interpretación de la señal.
> > - Visualización en tiempo real del estado del fruto + ubicación GPS.
> > - Mapa tipo “calor” para observar zonas afectadas.
> > - Posible conexión a base de datos en la nube (Firebase o Supabase).
> >  <img width="941" height="523" alt="image" src="https://github.com/user-attachments/assets/b214b3d0-aa86-42a5-99c0-9fa79f3d1789" />

SARA FALTA EL DIAGRAMA DE CONTEXTO 

> ### 1.4 Descripción del proceso de interacción

> > Usuario: Agricultor
> > - Conecta el sensor al fruto.
> > - El microcontrolador procesa la capacitancia.
> > - Envía el valor a la app móvil.
> > - La app interpreta el estado del fruto (colores/íconos).
> > - Geolocaliza automáticamente el análisis.
> > - Guarda el dato en la nube y lo visualiza en el mapa.
> > - Si hay múltiples registros enfermos cercanos, genera una alerta de zona crítica.
> > - Envía reportes. 
> > - El usuario puede consultar un historial o exportar reportes.

SARA FALTA DIAGRAMA DE FLUJO 

> ### 1.5  Glosario de términos 
> > - Capacitancia: Magnitud eléctrica que se relaciona con el estado interno del fruto.
> > - ESP32: Microcontrolador utilizado para procesar señales del sensor.
> > - SIATA: Sistema de Alerta Temprana del Valle de Aburrá; referencia conceptual para este proyecto.
> > - Geolocalización: Registro de coordenadas del lugar donde se hace el análisis.
> > - Mapa de calor: Visualización en colores según intensidad o frecuencia de eventos.
> > - Firebase: Plataforma usada para almacenamiento y análisis de datos en tiempo real.
> > - Moniliasis: Enfermedad fúngica que afecta principalmente al cultivo de cacao, afectando su desarrollo y calidad.
> > - SISE: Semillero de Sistemas Embebidos de la Universidad EAFIT. 

### 2. Determinación de necesidades
> ### 2.1 Requisitos Funcionales
> ### 2.2 Exploración de antecedentes
> > A. Plantix
> > > URL: https://plantix.net
> > > App que diagnostica enfermedades por foto. No muestra mapas comunitarios ni zonas críticas.

> > B. AgroSmart
> > > URL: https://agrosmart.com.br
> > > Herramienta para grandes cultivos, centrada en clima y sensores. No es accesible para pequeños agricultores.

> > C. CropIn
> > > URL: https://www.cropin.com
> > > Plataforma empresarial con análisis satelital. No permite entrada manual ni mapas comunitarios.

> > <img width="1169" height="491" alt="image" src="https://github.com/user-attachments/assets/8066ba3e-bdcf-4a6e-b0f7-cd84a3a6a383" />

> > Diferenciador de nuestra app:
> > - Simple, accesible, específica para cacao.
> > - Visualiza zonas enfermas en un mapa comunitario.
> > - Se adapta a las necesidades y geolocalización del cacaocultor. 
> > - Integración con sensores precisos. 

### 3. User Story Mapping y Backlog del producto 
> ### 3.1 Story Mapping
> > Objetivo principal del usuario: Monitorear el estado de salud del cacao y visualizar zonas afectadas en un mapa.

> > Épica 1: Gestión de usuario y cultivo
> > > - HU01: Como agricultor, quiero registrarme en la app para guardar mi información.
> > > - HU02: Como agricultor, quiero registrar mis cultivos y lotes para organizarlos.

> > Épica 2: Registro de análisis
> > > - HU03: Como agricultor, quiero registrar manualmente el estado del fruto (sano, maduro, enfermo).
> > > - HU04: Como agricultor, quiero que se capture automáticamente mi ubicación cuando realizo un análisis.
> > > - HU05: Como agricultor, quiero guardar los datos del análisis para consultar después.

> > Épica 3: Visualización en mapa
> > > - HU06: Como agricultor, quiero ver en un mapa todos los registros de análisis.
> > > - HU07: Como agricultor, quiero identificar zonas con alta concentración de enfermedades mediante colores o alertas.
> > > - HU08: Como agricultor, quiero poder filtrar los datos del mapa por fecha o lote.

> > Épica 4: Historial y reportes
> > > - HU09: Como agricultor, quiero ver un historial de mis registros de análisis.
> > > - HU10: Como agricultor, quiero exportar mis datos por zona y fecha.

> > <img width="885" height="315" alt="image" src="https://github.com/user-attachments/assets/12db1d72-d557-4a9f-8c8c-628ace3fe1c9" />


> ### 3.2 Backlog
> > La siguiente es una descripción de lo que se encuentra a detalle en el backlog del proyecto: 

> > HU03: Como agricultor, quiero registrar un análisis manual
> > > - Tareas: Crear formulario - Agregar campos de estado (sano, maduro, enfermo) - Validar entrada de datos.
> > > - Criterios de Aceptación: El usuario puede registrar el análisis y se guarda correctamente.
> > > - Estimación: 3 puntos. 
> > > - Responsable: Dev Frontend.

> > Se adjunta el backlog del proyecto (por ahora) con las HU:

> > SARA PONER IMAGEN 

> ### 3.3 Sprint 1 Planning 
> >

# Diseño de la Arquitectura 
> ### 1. Alcance 
> > El MVP del proyecto se limita a:
> > - Registrar análisis del estado del fruto de manera manual.
> > - Geolocalizar automáticamente el análisis.
> > - Guardar los datos en la nube.
> > - Mostrar un mapa con los registros realizados.
> > - Visualizar zonas críticas mediante alertas visuales.
> > - Consultar historial de registros por zona y fecha.
> > - Integración de sensor. 
> > - Panel web para análisis masivo.

> ### 2. Dimensiones del sistema y Requisitos no funcionales
> > - Usuarios esperados: hasta 100 agricultores en pruebas piloto.
> > - Peticiones estimadas: 1000-1500 mensuales (registro y consulta).
> > - Tiempo de respuesta esperado: menos de 2 segundos por operación.

> > Requisitos no funcionales:
> > - Usabilidad: interfaz intuitiva, diseño rural-friendly.
> > - Accesibilidad: posible uso sin conexión (caché local temporal).
> > - Seguridad: autenticación de usuarios (Google/Firebase Auth).
> > - Mantenibilidad: código modular, repositorio en GitHub.
> > - Escalabilidad: integración futura con sensores y dashboard web.

> ### 3. Modelado del dominio

SARA PEGAR DIAGRAMA DE CLASES 

> ### 4. Descripción de los componentes 
> > Se adjunta la descripción de los componentes del sistema que se emplearán en el proyecto. 

> > <img width="886" height="209" alt="image" src="https://github.com/user-attachments/assets/3424d4c5-c4eb-458a-adf4-a75ce1863554" />

> ### 5. Diagrama de componentes del sistema 
> > Descripción del flujo:
> > - El usuario usa la app para registrar un análisis.
> > - La app envía los datos (estado + ubicación) al backend.
> > - El backend guarda en PostgreSQL (estructura) e InfluxDB (consultas por tiempo).
> > - Si se detecta acumulación de enfermedades en una zona → se genera una alerta.
> > - Firebase envía una notificación push a los usuarios cercanos.
> > - El mapa (OpenStreetMap) se actualiza en tiempo real con los nuevos puntos.

> > Se adjunta el diagrama de componentes del sistema a continuación: 

SARA PEGAR DIAGRAMA DE COMPONENTES

> ### 6. Tecnologías a emplear 
> > Se adjunta, un resumen de las tecnologías a utilizar en el proyecto.

> > <img width="729" height="236" alt="image" src="https://github.com/user-attachments/assets/0cd01a10-7a4c-4440-8d08-6101f059453c" />


# Diseño de Interfaces 
> ### 1. Prototipo 
> > Se adjuntan algunos de los Mockups realizados para la elaboración de la app: 

> > <img width="693" height="374" alt="image" src="https://github.com/user-attachments/assets/047954ed-9a3b-4034-9f12-33690f2c4dbd" />


> ### 2. Prueba de prototipo 
