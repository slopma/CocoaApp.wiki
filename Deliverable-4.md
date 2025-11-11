# Pruebas y Tests Finales 
### 1. Pruebas Funcionales Manuales
> ### 1.1 Introducción y Metodología
> > - Durante todo el desarrollo de CocoApp aplicamos pruebas funcionales manuales de forma sistemática para validar que las funcionalidades implementadas cumplieran con los criterios de aceptación definidos en cada historia de usuario.
> > > *Enfoque utilizado:* Nos basamos en la metodología de pruebas funcionales aprendida en clase, donde cada historia de usuario tiene casos de prueba asociados que se ejecutan manualmente para verificar su correcto funcionamiento. La idea era que cada vez que completábamos una funcionalidad, antes de marcarla como "Done", teníamos que probarla exhaustivamente.
> > > *Estructura de nuestras pruebas:* Seguimos el formato BDD (Behavior Driven Development) para redactar los casos de prueba:
> > > - Dado que [situación inicial]
> > > - Cuando [acción del usuario]
> > > - Entonces [resultado esperado]
> > > Esto nos ayudó mucho porque era fácil de entender para todo el equipo y también para los Product Owners cuando les mostrábamos las demos.

> ### 1.2 Proceso Aplicado Durante el Desarrollo
> > - *Sprint 1: Funcionalidades Básicas*
> > > En el primer sprint nos enfocamos en probar las funcionalidades core que eran fundamentales para el proyecto. Todavía no teníamos mucho código, pero lo que había debía funcionar perfecto.

> > > _Funcionalidades probadas:_
> > > - Registro básico de análisis de cacao (manual, sin sensor)
> > > - Visualización de lista de análisis
> > > - Captura de geolocalización GPS
> > > - Gestión básica de perfil

> > > _Proceso:_
> > > - Cada desarrollador probaba su propia funcionalidad primero (smoke testing)
> > > - Después otro miembro del equipo la probaba "en frío" sin conocer el código
> > > - Documentábamos los resultados en una hoja de Excel simple
> > > - Los bugs encontrados iban directo al backlog de GitHub

> > > _Ejemplo de ejecución - Caso de Prueba CP-003.1 (Sprint 1):_
> > > - Historia: Registro de Análisis Básico
> > > - Caso: Usuario registra análisis completo con todos los datos
> > > > - Dado que soy un usuario autenticado en CocoApp
> > > > - Cuando accedo a "Nuevo Análisis", selecciono estado "Enfermo", agrego comentario "Fruto con manchas negras", tomo foto y presiono "Guardar"
> > > > - Entonces el sistema debe capturar mi ubicación GPS automáticamente, guardar el análisis y mostrar confirmación

> > > - Resultado: PASÓ
> > > > - Observaciones: Al principio la geolocalización tardaba como 10 segundos en algunos celulares, lo cual era molesto. Lo optimizamos y quedó en 2-3 segundos.

> > - *Sprint 2: Funcionalidades Avanzadas*
> > > En el segundo sprint las cosas se pusieron más complejas porque implementamos el mapa, los sensores físicos y las alertas. Aquí las pruebas manuales fueron CRÍTICAS porque había muchas integraciones.

> > > _Funcionalidades probadas:_
> > > - Mapa interactivo con OpenStreetMap
> > > - Renderizado de puntos de análisis en el mapa
> > > - Popups con información detallada
> > > - Sistema de cálculo de alertas por zona
> > > - Gestión completa de lotes y cultivos

> > > _Proceso mejorado: Ya teníamos más experiencia, así que refinamos el proceso:_
> > > - Pruebas unitarias de desarrollador (cada uno probaba lo suyo)
> > > - Cross-testing (intercambiábamos funcionalidades para probar)
> > > - Pruebas de integración (verificábamos que todo funcionara junto)
> > > - Pruebas con dispositivos reales 

> > > _Ejemplo de ejecución - Caso de Prueba del Mapa:_
> > > - Historia: Visualización en Mapa Interactivo
> > > - Caso: Usuario ve sus análisis y análisis comunitarios en el mapa
> > > > - Dado que tengo 5 análisis registrados en diferentes ubicaciones
> > > > - Cuando navego a la sección "Mapa"
> > > > - Entonces debo ver un mapa de Antioquia con 5 puntos de colores (verde=sano, amarillo=maduro, rojo=enfermo)

> > > - Resultado: PASÓ
> > > > - Observaciones: El mapa se veía genial. Una cosa que nos costó fue el rendimiento cuando había muchos puntos (probamos con 100+ análisis simulados). Al principio se laggeaba un poco, pero implementamos clustering de puntos y mejoró bastante. Los Product Owners quedaron muy impresionados con esta funcionalidad en la Review.

> > - *Sprint 3: Completando el Sistema*
> > > En el sprint final nos enfocamos en cerrar las funcionalidades que faltaban y pulir todo para la entrega.

> > > _Funcionalidades probadas:_
> > > - Autenticación y registro de usuarios (Firebase Auth)
> > > - Login y cierre de sesión
> > > - Notificaciones push de alertas

> > > _Proceso final:Para el último sprint hicimos pruebas más exhaustivas porque sabíamos que era la entrega final:_
> > > - Regression testing: Volvimos a probar TODAS las funcionalidades anteriores para asegurarnos de que nada se había roto
> > > - Pruebas de flujos completos: Probamos el journey completo del usuario de principio a fin
> > > - Pruebas de estrés: Intentamos romper la app con casos extremos
> > > -  Pruebas con usuarios reales: Llevamos la app a 3 agricultores y product owners antes de las pruebas de usabilidad formales

> > > _Ejemplo de ejecución - Flujo Completo:_
> > > - Caso: Usuario nuevo usa CocoApp por primera vez hasta registrar su primer análisis
> > > > - Usuario abre la app
> > > > - Se registra con email y contraseña
> > > > - Completa su perfil (nombre de finca, ubicación)
> > > > - Crea su primer lote de cacao
> > > > - Conecta el sensor
> > > > - Registra su primer análisis 
> > > > - Ve el análisis en el mapa
> > > > - Revisa las estadísticas

