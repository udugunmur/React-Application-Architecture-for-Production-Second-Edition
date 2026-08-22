# Parte 3: Autenticación, Seguridad y Rendimiento

## Capítulo 8: Mejora del Rendimiento de la Aplicación

### Sección: Introducción

El rendimiento es uno de los aspectos más importantes de cualquier aplicación web. Cuando los usuarios interactúan con nuestra aplicación, esperan que responda lo antes posible. Los retrasos de incluso unos pocos cientos de milisegundos pueden percibirse lentos y frustrantes.

Para toda aplicación, el rendimiento importa en la experiencia del usuario. Es más probable que los usuarios interactúen con el contenido y completen acciones cuando la aplicación responde rápidamente. Las aplicaciones lentas pueden afectar las métricas comerciales y perder usuarios. Incluso pequeños retrasos pueden afectar significativamente las tasas de conversión y la participación de los usuarios.

Afortunadamente, con las decisiones arquitectónicas correctas, podemos crear aplicaciones que resulten mucho más rápidas para los usuarios.

Cubriremos los siguientes temas:

- Detección de problemas de rendimiento.
- Optimización de componentes.
- División de código y carga diferida (*Code splitting* y *lazy loading*).
- Transmisión de contenido desde el servidor (*Streaming*).
- Retardo de la entrada del usuario (*Debouncing*).
- Manejo de grandes conjuntos de datos con paginación y virtualización.
- Actualizaciones optimistas (*Optimistic updates*).

Al final de este capítulo, habremos implementado varias optimizaciones de rendimiento que harán que nuestra aplicación sea ágil y receptiva, incluso cuando se enfrente a redes lentas o grandes cantidades de datos.

---

### Sección: Requisitos técnicos

Antes de comenzar, necesitamos configurar nuestro proyecto. Para poder desarrollar nuestro proyecto, necesitaremos tener las siguientes herramientas instaladas en nuestra computadora:

