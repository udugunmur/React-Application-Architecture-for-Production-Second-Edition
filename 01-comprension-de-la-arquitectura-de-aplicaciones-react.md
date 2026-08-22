# Parte 1: Fundamentos de Arquitectura en React

## Capítulo 1: Comprensión de la Arquitectura de Aplicaciones React

### Sección: Introducción

**React** es la biblioteca de JavaScript más popular del mundo para crear interfaces de usuario. El mercado laboral está repleto de oportunidades basadas en React.

React se ha vuelto tan popular por múltiples razones: su reducida API, su enorme ecosistema de componentes prediseñados y su flexibilidad. Sin embargo, para el desarrollador moderno, esa flexibilidad también puede ser un arma de doble filo. Esto se debe a que React no proporciona una opinión estricta sobre cómo estructurar su aplicación, por lo que cada equipo debe resolverlo por su cuenta. Eso genera inconsistencia entre proyectos, decisiones arquitectónicas tomadas bajo la presión de los plazos de entrega sin comprender plenamente las compensaciones (*trade-offs*), y bases de código que se vuelven cada vez más difíciles de mantener a medida que crecen.

Esto significa que cada equipo se enfrenta a preguntas importantes: ¿Cómo estructura su aplicación? ¿Cómo fluye el estado a través de ella? ¿Cómo maneja el enrutamiento, los estilos de los componentes y cada una de las demás decisiones arquitectónicas que debe tomar un desarrollador? React no proporciona una respuesta definitiva.

Sin embargo, las buenas decisiones arquitectónicas marcan la diferencia entre construir una aplicación mantenible o crear un desastre de código espagueti difícil de depurar.

Este libro tiene como objetivo brindarle esa claridad que falta: cómo diseñar la arquitectura de una aplicación React para que sea escalable, mantenible y pueda crecer junto a usted y su equipo.

En este capítulo, cubriremos lo siguiente:

- Analizar los beneficios de contar con una buena arquitectura de aplicación.
- Explorar los desafíos arquitectónicos de las aplicaciones React.
- Comprender las decisiones arquitectónicas a las que nos enfrentamos al crear aplicaciones React.
- Planificar la aplicación que construiremos a lo largo de este libro.

Al final de este capítulo, comprenderá cómo abordar las aplicaciones React desde una perspectiva arquitectónica y tomar decisiones informadas que preparen sus proyectos para el éxito a largo plazo.

---

> [!NOTE]
> **Su compra incluye una copia gratuita en PDF + extras exclusivos**
> 
> Su compra incluye una copia en PDF sin DRM de este libro, el paquete de código y extras exclusivos adicionales. Consulte la sección de beneficios gratuitos con su libro en el Prefacio para desbloquearlos al instante y maximizar su aprendizaje.

---

### Sección 1: Por qué importa la arquitectura

Toda aplicación tiene una arquitectura, incluso aquellas en las que nadie pensó en ella. Es posible que abra un proyecto de React y encuentre 47 componentes en una única carpeta `components/`, llamadas a la API dispersas en archivos aleatorios y el estado gestionado de tres formas diferentes según quién escribió el código.

Eso es arquitectura; simplemente no fue una deliberada. La pregunta no es si su aplicación tiene arquitectura, sino si esa arquitectura fue elegida deliberadamente o surgió por accidente.

Cuando hablamos de arquitectura, nos referimos a las decisiones de alto nivel que dan forma al funcionamiento de su aplicación. ¿Cómo está organizado el código? ¿Cómo se comunican las diferentes partes? ¿Qué patrones sigue el equipo? Estas decisiones son difíciles de cambiar más adelante porque afectan a todo lo que se construye sobre ellas.

En este capítulo, exploraremos por qué la arquitectura importa en primer lugar, examinaremos los desafíos arquitectónicos específicos que presenta React, analizaremos los patrones que funcionan y los que no, y luego planificaremos la aplicación real que construiremos durante el resto del libro.

#### La arquitectura como base

Cuando se construye un edificio, se empieza por los cimientos. No se empieza por las paredes para descubrir los cimientos más tarde. El software funciona de la misma manera, pero las consecuencias no son tan inmediatas. Puede comenzar a crear funciones sin pensar en la arquitectura y las cosas funcionarán bien por un tiempo. Los problemas aparecen más tarde, cuando necesita cambiar algo.

Una base arquitectónica sólida hace que su aplicación sea resistente al cambio. Y el cambio es la única constante en el software. Los requisitos cambian. Se agregan nuevas funciones. Los miembros del equipo van y vienen. Aparecen nuevas tecnologías. Las prioridades comerciales cambian de rumbo. Una aplicación construida sobre una base sólida puede adaptarse a estos cambios. Una construida sobre una base inestable requiere soluciones alternativas cada vez más costosas hasta que, finalmente, la única opción es la más costosa de todas: una reescritura total.

#### Coordinación y velocidad

Una buena arquitectura facilita el trabajo en equipo. Cuando los componentes tienen límites y responsabilidades claras, los desarrolladores pueden trabajar en diferentes partes de la aplicación sin interferir entre sí. Puede dividir el trabajo entre los miembros del equipo de manera más efectiva. Puede hacer mejores estimaciones porque comprende el alcance de los cambios.