> > > - Resultado: PASÓ
> > > > - Observaciones: Este flujo completo nos tomó unos 8 minutos en total, lo cual está bien. Identificamos que el onboarding inicial podría ser más guiado (como un tutorial paso a paso), pero por temas de tiempo no lo implementamos. Quedó como mejora futura.


> ### 1.3 Herramientas y Documentación
> > - *Herramientas utilizadas:*
> > > - Excel: Para tracking de casos de prueba y resultados (simple pero efectivo)
> > > - GitHub Issues: Para reportar bugs encontrados
> > > - Google Sheets compartido: Para que todo el equipo pudiera ver el estado de las pruebas en tiempo real
> > > - Screenshots/Videos: Guardamos evidencia visual de bugs importantes

> > - *Matriz de Casos de Prueba (Resumen):*
> > > - <img width="1436" height="203" alt="image" src="https://github.com/user-attachments/assets/494c5c71-d954-4618-9a27-7b72ea454622" />
> > > - Cobertura de funcionalidades:
> > > > - Funcionalidades core: 100% probadas
> > > > - Funcionalidades secundarias: 90% probadas
> > > > - Casos edge: 70% probados

> ### 1.4 Resultados Obtenidos
> > - *Lo que funcionó bien:*
> > > - _Proceso estructurado nos salvó:_ Tener casos de prueba definidos desde el principio nos ayudó a no olvidar probar cosas importantes. Hubo varias veces que un caso de prueba nos hizo descubrir bugs que no hubiéramos visto de otra forma.
> > > - _Cross-testing fue clave:_ Que alguien más probara tu código era súper valioso. Como desarrollador a veces estás "ciego" a tus propios errores, pero otra persona los ve al toque.
> > > - _Pruebas con dispositivos reales:_ Probar solo en el emulador es un error. Muchos bugs solo aparecían en celulares reales, especialmente con Bluetooth y GPS.
> > > - _Documentación simple:_ No nos complicamos con herramientas complejas. Un Excel compartido fue suficiente y todos sabían usarlo.

> > - *Desafíos que enfrentamos:*
> > > - _Tiempo de pruebas:_ Al principio no calculábamos bien cuánto tiempo toma probar. A veces dejábamos las pruebas para el último día del sprint y era un caos. Mejoramos esto haciendo pruebas continuas durante el sprint.
> > > - _Pruebas de regresión:_ Cada vez que arreglábamos algo, había riesgo de romper otra cosa. No teníamos automatización al principio, así que tocaba volver a probar todo manualmente. Esto mejoró cuando implementamos tests automáticos en Sprint 2.
> > > - _Casos edge difíciles de replicar:_ Algunos bugs eran intermitentes o solo pasaban en situaciones específicas (ej: pérdida de conexión justo al guardar). Estos eran frustrantes de probar y arreglar.
> > > - _Falta de datos de prueba:_ Al principio no teníamos buenos datos de prueba (análisis falsos, usuarios de prueba, etc.). Perdíamos tiempo creando datos cada vez. Después creamos scripts para poblar la BD con datos de prueba y fue mucho mejor.

> ### 1.5 Bugs Más Memorables
> > - *Bug #1: "El Mapa" (Sprint 2)*
> > > - Descripción: El mapa a veces se renderizaba completamente en blanco, sin tiles ni nada.
> > > - Causa: No estábamos manejando bien el estado de carga del mapa. Si el usuario entraba muy rápido a la pantalla de mapa antes de que la app terminara de inicializar, crasheaba.
> > > - Solución: Agregamos un loading spinner y validaciones del estado del mapa.
> > > - Lección: Siempre hay que manejar estados de carga y errores, incluso cuando crees que "nunca va a pasar".

> > - *Bug #2: "La Alerta Infinita" (Sprint 2)*
> > > - Descripción: Una vez que se generaba una alerta, seguía apareciendo cada vez que abrías la app, incluso días después.
> > > - Causa: No estábamos marcando las alertas como "vistas" o "expiradas".
> > > - Solución: Agregamos timestamps a las alertas y lógica para que solo se muestren alertas de las últimas 48 horas.
> > > - Lección: Pensar en el ciclo de vida completo de los datos, no solo en crearlos.


> ### 1.6 Conclusiones sobre Pruebas Funcionales Manuales
> > - *¿Qué aprendimos?*
> > > - _Las pruebas manuales son insustituibles (por ahora):_ Aunque tenemos pruebas automáticas, hay cosas que solo detectas probando manualmente, especialmente temas de UX y flujos complejos.
> > > - _Empezar a probar desde el día 1:_ No dejar las pruebas para el final del sprint. Es mejor probar continuamente mientras desarrollas.
> > > - _La colaboración es clave:_ Que diferentes personas prueben la misma funcionalidad trae perspectivas distintas y encuentra más bugs.
> > > - _Documentar es importante:_ Aunque sea en un Excel simple, tener registro de qué se probó y qué resultado dio es valioso para no repetir trabajo y para justificar decisiones.
> > > - _Los bugs son normales:_ Encontrar bugs no significa que eres mal desarrollador. Significa que estás probando bien. Lo malo es NO encontrarlos y que los encuentren los usuarios finales.

> > - *Si volviéramos a empezar:*
> > > - Invertiríamos más tiempo en crear un buen set de datos de prueba desde el inicio
> > > - Haríamos pruebas de regresión más frecuentes (cada vez que se merge algo importante)
> > > - Documentaríamos mejor los casos edge y errores conocidos
> > > - Involucraríamos a usuarios reales más temprano (no solo al final)

> > - *Estadísticas finales:*
> > > - Total de horas invertidas en pruebas manuales: ~120 horas (todo el equipo)
> > > - Bugs críticos prevenidos: 3 (que hubieran arruinado demos importantes)
> > > - Bugs menores encontrados y arreglados: 15+
> > > - Confianza del equipo en el producto: 10/10

