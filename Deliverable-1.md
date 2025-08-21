# Definición del Producto
### 1. Generalidades del Proyecto
> ### 1.1 Descripción del problema y su solución software
> > En Colombia, y particularmente en Antioquia, las enfermedades en el cacao (en este caso la Moniliasis) afectan gravemente la productividad y calidad del fruto. Actualmente, los métodos de detección son tardíos, poco precisos y dependen del criterio visual de los agricultores, lo cual puede causar pérdidas significativas.

> > La solución planteada es un sistema inteligente compuesto por sensores capacitivos (desarrollados en el SISE de EAFIT) conectados a una app móvil que determina el estado del fruto (inmaduro, maduro, enfermo). Además, la app contará con geolocalización, para mapear zonas de cultivo con presencia de enfermedades, creando alertas comunitarias y permitiendo a los agricultores tomar decisiones informadas.

> > Esta app funcionará como una especie de SIATA agrícola, identificando y visualizando focos de enfermedad en tiempo real sobre un mapa, con alertas y análisis históricos.

> ### 1.2 Personas y roles del proyecto
> > El proyecto está compuesto por: 

> > <img width="453" height="328" alt="image" src="https://github.com/user-attachments/assets/ca200912-c0bd-43ca-b36b-1fa32106c8e1" />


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

> > Diagrama de contexto:

> > <img width="623" height="622" alt="Contexto drawio (1) drawio" src="https://github.com/user-attachments/assets/dabf2074-3f3f-43cd-8b61-606a3be53538"/>

> ### 1.4 Descripción del proceso de interacción

> > Usuario: Agricultor
> > A continuación, una breve descripción del flujo del programa.  
> > Usuario: Administrador finca/Agricultor  
> > Diagrama de flujo:  

> > <img width="849" height="819" alt="CocoApp_Flujo drawio (3)" src="https://github.com/user-attachments/assets/25c0eb9a-ce4e-4d19-9946-d31e509618e8"/>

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
> > Técnicas utilizadas: Lluvia de ideas + historias de usuario  
> > Participantes: Equipo completo 
> > Evidencias: Fotos de la sesión y trabajo en la wiki
> > <img width="1094" height="549" alt="image" src="https://github.com/user-attachments/assets/64290601-c793-49cd-9c0c-f9cfb7e8e0e0"/>

> > Requisitos funcionales: 
> > - RF01: Capturar ubicación GPS del análisis. 
> > - RF02: Visualizar los registros en un mapa interactivo. 
> > - RF03: Mostrar alertas visuales por zonas críticas. 
> > - RF04: Guardar registros históricos con filtros por fecha y zona. 
> > - RF05: Registrar y editar información del cultivo y del usuario. 

> > Para explicarlo mucho mejor decidimos dividirlo en módulos que contienen ciertos requisitos. Son los siguientes:  
> > Módulo: Usuario:
> > > - RF01. El sistema debe permitir a los usuarios registrarse y autenticarse mediante email y contraseña. 
> > > - RF02. El sistema debe permitir recuperar o cambiar la contraseña. 
> > > - RF03. El sistema debe permitir cerrar sesión. 
> > > - RF04. El sistema debe permitir ver y editar datos del perfil. 

> > Módulo: Análisis de cacao 
> > > - RF05. El sistema debe permitir registrar un análisis con: Estado del fruto (sano, maduro, enfermo) - Comentario opcional -Foto (codificada en base64) - Medida en nanofaradios (nF) - Ubicación geográfica automática (GeoJSON). 
> > > - RF06. El sistema debe guardar el análisis asociado a: Usuario que lo hizo - Lote y cultivo - Fecha y hora (timestamp) 

> > Módulo: Mapa 
> > > - RF07. El sistema debe mostrar en un mapa (OpenStreetMap) todos los análisis registrados como puntos geoetiquetados. 
> > > - RF08. El sistema debe permitir ver en un panel emergente los detalles  del análisis al presionar un punto (foto, comentario, nF, estado, etiqueta). 

> > Módulo: Alertas 
> > > - RF09. El sistema debe calcular si en una zona se supera un umbral de frutos enfermos. Si se supera el umbral, el sistema debe generar una alerta y enviar una notificación push al usuario. 

> > Módulo: Historial - 
> > > - RF11. El sistema debe permitir consultar un historial filtrable de análisis (por fecha, lote, estado, etc.). 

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

> > Épica 2: Análisis de los datos
> > > - HU03: Como agricultor, quiero visualizar el estado del fruto (sano, maduro, enfermo).
> > > - HU04: Como agricultor, quiero que se capture automáticamente mi ubicación cuando realizo un análisis.
> > > - HU05: Como agricultor, quiero guardar los datos del análisis para consultar después.