Esto importa aún más a medida que los equipos crecen. Un desarrollador en solitario puede mantener en su cabeza toda una aplicación mal estructurada, pero eso no escala. Cuando se une un segundo desarrollador, necesita comprender los patrones. Cuando se une un tercero, necesita que esos patrones sean consistentes. Para cuando tiene cinco desarrolladores, una arquitectura inconsistente crea una fricción constante.

Una mala arquitectura también afecta al desarrollo asistido por IA. Cuando utiliza herramientas como GitHub Copilot o Claude, estas predicen no solo en función de sus datos de entrenamiento, sino también de los patrones de su base de código. Una arquitectura consistente significa sugerencias consistentes. Una arquitectura inconsistente significa que la IA no puede determinar qué patrón seguir y pasará más tiempo corrigiendo sus sugerencias que el que ahorra usándola.

#### Velocidad a través de la claridad

De forma contraria a la intuición, dedicar tiempo a la arquitectura desde el principio en realidad aumenta la velocidad de desarrollo. Cuando se toman las decisiones arquitectónicas, los desarrolladores pueden centrarse en resolver problemas de negocio en lugar de debatir enfoques técnicos para cada característica. Las nuevas funciones encajan en los patrones existentes. Los nuevos desarrolladores pueden volverse productivos rápidamente porque la estructura es clara.

La alternativa es lo que podríamos llamar "fatiga de decisión arquitectónica". Cada nueva característica requiere decidir cómo debe funcionar, dónde debe ubicarse y cómo debe comunicarse con otras partes de la aplicación. Estas microdecisiones se acumulan. Crean inconsistencia. Lo ralentizan todo.

Esto es particularmente importante cuando se trabaja con LLMs para la generación de código. Si le pide a una IA que agregue una función a una aplicación bien estructurada, puede seguir los patrones existentes. Si le pide que agregue una función a una base de código inconsistente, tiene que adivinar qué patrón seguir, y esas suposiciones suelen ser erróneas.

#### Economía de una buena arquitectura

Los proyectos de software cuestan dinero. La mayor parte de ese costo son las personas: su tiempo, su esfuerzo, su atención. Una buena arquitectura reduce los costos al hacer que esas personas sean más efectivas. Reduce el tiempo dedicado a la depuración. Reduce el tiempo dedicado a buscar dónde están las cosas. Reduce el tiempo dedicado a eludir las limitaciones arquitectónicas.

Una arquitectura deficiente tiene un costo acumulativo. Cada nueva característica toma más tiempo porque tiene que sortear los problemas existentes. Cada error es más difícil de corregir porque los límites entre componentes no están claros. Con el tiempo, se llega a un punto en el que agregar nuevas funciones es prohibitivamente costoso y se hace necesaria una reescritura. Las reescrituras son caras y arriesgadas.

Una buena arquitectura también le ayuda a tomar mejores decisiones comerciales. Cuando comprende la estructura de su aplicación, puede estimar los costos con mayor precisión. Puede decidir qué funciones crear y cuáles posponer para más adelante.

#### Arquitectura y calidad del producto

Cuando los desarrolladores pasan menos tiempo lidiando contra la arquitectura, tienen más tiempo para concentrarse en las necesidades de los usuarios. Pueden dedicar tiempo al refinamiento. Pueden pensar en casos límite. Pueden mejorar el manejo de errores. Pueden hacer que la aplicación sea más accesible.

Una arquitectura deficiente crea un círculo vicioso. Los desarrolladores pasan tiempo solucionando problemas arquitectónicos. Las funciones se entregan con asperezas. Los usuarios encuentran errores. Los desarrolladores dedican más tiempo a correcciones de emergencia. Nunca hay tiempo para mejorar la arquitectura porque siempre hay algo urgente.

Una buena arquitectura crea un círculo virtuoso de mejora de la calidad. Los desarrolladores dedican tiempo a crear funciones. Las funciones se entregan con mayor calidad. Los usuarios están más contentos. Reaparecen menos errores. El equipo tiene tiempo para mantener la arquitectura saludable.

El objetivo de cualquier software es resolver problemas reales para personas reales. Todo lo demás está al servicio de ese objetivo. La arquitectura importa porque determina si puede concentrarse en ese objetivo o perderse en la deuda técnica.

---

### Sección 2: El desafío de la arquitectura en React

React es una excelente herramienta para crear interfaces de usuario, pero intencionalmente no resuelve ciertos problemas. Comprender lo que React hace y lo que no hace nos ayuda a entender las decisiones arquitectónicas que debemos tomar.

La flexibilidad de React es a la vez una bendición y una maldición. Es una bendición porque la biblioteca no le obliga a adoptar patrones que no se ajustan a su problema. Es una maldición porque usted es responsable de cada decisión. Esto ha impulsado la popularidad de React, creando un rico ecosistema de bibliotecas y herramientas que pueden considerarse decisiones prediseñadas. Sin embargo, esto crea un nuevo problema: la sobrecarga de opciones.

Echemos un vistazo al panorama. El ecosistema de React es enorme. Tómese un momento para examinar la ruta de aprendizaje de roadmap.sh:

> **Figura 1.1** – *React developer roadmap by roadmap.sh*

Este diagrama muestra solo una fracción de lo que está disponible. Cada cuadro representa un punto de decisión. Cada decisión tiene múltiples opciones. Cada opción tiene sus compensaciones (*trade-offs*).

Estas son las preguntas a las que se enfrenta todo equipo de desarrollo al iniciar un nuevo proyecto de React:

#### ¿Cómo estructuramos el proyecto?

React no tiene una opinión sobre la estructura de archivos. Podría:

- Poner todo en un solo archivo (aunque no debería).
- Tener una carpeta plana de componentes.
- Organizar por rol técnico (todos los componentes en una carpeta, todos los hooks en otra).
- Organizar por funcionalidad (*feature*).
- Organizar por concepto de dominio.

Dan Abramov, en su momento uno de los miembros clave del equipo de React, dijo célebremente: *"Mueva los archivos hasta que se sienta bien"*. Esto es útil, pero para algunos puede resultar frustrante. Es útil porque reconoce que diferentes aplicaciones tienen diferentes necesidades. Una red social y un editor de texto no necesariamente deberían organizarse de la misma manera. Es frustrante porque no le proporciona un punto de partida.

La estructura importa más de lo que podría pensar. Una buena estructura facilita la localización de las cosas. Una mala estructura significa que gasta energía cognitiva simplemente navegando por la base de código. Cuando entrena un LLM en su base de código o utiliza herramientas de programación en pareja con IA, la estructura se convierte en parte de la ventana de contexto. Una estructura clara ayuda a la IA a comprender su aplicación.

#### ¿Cómo renderizamos nuestra aplicación?

El término "renderizado" en sí mismo tiene múltiples significados en React, lo que genera confusión. Cuando hablamos de estrategia de renderizado en React, nos referimos a: ¿dónde y cuándo se ejecuta nuestro código para determinar cómo debería verse la interfaz de usuario?

- **Client-Side Rendering (CSR)**: La opción más simple es el renderizado en el lado del cliente; todo su código React se ejecuta en el navegador. El servidor envía un archivo HTML mínimo, JavaScript se descarga y ejecuta, y React construye la interfaz de usuario. Esto es perfecto para aplicaciones detrás de autenticación o para herramientas internas.
- **Server-Side Rendering (SSR)**: Pero, ¿qué pasa si desea que sea lo más fácil posible para los motores de búsqueda rastrear su aplicación? Entonces podría necesitar renderizado en el lado del servidor: su código React se ejecuta en el servidor para generar HTML, que se envía al navegador. El navegador lo muestra inmediatamente (bueno para el rendimiento percibido), luego descarga el JavaScript e "hidrata" la página para hacerla interactiva.
- **Static Site Generation (SSG)**: O tal vez su contenido no cambia con frecuencia, por lo que puede usar la generación de sitios estáticos, pre-renderizar HTML en tiempo de compilación y servirlo desde una CDN.

O quizás necesite las tres estrategias para diferentes partes de su aplicación. React y sus diversos frameworks admiten todas ellas, pero debe decidir cuál usar y dónde.

Los **React Server Components (RSC)** añaden otra dimensión a esta cuestión. Algunos componentes pueden ejecutarse únicamente en el servidor, sin enviar nunca su código al cliente. Esto a veces puede ayudar a reducir el tamaño del bundle, pero crea nuevas reglas sobre lo que esos componentes pueden y no pueden hacer, y puede enviar más datos en el HTML de lo que se ahorra en el bundle.

#### ¿Cómo gestionamos el estado?

React proporciona `useState` y `useReducer` para el estado local, y la **Context API** para compartir estado entre componentes. Para muchas aplicaciones, esto es suficiente. Para muchas otras, no lo es.

El desafío radica en que el "estado" no es una sola cosa. Existe:
- **Estado de UI local** (¿está abierto este menú desplegable?).
- **Estado de formularios** (¿qué ha escrito el usuario?).
- **Estado global de la aplicación** (¿quién es el usuario actual?).
- **Estado del servidor** (¿qué datos obtuvimos de la API?).
- **Estado de la URL** (¿en qué página estamos, cuáles son los parámetros de búsqueda?).

Cada uno de estos tiene características y requisitos diferentes. El estado local de la UI suele ser simple. El estado del servidor es complejo porque implica almacenamiento en caché, invalidación, actualizaciones en segundo plano y manejo de errores. Tratar todo el estado por igual genera problemas.

El ecosistema ofrece muchas soluciones: **Redux**, **MobX**, **Zustand**, **Jotai**, **Recoil**, **XState**, entre otros. Luego existen herramientas especializadas para el estado del servidor como **TanStack Query** (React Query) y **SWR**. Cada una tiene diferentes filosofías y compensaciones.

#### ¿Cómo aplicamos estilos a los componentes?

Algunos desarrolladores prefieren archivos CSS tradicionales. Otros prefieren **CSS Modules** para el aislamiento de alcance (*scoping*). Otros prefieren CSS basado en utilidades como **Tailwind**. Otros prefieren soluciones **CSS-in-JS**, y más.

La elección afecta más que solo la preferencia del desarrollador. Afecta al rendimiento (tiempo de compilación vs. tiempo de ejecución), a cómo piensa sobre la reutilización de componentes, a la facilidad con la que puede mantener un diseño consistente y al tamaño de su paquete final (*bundle size*).

#### ¿Cómo manejamos la obtención de datos (*data fetching*)?

React no incluye obtención de datos integrada. En su lugar, tiene varias opciones:

- Podría usar la API `fetch` del navegador directamente.
- Podría usar una biblioteca como **Axios** ([https://axios-http.com/](https://axios-http.com/)).
- Podría usar una herramienta especializada como **TanStack Query** ([https://tanstack.com/query/latest](https://tanstack.com/query/latest)) que maneja el almacenamiento en caché y las actualizaciones en segundo plano.
- Podría utilizar las capacidades de obtención de datos de un meta-framework como **Next.js** ([https://nextjs.org/](https://nextjs.org/)).

El lugar donde se realiza la obtención de datos también importa. ¿En el componente? ¿En un custom hook? ¿En una capa de datos separada? ¿En el servidor? Cada enfoque tiene implicaciones sobre cómo prueba su código y cómo maneja los estados de carga y de error.

#### ¿Cómo manejamos la autenticación?

La autenticación se cruza con varias otras decisiones. ¿Está utilizando autenticación basada en tokens (donde los tokens se almacenan en `localStorage` o `sessionStorage`)? ¿O autenticación basada en cookies (donde las cookies `httpOnly` se incluyen automáticamente con las solicitudes)? La autenticación basada en cookies es más segura pero requiere el manejo de sesiones en el servidor. La autenticación basada en tokens es más simple pero vulnerable a ataques XSS si no se maneja con cuidado.

¿Cómo protege las rutas? ¿Cómo maneja los errores de autenticación? ¿Cómo maneja la renovación de tokens?

Estos patrones deben ser consistentes en toda su aplicación.

#### ¿Cómo probamos una aplicación React?

Las aplicaciones React se pueden probar en múltiples niveles: pruebas para funciones individuales, pruebas para componentes, pruebas de extremo a extremo (*end-to-end*) para flujos de usuario completos y pruebas de regresión para cambios en la interfaz de usuario.

Pero el tiempo no es un recurso infinito. ¿Qué pruebas le brindan la mayor confianza con la menor carga de mantenimiento? ¿Prueba los detalles de implementación o el comportamiento del usuario? ¿Cómo prueba los componentes que obtienen datos? ¿Cómo prueba los flujos autenticados?

La estrategia de pruebas afecta su arquitectura porque diferentes patrones arquitectónicos son más fáciles o más difíciles de probar.

#### La meta-decisión

Subyacente a todas estas decisiones hay una meta-decisión: ¿utiliza un meta-framework como **Next.js**, **React Router** o **TanStack Start**? Estos frameworks toman algunas de las decisiones anteriores por usted, pero también lo encierran en sus propios patrones. Eso no es necesariamente malo. Las restricciones pueden liberarlo para pensar menos en la arquitectura y más en la aplicación en sí. Pero es una elección que afecta a todo lo demás.

---

### Sección 3: Pensar en decisiones arquitectónicas

No todas las decisiones arquitectónicas son iguales. Algunas son claramente erróneas en casi cualquier contexto. Algunas son claramente correctas. La mayoría se sitúa en un punto intermedio, donde la respuesta correcta depende de su situación específica. Veamos algunos ejemplos.

#### Patrones que usualmente no funcionan

Algunos patrones arquitectónicos parecen razonables al principio, pero causan problemas a medida que las aplicaciones crecen. Estos son algunos de los más comunes en bases de código React y la razón por la que fracasan:

- **Todo en un solo lugar (*Everything in One Place*)**: Colocar todos sus componentes en una sola carpeta plana funciona bien cuando tiene 10 componentes. Con 50 componentes, encontrar cualquier cosa se convierte en una tarea pesada. Con 100 componentes, es un desastre. Lo mismo ocurre con colocar toda la aplicación en un solo archivo. El hecho de que pueda hacer algo no significa que deba hacerlo. ¿Por qué no funciona? Porque los humanos somos malos manejando listas largas e indiferenciadas. Necesitamos estructura para dar sentido a las cosas. El sistema de archivos es parte de la documentación de su aplicación; debe comunicar estructura, no ocultarla.
- **Un componente gigante (*One Big Component*)**: Un componente que hace de todo parece eficiente al principio. Tiene toda la lógica en un solo lugar. Pero estos componentes se vuelven inmantenibles. Son difíciles de probar porque tiene que configurar todo el entorno que rodea al componente. Son difíciles de reutilizar porque están acoplados a demasiadas cosas. Son difíciles de razonar porque tiene que retener demasiado en la cabeza a la vez.
- **Componentes grandes frente a la IA**: Cuando usa IA para modificar código, los componentes grandes crean problemas. El componente puede llenar gran parte de la ventana de contexto de la IA, o la IA puede sugerir cambios que no toman en cuenta las interacciones sutiles en el componente.
- **Todo global (*Everything Global*)**: Poner todo su estado en un almacén global parece simplificar las cosas. ¡Todo en un solo lugar! Pero esto en realidad complica todo. Cuando cualquier componente puede modificar cualquier estado, comprender el flujo de datos se vuelve imposible. No puede mirar un componente y entender de qué estado depende. Los cambios se vuelven riesgosos porque no sabe qué más podría romperse. El estado global tiene su lugar, pero la mayor parte del estado debe ser local. Mantenga el estado lo más cerca posible de donde se utiliza y elévelo solo cuando necesite compartirlo.
- **Herramienta equivocada para el problema correcto (*Wrong Tool, Right Problem*)**: El ecosistema de React tiene herramientas especializadas para problemas especializados. Usar un administrador de estado global genérico para manejar datos del servidor (datos obtenidos de una API) significa reimplementar almacenamiento en caché, revalidación, actualizaciones optimistas y sincronización en segundo plano. Estos son problemas complejos. Herramientas como TanStack Query los resuelven y están probadas a escala. Ignorar herramientas especializadas para evitar agregar dependencias parece pragmático, pero termina con más código, más errores y una mayor carga de mantenimiento. Una dependencia cuidadosamente elegida es la solución, no el problema.
- **Ignorar la seguridad**: No desinfectar la entrada del usuario no es una decisión arquitectónica; es un error. Si su aplicación muestra contenido generado por el usuario (y construiremos una que lo hace), debe sanitizarlo. De lo contrario, será vulnerable a ataques donde usuarios malintencionados inyecten scripts que se ejecuten en los navegadores de otros usuarios. Esto es especialmente importante si usa Markdown o texto enriquecido.
- **Ignorar la infraestructura de rendimiento**: Servir su aplicación desde un solo servidor en una única ubicación geográfica significa que los usuarios alejados de ese servidor experimentarán tiempos de carga lentos. Este es un problema resuelto: las redes de distribución de contenido (**CDN**) distribuyen su aplicación a nivel global. Los usuarios son atendidos desde la ubicación perimetral (*edge location*) más cercana a ellos. Esto es un requisito fundamental para las aplicaciones web modernas.

#### Patrones que usualmente funcionan

Por otro lado, ciertos patrones han demostrado su eficacia en equipos y bases de código de todos los tamaños. No son reglas absolutas; son decisiones que tienden a ser beneficiosas a menos que tenga una buena razón para desviarse:

- **Estructura basada en funcionalidades (*Feature-Based Structure*)**: Organizar el código por funcionalidad en lugar de por rol técnico escala mejor. En lugar de una carpeta para todos los componentes, una carpeta para todos los hooks y una carpeta para todas las llamadas a la API, tiene una carpeta para la autenticación de usuarios, una carpeta para la funcionalidad de ideas, una carpeta para las reseñas. Cada carpeta contiene todo lo relacionado con esa funcionalidad, y los equipos pueden trabajar dentro de funciones separadas con menos conflictos de fusión (*merge conflicts*). ¿Por qué funciona? Porque las características son la forma en que pensamos sobre las aplicaciones. Cuando necesita modificar cómo funcionan las ideas, va a la carpeta de ideas; todo lo que necesita está ubicado allí. Cuando se une un nuevo desarrollador, puede comprender la aplicación entendiendo sus funcionalidades. Esto también ayuda con el desarrollo asistido por IA: cuando un LLM le ayuda a modificar una función, todo el contexto relevante está en un solo lugar, facilitando que comprenda el alcance completo de aquello con lo que está trabajando.
- **Estado coubicado (*Co-located State*)**: Mantener el estado lo más local posible. Si solo un componente lo necesita, use `useState` en ese componente. Si varios componentes cercanos lo necesitan, elévelo a su padre común. Solo coloque el estado en un almacén global si realmente necesita ser global (autenticación de usuario, preferencias de tema, etc.). Esto mantiene claro el alcance del estado. Cuando mira un componente, puede ver de qué estado depende. Los cambios son menos arriesgados porque el impacto está localizado.
- **Especialización adecuada**: Utilice herramientas especializadas para problemas especializados. Use TanStack Query para el estado del servidor. Use React Hook Form para formularios complejos. Use Zod para la validación. Estas herramientas existen porque resuelven bien problemas difíciles. Su código específico de la aplicación debe centrarse en los problemas específicos de la aplicación, no en reimplementar soluciones genéricas.
- **Defensa en capas**: La seguridad no es una sola decisión; es una serie de decisiones. Use cookies `httpOnly` para los tokens de autenticación para que JavaScript no pueda acceder a ellos. Valide la entrada tanto en el cliente como en el servidor. Sanitice el contenido generado por el usuario antes de renderizarlo. Use TypeScript para detectar errores de tipos en tiempo de compilación. Use ESLint para detectar errores comunes. Cada capa detecta cosas que las demás pasan por alto.
- **Componentes pequeños y enfocados**: Los componentes deben hacer una sola cosa. Si un componente se está haciendo grande, esa es una señal para dividirlo. Los componentes pequeños son más fáciles de entender, probar, modificar y reutilizar. También son más fáciles de procesar para la IA, ya que encajan más fácilmente en las ventanas de contexto y su comportamiento es más claro.
- **Herramientas y análisis**: Utilice herramientas para imponer coherencia, como ESLint para la calidad del código, Prettier para el formateo y TypeScript para la seguridad de tipos. Estas herramientas detectan errores antes de que se ejecute el código. Reducen la carga cognitiva porque no tiene que recordar reglas. Crean coherencia en todo el equipo porque las herramientas la imponen. Esto es particularmente valioso cuando se utilizan herramientas de generación de código por IA: cuando las sugerencias de la IA se formatean y comprueban automáticamente mediante tipos, los problemas se detectan de inmediato.

Estos patrones y antipatrones nos brindan un menú de posibilidades arquitectónicas. Pero los patrones en abstracto solo llegan hasta cierto punto. Para ver cómo se desarrollan estas ideas en la práctica, necesitamos una aplicación real con requisitos reales. Eso es lo que planificaremos a continuación.

---

### Sección 4: Planificación de nuestra aplicación

Las discusiones abstractas sobre arquitectura son útiles, pero las decisiones arquitectónicas ocurren en el contexto de aplicaciones reales con requisitos reales. Por lo tanto, vamos a construir una.

A lo largo de este libro, construiremos una **Plataforma Comunitaria de Ideas de IA** (*AI Ideas Community Platform*). Se trata de una aplicación social donde los usuarios pueden compartir ideas de aplicaciones de IA, explorar ideas de otros y escribir reseñas. Piense en ella como un centro comunitario para personas que desean compartir lo que están creando o pensando en crear en el espacio de la IA.

¿Por qué esta aplicación? Porque aborda la mayoría de las decisiones arquitectónicas que hemos estado discutiendo:
- Tiene páginas públicas (para SEO).
- Tiene páginas autenticadas (para publicar ideas y reseñas).
- Tiene contenido generado por el usuario (lo que significa que necesitamos sanitización).
- Tiene formularios (ideas y reseñas).
- Tiene vistas de listas con filtrado y búsqueda.
- Tiene datos relacionales (usuarios, ideas, reseñas).
- Es conceptualmente lo suficientemente sencilla como para que podamos centrarnos en la arquitectura sin perdernos en la complejidad del dominio.

Este es un **MVP** (*Minimum Viable Product* o Producto Mínimo Viable). Construiremos las funciones principales, pero diseñaremos su arquitectura para que pueda crecer. Las mejoras futuras podrían incluir colaboración en ideas, votaciones, notificaciones, recomendaciones impulsadas por IA, análisis y más. Una buena arquitectura significa que esas características se pueden agregar sin reestructurarlo todo.

#### Comprensión de los requisitos

Antes de tomar decisiones arquitectónicas, necesitamos entender qué estamos construyendo. Los requisitos se dividen en dos tipos:

##### Requisitos funcionales: Qué hace

Describen las características desde la perspectiva del usuario. Definir claramente los requisitos funcionales antes de escribir código tiene dos propósitos:
1. Nos brindan requisitos concretos sobre los cuales tomar decisiones arquitectónicas; no estamos eligiendo herramientas en abstracto, sino herramientas que se ajustan a lo que necesitamos construir.
2. Se convertirán en los criterios de aceptación para saber cuándo se completa una característica. A medida que los lea, piense en cuál de los desafíos arquitectónicos discutidos anteriormente aborda cada requisito.

###### 1. Autenticación y gestión de usuarios
La base de una plataforma comunitaria es la identidad. Los usuarios deben poder crear cuentas, iniciar sesión y administrar su presencia:
- **Registro de usuarios**: Los nuevos usuarios pueden crear cuentas con nombre de usuario, correo electrónico y contraseña.
- **Inicio/cierre de sesión de usuarios**: Los usuarios registrados pueden autenticarse y administrar sus sesiones.
- **Perfiles de usuario**: Los usuarios pueden ver y editar sus perfiles, incluida información biográfica compatible con el formato Markdown.
- **Panel de control del usuario (*Dashboard*)**: Los usuarios autenticados obtienen un panel personalizado para administrar su contenido.

###### 2. Gestión de ideas
El núcleo de la plataforma son las ideas en sí. Los usuarios necesitan un control total sobre la creación, exploración y administración de ideas de aplicaciones de IA:
- **Crear ideas**: Los usuarios que han iniciado sesión pueden enviar nuevas ideas de aplicaciones de IA con un título, descripción corta, descripción detallada (con soporte de Markdown) y etiquetas.
- **Explorar ideas**: Todos los visitantes pueden explorar ideas en una lista paginada ordenada por fecha de creación.
- **Ver detalles de la idea**: Vista detallada que muestra información completa de la idea, incluidas todas las reseñas asociadas.
- **Editar ideas**: Los usuarios pueden editar sus propias ideas para mejorar y actualizar el contenido.
- **Eliminar ideas**: Los usuarios pueden eliminar sus propias ideas (con eliminación en cascada de las reseñas asociadas).
- **Buscar y filtrar**: Los usuarios pueden buscar ideas por título o descripción y filtrar por etiquetas.

###### 3. Sistema de reseñas
El valor comunitario proviene de la retroalimentación. El sistema de reseñas permite a los usuarios evaluar y debatir las ideas de los demás:
- **Escribir reseñas**: Los usuarios autenticados pueden escribir reseñas de ideas con una calificación de 1 a 5 estrellas y contenido de texto.
- **Ver reseñas**: Todos los visitantes pueden ver reseñas en las páginas de detalles de las ideas, ordenadas por fecha.
- **Editar reseñas**: Los usuarios pueden actualizar sus propias reseñas.
- **Eliminar reseñas**: Los usuarios pueden eliminar sus propias reseñas.
- **Restricciones de reseñas**: Los usuarios solo pueden escribir una reseña por idea.

###### 4. Descubrimiento de contenido
Una plataforma solo es útil si los usuarios pueden encontrar lo que buscan. Las funciones de descubrimiento ayudan a mostrar contenido relevante:
- **Listado de ideas**: Listado de todas las ideas mediante paginación o desplazamiento infinito (*infinite scroll*).
- **Filtrado basado en etiquetas**: Filtrar ideas seleccionando etiquetas.
- **Búsqueda en tiempo real**: Funcionalidad de búsqueda con actualizaciones mediante *debounce*.
- **Vistas de contenido del usuario**: Los usuarios pueden ver todas sus propias ideas y reseñas en páginas dedicadas.

##### Requisitos no funcionales: Cómo funciona

Describen los atributos de calidad y las restricciones, las características que determinan si la aplicación se siente profesional y confiable, incluso cuando nada está visiblemente "roto". Los requisitos no funcionales son fáciles de pasar por alto, pero son cruciales para el éxito de una aplicación. Cada categoría a continuación define un estándar que mantendremos a lo largo del libro:

- **Rendimiento (*Performance*)**: La aplicación debe cumplir con los estándares modernos de rendimiento web:
  - Carga inicial de la página en menos de 3 segundos en banda ancha estándar.
  - La navegación del lado del cliente debe sentirse instantánea (< 100 ms).
  - Tamaño del paquete (*bundle size*) inferior a 1 MB para la carga inicial de la página.
  - Cumplir con los umbrales de Core Web Vitals (LCP < 2.5s, FID < 100ms, CLS < 0.1).
- **Usabilidad**: La aplicación debe ser fácil de usar e intuitiva:
  - Diseño responsivo que funcione en dispositivos desde 320px hasta 1920px de ancho.
  - Interfaz táctil optimizada para dispositivos móviles.
  - Navegación consistente en todas las rutas.
  - Estados de carga claros y pantallas esqueleto (*skeleton screens*) durante la obtención de datos.
  - Validación intuitiva de formularios con mensajes de error útiles.
- **Accesibilidad**: La aplicación debe ser accesible para todos los usuarios:
  - Cumplir con los estándares de accesibilidad WCAG 2.1 AA.
  - Soporte de navegación por teclado para todos los elementos interactivos.
  - Etiquetas ARIA adecuadas y HTML semántico.
  - Relación de contraste de color mínima de 4.5:1 para el texto.
- **Seguridad**: Se deben implementar medidas de seguridad en el lado del cliente:
  - Validación y sanitización de entradas para prevenir ataques XSS.
  - Sanitización de contenido Markdown antes de renderizar.
  - Almacenamiento seguro de tokens de autenticación (cookies `httpOnly`).
  - Protección contra vulnerabilidades web comunes.
- **Confiabilidad**: La aplicación debe manejar las fallas de manera elegante:
  - Manejo de errores de red con mecanismos de reintento.
  - Límites de error de React (*Error Boundaries*) para el manejo de errores en componentes.
  - Degradación elegante cuando ciertas características no están disponibles.
  - Contenido alternativo (*fallback*) apropiado para la obtención fallida de datos.

#### El modelo de datos

Nuestra aplicación tiene tres entidades centrales que trabajan juntas para crear la plataforma comunitaria:

```
User
├── id: Identificador único
├── username: Nombre de usuario único
├── email: Dirección de correo electrónico del usuario
├── password: Hash de la contraseña para autenticación
├── bio: Biografía del usuario compatible con Markdown (opcional)
└── createdAt: Marca de tiempo de creación de la cuenta

Idea
├── id: Identificador único
├── title: Título de la idea
├── shortDescription: Breve resumen de la idea
├── description: Descripción detallada con soporte para Markdown
├── tags: Array de etiquetas para categorización
├── authorId: Referencia al usuario que la creó
├── createdAt: Marca de tiempo de creación
└── updatedAt: Marca de tiempo de la última actualización

Review
├── id: Identificador único
├── content: Contenido de texto de la reseña
├── rating: Calificación por estrellas (1–5)
├── ideaId: Referencia a la idea que se está revisando
├── authorId: Referencia al usuario que escribió la reseña
├── createdAt: Marca de tiempo de creación
└── updatedAt: Marca de tiempo de la última actualización
```

Las relaciones entre estas entidades son las siguientes:
- Un **Usuario** puede crear muchas ideas (uno a muchos).
- Un **Usuario** puede escribir muchas reseñas (uno a muchos).
- Una **Idea** puede tener muchas reseñas (uno a muchos).
- Cada **Reseña** pertenece a una Idea y a un Usuario.
- Un **Usuario** solo puede escribir una Reseña por Idea (restricción obligatoria).

Este es un modelo relacional limpio. Admite todo lo que el MVP necesita sin dejar de ser lo suficientemente simple como para entenderlo rápidamente.

#### Decisiones arquitectónicas

Ahora podemos tomar decisiones informadas. Hemos definido lo que hace la aplicación (requisitos funcionales), qué tan bien debe hacerlo (requisitos no funcionales) y con qué datos trabaja (el modelo de datos). Cada decisión arquitectónica a continuación es una respuesta directa a estos requisitos.

No estamos eligiendo herramientas porque sean populares; las elegimos porque resuelven los problemas específicos que presenta nuestra aplicación. Para cada decisión, nombraremos el enfoque y explicaremos por qué se ajusta a nuestros requisitos.

##### Estructura del proyecto: Basada en funcionalidades (*Feature-based*)

Organizaremos por funcionalidades de dominio (`users`, `ideas`, `reviews`) en lugar de por rol técnico. Cada carpeta de funcionalidad contiene sus componentes, llamadas a la API, hooks, tipos y utilidades. El código compartido (autenticación, componentes de UI, utilidades) reside en carpetas compartidas.

Esto escala a medida que la aplicación crece. Las funcionalidades se pueden desarrollar de forma independiente. El código relacionado se encuentra coubicado. Los nuevos desarrolladores pueden comprender la estructura entendiendo las funcionalidades.

##### Estrategia de renderizado: Híbrida

Diferentes páginas tienen diferentes necesidades. Usaremos **React Router v7**, que admite lo siguiente:
- **Static Site Generation (SSG)** para la página de inicio (*landing page*): pre-renderizada en tiempo de compilación, carga instantánea, perfecta para marketing.
- **Server-Side Rendering (SSR)** para páginas públicas de ideas: renderizadas bajo demanda en el servidor, óptimas para SEO y rendimiento de carga inicial.
- **Client-Side Rendering (CSR)** para páginas autenticadas: rica interactividad, navegación rápida tras la carga inicial.

También utilizaremos división de código (*code splitting*) para cargar rutas de forma diferida (*lazy loading*), precarga (*prefetching*) para recursos críticos, **TanStack Query** para almacenar en caché las respuestas de la API y pantallas esqueleto (*skeleton screens*) para los estados de carga.

React Router v7 hace que esto sea sencillo. Podemos usar un enfoque de renderizado híbrido, lo que significa que cada ruta puede especificar su propio método de renderizado.

##### Gestión de estado: Multi-nivel

Diferentes tipos de estado necesitan diferentes herramientas:
- **Estado local** (específico del componente): `useState` y `useReducer`.
- **Estado global de la aplicación** (en el contexto de nuestra aplicación, es solo el sistema de notificaciones): **Zustand**.
- **Estado del servidor** (datos de la API): **TanStack Query**.
- **Estado de formularios**: **React Hook Form** con validación mediante **Zod**.
- **Estado de la URL** (búsqueda, filtros, paginación): biblioteca **Nuqs** para manejar el estado de la URL ([https://nuqs.dev/](https://nuqs.dev/)).

Esto evita el sobre-diseño (*over-engineering*). Cada herramienta está diseñada específicamente para su caso de uso.

##### Estilizado: Tailwind CSS + Base UI

Usaremos **Tailwind CSS** para un estilo basado en utilidades. Es rápido (tiempo de compilación, no tiempo de ejecución), impone coherencia a través de tokens de diseño y su función de purga mantiene los paquetes pequeños. La experiencia del desarrollador es excelente una vez que se aprenden las utilidades.

Para los componentes primitivos (menús desplegables, cuadros de diálogo, etc.), utilizaremos **Base UI**. Base UI proporciona componentes accesibles y sin estilos predeterminados. Maneja la navegación por teclado, la gestión del foco y los atributos ARIA. Nosotros les aplicamos estilo con Tailwind.

Esto nos brinda un control de diseño total con una excelente accesibilidad integrada.

##### Autenticación: Basada en cookies

Usaremos cookies `httpOnly` para la autenticación. El servidor establece la cookie y esta se incluye automáticamente en las solicitudes. JavaScript no puede acceder a ella, lo que protege contra ataques XSS.

En el frontend, **Zustand** rastreará al usuario actual. Las rutas protegidas redirigirán a los usuarios no autenticados al inicio de sesión. Manejaremos los errores de autenticación de forma elegante y persistiremos las sesiones entre recargas de página consultando al servidor.

##### Pruebas: Pragmáticas

Seguiremos el principio del trofeo de pruebas (*testing trophy*): principalmente pruebas de integración, algunas pruebas de extremo a extremo para rutas críticas y pruebas unitarias para lógica compleja.
- **Pruebas unitarias (Vitest)**: Funciones de utilidad, custom hooks, cálculos.
- **Pruebas de integración (Playwright + API simulada)**: Probar páginas completas desde la perspectiva del usuario.
- **Pruebas de extremo a extremo (Playwright)**: Recorridos críticos (registro, inicio de sesión, creación de idea, redacción de reseña).

No sobrecargaremos de pruebas a los componentes meramente visuales ni a las integraciones de terceros. El objetivo es la confianza, no el porcentaje de cobertura.

---

### Sección: Resumen

Hemos cubierto mucho terreno. Hablamos de por qué la arquitectura es importante, no solo en teoría sino en la práctica. Exploramos el panorama arquitectónico de las aplicaciones React y las decisiones a las que se enfrentará. Analizamos patrones que funcionan y patrones que no. Y planificamos una aplicación real que construiremos juntos.

Las decisiones que tomamos no son arbitrarias. Están impulsadas por nuestros requisitos. Una aplicación diferente con requisitos diferentes podría requerir elecciones diferentes. Ese es el punto fundamental. La arquitectura no se trata de seguir reglas a ciegas; se trata de comprender las ventajas y desventajas (*trade-offs*) y tomar decisiones informadas.

En el siguiente capítulo, configuraremos nuestro entorno de desarrollo y nuestras herramientas. Instalaremos y configuraremos todo lo que necesitamos para construir esta aplicación. Luego comenzaremos a construir una pieza a la vez, viendo cómo se desarrollan estas decisiones arquitectónicas en la práctica.

El objetivo no es solo crear una aplicación. Es entender por qué la construimos de la manera en que lo hacemos. Esa comprensión es lo que le permite tomar buenas decisiones arquitectónicas en sus propios proyectos, con sus propios requisitos y en su propio contexto.

¿Listo? No vamos a limitarnos a crear una aplicación React. Vamos a diseñar su arquitectura.