- **Node.js versión 24 o superior**: npm versión 11 o superior se incluye con Node. Podemos confirmar esto ejecutando `node -v` y `npm -v` en la terminal. Hay múltiples formas de instalar Node.js y npm. Aquí hay un gran artículo que entra en más detalles: [https://www.nodejsdesignpatterns.com/blog/5-ways-to-install-node-js](https://www.nodejsdesignpatterns.com/blog/5-ways-to-install-node-js).
- **VS Code** (opcional): un editor popular para JavaScript y TypeScript: de código abierto, con sólido soporte para TypeScript y extensiones. Se puede descargar desde [https://code.visualstudio.com](https://code.visualstudio.com/).

El código de este libro está disponible en el repositorio del libro. Para acceder al enlace del repositorio, siga los pasos en la sección "Descargar los archivos de código de ejemplo" en el Prefacio. Clónelo e ingrese a la raíz del repositorio:

```bash
git clone https://github.com/PacktPublishing/React-Application-Architecture-for-Production-Second-Edition.git
```

El repositorio contiene carpetas de capítulos con el código para cada capítulo, más una carpeta compartida `api` con el servidor API utilizado en todos los capítulos.

Estamos en el Capítulo 8, por lo que debemos navegar al directorio `chapter-08`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-08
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

Ahora debemos ejecutar el script de configuración para el Capítulo 8 para configurar todo por nosotros:

```bash
npm run setup 08
```

Luego debemos ejecutar el servidor API:

```bash
npm run dev
```

Deberíamos ver el servidor API ejecutándose en [http://localhost:9999](http://localhost:9999/).

Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: Detección de problemas de rendimiento

Antes de que podamos solucionar los problemas de rendimiento, debemos identificarlos. Las aplicaciones React pueden sufrir de re-renderizados innecesarios, que desperdician ciclos de CPU y hacen que la interfaz de usuario no responda. Comprender cuándo y por qué los componentes se vuelven a renderizar es crucial para crear aplicaciones React rápidas.

**React DevTools** es la mejor manera de entender cómo se renderiza nuestra aplicación e identificar componentes que podrían estar causando ralentizaciones. Es una extensión de navegador creada por el equipo de React que nos brinda información sobre lo que hace React tras bambalinas.

La pestaña **Profiler** de React DevTools nos permite grabar una sesión y ver exactamente qué componentes se renderizaron, cuánto tiempo tomó cada renderizado y qué desencadenó el renderizado. Para usarla, abrimos la pestaña Profiler, hacemos clic en el botón de grabar, interactuamos con nuestra aplicación y luego detenemos la grabación. El generador de perfiles nos muestra un gráfico de llamas (*flame graph*) de los renderizados, donde las barras más anchas indican tiempos de renderizado más largos.

La salida del generador de perfiles se ve así:

> **Figura 8.1** – *Profiler output*

Al observar la salida del generador de perfiles, podemos ver qué componentes se renderizan, cuánto tiempo tomó el renderizado y cuántas veces se renderizaron. Debemos centrarnos en tres cosas:
- **Componentes que se renderizan con frecuencia**: Si un componente se vuelve a renderizar con demasiada frecuencia, podría estar haciendo un trabajo innecesario.
- **Componentes con tiempos de renderizado prolongados**: Estos son los más impactantes de optimizar, ya que bloquean la interfaz de usuario durante más tiempo.
- **Renderizados en cascada**: Cuando la actualización de un componente hace que muchos componentes secundarios se vuelvan a renderizar, es posible que tengamos un problema de gestión del estado.

La idea clave es que **no todos los re-renderizados son malos**. React está diseñado para re-renderizar de manera eficiente. Solo debemos optimizar cuando vemos problemas de rendimiento reales. La optimización prematura puede hacer que el código sea más difícil de entender sin proporcionar beneficios reales.

---

### Sección 2: Optimización de componentes

Dado que React gira en torno a los componentes, debemos tener el enfoque correcto cuando se trata de construirlos y componerlos juntos para un rendimiento óptimo. La forma en que estructuramos nuestros componentes impacta directamente en la frecuencia con la que se vuelven a renderizar y en cuánto trabajo debe hacer React.

Aquí hay algunas técnicas importantes para optimizar componentes para obtener el mejor rendimiento:
- Colocar el estado (*Colocate state*).
- Memorizar cálculos costosos (*Memoize expensive calculations*).
- Usar la composición de componentes (*Use component composition*).

Veamos un ejemplo práctico de cómo aplicar estas técnicas.

#### Colocación del estado (Colocating state)

La colocación del estado significa mantener el estado lo más cerca posible de donde se utiliza. Si solo un componente necesita una parte del estado, ese estado debe residir en ese componente, no en uno principal (*parent*). Esta es una de las optimizaciones de rendimiento más impactantes porque controla directamente qué componentes se vuelven a renderizar.

Considere un panel que tiene una sección de perfil de usuario y una lista de ideas. He aquí un error común en el que todo el estado reside en un solo componente:

```tsx
function Dashboard() {
  const [user, setUser] = useState({ name: '', email: '' });
  const [ideas, setIdeas] = useState([
    { id: 1, title: 'Smart City Noise Monitoring' },
    { id: 2, title: 'AI-Powered Personal Assistant' },
  ]);
  const [searchTerm, setSearchTerm] = useState('');

  const filteredIdeas = ideas.filter((idea) =>
    idea.title.toLowerCase().includes(searchTerm.toLowerCase()),
  );

  return (
    <div>
      <div>
        <h2>Profile</h2>
        <input
          value={user.name}
          onChange={(e) => setUser({ ...user, name: e.target.value })}
          placeholder="Name"
        />
        <input
          value={user.email}
          onChange={(e) => setUser({ ...user, email: e.target.value })}
          placeholder="Email"
        />
      </div>

      <div>
        <h2>My Ideas</h2>
        <input
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          placeholder="Search ideas..."
        />
        {filteredIdeas.map((idea) => (
          <div key={idea.id}>{idea.title}</div>
        ))}
      </div>
    </div>
  );
}
```

¿Qué tiene de malo esto? Cada vez que escribimos en el campo de nombre del perfil, se vuelve a renderizar todo el componente, incluida la lista de ideas. Cuando buscamos ideas, las entradas del perfil también se vuelven a renderizar. Todo afecta a todo porque todo el estado reside en un solo lugar.

Podemos solucionar esto dividiendo el código en componentes enfocados donde cada parte del estado reside en el componente que lo usa. Observe cómo cada componente gestiona su propio estado:

```tsx
function UserProfile() {
  const [user, setUser] = useState({ name: '', email: '' });

  return (
    <div>
      <h2>Profile</h2>
      <input
        value={user.name}
        onChange={(e) => setUser({ ...user, name: e.target.value })}
        placeholder="Name"
      />
      <input
        value={user.email}
        onChange={(e) => setUser({ ...user, email: e.target.value })}
        placeholder="Email"
      />
    </div>
  );
}

function IdeasList() {
  const [ideas] = useState([
    { id: 1, title: 'Smart City Noise Monitoring' },
    { id: 2, title: 'AI-Powered Personal Assistant' },
  ]);
  const [searchTerm, setSearchTerm] = useState('');

  const filteredIdeas = ideas.filter((idea) =>
    idea.title.toLowerCase().includes(searchTerm.toLowerCase()),
  );

  return (
    <div>
      <h2>My Ideas</h2>
      <input
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        placeholder="Search ideas..."
      />
      {filteredIdeas.map((idea) => (
        <div key={idea.id}>{idea.title}</div>
      ))}
    </div>
  );
}

function Dashboard() {
  return (
    <div>
      <UserProfile />
      <IdeasList />
    </div>
  );
}
```

Ahora el estado está colocado adecuadamente. Analicemos qué cambió:
- El estado `user` reside en `UserProfile`: solo la sección de perfil necesita estos datos, por lo que es dueña del estado.
- `ideas` y `searchTerm` residen en `IdeasList`: la sección de ideas gestiona sus propios datos y funcionalidad de búsqueda.
- `Dashboard` no tiene estado: es puramente un componente de composición que organiza el diseño (*layout*).

¿El resultado? Cuando escribimos en el cuadro de búsqueda, solo se vuelve a renderizar `IdeasList`. Cuando editamos nuestro perfil, solo se vuelve a renderizar `UserProfile`. El `Dashboard` principal nunca se vuelve a renderizar porque no tiene estado. La colocación de estado evita directamente re-renderizados innecesarios al mantener los componentes aislados de los cambios de los demás.

#### Memorización de cálculos costosos (useMemo)

Con nuestro estado colocado correctamente, nuestros componentes están optimizados para la mayoría de los escenarios. Pero, ¿qué sucede si un componente realiza un cálculo costoso que no necesita ejecutarse en cada renderizado?

Supongamos que nuestra lista de ideas necesita calcular estadísticas sobre los resultados filtrados y también queremos permitir que los usuarios alternen entre las vistas de lista y cuadrícula:

```tsx
function IdeasList() {
  const [ideas] = useState([
    { id: 1, title: 'Smart City Noise Monitoring' },
    { id: 2, title: 'AI-Powered Personal Assistant' },
  ]);
  const [searchTerm, setSearchTerm] = useState('');
  const [viewMode, setViewMode] = useState<'list' | 'grid'>('list');

  const filteredIdeas = ideas.filter((idea) =>
    idea.title.toLowerCase().includes(searchTerm.toLowerCase()),
  );

  const stats = calculateIdeaStatistics(filteredIdeas);

  return (
    <div>
      <h2>My Ideas</h2>
      <div>
        <input
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          placeholder="Search ideas..."
        />
        <button
          onClick={() => setViewMode(viewMode === 'list' ? 'grid' : 'list')}
        >
          {viewMode === 'list' ? 'Grid View' : 'List View'}
        </button>
      </div>
      <div>
        <p>Total: {stats.total}</p>
        <p>Average length: {stats.averageLength}</p>
      </div>
      <div className={viewMode === 'grid' ? 'grid grid-cols-2 gap-4' : ''}>
        {filteredIdeas.map((idea) => (
          <div key={idea.id}>{idea.title}</div>
        ))}
      </div>
    </div>
  );
}
```

El problema aquí es que `calculateIdeaStatistics` se ejecuta en cada renderizado, incluso cuando no es necesario. Cuando el usuario cambia el modo de visualización, el componente se vuelve a renderizar, pero las ideas filtradas no han cambiado, por lo que recalcular las estadísticas es un trabajo desperdiciado. Podemos solucionar esto memorizando el cálculo costoso con `useMemo`:

```tsx
function IdeasList() {
  const [ideas] = useState([
    { id: 1, title: 'Smart City Noise Monitoring' },
    { id: 2, title: 'AI-Powered Personal Assistant' },
  ]);
  const [searchTerm, setSearchTerm] = useState('');
  const [viewMode, setViewMode] = useState<'list' | 'grid'>('list');

  const filteredIdeas = useMemo(() => {
    return ideas.filter((idea) =>
      idea.title.toLowerCase().includes(searchTerm.toLowerCase()),
    );
  }, [ideas, searchTerm]);

  const stats = useMemo(() => {
    return calculateIdeaStatistics(filteredIdeas);
  }, [filteredIdeas]);

  // ...
}
```

Ahora, cuando el usuario cambia el modo de vista, React ve que `ideas` y `searchTerm` no han cambiado, por lo que omite el filtrado y devuelve el `filteredIdeas` almacenado en caché. De manera similar, dado que `filteredIdeas` es la misma referencia, también se omite el costoso cálculo de `calculateIdeaStatistics`.

No debemos memorizarlo todo. `useMemo` tiene una sobrecarga (*overhead*), por lo que solo debemos usarlo para cálculos que sean realmente costosos. Para tomar esta decisión, debemos determinar si tenemos otra parte del estado en nuestro componente que sea irrelevante para el cálculo costoso. En el contexto de nuestro ejemplo, `viewMode` provoca re-renderizados sin afectar el valor memorizado de `stats`. Podemos usar el Profiler de React DevTools para identificar qué cálculos están causando re-renderizados lentos antes de recurrir a `useMemo`.

#### Uso de la composición de componentes

La composición de componentes nos permite crear interfaces de usuario complejas a partir de piezas simples y reutilizables, manteniendo al mismo tiempo excelentes características de rendimiento. Cuando se realiza correctamente, la composición nos brinda una optimización automática a través de referencias de props estables.

Supongamos que queremos agregar un indicador visual cuando la sección de perfil de usuario está enfocada. Un enfoque común es agregar el seguimiento de foco directamente al componente:

```tsx
function UserProfile() {
  const [user, setUser] = useState({ name: '', email: '' });
  const [isFocused, setIsFocused] = useState(false);

  return (
    <div
      style={{ border: isFocused ? '2px dashed blue' : 'none' }}
      onFocus={() => setIsFocused(true)}
      onBlur={() => setIsFocused(false)}
    >
      <h2>Profile</h2>
      <input
        value={user.name}
        onChange={(e) => setUser({ ...user, name: e.target.value })}
        placeholder="Name"
      />
      <input
        value={user.email}
        onChange={(e) => setUser({ ...user, email: e.target.value })}
        placeholder="Email"
      />
    </div>
  );
}
```

El problema con este enfoque es que los cambios de foco re-renderizan todo el formulario de perfil, y los cambios de entrada del formulario re-renderizan la lógica de manejo de foco. Son preocupaciones no relacionadas que no deberían afectarse entre sí.

Podemos usar la composición para separar estas responsabilidades:

```tsx
function FocusTracker({ children }) {
  const [isFocused, setIsFocused] = useState(false);

  return (
    <div
      style={{ border: isFocused ? '2px dashed blue' : 'none' }}
      onFocus={() => setIsFocused(true)}
      onBlur={() => setIsFocused(false)}
    >
      {children}
    </div>
  );
}

function UserProfile() {
  const [user, setUser] = useState({ name: '', email: '' });

  return (
    <div>
      <h2>Profile</h2>
      <input
        value={user.name}
        onChange={(e) => setUser({ ...user, name: e.target.value })}
        placeholder="Name"
      />
      <input
        value={user.email}
        onChange={(e) => setUser({ ...user, email: e.target.value })}
        placeholder="Email"
      />
    </div>
  );
}

function Dashboard() {
  return (
    <div>
      <FocusTracker>
        <UserProfile />
      </FocusTracker>
      <IdeasList />
    </div>
  );
}
```

Ahora, cuando nos enfocamos en una sección, solo `FocusTracker` se vuelve a renderizar para actualizar su estilo de borde. Dado que el componente `UserProfile` gestiona su propio estado de forma independiente, los cambios de foco en el componente `FocusTracker` no provocan re-renderizados en `UserProfile` porque los dos componentes están aislados de las actualizaciones de estado del otro.

Este patrón de composición nos brinda dos beneficios de optimización:
- **Optimización de props**: La prop `children` se crea una vez en el componente padre y se pasa hacia abajo. Aunque `FocusTracker` se vuelve a renderizar cuando cambia el foco, React no vuelve a renderizar a los hijos porque la referencia de la prop es estable.
- **Optimización de renderizado**: Cada componente solo se vuelve a renderizar cuando cambia su propio estado. Las actualizaciones de foco están aisladas en `FocusTracker` y los cambios de formulario están aislados en `UserProfile`.

Cuando los componentes están estructurados adecuadamente con estado colocado, cálculos memorizados y una composición reflexiva, naturalmente se vuelven a renderizar con menos frecuencia. Esta es la razón por la cual una buena arquitectura de componentes es un gran paso hacia la optimización del rendimiento de la aplicación.

Estas fueron algunas optimizaciones básicas de React. Ahora veamos algunas técnicas más avanzadas que van más allá de React para optimizar diferentes aspectos de nuestra aplicación.

---

### Sección 3: División de código y carga diferida (Code splitting y lazy loading)

Cuando los usuarios visitan nuestra aplicación por primera vez, el navegador descarga todo el código JavaScript antes de que la página sea interactiva. Para aplicaciones grandes, esto puede suponer varios megabytes de código. Pero la cuestión es: es posible que los usuarios no necesiten todas las funciones de la aplicación, así que ¿por qué hacerles descargar código que nunca usarán?

El **code splitting** (división de código) nos permite dividir nuestro paquete JavaScript en partes más pequeñas que se cargan a petición (*on demand*). En lugar de descargar todo el código por adelantado, los usuarios solo descargan lo que necesitan. Esto es especialmente valioso para aplicaciones grandes, donde los usuarios tal vez nunca visiten ciertas páginas.

Deberíamos al menos dividir el código a nivel de ruta, de modo que el código de cada página se cargue solo cuando el usuario navegue hacia ella. La buena noticia es que React Router en modo framework divide automáticamente el código de las rutas. Sin embargo, aún debemos considerar la división de código y la carga diferida de componentes pesados dentro de las páginas, como gráficos complejos, editores o funciones que muchos usuarios no utilizarán.

React proporciona la función `lazy` para cargar componentes a petición:

```tsx
import { lazy, Suspense } from 'react';

const HeavyComponent = lazy(() => import('@/components/heavy-component'));

function Ideas() {
  const [showHeavyComponent, setShowHeavyComponent] = useState(false);

  return (
    <div>
      <button onClick={() => setShowHeavyComponent(true)}>
        View Heavy Component
      </button>
      <Suspense fallback={<div>Loading...</div>}>
        {showHeavyComponent && <HeavyComponent />}
      </Suspense>
    </div>
  );
}
```

La función `lazy` toma una función que devuelve una importación dinámica (`import()`). Cuando el componente se renderiza por primera vez, React cargará el archivo JavaScript que contiene `HeavyComponent`. El componente `Suspense` muestra un contenido de reserva (*fallback*) mientras se carga el código.

Tenga en cuenta que solo debemos dividir el código y cargar de forma diferida los componentes que sean realmente pesados, ya que no queremos realizar solicitudes de fragmentos (*chunks*) adicionales sin un beneficio significativo. Para comprender el tamaño de los chunks, podemos usar el plugin analizador para Vite. Para obtener el informe, podemos ejecutar el comando `analyze` y luego abrir el informe en el navegador:

```bash
npm run analyze
```

Esto abrirá un informe en el navegador:

> **Figura 8.2** – *Bundle analyzer report*

Aquí podemos explorar qué partes de la aplicación son pesadas y deben dividirse y cargarse de forma diferida.

---

### Sección 4: Transmisión de contenido desde el servidor (Streaming)

El renderizado del lado del servidor (SSR) mejora la carga inicial de la página al renderizar HTML en el servidor. Sin embargo, el SSR tradicional suele tener una limitación: el servidor debe esperar todos los datos antes de enviar nada al navegador. Si una llamada a la API es lenta, se retrasa toda la página.

Esto crea una experiencia frustrante. Imagine una página que muestra una idea y sus reseñas. Los datos de la idea se cargan en 100 ms, pero las reseñas tardan 2 segundos. Con el SSR tradicional, los usuarios esperan 2 segundos para ver cualquier cosa, aunque la idea estuviera lista casi de inmediato.

La solución es **transmitir (*stream*)** el contenido a medida que llega. El contenido rápido aparece de inmediato, mientras que el contenido más lento se carga progresivamente en segundo plano.

Implementemos streaming para la página de detalles de la idea. Los datos de la idea se cargan primero porque los usuarios necesitan verlos de inmediato. Las reseñas pueden cargarse después, ya que son menos críticas para el usuario:

```typescript
// src/app/routes/ideas/idea.tsx
export async function loader({ params }: Route.LoaderArgs) {
  const idea = await getIdeaById(params.id);
  const reviewsPromise = getReviewsByIdea(params.id);

  return routerData({
    idea,
    reviewsPromise,
  });
}
```

Observe la diferencia en cómo manejamos los dos fragmentos de datos. Hacemos `await` a la idea, lo que significa que el servidor espera por ella antes de enviar nada. Pero no hacemos `await` a las reseñas; pasamos la promesa directamente al componente. `reviewsPromise` se envía al componente como una promesa no resuelta. El renderizador de streaming de React detecta la promesa pendiente a través del límite de `Suspense` y comienza a enviar el HTML disponible al navegador de inmediato, sin esperar a que se resuelvan las reseñas.

En el componente, usamos el `Suspense` de React para manejar el estado de carga de las reseñas:

```tsx
export default function IdeaDetailPage({
  params,
  loaderData,
}: Route.ComponentProps) {
  const ideaId = params.id as string;
  const ideaQuery = useIdeaByIdQuery({
    id: ideaId,
    options: {
      ...(loaderData?.idea && { initialData: loaderData.idea }),
    },
  });
  const idea = ideaQuery?.data ?? loaderData?.idea;

  return (
    <div className="container mx-auto px-4 py-8">
      <Seo
        title={`${idea?.title || 'Idea'} | AIdeas`}
        description={idea?.shortDescription || 'View idea details'}
      />
      <div className="max-w-4xl mx-auto">
        <IdeaDetails idea={idea} />
        <Suspense fallback={<ReviewsSkeleton />}>
          <IdeaReviews
            idea={idea}
            reviewsPromise={loaderData.reviewsPromise}
          />
        </Suspense>
      </div>
    </div>
  );
}
```

El componente `Suspense` envuelve la sección de reseñas. Mientras la promesa de reseñas aún está pendiente, React muestra el fallback `ReviewsSkeleton`. Cuando llegan los datos, el esqueleto se reemplaza sin problemas con las reseñas reales.

¿Pero cómo accede el componente `IdeaReviews` a los datos de la promesa? React proporciona el hook `use` exactamente para este propósito:

```tsx
function IdeaReviews({
  idea,
  reviewsPromise,
}: {
  idea: Idea;
  reviewsPromise: Promise<ReviewListResponse>;
}) {
  const reviewsData = use(reviewsPromise);
  // Now we can use reviewsData to render the reviews
  // ...
}
```

El hook `use` de React desenvuelve la promesa. Cuando la promesa se resuelve, React vuelve a renderizar el componente con los datos. Si la promesa aún está pendiente, `use` suspende el componente, por lo que necesitamos el contenedor `Suspense` anterior. Vale la pena señalar que el hook `use` está disponible a partir de React 19. Alternativamente, podemos usar el componente `Await` de React Router para desenvolver la promesa de manera similar:

```tsx
import { Await } from 'react-router';

function IdeaReviews({
  idea,
  reviewsPromise,
}: {
  idea: Idea;
  reviewsPromise: Promise<ReviewListResponse>;
}) {
  return (
    <Await promise={reviewsPromise}>
      {({ data }) => (
        // Use data to render the reviews
      )}
    </Await>
  );
}
```

Con streaming SSR, los detalles de la idea aparecen inmediatamente mientras un esqueleto muestra dónde aparecerán las reseñas. Cuando las reseñas terminan de cargarse, reemplazan sin problemas al esqueleto. Esto hace que la página se sienta más rápida porque los usuarios pueden comenzar a leer la idea mientras las reseñas se cargan en segundo plano.

---

### Sección 5: Retardo de la entrada del usuario (Debouncing)

Cuando los usuarios escriben en una entrada de búsqueda, cada pulsación de tecla puede activar una nueva solicitud de API. Si alguien busca ideas relacionadas con la educación y escribe "Education" rápidamente, son nueve caracteres y probablemente nueve solicitudes de red independientes. La mayoría de estas solicitudes se desperdician porque el usuario aún no ha terminado de escribir.

Podemos ver este problema en acción desde la pestaña de red en el navegador:

> **Figura 8.3** – *Network requests while typing without debouncing*

Como podemos ver, se realizan 9 solicitudes de red mientras el usuario escribe. Esto desperdicia ancho de banda, genera una carga innecesaria en el servidor y puede provocar condiciones de carrera en las que las respuestas lleguen fuera de orden. Imagine si la respuesta para "Edu" llega después de la respuesta para "Education"; la interfaz de usuario mostraría resultados incorrectos, lo que representa una mala experiencia de usuario.

El **debouncing** resuelve esto esperando una pausa en la entrada del usuario antes de realizar la solicitud. En lugar de disparar en cada pulsación de tecla, esperamos hasta que el usuario deje de escribir durante una duración específica (generalmente 300–500 ms) y luego hacemos una sola solicitud con el valor final.

Para implementar el debounce en la entrada, comencemos creando un hook reutilizable `useDebouncedValue`:

```typescript
// src/hooks/use-debounced-value.ts
import { useEffect, useState } from 'react';

export function useDebouncedValue<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}
```

El hook acepta cualquier valor y un retraso en milisegundos. Así es como funciona: cuando el valor cambia, inicia un temporizador. Si el valor vuelve a cambiar antes de que se complete el temporizador, el temporizador se reinicia. Solo cuando el valor se mantiene estable durante todo el retraso, se actualiza el valor con retardo (*debounced*).

Ahora usemos este hook en nuestro hook de búsqueda y filtros:

```typescript
// src/features/ideas/hooks/use-search-and-filters.ts
export function useSearchAndFilters(debounceMs: number = 500) {
  const [urlSearchTerm, setUrlSearchTerm] = useQueryState(
    'search',
    parseAsString.withDefault(''),
  );

  const debouncedSearchTerm = useDebouncedValue(urlSearchTerm, debounceMs);

  return {
    searchTerm: urlSearchTerm,
    debouncedSearchTerm,
    params: {
      ...(debouncedSearchTerm && { search: debouncedSearchTerm }),
      // ...other params
    },
    setSearchTerm: setUrlSearchTerm,
    // ...other actions
  };
}
```

Aquí devolvemos dos valores diferentes, y esto es importante:
- `searchTerm` se actualiza inmediatamente cuando los usuarios escriben, lo que mantiene el campo de entrada receptivo; los usuarios ven aparecer sus caracteres al instante.
- `debouncedSearchTerm` solo se actualiza después de que el usuario hace una pausa, y usamos este valor retardado en nuestro objeto `params` para las solicitudes de API.

En el componente, la entrada de búsqueda se vincula directamente a `searchTerm`:

```tsx
// src/features/ideas/components/idea-search-and-filters.tsx
export function IdeaSearchAndFilters() {
  const {
    searchTerm,
    setSearchTerm,
    // ...
  } = useSearchAndFilters();

  return (
    <div className="space-y-4">
      <div className="relative">
        <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 h-4 w-4 text-muted-foreground" />
        <Input
          placeholder="Search ideas by title or description..."
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          className="pl-10"
        />
      </div>
      {/* ... */}
    </div>
  );
}
```

La entrada muestra lo que los usuarios escriben al instante, pero el objeto `params` utilizado por la consulta solo se actualiza después de que el usuario deja de escribir durante 500 ms:

```tsx
// src/app/routes/ideas/ideas.tsx
function Ideas() {
  const { params } = useSearchAndFilters();
  const ideasInfiniteQuery = useIdeasInfiniteQuery({
    params: params as GetAllIdeasData['query'],
  });
  // ...
}
```

Después de implementar debouncing, podemos ver la diferencia en la pestaña de red:

> **Figura 8.4** – *Network requests while typing with debouncing*

Como podemos ver, solo se realiza una solicitud de red después de que el usuario deja de escribir durante 500 ms. El debouncing es una de las optimizaciones más sencillas que podemos hacer, pero el impacto es significativo. Esto reduce las llamadas a la API de nueve a una por búsqueda, mejorando tanto el rendimiento del cliente como la carga del servidor.

---

### Sección 6: Optimización de grandes conjuntos de datos

Cuando se trata de grandes conjuntos de datos, el rendimiento puede convertirse en un cuello de botella tanto para el servidor como para el cliente. El servidor debe procesar potencialmente miles de registros, lo que aumenta el tiempo de respuesta y el uso de ancho de banda. El cliente debe procesar todos esos registros, lo que puede ser lento y requerir mucha memoria, especialmente en dispositivos móviles y de gama baja.

Podemos abordar estos desafíos con dos técnicas: **paginación**, que reduce la cantidad de datos transferidos, y **virtualización**, que reduce la cantidad de elementos de la lista renderizados en la página.

#### Paginación (Pagination)

En lugar de devolver todas las ideas a la vez, podemos implementar la paginación infinita para obtener un conjunto de ideas y luego obtener más ideas a medida que el usuario se desplaza o hace clic en un botón "Cargar más". De esta manera, los usuarios comienzan con un conjunto de datos pequeño y de carga rápida y pueden cargar más cuando lo necesitan.

> **Figura 8.5** – *Infinite pagination*

React Query proporciona el hook `useInfiniteQuery` específicamente para este patrón. Gestiona varias páginas de datos y sabe cuándo hay más páginas disponibles. Actualicemos nuestra API de ideas para admitir la carga infinita:

```typescript
// src/features/ideas/api/get-ideas.ts
export async function getIdeas(
  params?: GetAllIdeasData['query'],
): Promise<GetAllIdeasResponse> {
  const validatedData = zGetAllIdeasData.parse({ query: params });
  const response = await api.get<GetAllIdeasResponse>('/ideas', {
    params: { ...validatedData.query, limit: 10 },
  });
  return zGetAllIdeasResponse.parse(response);
}

export function getIdeasInfiniteQueryOptions(
  params?: GetAllIdeasData['query'],
) {
  return infiniteQueryOptions({
    queryKey: ideasQueryKeys.list(params),
    queryFn: ({ pageParam }) =>
      getIdeas({ ...params, page: pageParam.toString() }),
    getNextPageParam: ({ pagination }) => pagination.nextPage,
    initialPageParam: 1,
  });
}

export function useIdeasInfiniteQuery({
  params,
  options,
}: {
  params?: GetAllIdeasData['query'];
  options?: Omit<
    ReturnType<typeof getIdeasInfiniteQueryOptions>,
    'queryKey' | 'queryFn'
  >;
}) {
  return useInfiniteQuery({
    ...getIdeasInfiniteQueryOptions(params),
    ...options,
  });
}
```

Analicemos las partes clave:
- `limit: 10`: Solicitamos solo 10 ideas por página en lugar de todas las ideas a la vez. Esto mantiene cada solicitud rápida y la respuesta pequeña.
- `getNextPageParam`: La función extrae el número de la página siguiente de la respuesta de la API. React Query utiliza esto para saber cuándo hay más páginas para cargar. Si devuelve `undefined`, no hay más páginas.
- `initialPageParam: 1`: La primera página que se cargará cuando se ejecute la consulta.

Ahora usemos esto en la página de ideas:

```tsx
// src/app/routes/ideas/ideas.tsx
export async function loader({ request }: Route.LoaderArgs) {
  // ...
  await Promise.all([
    queryClient.prefetchInfiniteQuery(
      getIdeasInfiniteQueryOptions(ideasParams),
    ),
    queryClient.prefetchQuery(getTagsQueryOptions()),
  ]);

  return routerData({
    dehydratedState: dehydrate(queryClient),
  });
}

function Ideas() {
  const { params } = useSearchAndFilters();
  const ideasInfiniteQuery = useIdeasInfiniteQuery({
    params: params as GetAllIdeasData['query'],
  });

  const allIdeas =
    ideasInfiniteQuery.data?.pages.flatMap((page) => page.data) || [];

  return (
    <div className="container mx-auto px-4 py-8">
      <Seo
        title="Discover AI Ideas | AIdeas"
        description="Browse and explore innovative AI application ideas from the community"
      />
      <div className="mb-8">
        <h1 className="text-3xl font-bold mb-4">Discover AI Ideas</h1>
        <p className="text-muted-foreground mb-6">
          Browse and explore innovative AI application ideas from the community
        </p>
        <IdeaSearchAndFilters />
      </div>

      <IdeasList
        ideas={allIdeas}
        isLoading={ideasInfiniteQuery.isLoading && allIdeas.length === 0}
        emptyMessage="No ideas available yet"
        error={ideasInfiniteQuery.error}
      />

      {allIdeas.length > 0 && ideasInfiniteQuery.hasNextPage && (
        <div className="flex justify-center mt-8">
          <Button
            onClick={() => ideasInfiniteQuery.fetchNextPage()}
            disabled={ideasInfiniteQuery.isFetchingNextPage}
          >
            {ideasInfiniteQuery.isFetchingNextPage
              ? 'Loading more ideas...'
              : 'Load more ideas'}
          </Button>
        </div>
      )}
    </div>
  );
}
```

La matriz `pages` contiene todas las páginas que hemos cargado hasta ahora. Cada página tiene su propia matriz `data` de ideas. Usamos `flatMap` para combinar todas las ideas de todas las páginas en una sola matriz que podemos pasar a nuestro componente de lista.

Cuando el usuario hace clic en "Load more ideas", `fetchNextPage` carga la página siguiente y la agrega a la matriz `pages`. React Query maneja todo el almacenamiento en caché y la administración del estado por nosotros. El booleano `hasNextPage` nos dice si hay más páginas para cargar, por lo que podemos ocultar el botón cuando llegamos al final.

La paginación mejora el rendimiento del servidor y el tiempo de carga inicial, pero a medida que los usuarios cargan más páginas, podemos terminar con cientos de elementos en el DOM. Exploremos cómo podemos optimizar esto.

#### Virtualización de listas (List virtualization)

Incluso con paginación, los usuarios pueden cargar 10, 20 o 50 páginas de datos. Si cada página tiene 10 elementos, son 500 elementos DOM, cada uno con sus propios detectores de eventos, cálculos de diseño y uso de memoria. En dispositivos más lentos, esto puede hacer que la página se sienta lenta. Esto se puede demostrar inspeccionando el DOM en el navegador:

> **Figura 8.6** – *DOM inspection*

Como podemos ver, se renderizan más elementos DOM de los que el usuario puede ver a la vez. Esto puede ser un cuello de botella en el rendimiento, especialmente en dispositivos más lentos. Aquí es donde entra en juego la virtualización de listas.

La **virtualización de listas** es una técnica que solo renderiza los elementos actualmente visibles en la ventana gráfica (*viewport*). En lugar de crear elementos DOM para los 500 elementos de una lista, es posible que solo rendericemos los 10 que están visibles, más algunos adicionales para un desplazamiento suave. A medida que el usuario se desplaza, los elementos se montan y desmontan a medida que entran y salen del viewport.

> **Figura 8.7** – *List virtualization*

Usaremos la biblioteca `@tanstack/react-virtual` para implementar esto. La biblioteca maneja todo el cálculo matemático complejo de desplazamiento y el posicionamiento de elementos por nosotros:

```tsx
// src/features/ideas/components/virtualized-ideas-list.tsx
import { useWindowVirtualizer } from '@tanstack/react-virtual';

export function VirtualizedIdeasList({
  ideas,
  isLoading,
  emptyMessage,
  error,
}: VirtualizedIdeasListProps) {
  const virtualizer = useWindowVirtualizer({
    count: ideas?.length || 0,
    estimateSize: () => 150,
    overscan: 5,
  });

  // ...

  return (
    <Card>
      <CardContent className="p-0">
        <div
          style={{
            height: `${virtualizer.getTotalSize()}px`,
            width: '100%',
            position: 'relative',
          }}
        >
          {virtualizer.getVirtualItems().map((virtualItem) => {
            const idea = ideas[virtualItem.index];

            return (
              <div
                key={virtualItem.key}
                data-index={virtualItem.index}
                ref={virtualizer.measureElement}
                style={{
                  position: 'absolute',
                  top: 0,
                  left: 0,
                  width: '100%',
                  transform: `translateY(${virtualItem.start}px)`,
                }}
              >
                <div className="px-6 border-b border-border last:border-b-0">
                  <IdeaListItem idea={idea} />
                </div>
              </div>
            );
          })}
        </div>
      </CardContent>
    </Card>
  );
}
```

El hook `useWindowVirtualizer` toma tres opciones clave:
- `count`: El número total de elementos en la lista. El virtualizador necesita saber esto para calcular la altura total del desplazamiento.
- `estimateSize`: Una función que devuelve la altura estimada de cada elemento. Esto no necesita ser exacto, ya que el virtualizador medirá los tamaños reales a medida que se procesan los elementos. Una buena estimación ayuda con el diseño inicial y evita cambios de diseño (*layout shifts*) y desplazamientos bruscos durante las representaciones iniciales.
- `overscan`: Cuántos elementos renderizar fuera del área visible. Un valor más alto hace que el desplazamiento sea más suave (los elementos están listos antes de que sean visibles) pero procesa más elementos. 5 es un buen punto de partida.

El virtualizador nos brinda varios métodos que hacen posible la magia:
- `getTotalSize()`: Devuelve la altura total necesaria para contener todos los elementos. Usamos esto para la altura del contenedor para que la barra de desplazamiento tenga el tamaño correcto.
- `getVirtualItems()`: Devuelve solo los elementos que deben renderizarse en este momento. Esta es la clave de la virtualización: en lugar de iterar sobre las 500 ideas, solo iteramos sobre las 15-20 que están visibles.
- `measureElement`: Mide el tamaño real de cada elemento con una devolución de llamada de referencia (*ref callback*). Esto es importante porque las alturas de los elementos pueden variar.

Dado que la virtualización es una optimización del lado del cliente que depende de la posición de desplazamiento, debemos usar la lista normal durante el renderizado del lado del servidor porque el servidor no sabe qué es visible en el viewport ni cuál es la posición de desplazamiento. Podemos usar condicionalmente la lista virtualizada en el cliente después de la hidratación:

```tsx
// src/app/routes/ideas/ideas.tsx
function Ideas() {
  // ...
  const isClient = useIsClient();
  const ListComponent = isClient ? VirtualizedIdeasList : IdeasList;

  return (
    <div className="container mx-auto px-4 py-8">
      {/* ... */}
      <ListComponent
        ideas={allIdeas}
        isLoading={ideasInfiniteQuery.isLoading && allIdeas.length === 0}
        emptyMessage="No ideas available yet"
        error={ideasInfiniteQuery.error}
      />
      {/* ... */}
    </div>
  );
}
```

Podemos verificar que la virtualización está funcionando inspeccionando el DOM. Incluso con cientos de ideas cargadas, solo existe una pequeña cantidad de elementos DOM:

> **Figura 8.8** – *List virtualization DOM*

Como podemos ver, solo se representan los elementos visibles en el viewport. El resto se crea a medida que el usuario se desplaza, manteniendo el DOM ligero independientemente de cuántos elementos haya en la lista.

---

### Sección 7: Actualizaciones optimistas (Optimistic updates)

Cuando un usuario envía un formulario, normalmente tiene que esperar a que el servidor responda antes de ver sus cambios. Este viaje de ida y vuelta puede llevar algún tiempo dependiendo de las condiciones de la red y el tiempo de respuesta del servidor, lo que potencialmente hace que la aplicación se sienta lenta. Piense en publicar una reseña: hacemos clic en enviar, vemos una rueda giratoria de carga, esperamos al servidor y finalmente vemos aparecer nuestra reseña. Funciona, pero a veces parece lento.

Las **actualizaciones optimistas** resuelven esto mostrando inmediatamente el resultado esperado antes de que el servidor lo confirme. Cuando un usuario envía una reseña, la mostramos de inmediato como si ya hubiera tenido éxito. En la mayoría de los casos, el servidor confirma la acción momentos después y el usuario nunca nota la diferencia. La aplicación se siente instantánea.

El enfoque consta de tres partes:
1. **Actualizar inmediatamente**: Cuando el usuario envía, actualizar la UI como si la solicitud hubiera tenido éxito.
2. **Manejar errores**: Si la solicitud falla, revertir al estado anterior y mostrar un error.
3. **Sincronizar con el servidor**: Cuando la solicitud tiene éxito, reemplazar los datos optimistas con datos reales del servidor.

Implementemos actualizaciones optimistas para crear reseñas.

Primero, manejamos la actualización optimista en `onMutate`. Esta función de callback se ejecuta antes de que la solicitud se envíe al servidor:

```typescript
// src/features/reviews/api/create-review.ts
export function useCreateReviewMutation({
  options,
  onSuccess,
  onError,
  ideaId,
}: {
  options?: Omit<
    UseMutationOptions<
      CreateReviewResponse,
      Error,
      CreateReviewData['body']
    >,
    'mutationFn'
  >;
  onSuccess: () => void;
  onError: () => void;
  ideaId: string;
}) {
  const queryClient = useQueryClient();
  const user = useUser();

  return useMutation({
    ...getCreateReviewMutationOptions(),
    ...options,
    onMutate: async (newReview) => {
      // Cancel any outgoing refetches to prevent them from overwriting our optimistic update
      await queryClient.cancelQueries({
        queryKey: reviewsQueryKeys.byIdea(ideaId),
      });
      await queryClient.cancelQueries({
        queryKey: reviewsQueryKeys.current(),
      });

      // Snapshot the previous values
      const previousReviewsByIdea =
        queryClient.getQueryData<GetReviewsByIdeaResponse>(
          reviewsQueryKeys.byIdea(ideaId),
        );
      const previousCurrentReviews =
        queryClient.getQueryData<GetReviewsByIdeaResponse>(
          reviewsQueryKeys.current(),
        );

      // Optimistically update the cache with the new review
      if (user) {
        const optimisticReview: Review = {
          id: `temp-${Date.now()}`,
          content: newReview.content,
          rating: newReview.rating,
          authorId: user.id,
          author: {
            username: user.username,
            email: user.email,
            id: user.id,
          },
          ideaId,
          createdAt: new Date().toISOString(),
          updatedAt: new Date().toISOString(),
        };

        queryClient.setQueryData<GetReviewsByIdeaResponse>(
          reviewsQueryKeys.byIdea(ideaId),
          (old) => ({
            data: old?.data
              ? [optimisticReview, ...old.data]
              : [optimisticReview],
          }),
        );

        queryClient.setQueryData<GetReviewsByIdeaResponse>(
          reviewsQueryKeys.current(),
          (old) => ({
            data: old?.data
              ? [optimisticReview, ...old.data]
              : [optimisticReview],
          }),
        );
      }

      // Return context with the previous values for rolling back if the request fails
      return { previousReviewsByIdea, previousCurrentReviews };
    },
    // ...
  });
}
```

Analicemos lo que está sucediendo aquí. La función de callback `onMutate` se ejecuta antes de que comience la mutación, lo que nos da la oportunidad de actualizar la interfaz de usuario de inmediato:
- **Cancelar consultas en curso**: Cancela cualquier consulta que pueda estar obteniendo reseñas. Si no hacemos esto, una nueva búsqueda pendiente que ocurra después de nuestra actualización optimista podría sobrescribirla con datos obsoletos, lo que provocaría que la interfaz de usuario se revierta brevemente.
- **Instantánea de valores anteriores**: Guarda los datos de caché actuales para que podamos restaurarlos si la solicitud falla. Este es nuestro plan de reversión (*rollback*).
- **Crear reseña optimista**: Construye un objeto de reseña que se parece a lo que devolverá el servidor. Usamos un ID temporal porque aún no conocemos el ID real.
- **Actualizar la caché**: Agrega la reseña optimista a la caché. React Query volverá a renderizar inmediatamente cualquier componente que use estos datos.
- **Devolver contexto**: Devuelve los valores anteriores para que podamos acceder a ellos en `onError` si necesitamos revertir.

A continuación, manejamos los errores y el éxito:

```typescript
export function useCreateReviewMutation({
  // ...
}) {
  const queryClient = useQueryClient();
  const user = useUser();

  return useMutation({
    // ...
    onError: (_err, _newReview, context) => {
      // Rollback to the previous values on error
      if (context?.previousReviewsByIdea) {
        queryClient.setQueryData(
          reviewsQueryKeys.byIdea(ideaId),
          context.previousReviewsByIdea,
        );
      }
      if (context?.previousCurrentReviews) {
        queryClient.setQueryData(
          reviewsQueryKeys.current(),
          context.previousCurrentReviews,
        );
      }
      onError();
    },
    onSuccess: () => {
      // Refetch to get the server data with the real ID
      queryClient.invalidateQueries({
        queryKey: reviewsQueryKeys.byIdea(ideaId),
      });
      queryClient.invalidateQueries({
        queryKey: reviewsQueryKeys.current(),
      });
      onSuccess();
    },
  });
}
```

Si la solicitud falla, restauramos los datos de caché anteriores del contexto que devolvimos en `onMutate`. La reseña optimista desaparece y llamamos a `onError` para que el componente pueda mostrar un mensaje de error.

Si la solicitud tiene éxito, invalidamos las consultas para volver a obtenerlas del servidor. Esto reemplaza nuestra reseña optimista (con su ID temporal) con la reseña real del servidor. El usuario no notará este intercambio porque la actualización se realiza en segundo plano y la reseña permanece en su lugar, pero ahora tiene el ID correcto y cualquier modificación del lado del servidor.

La experiencia del usuario es mucho mejor ahora: ven aparecer su reseña inmediatamente cuando la envían. Si algo sale mal, la reseña desaparece y ven un mensaje de error. La mayor parte del tiempo, el servidor confirma la acción y los usuarios ni siquiera notan la nueva solicitud en segundo plano que intercambia los datos reales.

---

### Sección: Resumen

En este capítulo, exploramos varias técnicas para hacer que nuestra aplicación React sea más rápida y receptiva. Aprendimos a usar React DevTools para identificar problemas de rendimiento y luego abordamos esos problemas con optimizaciones específicas.

Comenzamos con las mejores prácticas de gestión del estado: colocar el estado (*collocating state*) y mantener los componentes enfocados. Cuando el estado reside cerca de donde se usa, menos componentes se vuelven a renderizar cuando cambia.

Luego analizamos la división de código y la carga diferida (*code splitting* y *lazy loading*) para reducir los tamaños de los paquetes iniciales. Al cargar código a petición, los usuarios solo descargan lo que necesitan para la página actual.

La transmisión de contenido lento durante el SSR (*Streaming*) nos permitió mostrar contenido de forma progresiva en lugar de esperar todos los datos. El contenido rápido aparece de inmediato, mientras que el contenido más lento se carga en segundo plano.

El debouncing redujo las llamadas a la API innecesarias cuando los usuarios escriben en los campos de búsqueda. En lugar de 9 solicitudes por escribir "Education", hacemos solo 1 solicitud después de que el usuario hace una pausa.

Para grandes conjuntos de datos, combinamos la paginación con la virtualización de listas. La paginación mantiene las respuestas de la API pequeñas y rápidas. La virtualización mantiene el DOM ligero al renderizar solo los elementos visibles, sin importar cuántos elementos haya cargado el usuario.

Finalmente, las actualizaciones optimistas hicieron que las mutaciones se sintieran instantáneas al mostrar los cambios antes de la confirmación del servidor. La interfaz de usuario se actualiza inmediatamente y nos sincronizamos con el servidor en segundo plano.

Estas técnicas se complementan entre sí. Una aplicación bien optimizada utiliza la herramienta adecuada para cada situación: debouncing para la entrada del usuario, paginación para listas grandes, streaming para datos lentos y actualizaciones optimistas para mutaciones. El objetivo es siempre el mismo: hacer que la aplicación se sienta instantánea y receptiva para los usuarios.