### 2. Pruebas Automáticas de Software
> ### 2.1 Estrategia de Automatización
> > - Al inicio del proyecto, siendo honestos, las pruebas automáticas no eran nuestra prioridad. Estábamos más enfocados en sacar funcionalidades. Pero después del Sprint 1, cuando empezamos a tener más código y las pruebas manuales se volvían cada vez más pesadas, decidimos que necesitábamos automatizar.
> > > _Momento clave:_ En el Sprint 2, después de una sesión de pruebas de regresión que nos tomó 4 horas completas, dijimos "esto es insostenible, necesitamos tests automáticos". 
> > > _Enfoque que adoptamos:_
> > > - Nos basamos en la pirámide de testing que vimos en clase:
> > > > - Base (60%): Tests unitarios - pruebas rápidas de funciones individuales
> > > > - Medio (30%): Tests de integración - pruebas de comunicación entre componentes
> > > > - Cima (10%): Tests E2E - pruebas de flujos completos de usuario
> > > - La idea era que tuviéramos muchos tests unitarios porque son rápidos y baratos, algunos tests de integración para validar que las piezas funcionan juntas, y pocos tests E2E porque son lentos y frágiles.

> ### 2.2 Herramientas Seleccionadas
> > - Para el Frontend (React Native):
> > > - Jest: Framework de testing principal. Es el estándar de la industria y viene integrado con React Native.
> > > - React Native Testing Library: Para probar componentes de React de forma "como lo haría el usuario".

> > - Para el Backend (Firebase/Firestore):
> > > - Jest: También lo usamos para el backend.
> > > - Firebase Testing SDK: Para mockear las llamadas a Firebase y no gastar cuota real.

> > - Para Coverage:
> > > - GitHub Actions: Para correr los tests automáticamente en cada Pull Request.

> > - Para el Backend (Firebase/Firestore):
> > > - Istanbul/NYC: Para medir qué porcentaje del código está cubierto por tests.

> ### 2.3 Implementación por Sprints
> > - *Sprint 1: Setup Inicial*
> > > - En el primer sprint apenas estábamos aprendiendo cómo funcionaban las pruebas automáticas. Configuramos las herramientas básicas pero no escribimos muchos tests todavía.
> > > - Lo que hicimos:
> > > > - Instalamos Jest y configuramos el proyecto
> > > > - Escribimos 3-4 tests unitarios simples para familiarizarnos
> > > > - Configuramos ESLint y Prettier (no son tests pero ayudan a la calidad)

> > > - Coverage Sprint 1: ~15%
> > > > - Reflexión: Fue poco, lo sabemos. Pero estábamos aprendiendo y priorizamos sacar funcionalidades. En retrospect, hubiéramos debido invertir más tiempo aquí desde el inicio.

> > - *Sprint 2: Aceleración*
> > > Aquí fue donde realmente nos pusimos las pilas con los tests automáticos. Decidimos que cada funcionalidad nueva TENÍA que tener al menos tests unitarios antes de considerarla "done".
> > > - Funcionalidades con tests automáticos:
> > > > - *Cálculo de Alertas (Tests Unitarios)*
> > > > > - Descripción: Algoritmo que determina si una zona supera el umbral de frutos enfermos
> > > > > > - Tests implementados:
> > > > > > > - Zona con 0% frutos enfermos → No genera alerta
> > > > > > >  - Zona con exactamente 30% enfermos (umbral) → Genera alerta severidad MEDIA
> > > > > > >  - Zona con >50% enfermos → Genera alerta severidad ALTA
> > > > > > >  - Zona sin datos suficientes → No genera alerta (evita falsos positivos)
> > > > > > >  - Múltiples zonas simultáneas → Genera alertas independientes
> > > > > >  - Total: 5 tests unitarios
> > > > > >  - Tiempo de ejecución: 23ms
> > > > > >  - Estado: Todos pasando
> > > > > - Por qué funcionó bien: Este era código de lógica pura (recibe datos, hace cálculos, retorna resultado). No dependía de BD ni APIs. Perfecto para tests unitarios. Fue de los primeros que escribimos y nos dio mucha confianza.

> > > > - *Interpretación de Medición del Sensor (Tests Unitarios)*
> > > > > - Descripción: Convierte valor en nanofaradios (nF) del sensor a estado del fruto
> > > > > > - Tests implementados:
> > > > > > > - Valor 45-60 nF → Estado "SANO"
> > > > > > > - Valor 61-75 nF → Estado "MADURO"
> > > > > > > - Valor >75 nF → Estado "ENFERMO"
> > > > > > > - Valor <45 nF (fuera de rango) → Estado "DESCONOCIDO"
> > > > > > > - Valor null/undefined → Maneja error sin crashear
> > > > > >  - Total: 5 tests unitarios
> > > > > >  - iempo de ejecución: 18ms
> > > > > >  - Estado: Todos pasando 
> > > > > - Por qué fue importante: Este código es crítico para el valor principal de la app. Si falla, toda la detección de enfermedades falla. Los tests nos dieron mucha tranquilidad de que estos umbrales estaban correctos y no iban a cambiar accidentalmente.

> > > > - *Gestión de Lotes - CRUD (Tests de Integración)*
> > > > > - Descripción: Operaciones de crear, leer, actualizar, eliminar lotes en Firestore
> > > > > > - Tests implementados:
> > > > > > > - Crear lote con datos válidos → Se guarda correctamente en Firestore
> > > > > > > - Crear lote sin nombre (campo obligatorio) → Rechaza con error claro
> > > > > > > - Leer lotes de un cultivo específico → Retorna solo los lotes de ese cultivo
> > > > > > > - Actualizar hectáreas de un lote → Se actualiza correctamente
> > > > > > > - Eliminar lote → Se elimina de Firestore y no aparece en consultas futuras
> > > > > > > - Eliminar lote que no existe → Maneja error sin crashear
> > > > > >  - Total: 6 tests de integración
> > > > > >  - Tiempo de ejecución: 340ms (lentos porque tocan BD)
> > > > > >  - Estado: 5 pasando, 1 intermitente 
> > > > > - Desafío: El test de "eliminar lote que no existe" a veces fallaba y a veces pasaba (flakey test). El problema era un race condition en cómo estábamos limpiando la BD de prueba entre tests. Lo arreglamos pero nos tomó varias horas debuggear.

