# Parte 3: Seguridad, Rendimiento, Internacionalización y Accesibilidad

## Capítulo 10: Hacer la Aplicación Accesible

### Sección: Introducción

Imagine que es un usuario que depende del teclado para navegar por la aplicación. Quizás una discapacidad motora dificulte el uso del mouse, o tal vez sea simplemente su preferencia. Abre la aplicación, presiona Tab para moverse por la interfaz y no sucede nada. Sin indicadores de foco, sin un orden de tabulación lógico, sin forma de avanzar. Cierra la pestaña y continúa. Para usted, la aplicación es inutilizable.

La **accesibilidad**, a menudo abreviada como **a11y**, garantiza que nuestras aplicaciones puedan ser utilizadas por todos, incluidas las personas con discapacidades. Esto incluye a los usuarios que dependen de lectores de pantalla, navegan con teclados, tienen baja visión o experimentan problemas motores. Crear aplicaciones accesibles no es solo lo correcto: a menudo es un requisito legal y amplía significativamente nuestra base de usuarios potenciales.

Cubriremos los siguientes temas:

- Comprensión de los fundamentos de la accesibilidad.
- Establecimiento de las bases arquitectónicas con HTML semántico y bibliotecas de componentes accesibles.
- Optimizaciones prácticas de accesibilidad.

Al final de este capítulo, aprenderemos a pensar en la accesibilidad desde el principio. Veremos cómo tomar las decisiones correctas desde el comienzo hace que nuestras aplicaciones sean más fáciles de mantener y nos ayuda a llegar a más usuarios.

---

### Sección: Requisitos técnicos

Antes de comenzar, necesitamos configurar nuestro proyecto. Para poder desarrollar nuestro proyecto, necesitaremos tener las siguientes herramientas instaladas en nuestra computadora:

- **Node.js versión 24 o superior**: npm versión 11 o superior se incluye con Node. Podemos confirmar esto ejecutando `node -v` y `npm -v` en la terminal. Hay múltiples formas de instalar Node.js y npm. Aquí hay un excelente artículo que entra en más detalles: [https://www.nodejsdesignpatterns.com/blog/5-ways-to-install-node-js](https://www.nodejsdesignpatterns.com/blog/5-ways-to-install-node-js).
- **VS Code** (opcional): un editor popular para JavaScript y TypeScript: de código abierto, con sólido soporte para TypeScript y extensiones. Se puede descargar desde [https://code.visualstudio.com](https://code.visualstudio.com/).

El código de este libro está disponible en el repositorio del libro. Para acceder al enlace del repositorio, siga los pasos en la sección "Descargar los archivos de código de ejemplo" en el Prefacio. Clónelo e ingrese a la raíz del repositorio:

```bash
git clone https://github.com/PacktPublishing/React-Application-Architecture-for-Production-Second-Edition.git
```

El repositorio contiene carpetas de capítulos con el código para cada capítulo, además de una carpeta compartida `api` con el servidor API utilizado en todos los capítulos.

Estamos en el Capítulo 10, por lo que debemos navegar al directorio `chapter-10`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-10
```

Luego debemos instalar las dependencias:

```bash
npm install
```

También necesitamos proporcionar las variables de entorno:

```bash
cp .env.example .env
```

Ahora deberíamos tener el frontend ejecutándose en [http://localhost:5173](http://localhost:5173/).

También necesitamos tener nuestro servidor API en ejecución. Abramos una nueva ventana de terminal y naveguemos al directorio `api`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/api
```

Ahora debemos ejecutar el script de configuración para el Capítulo 10 para configurar todo por nosotros:

```bash
npm run setup 10
```

Luego debemos ejecutar el servidor API:

```bash
npm run dev
```

Deberíamos ver el servidor API ejecutándose en [http://localhost:9999](http://localhost:9999/).

Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: Comprensión de los fundamentos de la accesibilidad

Antes de sumergirnos en los detalles técnicos, veamos por qué la accesibilidad es importante y qué principios guían nuestro trabajo.

- **Se trata de las personas**: Más de mil millones de personas experimentan algún tipo de discapacidad. Estas discapacidades van desde condiciones permanentes como la ceguera hasta situaciones temporales como un brazo roto o limitaciones situacionales como intentar usar un teléfono bajo la luz solar brillante. Cuando creamos aplicaciones inaccesibles, excluimos a una porción significativa de usuarios potenciales.
- **Es bueno para el negocio**: Las aplicaciones accesibles llegan a más usuarios. Cada barrera que eliminamos abre nuestra aplicación a más personas. Las principales empresas de tecnología han descubierto que priorizar la accesibilidad no solo ayuda a los usuarios con discapacidades, sino que a menudo mejora la experiencia para todos.
- **A menudo lo exige la ley**: Muchos países tienen leyes que exigen la accesibilidad digital. En los Estados Unidos, la Ley de Estadounidenses con Discapacidades (ADA) se aplica a muchos sitios web. La Unión Europea tiene la Ley Europea de Accesibilidad. Existen leyes similares en todo el mundo. Las organizaciones se enfrentan a demandas cuando sus propiedades digitales no son accesibles.
- **Genera mejor código**: El código accesible tiende a ser mejor código. Nos obliga a utilizar buenas prácticas. Cuando usamos HTML semántico, nuestro marcado se vuelve más significativo. Cuando estructuramos el contenido de forma lógica, resulta más fácil de mantener. Cuando probamos con teclados y lectores de pantalla, encontramos errores que afectan a todos los usuarios.

#### Principios de accesibilidad

Las Pautas de Accesibilidad para el Contenido Web (WCAG) proporcionan un marco para hacer que el contenido web sea accesible. Las WCAG se organizan en torno a cuatro principios, a menudo recordados por el acrónimo **POUR**:

- **Perceptible (*Perceivable*)**: La información debe poder presentarse en formas que los usuarios puedan percibir. Esto significa proporcionar alternativas de texto para imágenes, subtítulos para vídeos y suficiente contraste de color.
- **Operable (*Operable*)**: Los usuarios deben poder operar la interfaz. Esto significa admitir la navegación por teclado, brindar a los usuarios suficiente tiempo para leer el contenido y evitar contenido que cause convulsiones.
- **Comprensible (*Understandable*)**: Los usuarios deben poder entender la información y el funcionamiento de la interfaz. Esto significa utilizar un lenguaje claro, una navegación coherente y mensajes de error útiles.
- **Robusto (*Robust*)**: Los usuarios deben poder confiar en que el contenido sea interpretado de forma fiable por una amplia variedad de tecnologías. Esto significa utilizar HTML válido y seguir estándares.

Utilizaremos estos principios a lo largo de este capítulo para centrarnos en las decisiones arquitectónicas que tienen el mayor impacto en los usuarios reales.

---

### Sección 2: Establecimiento de las bases arquitectónicas

La base tiene dos partes importantes: el uso de **HTML semántico** y el uso de **bibliotecas de componentes accesibles**. Es importante hacerlos correctamente desde el principio, ya que afectarán a toda la aplicación.

#### HTML semántico

HTML no es solo marcado. Es una API de accesibilidad que comprenden los navegadores y las tecnologías de asistencia. Cuando usamos el elemento HTML correcto, obtenemos comportamiento de forma gratuita. Cuando usamos el incorrecto, tenemos que reconstruir ese comportamiento nosotros mismos.

Piense en un `<button>` frente a un `<div>` con un controlador `onClick`. Pueden parecer idénticos y ambos responder a clics. Pero bajo el capó, son diferentes:
- Un elemento `button` viene con un comportamiento integrado: responde a eventos del teclado, los lectores de pantalla lo anuncian como un botón, los envíos de formularios lo reconocen y los sistemas de gestión de foco saben cómo manejarlo.
- Cuando usamos un `div` en su lugar, perdemos todo eso: necesitamos agregar `tabIndex` para que sea enfocable, controladores `onKeyDown` para responder a Enter y Espacio, y `role="button"` para decirles a los lectores de pantalla qué es. E incluso entonces, todavía nos quedamos cortos. Un `div` nunca puede participar en el envío de formularios ni tener la semántica completa de `disabled`. No estamos solucionando el problema; estamos aplicando parches a su alrededor.

En el contexto de nuestra aplicación, cuando los usuarios filtran ideas por etiqueta usamos el componente `Badge`. Cuando hacemos clic en una insignia, alternamos el filtro de etiquetas. Eso suena como el comportamiento de un botón. Pero nuestro componente `Badge` representa un `<span>` de forma predeterminada:

```tsx
// src/components/ui/badge.tsx
function Badge({
  className,
  variant = 'default',
  render,
  ...props
}: useRender.ComponentProps<'span'> &
  VariantProps<typeof badgeVariants>) {
  return useRender({
    defaultTagName: 'span',
    props: mergeProps<'span'>(
      {
        className: cn(badgeVariants({ className, variant })),
      },
      props,
    ),
    render,
    state: {
      slot: 'badge',
      variant,
    },
  });
}
```

¿Cómo mantenemos el estilo de `Badge` mientras usamos un elemento `button`? Necesitamos asegurarnos de que nuestro sistema de diseño sea lo suficientemente flexible como para admitir anulaciones cuando sea necesario. Afortunadamente, podemos lograrlo fácilmente mediante el uso de la prop `render`, que nos permite proporcionar un elemento personalizado para renderizar. Cuando la proporcionamos, el componente `Badge` pasa su estilo al elemento proporcionado en lugar de crear su propio elemento `span`. Esto nos permite proporcionar un `button` y obtener la apariencia de `Badge`:

```tsx
// src/features/ideas/components/idea-search-and-filters.tsx
<Badge
  key={tag}
  variant={selectedTags.includes(tag) ? 'default' : 'outline'}
  className="cursor-pointer"
  render={
    <button
      type="button"
      aria-pressed={selectedTags.includes(tag)}
      aria-label={t('ideas:tagStatus', {
        tag,
        status: selectedTags.includes(tag)
          ? t('common:selected')
          : t('common:notSelected'),
      })}
      onClick={() => toggleTag(tag)}
    >
      {tag}
    </button>
  }
/>
```

El elemento `button` aporta todo lo que necesitamos: es enfocable con el teclado, responde a eventos del teclado y los lectores de pantalla lo anuncian como un botón.

Si hubiéramos usado `div` o `span`, tendríamos que agregar manualmente todo este comportamiento a cada filtro de etiquetas. Al usar un botón, obtenemos todo ese comportamiento directamente de la plataforma: manejo de teclado, rol ARIA y semántica de eventos sin escribir una sola línea de JavaScript adicional.

Si quisiéramos ir más allá, podríamos crear una abstracción como `SelectableBadge` sobre el componente `Badge` para no tener que repetir este patrón en todas partes.

#### Definición de puntos de referencia de la página (Landmarks)

Los botones y enlaces manejan elementos interactivos, pero el HTML semántico también proporciona elementos estructurales que ayudan a los usuarios a navegar por la página en sí. Elementos como `<header>`, `<main>`, `<nav>` y `<footer>` crean puntos de referencia (*landmarks*) entre los que los lectores de pantalla pueden saltar.

Veamos la estructura de diseño de nuestra aplicación:

```tsx
// src/app/routes/layout.tsx
export default function Layout() {
  // ...
  return (
    <div className="min-h-screen flex flex-col">
      {/* ... */}
      <header>
        <Navigation user={user} onLogout={handleLogout} />
      </header>
      <main id="main-content" className="flex-1 bg-background">
        <Outlet />
      </main>
      <footer className="border-t py-6 px-4 text-center text-sm text-muted-foreground">
        © {new Date().getFullYear()} AIdeas. All rights reserved.
      </footer>
    </div>
  );
}
```

Los elementos `<header>`, `<main>` y `<footer>` crean puntos de referencia por los que pueden navegar los lectores de pantalla. Los usuarios pueden saltar directamente al contenido principal o al pie de página sin tabular a través de todo. Esto funciona sin JavaScript, sobrevive a fallos de CSS y proporciona significado a las tecnologías de asistencia.

#### Uso de bibliotecas de componentes accesibles

El HTML semántico maneja elementos simples, pero las interfaces de usuario complejas necesitan más. Construir componentes interactivos accesibles desde cero es difícil, y la dificultad no termina en la implementación inicial. Los navegadores y las tecnologías de asistencia se comportan de manera inconsistente y evolucionan de forma independiente, por lo que mantener los componentes correctos a lo largo del tiempo es donde los equipos fallan con más frecuencia. Un menú desplegable necesita navegación por teclado con teclas de flecha, gestión del foco, Escape para cerrar, manejo del estado deshabilitado, anuncios del lector de pantalla y atributos ARIA correctos. Si algo falla, algunos usuarios no podrán usar el menú.

Aquí es donde importan las bibliotecas de componentes. Ya cubrimos cómo elegir una biblioteca de componentes en el Capítulo 3. Además de su funcionalidad integrada, también deben proporcionar soporte de accesibilidad y permitirnos centrarnos en la lógica y el estilo de la aplicación.

Tomemos los cuadros de diálogo (*dialogs*) como ejemplo. Un cuadro de diálogo adecuadamente accesible necesita:
- **Atrapamiento de foco (*Focus trapping*)**: El foco permanece dentro del cuadro de diálogo hasta que se cierra.
- **Retorno del foco (*Return focus*)**: El foco vuelve al desencadenante cuando se descarta.
- **Manejo del teclado**: Escape cierra el diálogo, Tab recorre el contenido.
- **Atributos ARIA**: Configuración automática del rol adecuado, `aria-modal`, `aria-labelledby`.
- **Bloqueo del desplazamiento del cuerpo (*Body scroll locking*)**: Evita que el contenido de la página se desplace detrás del modal.
- **Renderizado mediante portales (*Portal rendering*)**: Representa el diálogo en la raíz del documento para un apilamiento adecuado.

Cuando usamos la biblioteca de componentes adecuada, obtenemos todo esto de forma gratuita. Por eso tomar la decisión correcta aquí es muy importante, ya que afectará a toda la aplicación y puede resultar difícil cambiarla más adelante.

---

### Sección 3: Optimizaciones prácticas de accesibilidad

El HTML semántico y las bibliotecas de componentes accesibles manejan la mayoría de las preocupaciones de accesibilidad, pero algunas situaciones requieren trabajo adicional. Veamos las optimizaciones más comunes y dónde encajan en la aplicación.

#### Enlaces de salto para navegación por teclado (Skip links)

Cuando los usuarios navegan con un teclado, tabulan a través de cada elemento interactivo. Si nuestra navegación tiene cinco enlaces, los usuarios de teclado deben presionar Tab cinco veces en cada página solo para llegar al contenido principal. Para los usuarios que usan solo teclados, esto se vuelve agotador.

La solución es un **enlace de salto (*skip link*)**: un ancla oculta que navega directamente al contenido principal. Es el primer elemento enfocable de la página:

```tsx
// src/app/routes/layout.tsx
export default function Layout() {
  const { t } = useTranslation(['navigation']);
  // ...
  return (
    <div className="min-h-screen flex flex-col">
      <a
        href="#main-content"
        className="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:bg-background focus:text-foreground focus:px-4 focus:py-2 focus:border focus:rounded focus:ring-2 focus:ring-ring"
      >
        {t('navigation:skipToContent')}
      </a>
      <header>
        <Navigation user={user} onLogout={handleLogout} />
      </header>
      <main id="main-content" className="flex-1 bg-background">
        <Outlet />
      </main>
      <footer className="border-t py-6 px-4 text-center text-sm text-muted-foreground">
        © {new Date().getFullYear()} AIdeas. All rights reserved.
      </footer>
    </div>
  );
}
```

El enlace de salto está visualmente oculto de forma predeterminada (`sr-only`), pero se vuelve visible cuando se enfoca (`focus:not-sr-only`). Apunta al elemento principal a través de `id="main-content"`, por lo que los usuarios pueden omitir la navegación con un solo Tab y Enter.

Si presionamos el botón Tab, el enlace de salto se hace visible:

> **Figura 10.1** – *Skip link becomes visible when focused*

Esto nos lleva directamente al contenido principal, omitiendo la navegación y otros elementos menos importantes.

#### Proporcionar etiquetas accesibles (Accessible labels)

Cuando mostramos un botón con solo un icono (como un botón de menú de tres puntos), los usuarios videntes saben que abre un menú. Sin embargo, los usuarios de lectores de pantalla solo escuchan "botón" sin información sobre lo que hace, ya que no hay texto visible.

Cada elemento interactivo necesita un nombre accesible. Para cualquier elemento que no tenga texto visible, usamos `aria-label`:

```tsx
// src/features/ideas/components/idea-actions.tsx
<DropdownMenuTrigger
  render={
    <Button
      variant="ghost"
      size="sm"
      className="h-8 w-8 p-0"
      aria-label={t('ideas:ideaActionsMenu')}
    >
      <MoreHorizontal className="h-4 w-4" aria-hidden="true" />
    </Button>
  }
/>
```

El `aria-label` proporciona el nombre accesible que anuncian los lectores de pantalla: "Menú de acciones de la idea, botón". El icono en sí recibe `aria-hidden="true"` porque es puramente visual, por lo que los lectores de pantalla no lo anuncian. Este mismo patrón se aplica en cualquier lugar donde necesitemos proporcionar texto que los lectores de pantalla puedan anunciar pero que los usuarios videntes no necesiten ver: botones de cierre, botones de menú, interruptores de iconos o cualquier representación visual que no se traduzca bien a texto.

#### Anunciar cambios dinámicos (Live regions)

Cuando los usuarios seleccionan un filtro de etiquetas, React actualiza la lista sin recargar la página. Los usuarios videntes ven cambiar la lista, pero los usuarios de lectores de pantalla no reciben ninguna notificación. No saben si el filtro funcionó o cuántos resultados se muestran. Para las aplicaciones dinámicas, esto crea una brecha entre la acción y la retroalimentación.

Las aplicaciones React se actualizan sin recargas de página, y los lectores de pantalla no anuncian cambios en el DOM a menos que afecten el foco o una región activa (*live region*). Para resolver esto, podemos utilizar regiones activas ARIA.

Veamos cómo anunciamos los resultados de búsqueda a los lectores de pantalla:

```tsx
// src/app/routes/ideas/ideas.tsx
function Ideas() {
  const { t } = useTranslation(['ideas', 'common']);
  const { params } = useSearchAndFilters();
  const ideasInfiniteQuery = useIdeasInfiniteQuery({
    params: params as GetAllIdeasData['query'],
  });

  const allIdeas =
    ideasInfiniteQuery.data?.pages.flatMap((page) => page.data) || [];
  // ...

  return (
    <div className="container mx-auto px-4 py-8">
      <div className="mb-8">
        {/* ... */}
        <IdeaSearchAndFilters />
      </div>

      <div
        aria-live="polite"
        aria-atomic="true"
        className="sr-only"
        role="status"
      >
        {t('ideas:resultsFound', { count: allIdeas.length })}
      </div>

      <ListComponent
        ideas={allIdeas}
        isLoading={ideasInfiniteQuery.isLoading && allIdeas.length === 0}
        emptyMessage={t('ideas:noIdeasAvailable')}
        error={ideasInfiniteQuery.error}
      />
    </div>
  );
}
```

La región activa está visualmente oculta (`sr-only`), pero los lectores de pantalla la monitorean. Cuando `allIdeas.length` cambia, los lectores de pantalla anuncian "5 resultados encontrados". El atributo `aria-live="polite"` significa que el anuncio espera una pausa en el habla. Use `aria-live="assertive"` para actualizaciones críticas como errores. El `role="status"` indica que se trata de información de estado. Para escalarlo aún más, podemos considerar centralizar los anuncios en una utilidad o hook compartido para mantener consistente la lógica de la región activa.

---

### Sección: Resumen

La accesibilidad es importante por múltiples razones: se trata de las personas, es buena para el negocio, a menudo la exige la ley y conduce a un mejor código. Podemos utilizar los principios **POUR** de WCAG para guiar nuestras decisiones y crear aplicaciones que sean accesibles para todos.

El **HTML semántico** y las **bibliotecas de componentes accesibles** forman la base. El HTML semántico nos brinda compatibilidad con el teclado y el lector de pantalla para interacciones simples. Las bibliotecas de componentes accesibles manejan patrones complejos, administrando el foco y los atributos ARIA para que no tengamos que hacerlo nosotros mismos.

Más allá de la base, cubrimos tres optimizaciones clave:
- Los **enlaces de salto (*skip links*)** permiten a los usuarios de teclado saltar directamente al contenido principal.
- Las **etiquetas accesibles (*accessible labels*)** proporcionan contexto para botones de solo iconos y elementos visuales.
- Las **regiones activas (*live regions*)** anuncian cambios dinámicos para que los usuarios de lectores de pantalla sepan cuándo se actualiza el contenido.