> > Épica 3: Visualización en mapa
> > > - HU06: Como agricultor, quiero ver en un mapa todos los registros de análisis.
> > > - HU07: Como agricultor, quiero identificar zonas con alta concentración de enfermedades mediante colores o alertas.
> > > - HU08: Como agricultor, quiero poder filtrar los datos del mapa por fecha o lote.

> > Épica 4: Historial y reportes
> > > - HU09: Como agricultor, quiero ver un historial de mis registros de análisis.
> > > - HU10: Como agricultor, quiero exportar mis datos por zona y fecha.

> > <img width="723" height="256" alt="image" src="https://github.com/user-attachments/assets/1388764c-87d4-4ee5-80eb-41f465061a4d" />


> ### 3.2 Backlog
> > La siguiente es una descripción de lo que se encuentra a detalle en el backlog del proyecto: 

> > HU03: Como agricultor, quiero registrar un análisis manual
> > > - Tareas: Crear formulario - Agregar campos de estado (sano, maduro, enfermo) - Validar entrada de datos.
> > > - Criterios de Aceptación: El usuario puede registrar el análisis y se guarda correctamente.
> > > - Estimación: 3 puntos. 
> > > - Responsable: Dev Frontend.

> > Se adjunta el backlog del proyecto (por ahora) con las HU:

> > <img width="575" height="444" alt="image" src="https://github.com/user-attachments/assets/1f9bb32d-ba7e-4691-b0c2-999f1d3fd393" />


> ### 3.3 Sprint 1 Planning 
> > Las HU relacionadas al sprint 1 también se encuentran en el backlog. Hicimos énfasis en: 
> > > - Enviar y guardar datos con FastAPI
> > > - Mostrar mapa con puntos geoetiquetados ***
> > > - Enviar alerta si se supera umbral
> > > - Notificación push ***

# Diseño de la Arquitectura 
> ### 1. Alcance 
> > El MVP del proyecto se limita a:
> > - Geolocalizar automáticamente el análisis.
> > - Guardar los datos en la nube.
> > - Mostrar un mapa con los registros realizados.
> > - Visualizar zonas críticas mediante alertas visuales.
> > - Consultar historial de registros por zona y fecha.
> > - Integración de sensor. 
> > - Panel web para análisis masivo.

> > En cuanto a la estructura modular del proyecto, tenemos los siguientes diagramas, del Frontend y Backend respectivamente:  

> > - <img width="821" height="498" alt="image" src="https://github.com/user-attachments/assets/5d41d9dc-06ba-4bc3-8d8f-1e94e9a542f4"/>
> > - <img width="781" height="413" alt="image (1)" src="https://github.com/user-attachments/assets/7cafc06c-e1ac-4588-ad28-91348249b337"/>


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
> > En cuanto al dominio, consideramos las siguientes entidades principales:  
> > - Usuario (id, nombre, correo, rol) 
> > - Cultivo (id, nombre, ubicación, usuario_id) 
> > - Lote (id, nombre, cultivo_id) 
> > - Análisis (id, estado_fruto, ubicación, fecha, lote_id) 
> > - Zona (id, coordenadas, nivel_alerta) 
> > - Alerta (id, tipo, zona_id, fecha) 

> ### 4. Descripción de los componentes 
> > Se adjunta la descripción de los componentes del sistema que se emplearán en el proyecto. 

> > <img width="733" height="144" alt="image" src="https://github.com/user-attachments/assets/f60457b2-b13e-4434-acfa-05d6eddb6245" />

> ### 5. Tecnologías a emplear 
> > Se adjunta, un resumen de las tecnologías a utilizar en el proyecto.

> > <img width="829" height="194" alt="image" src="https://github.com/user-attachments/assets/4d601704-e8d1-4f0c-8877-91c961887514" />



# Diseño de Interfaces 
> ### 1. Prototipo 
> > Se adjuntan algunos de los Mockups realizados para la elaboración de la app: 

> > <img width="693" height="374" alt="image" src="https://github.com/user-attachments/assets/047954ed-9a3b-4034-9f12-33690f2c4dbd" />


> ### 2. Prueba de prototipo 
> > Se le presentan los mockups anteriores a los diferentes Product Owner y todos están de acuerdo con los diseños preliminares e iniciales de la app.  

> > Nos recomiendan hacer énfasis en el tema del mapa, ya que consideran que es lo 
que tiene más valor tanto para ellos como para los usuarios finales. 