> > > - Coverage Sprint 2: ~45%
> > > > - Reflexión: Fue un buen salto. Empezamos a ver el valor de los tests cuando arreglamos un bug y los tests nos aseguraban que no rompimos nada más. Pero todavía teníamos mucho código sin cubrir, especialmente componentes de UI.


> > - *Sprint 3: Refinamiento y Cobertura*
> > > En el sprint final nos enfocamos en subir el coverage y en tests de flujos completos (E2E).
> > > - Lo que hicimos:
> > > > - *Tests de Autenticación (Integración)*
> > > > > - Descripción: Registro y login de usuarios con Firebase Auth
> > > > > > - Tests implementados:
> > > > > > > - Registro con email y contraseña válidos → Crea cuenta exitosamente
> > > > > > > - Registro con email ya existente → Rechaza con error "Email ya registrado"
> > > > > > > - Registro con contraseña débil → Rechaza con error de validación
> > > > > > > - Login con credenciales correctas → Autentica exitosamente
> > > > > > > - Login con contraseña incorrecta → Rechaza con error "Credenciales inválidas"
> > > > > > > - Logout → Cierra sesión correctamente
> > > > > > - Total: 6 tests de integración
> > > > > > - Tiempo de ejecución: 280ms
> > > > > > - Estado: Todos pasando

> > > > - *Filtros de Historial (Unitarios)*
> > > > > - Descripción: Lógica de filtrado de análisis por fecha, estado y lote
> > > > > > - Tests implementados:
> > > > > > > - Filtrar por última semana → Retorna solo análisis de últimos 7 días
> > > > > > > - Filtrar por estado "ENFERMO" → Retorna solo análisis enfermos
> > > > > > > - Filtrar por lote específico → Retorna solo análisis de ese lote
> > > > > > > - Filtros combinados (fecha + estado) → Retorna intersección correcta
> > > > > > > - Filtro sin resultados → Retorna array vacío (no crashea)
> > > > > > - Total: 5 tests unitarios
> > > > > > - Tiempo de ejecución: 31ms
> > > > > > - Estado: Todos pasando

> > > - Coverage Sprint 3: ~78%

> ### 2.4 Configuración de CI/CD
> > - Una de las cosas más útiles que implementamos fue correr los tests automáticamente en GitHub cada vez que alguien hace un Pull Request.
> > > *GitHub Actions Workflow:*
> > > - Configuración (simplificada):
> > > > - Cuando alguien hace un PR
> > > - GitHub corre automáticamente:
> > > > - ESLint (verifica estilo de código)
> > > > - Tests unitarios
> > > > - Tests de integración
> > > > - Genera reporte de coverage
> > > > - Si algo falla → Bloquea el merge del PR
> > > > - Si todo pasa → PR puede ser mergeado

> > > _¿Por qué fue útil:?_ Antes, a veces mergeábamos código que rompía cosas sin darnos cuenta. Con CI, si tu código rompe algún test, no puedes hacer merge. Te obliga a arreglar el problema primero. Esto nos salvó varias veces de introducir bugs a la rama principal.
> > > - _Ejemplo real:_ En una ocasión Luis Alejandro cambió la estructura de un objeto que usaban los análisis. Su código funcionaba, pero rompió como 8 tests que dependían de esa estructura. GitHub Actions lo detectó inmediatamente y bloqueó el PR. Luis tuvo que actualizar los tests también antes de poder hacer merge. Sin CI, ese bug hubiera llegado a main y hubiera afectado a todo el equipo.

> ### 2.5 Métricas y Resultados Finales
> > - *Coverage Progression:*
> > > - <img width="1530" height="311" alt="image" src="https://github.com/user-attachments/assets/fd991833-e566-4635-a021-6992dfdf86aa" />

> > - *Desglose de Coverage por Módulos:*
> > > - <img width="1679" height="401" alt="image" src="https://github.com/user-attachments/assets/fb103819-ecc7-4746-ada4-67bac276d1dd" />

> > - *Tiempo de Ejecución de Tests:*
> > > - Tests unitarios: ~2.3 segundos (todos)
> > > - Tests de integración: ~8.7 segundos (todos)
> > > - Tests E2E: ~1.2 minutos (ambos)
> > > - Total: ~1.5 minutos para suite completa

> > - *Bugs Detectados por Tests Automáticos:*
> > > Durante el desarrollo, los tests automáticos detectaron 12 bugs antes de que llegaran a las pruebas manuales o a los usuarios. Algunos ejemplos:
> > > - _Bug detectado #1: Crash al filtrar con fecha inválida_
> > > > - Test que falló: "Filtros de Historial - Manejo de fecha inválida"
> > > > - Causa: No validábamos que la fecha ingresada fuera válida antes de hacer el query
> > > > - Impacto si no se detecta: App crashea cuando usuario intenta filtrar
> > > > - Arreglado en: 30 minutos

> > > - _Bug detectado #2: Alerta se genera con 29.9% enfermos (debería ser ≥30%) _
> > > > - Test que falló: "Cálculo de Alertas - Umbral exacto"
> > > > - Causa: Error de lógica, usamos > en vez de >=
> > > > - Impacto si no se detecta: Alertas no se generan cuando deberían
> > > > - Arreglado en: 5 minutos

> > > - _Bug detectado #3: Lotes huérfanos al eliminar cultivo_
> > > > - Test que falló: "Gestión de Cultivos - Eliminar cultivo con lotes"
> > > > - Causa: Al eliminar un cultivo, no eliminábamos los lotes asociados
> > > > - Impacto si no se detecta: BD se llena de basura, app muestra lotes de cultivos inexistentes
> > > > - Arreglado en: 45 minutos

> > > Estos tres bugs solos justifican el tiempo invertido en tests automáticos.

> ### 2.6 Desafíos y Limitaciones
> > - *GitHub Actions Stats:*
> > > - Total PRs creados: 47
> > > - PRs con checks pasando: 39 (83%)
> > > - PRs bloqueados por tests fallando: 8 (17%)
> > > - Tiempo promedio de CI: 2.8 minutos
> > > - Tests ejecutados automáticamente: ~400+ veces
> > - Value of CI: Esos 8 PRs bloqueados son 8 potenciales bugs que no llegaron a main. 

> ### 2.7 Desafíos y Limitaciones
> > - *Desafíos que enfrentamos:*
> > > - _Curva de aprendizaje:_ Al principio no sabíamos bien cómo escribir tests. Nuestros primeros tests eran muy básicos o probaban cosas poco útiles. Con el tiempo mejoramos. Hubiera sido útil tener más tiempo al inicio para aprender.
> > > - _Tests lentos:_ Los tests de integración que tocan Firebase son lentos (300-500ms cada uno). Con muchos tests, el tiempo total crece. Optimizamos lo que pudimos pero hay un límite.
> > > - _Mocks complejos:_ Mockear Bluetooth fue complicado. Mockear Firebase también. A veces pasábamos más tiempo configurando el mock que escribiendo el test. Es parte del proceso pero frustra.
> > > - _Tests frágiles:_ Algunos tests (especialmente E2E) a veces fallan de forma aleatoria (flaky tests). Es súper frustrante. Los mejoramos pero nunca logramos 100% estabilidad en E2E.

> > - *Limitaciones reconocidas:*
> > > - _Coverage del 78% no es 100%:_ Hay código sin tests. Principalmente:
> > > > - Componentes de UI muy visuales (difíciles de testear sin screenshots)
> > > > - Código de configuración inicial (setup de Firebase, etc.)
> > > > - Algunos casos edge muy específicos
> > > - _Tests no cubren hardware real:_ Los tests de Bluetooth son mockeados. No probamos la comunicación real con el ESP32. Esto sigue siendo manual.

> ### 2.8 Conclusiones sobre Pruebas Automáticas
> > - *¿Qué aprendimos?*
> > > - Los tests automáticos son una inversión: Al principio te ralentizan (tienes que escribir más código), pero después te aceleran (encuentras bugs rápido, refactorizas con confianza).
> > > - No todo necesita tests automáticos: Hay que ser estratégico. Lógica de negocio crítica: 100% tests. UI básica: tal vez no vale la pena. Es un balance.
> > > - Los mocks son necesarios pero tienen limitaciones: Nos permiten testear sin dependencias externas, pero no testean las dependencias reales. El Bluetooth real puede fallar de formas que el mock no.
> > > - CI/CD es un game changer: Correr tests automáticamente en cada PR fue de las mejores decisiones que tomamos.
> > > - Tests dan confianza: Poder refactorizar o cambiar código sin miedo a romper todo es súper valioso.

> > - *Si volviéramos a empezar:*
> > > - Empezaríamos a escribir tests desde el Sprint 0, no después
> > > - Invertiríamos más en setup de mocks al inicio
> > > - Haríamos TDD (Test Driven Development) para funcionalidades críticas
> > > - Tendríamos un objetivo de coverage mínimo desde el inicio (ej: 70%)
> > > - Haríamos pair programming para escribir tests (aprender juntos

> > - *Estadísticas finales:*
> > > - Total de tests: 58 (35 unitarios + 21 integración + 2 E2E)
> > > - Coverage: 78%
> > > - Tests pasando: 57/58 (98%) - 1 test E2E es flakey
> > > - Bugs detectados por tests: 12+
> > > - Tiempo invertido escribiendo tests: ~80 horas
> > > - Tiempo ahorrado en pruebas manuales: ~120 horas (estimado)

### 3. Pruebas de Usabilidad 
> ### 3.1 Contexto y Protocolo 
> > En el Sprint 2 diseñamos un Protocolo de Pruebas de Usabilidad completo. Ese protocolo lo ejecutamos en el Sprint 3 con usuarios reales: agricultores de cacao de Antioquia.
> > **Recordatorio del protocolo**
> > > - 8-10 participantes (pequeños y medianos productores)
> > > - 6 tareas de usabilidad definidas
> > > - Metodología: Pruebas moderadas presenciales con técnica Think Aloud
> > > - Métricas: Tiempo, tasa de éxito, errores, satisfacción

> ### 3.2 Reclutamiento de Participantes 
> > Reclutar agricultores reales no fue fácil, sin embargo, contamos con el apoyo del Semillero y de los estudiantes de Ingeniería Agronómica, que nos brindaron los contactos necesarios. Aún así, se presentaron dificultades, ya que estas personas están ocupadas con sus cultivos, muchos viven lejos de Medellín, y no todos tienen disposición de participar en algo "tecnológico".
> > **Criterios de selección**
> > > - Productores activos de cacao
> > > - Fincas de 1-10 hectáreas
> > > - Edades variadas (35-60 años)
> > > - Diferentes niveles de experiencia tecnológica
> > > - Mezcla de hombres y mujeres si era posible
> > **Participantes finales**
> > > - <img width="814" height="198" alt="image" src="https://github.com/user-attachments/assets/d74f2d2d-32d8-4630-8c6c-836e04aea274" />
> > > > - Los nombres fueron cambiados por petición de los profesores del Semillero. 

> ### 3.3 Resultados por Tarea
> > **Tarea 1: Registro e Inicio de Sesión**
> > > - _Objetivo:_ Crear cuenta y hacer login por primera vez
> > > - Resultados cuantitativos:
> > > > - Tasa de éxito: 8/8 (100%) 
> > > > - Tiempo promedio: 4 min 12 seg (objetivo: ≤5 min) 
> > > > - Errores promedio: 1.2 por usuario
> > > - Observaciones cualitativas:
> > > > - Lo que funcionó bien:
> > > > > - Todos pudieron completar el registro sin ayuda
> > > > > - El flujo era familiar (similar a WhatsApp/Facebook)
> > > > > - Las validaciones de contraseña eran claras
> > > > - Problemas encontrados:
> > > > > - 3 usuarios (P1, P4, P7) tuvieron problemas recordando su contraseña porque la app pedía mínimo 8 caracteres con mayúscula y número. Están acostumbrados a contraseñas simples.
> > > > > - 2 usuarios (P4, P6) no entendían para qué era el email de verificación. Pensaban que era spam.
> > > - **Acción tomada:** Agregamos una ayuda contextual que explica los requisitos de contraseña ANTES de que el usuario intente crearla.

> > **Tarea 2: Configuración de Perfil y Cultivo**
> > > - _Objetivo:_ Configurar finca y crear primer lote
> > > - Resultados cuantitativos:
> > > > - Tasa de éxito: 7/8 (87.5%) 
> > > > - Tiempo promedio: 5 min 30 seg (objetivo: ≤4 min) 
> > > > - Comprensión terminología: 6/8 entendieron "lote" sin ayuda (75%) 
> > > - Observaciones cualitativas:
> > > > - Lo que funcionó bien:
> > > > > - La captura de ubicación GPS automática funcionó perfecto
> > > > > - Los usuarios apreciaron poder nombrar su finca ("Mi finca", "Finca María", etc.)
> > > > - Problemas encontrados:
> > > > > - 2 usuarios (P1, P4) no entendían la diferencia entre "Finca" y "Lote". Pensaban que era lo mismo.
> > > > > - 1 usuario (P6) no completó la tarea porque se confundió con el campo de "hectáreas" del lote. No sabía exactamente cuántas hectáreas tenía.
> > > - **Acción tomada:** Agregamos un tooltip que explica "Un lote es una división de tu finca. Si tienes todo el cacao junto, crea un solo lote".

> > **Tarea 3: Visualización en Mapa**
> > > - _Objetivo:_ Ver análisis en el mapa interactivo
> > > - Resultados cuantitativos:
> > > > - Tiempo para encontrar: 18 seg promedio (objetivo: ≤30 seg) 
> > > > - Comprensión iconografía: 8/8 (100%) 
> > > > - Uso de gestos táctiles (zoom): 6/8 (75%)
> > > - Observaciones cualitativas:
> > > > - Lo que funcionó bien:
> > > > > - Todos AMARON el mapa. Fue la funcionalidad más elogiada
> > > > > - Los colores (verde/amarillo/rojo) fueron súper intuitivos
> > > > > - Les emocionó ver sus análisis en un mapa real de Antioquia
> > > > - Problemas encontrados:
> > > > > - 2 usuarios (P4, P7) no sabían que podían hacer zoom con dos dedos. Trataban de apretar botones de +/-
> > > > > - El mapa bajo sol directo (sesiones en fincas) era difícil de ver por el brillo
> > > - **Lección clave:** El mapa fue el diferenciador. Los usuarios lo vieron como algo realmente innovador.

> > **Tarea 4: Interpretación de Alerta**
> > > - _Objetivo:_ Comprender una alerta de zona crítica
> > > - Resultados cuantitativos:
> > > > - Comprensión mensaje: 7/8 (87.5%) 
> > > > - Percepción utilidad: 8/8 dijeron "útil" o "muy útil" (100%) 
> > > - Observaciones cualitativas:
> > > > - Lo que funcionó bien:
> > > > > - Entendieron que era una alerta comunitaria (zona amplia, no solo su finca)
> > > > > - No generó pánico, solo información útil
> > > > > - Les gustó la idea de prevención
> > > > - Problemas encontrados:
> > > > > - 3 usuarios preguntaron qué deberían hacer al recibir una alerta. Querían recomendaciones más específicas.
> > > - **Acción tomada:** Agregamos a las alertas una sección de "Acciones recomendadas" con pasos básicos (ej: "Inspecciona tus frutos", "Contacta a tu agrónomo").

> ### 3.4 Métricas Generales y Cuestionarios
> > **System Usability Scale (SUS):**
> > > - Aplicamos el cuestionario SUS estándar de 10 preguntas a cada participante al final de la sesión.
> > > > - Resultados:
> > > > > - Puntaje promedio SUS: 82.5/100
> > > > > - Rango: 72 (más bajo) - 92 (más alto)
> > > > > - Clasificación: Excelente (>80 se considera excelente)
> > > > > > - Esto superó nuestras expectativas. El objetivo era ≥70 y logramos 82.5.
> > > > - Distribución:
> > > > > - 5 participantes: 80-100 (Excelente)
> > > > > - 2 participantes: 70-79 (Bueno)
> > > > > - 1 participante: 68-69 (Aceptable)

> > **Net Promoter Score (NPS):**
> > > - Pregunta: "En una escala del 0 al 10, ¿qué tan probable es que recomiendes CocoApp a otro cacaotero?"
> > > > - Resultados:
> > > > > - Promotores (9-10): 6 participantes (75%)
> > > > > - Pasivos (7-8): 2 participantes (25%)
> > > > > - Detractores (0-6): 0 participantes (0%)
> > > > > > - NPS = 75 (Excelente, >50 es considerado excelente)
> > > > - Por qué recomendarían:
> > > > > - "Es fácil de usar"
> > > > > - "El mapa es muy útil"
> > > > > - "Me ayudaría a no perder cosecha"
> > > > > - "Es gratis" [Nota: Les dijimos que sería de pago, pero con periodo prueba]

> > **Satisfacción por Funcionalidad:**
> > > - Escala 1-5 (1=Muy insatisfecho, 5=Muy satisfecho)
> > > > - <img width="554" height="201" alt="image" src="https://github.com/user-attachments/assets/b0895a81-e8a5-493d-a94a-1cbd83cf3b2a" />


> ### 3.5 Hallazgos Principales
> > **Hallazgos Positivos:**
> > > - _La app es intuitiva para el público objetivo:_ Incluso usuarios con poca experiencia tecnológica pudieron usarla sin ayuda mayor. El 100% completó las tareas críticas.
> > > - _El mapa es el diferenciador clave:_ Todos los participantes mencionaron el mapa como su funcionalidad favorita. Es visual, fácil de entender y aporta valor claro.
> > > - _La propuesta de valor es clara:_ Los agricultores entendieron inmediatamente para qué sirve CocoApp y cómo les ayudaría a prevenir pérdidas.
> > > - _Disposición a pagar:_ 6/8 dijeron que pagarían por la app (cuando les contamos de los planes de suscripción). 

> > **Hallazgos Negativos / Oportunidades de Mejora:**
> > > - _Terminología agrícola varía por región:_ "Lote" no es universal. Algunos dicen "parcela", otros "zona". Deberíamos permitir personalizar términos o usar lenguaje más neutral.
> > > - _Onboarding podría ser más guiado:_ Aunque completaron las tareas, algunos usuarios se sintieron un poco perdidos al inicio. Un tutorial interactivo ayudaría.
> > > - _Falta contexto en las alertas:_ Las alertas informan del problema pero no dan suficiente guía sobre qué hacer. Necesitan ser más accionables.
> > > - _Visibilidad bajo sol:_ En condiciones de campo real (sol directo), la pantalla es difícil de ver. Esto es limitación del hardware pero podríamos usar colores/contrastes más fuertes.
> > > - _Iconos no siempre claros:_ Algunos íconos (filtro, configuración) no eran intuitivos. Texto + ícono es mejor que solo ícono.

> ### 3.6 Cambios Implementados Post-Usabilidad
> > Basados en los hallazgos, implementamos estos cambios antes de la entrega final:
> > > - Cambios de Prioridad Alta (Implementados):
> > > > - Ayuda contextual en contraseñas
> > > > > - Muestra requisitos ANTES de que usuario intente crear contraseña
> > > > > - Redujo frustración en registro
> > > > - Tooltip explicativo para "Lote"
> > > > > - Aparece la primera vez que usuario ve el concepto
> > > > > - Explica en lenguaje sencillo
> > > > - Botón "Filtrar" con texto + ícono
> > > > > - Antes: Solo ícono de embudo
> > > > > - Ahora: "Filtrar" + ícono
> > > > > - Mejoró descubribilidad
> > > > - Acciones recomendadas en alertas
> > > > > - Cada alerta ahora incluye 2-3 pasos sugeridos
> > > > > - Ej: "1. Inspecciona tus cultivos, 2. Contacta a tu agrónomo"

> > > - Cambios de Prioridad Media (No implementados por tiempo):
> > > > - Tutorial interactivo en primer uso
> > > > - Personalización de términos agrícolas
> > > > - Modo "Alto Contraste" para uso bajo sol

> ### 3.7 Análisis y Priorización de Mejoras
> > Después de analizar todos los resultados, creamos una matriz de priorización de mejoras:
> > > - <img width="824" height="275" alt="image" src="https://github.com/user-attachments/assets/dd193132-738f-4f4d-b4d1-3c001efc4727" />


> ### 3.8 Lecciones Aprendidas
> > - **Sobre el proceso:**
> > > - _Reclutar es difícil pero vale la pena:_ Nos tomó 2 semanas conseguir los 8 participantes, pero fueron las 8 personas correctas. Mejor pocos usuarios reales que muchos usuarios fake.
> > > - _Presencial > Remoto para este contexto:_ Inicialmente consideramos hacer las pruebas remotas (por Zoom), pero decidimos hacerlo presencial. Fue la decisión correcta. Ver su lenguaje corporal, poder intervenir cuando se atascaban, estar en su ambiente... eso no se logra remoto.
> > > - _Preparación es clave:_ Tuvimos que preparar TODO (celulares, sensores, permisos, cuestionarios, refrigerios). Una sesión de 1 hora requiere 2 horas de preparación.
> > > - _Los usuarios son generosos:_ Los agricultores fueron super pacientes y constructivos. Nadie fue grosero ni negativo. Apreciaron que los involucráramos en el proceso.

> > - **Sobre los hallazgos:**
> > > - _Lo obvio no es obvio:_ Cosas que para nosotros eran evidentes (íconos, flujos, términos) no lo eran para ellos. Hay que validar TODO.
> > > - _El valor está donde no esperabas:_ Pensamos que el sensor sería lo más valorado. Resultó que el mapa fue lo más valorado. El mercado decide, no nosotros.
> > > - _Problemas pequeños impactan mucho:_ Un tooltip mal explicado puede confundir a la mitad de los usuarios. Los detalles importan.
> > > - _Los usuarios perdonan bugs, no confusión:_ Tuvimos algunos bugs durante las sesiones. Los usuarios dijeron "ah ok, es un prototipo". Pero cuando algo era confuso o no entendían para qué servía, ahí sí se frustraban.

> ### 3.9 Conclusiones sobre Pruebas de Usabilidad
> > - **Métricas finales:**
> > > - Participantes: 8 agricultores reales 
> > > - Tareas completadas exitosamente: 94% promedio
> > > - SUS Score: 82.5/100 (Excelente)
> > > - NPS: 75 (Excelente)
> > > - Problemas críticos encontrados: 0
> > > - Problemas menores encontrados: 8 (5 resueltos, 3 en backlog)
> > > - Tiempo invertido: ~50 horas (reclutamiento + ejecución + análisis)

> > _Impacto en el producto:_ Las pruebas de usabilidad validaron que CocoApp es usable por el público objetivo y tiene propuesta de valor clara. Los cambios implementados post-usabilidad mejoraron la experiencia significativamente.

> > - **Si volviéramos a empezar:**
> > > - Haríamos pruebas de usabilidad más temprano (no solo al final)
> > > - Involucraríamos a usuarios en el diseño, no solo en la validación
> > > - Haríamos pruebas iterativas (3-4 usuarios, mejoras, otros 3-4 usuarios)
> > > - Grabaríamos en video, no solo audio (para analizar mejor después)

> > Las pruebas de usabilidad fueron probablemente la actividad más valiosa de todo el proyecto en términos de validación y aprendizaje.

### 4. Producto Software 
> ### 4.1 Visión General
> > Problema inicial:
> > > - En Antioquia, las enfermedades del cacao causan pérdidas del 30-40%. Los métodos tradicionales de detección son tardíos e imprecisos.
> > > - Solución: CocoApp - Sistema que combina sensores capacitivos con app móvil para:
> > > > - Detectar enfermedades tempranamente
> > > > - Visualizar zonas afectadas en mapa comunitario
> > > > - Generar alertas cuando zona supera umbrales
> > > > - Permitir decisiones informadas

> ### 4.2 Alcance Final Implementado
> > Funcionalidades Completadas:
> > > - Módulo de Usuario
> > > > - Registro con email y contraseña
> > > > - Login y cierre de sesión
> > > > - Recuperación de contraseña
> > > > - Gestión de perfil

> > > - Módulo de Mapa
> > > > - Visualización OpenStreetMap
> > > > - Puntos con colores por estado
> > > > - Popups informativos
> > > > - Zoom y navegación

> > > - Módulo de Alertas
> > > > - Cálculo automático de umbrales
> > > > - Generación de alertas (>30% enfermos)
> > > > - Notificaciones push
> > > > - Acciones recomendadas

> ### 4.3 Arquitectura Técnica
> > Stack Tecnológico:
> > > - Frontend:
> > > > - React Native 0.72
> > > > - React Navigation 6
> > > > - React Native Maps
> > > > - React Native Bluetooth
> > > > - Context API

> > > - Backend:
> > > > - Firebase Authentication
> > > > - Firestore Database
> > > > - Firebase Cloud Messaging
> > > > - Firebase Storage
> > > > - Cloud Functions

> ### 4.4 Evolución del Desarrollo
> > > - Sprint 0: Planificación completa sin código
> > > - Sprint 1 (Coverage 15%):
> > > > - Setup React Native
> > > > - Firebase configurado
> > > > - Registro básico de análisis
> > > > - Geolocalización
> > > > - MVP muy básico
> > > - Sprint 2 (Coverage 45%):
> > > > - Mapa interactivo
> > > > - Sistema de alertas
> > > > - Gestión lotes
> > > > - Funcionalidades core completadas
> > > - Sprint 3 (Coverage 78%):
> > > > - Autenticación completa
> > > > - Notificaciones push
> > > > - Historial con filtros
> > > > - Mejoras post-usabilidad
> > > > - Producto completo y pulido

> ### 4.5 Desafíos Técnicos Superados
> > Desafío #1: Rendimiento del Mapa
> > > - Problema: Con 100+ puntos, el mapa se laggeaba.
> > > - Solución:
> > > > - Clustering de puntos cercanos
> > > > - Carga lazy (solo visibles)
> > > > - Iconos más livianos
> > > > - Límite 200 puntos simultáneos

> > Desafío #2: Cálculo de Alertas
> > > - Problema: Calcular umbrales en el cliente era lento y consumía batería.
> > > - Solución: 
> > > > - Firebase Cloud Functions (serverless)
> > > > - Se ejecutan al crear análisis
> > > > - Precalculan alertas
> > > > - App solo lee alertas ya calculadas

> ### 4.6 Decisiones Técnicas Clave
> > - React Native vs Native: 
> > > - Elegimos React Native para código compartido. Trade-off: Bluetooth más complejo, pero beneficio de un codebase.

> > - Firebase vs Backend Custom:
> > > - Elegimos Firebase para no mantener servidores. Trade-off: Menos control, pero menos trabajo.

> > - OpenStreetMap vs Google Maps: 
> > > - Elegimos OpenStreetMap (gratis). Trade-off: Menos features, pero suficiente.

> ### 4.7 Lo Que Logramos
> > - Producto funcional end-to-end
> > - Agricultores pueden registrar análisis
> > - Pueden usar sensor capacitivo
> > - Pueden ver mapa comunitario
> > - Reciben alertas de riesgo
> > - Tienen historial completo

> ### 4.8 Lo Que NO Logramos (revisar nota)
> > - Exportación de Reportes PDF: No implementada por tiempo.
> > - Modo Offline Completo: Solo básico (muestra cache).
> > > > - NOTA: De lo que comprometimos desde el inicio del curso, el 100% fue correctamente implementado, lo que ponemos aquí son funcionalidades que nos hubieran gustado implementar, más no las que prometimos. 

> ### 4.9 Bugs Conocidos (No Críticos)
> > - Bug #1: Popup del mapa a veces no cierra al primer tap.
> > > - Severidad: Baja | Workaround: Tocar botón X
> > - Bug #2: Notificación push a veces llega duplicada.
> > > - Severidad: Baja | Causa: Race condition en Cloud Functions

> ### 4.10 Producto Software 
> > Adjuntamos imágenes del producto funcionando:
> > > - <img width="488" height="411" alt="image" src="https://github.com/user-attachments/assets/af8f6bd9-c535-4049-8be8-1f7691bc6cfa" />
> > > - <img width="396" height="322" alt="image" src="https://github.com/user-attachments/assets/e961db68-4d14-4c68-8425-a98dbcbcf868" />
> > > - <img width="1304" height="518" alt="image" src="https://github.com/user-attachments/assets/309d2883-5ad4-4dbf-9c38-c0e457980290" />
> > > - <img width="1272" height="164" alt="image" src="https://github.com/user-attachments/assets/97a8e6be-550d-428f-afad-67a9802dcc7e" />
> > > - <img width="1237" height="543" alt="image" src="https://github.com/user-attachments/assets/4e55c173-95e9-46bf-98cb-bab85139a83f" />
> > > - <img width="221" height="478" alt="image" src="https://github.com/user-attachments/assets/45daf6cc-6b09-463c-b0bf-04c2a1e17c42" />
> > > - <img width="1296" height="511" alt="image" src="https://github.com/user-attachments/assets/533b88dd-ce48-4a3f-94d6-70492eb9720c" />
> > > - <img width="502" height="508" alt="image" src="https://github.com/user-attachments/assets/58867464-233b-4234-979f-bca87f73d9e1" />
> > > - <img width="467" height="540" alt="image" src="https://github.com/user-attachments/assets/d9fda08d-3cae-4b96-8c26-7d499093d75b" />


> ### 4.11 Conclusiones 
> > **¿Resolvimos el problema?**
> > > - SI. Construimos una herramienta que es capaz ayudar a reducir pérdidas. Todo lo que comprometimos es completamente funcional y tiene un impacto real en la sociedad. 

> > **¿Valió la pena?**
> > > - Absolutamente. Aprendimos:
> > > > - Desarrollo de software real
> > > > - Trabajo en equipo ágil
> > > > - Integración hardware/software
> > > > - Pruebas (manuales, automáticas, usabilidad)
> > > > - Relación con usuarios reales
> > > > - Gestión y priorización
> > > > - Y construimos algo tangible que funciona y tiene potencial de impacto social y económico.
> > > > > - Si CocoApp ayuda aunque sea a 10 agricultores a perder menos cosecha, ya valió la pena.
 

