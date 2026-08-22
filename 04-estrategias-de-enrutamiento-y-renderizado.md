# Parte 1: Fundamentos de Arquitectura en React

## Capítulo 4: Estrategias de Enrutamiento y Renderizado

### Sección: Introducción

Cuando un usuario navega a la URL de nuestra aplicación, la aplicación debe decidir qué interfaz de usuario (UI) se le debe mostrar. Aquí es donde entra en juego el enrutamiento (*routing*). Más allá de simplemente mostrar la página correcta, también debemos considerar cómo y cuándo se renderiza esa página: si en el servidor, en el navegador o en una combinación de ambos. Estas decisiones pueden tener un impacto significativo en el rendimiento, la experiencia del usuario y el SEO.

Cubriremos los siguientes temas:

- Enrutamiento con React Router.
- Estrategias de renderizado.
- Adición de meta tags a las páginas.
- Adición de layouts a las páginas.

Al final de este capítulo, tendremos una sólida comprensión de cómo funciona el enrutamiento en las aplicaciones React modernas, cómo configurar rutas de manera efectiva y cómo elegir la estrategia de renderizado adecuada para cada página con el fin de optimizar el rendimiento y la experiencia del usuario.

---

### Sección: Requisitos técnicos

Antes de comenzar, necesitamos configurar nuestro proyecto. Para desarrollar nuestro proyecto, necesitamos las siguientes herramientas instaladas en nuestra computadora:

- **Node.js versión 24 o superior**: npm versión 11 o superior se incluye con Node. Podemos confirmar esto ejecutando `node -v` y `npm -v` en la terminal. Hay múltiples formas de instalar Node.js y npm. Aquí hay un artículo útil que entra en más detalles: [https://www.nodejsdesignpatterns.com/blog/5-ways-to-install-node-js](https://www.nodejsdesignpatterns.com/blog/5-ways-to-install-node-js).
- **VS Code** (opcional): un editor popular para JavaScript y TypeScript. Es de código abierto, tiene un sólido soporte para TypeScript y ofrece muchas extensiones. Se puede descargar desde [https://code.visualstudio.com](https://code.visualstudio.com/).

El código de este libro está disponible en el repositorio del libro. Para acceder al enlace del repositorio, siga los pasos en la sección "Descargar los archivos de código de ejemplo" en el Prefacio. Clónelo e ingrese a la raíz del repositorio:

```bash
git clone https://github.com/PacktPublishing/React-Application-Architecture-for-Production-Second-Edition.git
```

El repositorio contiene carpetas de capítulos con el código para cada capítulo, junto con una carpeta compartida `api` que incluye el servidor API utilizado en todos los capítulos.

Estamos trabajando en el Capítulo 4, así que navegue al directorio `chapter-04`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-04
```

A continuación, instale las dependencias:

```bash
npm install
```

También necesitamos proporcionar las variables de entorno:

```bash
cp .env.example .env
```

En este punto, el frontend debería estar listo y ejecutándose en [http://localhost:5173](http://localhost:5173/).

Ahora deberíamos tener el frontend listo. Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: Enrutamiento con React Router

El enrutamiento en React Router es muy sencillo. Todo comienza con un archivo de configuración de rutas.

#### Configuración de rutas en React Router

En React Router, podemos configurar las rutas en el archivo `src/app/routes.ts`. Este es un archivo especial que React Router espera encontrar en el directorio `src/app` y lo utiliza para administrar las rutas de la aplicación.

He aquí un ejemplo sencillo:

```typescript
// src/app/routes.ts
import {
  type RouteConfig,
  route,
} from '@react-router/dev/routes';

export default [
  route('/', './routes/home.tsx'),
] satisfies RouteConfig;
```

Definimos las rutas usando la función `route`. El primer argumento es la ruta (*path*) de la ruta y el segundo argumento es la ruta al módulo de la ruta. En este ejemplo, el path de la ruta es `/` y el módulo de la ruta se define en `./routes/home.tsx`.

Pero, ¿cómo se ve un módulo de ruta?

React Router espera que un módulo de ruta exporte el componente de UI de la página como la exportación por defecto (*default export*), por lo que se vería algo así:

```tsx
// src/app/routes/home.tsx
export default function HomePage() {
  return <div>Welcome to the home page!</div>;
}
```

Ahora, si el usuario navega a `/`, se renderizará el componente `HomePage` y se mostrará el texto `Welcome to the home page!`.

Pero, ¿qué pasaría si tuviéramos una página que necesitara tener una ruta dinámica? Por ejemplo, la página de detalles de una idea. En tales casos, tendríamos una ruta como esta: `/ideas/1`, donde `1` es el ID de la idea. Dado que podría haber muchas más ideas con diferentes IDs, sería muy poco práctico definir una ruta separada para cada idea, por lo que tendríamos que usar una ruta dinámica en su lugar.

En ese caso, podríamos definir la ruta de esta manera:

```typescript
// src/app/routes.ts
export default [
  route('/ideas/:id', './routes/ideas/idea.tsx'),
] satisfies RouteConfig;
```

Esta configuración definiría una ruta que coincide con cualquier ruta que comience con `/ideas/`, y `:id` es un parámetro dinámico que se pasará al componente.

```tsx
// src/app/routes/ideas/idea.tsx
export default function IdeaPage(props: Route.ComponentProps) {
  const ideaId = props.params.id;
  return <div>Idea {ideaId}</div>;
}
```

Esto significaría que cada vez que el usuario navegue a `/ideas/1`, el componente `IdeaPage` se renderizará y el `id` se pasará como una prop al componente a través de `props.params.id`.

Una vez que tenemos las rutas configuradas, necesitamos un mecanismo para navegar entre las páginas de la aplicación. No queremos escribir la URL en el navegador cada vez que queramos navegar a una página; existe una mejor manera.

#### Navegación entre páginas

Para definir enlaces entre las páginas en aplicaciones web, normalmente usamos la etiqueta `<a>` para enlazar a otras páginas.

En las aplicaciones multipágina tradicionales, hacer clic en un enlace hace que el navegador solicite un documento HTML completamente nuevo del servidor. Esto da como resultado una recarga visible de la página e interrumpe la experiencia del usuario.

Los frameworks modernos como React Router resuelven este problema mediante el uso del **enrutamiento del lado del cliente** (*client-side routing*). Cuando un usuario hace clic en un enlace, JavaScript intercepta la navegación, actualiza la URL en el navegador y luego carga y renderiza el componente apropiado sin solicitar un nuevo documento HTML del servidor. Esto crea una experiencia fluida, similar a la de una aplicación nativa, ya que no vemos la recarga completa de la página.

Esto es posible gracias a los componentes `Link` y `NavLink` que permiten definir enlaces entre páginas de forma declarativa.

##### Uso de Link para navegación básica
El componente `Link` es la forma más común de navegar entre páginas. Renderiza una etiqueta de ancla (`<a>`) que intercepta los clics para evitar recargas completas de la página:

```tsx
// src/components/navigation.tsx
import { Link } from 'react-router';

<Link to="/" className="text-xl font-bold">
  AIdeas
</Link>
```

Cuando un usuario hace clic en este enlace, React Router actualiza la URL a `/` y renderiza el componente de ruta correspondiente sin recargar la página. La prop `to` especifica la ruta de destino.

##### Uso de NavLink para navegación con estados activos
El componente `NavLink` es similar al componente `Link`, pero también lo amplía con la capacidad de aplicar estilos según si el enlace coincide con la ruta actual. Esto es muy útil para menús de navegación donde queremos resaltar la página actual:

```tsx
// src/components/navigation.tsx
import { NavLink } from 'react-router';

<NavLink
  to="/ideas"
  end
  className={({ isActive }) =>
    cn(
      'flex items-center gap-2 text-sm hover:text-primary px-3 py-2 rounded-md',
      isActive && 'font-semibold',
    )
  }
>
  <Lightbulb className="h-4 w-4" />
  Discover Ideas
</NavLink>
```

La prop `className` acepta una función que recibe un booleano `isActive`. Cuando la URL actual coincide con la ruta `to`, `isActive` es `true`, lo que nos permite aplicar diferentes estilos. En este ejemplo, hacemos que el texto esté en negrita cuando el enlace está activo.

Observe la prop `end` en este `NavLink`. De forma predeterminada, `NavLink` considera que una ruta está "activa" si la URL actual comienza con la ruta `to`. Esto significa que `/ideas/123` marcaría tanto `/ideas` como `/ideas/123` como activas. La prop `end` le dice a `NavLink` que solo considere el enlace activo si es una coincidencia exacta, evitando que la ruta de índice de ideas se resalte al ver subrutas.

`Link` y `NavLink` activan la navegación cuando el usuario hace clic en el enlace, pero ¿qué pasa si queremos navegar mediante programación en respuesta a acciones del usuario distintas a hacer clic en un enlace, como después de enviar un formulario o al manejar el clic de un botón?

##### Uso de useNavigate para la navegación programática
React Router proporciona el hook `useNavigate`, que se puede utilizar para navegar mediante programación. Veamos un ejemplo sencillo:

```tsx
import { useNavigate } from 'react-router';

function MyComponent() {
  const navigate = useNavigate();

  const handleSubmit = async (data) => {
    await saveData(data);
    // Navigate to success page
    navigate('/success');
  };

  return <form onSubmit={handleSubmit}>...</form>;
}
```

El hook `useNavigate` devuelve una función que se puede usar para navegar a una ruta diferente. La función toma la ruta como argumento y navega hacia ella.

Ahora que tenemos una comprensión básica de cómo funciona el enrutamiento en React Router, pasemos a qué estrategias de renderizado podemos usar para construir las páginas de nuestra aplicación.

---

### Sección 2: Estrategias de renderizado

Al pensar en las páginas de nuestra aplicación, debemos pensar en sus necesidades para comprender mejor cómo deben renderizarse. Algunos factores a considerar son: frecuencia de actualización del contenido de la página, número de páginas, requisitos de SEO, requisitos de rendimiento, infraestructura y si el contenido de la página es público o privado.

Podemos elegir algunas de las siguientes estrategias de renderizado:
- **Server-Side Rendering (SSR)** (Renderizado del lado del servidor).
- **Client-Side Rendering (CSR)** (Renderizado del lado del cliente).
- **Hybrid Rendering (SSR + CSR)** (Renderizado híbrido).
- **Static Pre-rendering** (Pre-renderizado estático).

Profundizaremos en cada estrategia implementándola en nuestra aplicación para aprender más sobre por qué usaríamos cada una de ellas.

#### Renderizado en el lado del servidor (SSR)

El renderizado del lado del servidor (SSR) significa que el contenido de la página se genera en el servidor para cada solicitud. Esto nos permite obtener datos actualizados de nuestra base de datos o API y renderizar contenido personalizado sin dejar de proporcionar cargas de página iniciales rápidas y un excelente SEO.

Visualicemos cómo funciona el renderizado del lado del servidor:

> **Figura 4.1** – *Server-side rendering flow*

Cada vez que un usuario visita una página con SSR, el servidor obtiene los datos de la API y genera el contenido de la página HTML. El navegador recibe el HTML completo y lo muestra inmediatamente, luego se carga JavaScript para hacer que la página sea interactiva.

##### ¿Cuáles son los principales beneficios de usar SSR?
- **Optimizado para SEO**: Los motores de búsqueda ven el contenido completo ya que todo está renderizado previamente en el servidor.
- **Carga percibida rápida**: El contenido es visible inmediatamente sin necesidad de esperar a que se cargue JavaScript.
- **Datos frescos**: Siempre actualizados desde la base de datos o API, ya que los datos se obtienen en el servidor en cada solicitud.
- **Funciona sin JavaScript**: El contenido es visible incluso si JavaScript falla o está deshabilitado.

Entonces, ¿cuándo deberíamos usar SSR? SSR es ideal para páginas que necesitan contenido dinámico y actualizado con buen SEO, como una página de detalles de producto en una plataforma de comercio electrónico, una página de perfil en una plataforma de red social, etc.

En el contexto de nuestra aplicación, la página de detalles de la idea es un gran ejemplo de una página que necesita SSR porque necesita mostrar los detalles de la idea y las reseñas, que pueden cambiar con frecuencia, y necesita ser compatible con SEO.

##### Creación de una página de detalles de idea renderizada en el servidor
Dado que estamos renderizando la página en el servidor, necesitamos una forma de cargar todos los datos allí y pasarlos a la página:

```typescript
// src/app/routes/ideas/idea.tsx
export async function loader({ params }: Route.LoaderArgs) {
  const [idea, reviews] = await Promise.all([
    getIdeaById(params.id),
    getReviewsByIdea({ id: params.id }),
  ]);

  return routerData({
    idea,
    reviews,
  });
}
```

En React Router, esto se puede hacer mediante la función `loader`, que se exporta desde el módulo de ruta y se ejecuta en el lado del servidor antes de que se renderice el componente. Nos permite obtener y proporcionar los datos para el componente de la página. El `loader` recibe `params.id` de la ruta URL `/ideas/:id`, obtiene datos de nuestra API y los pasa al componente:

```tsx
export default function IdeaDetailPage({ loaderData }: Route.ComponentProps) {
  const idea = loaderData?.idea;
  const reviews = loaderData?.reviews?.data;

  return (
    <div className="container mx-auto px-4 py-8">
      {/* ... */}
      <div className="max-w-4xl mx-auto">
        <IdeaDetails idea={idea} currentUser={null} />
        <div className="space-y-6">
          <div className="flex items-center justify-between">
            <h2 className="text-xl font-semibold">
              Reviews ({reviews?.length || 0})
            </h2>
          </div>
          <ReviewsList
            reviews={reviews}
            emptyMessage="No reviews yet. Be the first to review this idea!"
          />
        </div>
      </div>
    </div>
  );
}
```

Luego, el componente recibe los datos de la función loader a través de la prop `loaderData` y puede usarlos para renderizar el contenido de la página.

Otra gran ventaja aquí es que todo el módulo de ruta tiene seguridad de tipos mediante los tipos de TypeScript provenientes de `./+types/idea`, que React Router genera automáticamente.

¿Pero qué pasa si algo sale mal con el loader y arroja un error, o la solicitud falla? Para manejar errores de los loaders, podemos exportar `ErrorBoundary` desde el módulo de ruta:

```tsx
export function ErrorBoundary({ error }: { error: Error }) {
  return (
    <div className="container mx-auto px-4 py-8 max-w-3xl">
      {/* ... */}
    </div>
  );
}
```

Si la función loader arroja un error, se renderizará el componente `ErrorBoundary` y el error se mostrará al usuario.

Una vez creado el módulo de ruta, debemos registrarlo en el archivo `src/app/routes.ts`:

```typescript
// src/app/routes.ts
export default [
  // ...
  route('/ideas/:id', './routes/ideas/idea.tsx'),
] satisfies RouteConfig;
```

Ahora, si navegamos a `/ideas/1`, se renderizará el componente `IdeaDetailPage` y se mostrarán los detalles de la idea.

> **Figura 4.2** – *Server-side rendered idea detail page*

Para verificar que SSR está funcionando, podemos deshabilitar JavaScript en el navegador y recargar la página. Todo el contenido debería seguir siendo visible.

> **Figura 4.3** – *Server-side rendered idea detail page without JavaScript*

SSR es potente, pero a veces no necesitamos SEO ni visibilidad inmediata del contenido. Para las páginas autenticadas detrás de un inicio de sesión, el renderizado del lado del cliente es más que suficiente.

#### Renderizado en el lado del cliente (CSR)

El renderizado del lado del cliente (CSR) envía el HTML mínimo desde el servidor y obtiene los datos mediante JavaScript después de que se carga la página. Esto es ideal para páginas autenticadas donde el SEO no importa y queremos reducir la carga del servidor.

Así es como funciona CSR en nuestra aplicación:

> **Figura 4.4** – *CSR flow*

Cuando un usuario visita `/dashboard/ideas`, el servidor envía un HTML mínimo. JavaScript se carga, el contenido de la página se renderiza y luego el componente obtiene los datos. La página muestra el estado de carga inicialmente y luego actualiza el contenido de la página cuando llegan los datos.

Algunos de los beneficios de usar CSR son los siguientes:
- **Reduce la carga del servidor**: No hay renderizado del servidor por solicitud; solo necesitamos enviar el HTML mínimo al cliente.
- **Infraestructura más simple**: No es necesario configurar un servidor complejo para el renderizado, lo cual es excelente para reducir los costos de ejecución de la aplicación.

Algunas de las desventajas de usar CSR son las siguientes:
- Los usuarios ven estados de carga en lugar del contenido inicialmente, lo que no es una experiencia tan óptima como ver el contenido de inmediato.
- Peor SEO (aceptable para páginas que requieren autenticación) ya que el contenido de la página no se genera en el servidor.
- Requiere que JavaScript esté habilitado en el navegador. Si JavaScript está deshabilitado, el contenido de la página no será visible.

Entonces, ¿cuándo deberíamos usar CSR? CSR es mejor para páginas donde el SEO no es una preocupación y queremos reducir la carga del servidor. Nuestras páginas de panel (`/dashboard/ideas` y `/dashboard/reviews`) muestran contenido específico del usuario que no necesita SEO y está protegido por autenticación.

##### Creación de una página de panel renderizada en el cliente
La página de ideas del panel muestra las ideas del usuario actual. En lugar de obtener datos en un loader, obtiene datos en el cliente mediante un custom hook:

```tsx
// src/app/routes/dashboard/ideas/ideas.tsx
import { useCurrentUserIdeasQuery } from '@/features/ideas/api/get-current-user-ideas';
import { IdeasList } from '@/features/ideas/components/ideas-list';

export default function MyIdeasPage() {
  const ideasQuery = useCurrentUserIdeasQuery();
  const ideas = ideasQuery.data?.data;

  return (
    <div className="container mx-auto px-4 py-8">
      <div className="max-w-4xl mx-auto space-y-6">
        <div className="flex items-center justify-between">
          <div>
            <h1 className="text-3xl font-bold mb-2">My Ideas</h1>
            <p className="text-muted-foreground">
              Manage and track your submitted ideas
            </p>
          </div>
        </div>
        <IdeasList
          ideas={ideas}
          isLoading={ideasQuery.isLoading}
          emptyMessage="You haven't created any ideas yet."
          error={ideasQuery.error}
        />
      </div>
    </div>
  );
}
```

El componente `MyIdeasPage` es muy simple, ya que solo obtiene datos en el cliente usando un hook personalizado y renderiza el contenido de la página.

Ahora que tenemos el módulo de ruta para esta página, debemos registrarlo en el archivo `src/app/routes.ts`:

```typescript
// src/app/routes.ts
export default [
  // ...
  route('/dashboard/ideas', './routes/dashboard/ideas/ideas.tsx'),
] satisfies RouteConfig;
```

Si navegamos a `/dashboard/ideas`, se renderizará el componente `MyIdeasPage` y se mostrarán las ideas del usuario actual.

> **Figura 4.5** – *Client-rendered dashboard ideas page*

Para verificar lo que se muestra inicialmente, podemos deshabilitar JavaScript en el navegador y recargar la página.

> **Figura 4.6** – *Client-rendered dashboard ideas page without JavaScript*

Inicialmente, solo vemos el estado de carga y luego, una vez que los datos se obtienen en el lado del cliente, se actualiza el contenido de la página.

A veces necesitamos lo mejor de ambos mundos: contenido inmediato del servidor más obtención de datos adicional en el lado del cliente. Ahí es donde entra el renderizado híbrido.

#### Renderizado híbrido (SSR + CSR)

El renderizado híbrido es una combinación de SSR y CSR. Nos permite tener lo mejor de ambos mundos: contenido inmediato del servidor más obtención de datos adicional en el lado del cliente.

Así es como funciona el renderizado híbrido en nuestra aplicación:

> **Figura 4.7** – *Hybrid rendering flow*

Cuando un usuario visita `/profile/johndoe`, el loader del servidor obtiene los datos del perfil y renderiza HTML con los detalles completos del perfil. El navegador muestra esto inmediatamente. Después de que JavaScript se hidrata, el componente de la página se renderiza y el resto de los datos se obtienen en el lado del cliente, mostrando estados de carga hasta que llegan los datos.

El renderizado híbrido es ideal para páginas que necesitan tanto visibilidad inmediata del contenido crítico como contenido adicional que se puede obtener en el lado del cliente. Estos son los casos de uso principales:
- Páginas públicas que necesitan SEO pero también muestran contenido personalizado.
- Páginas con contenido crítico (renderizado en servidor) y contenido complementario (renderizado en cliente).
- Equilibrio entre rendimiento y funcionalidad.

Nuestra página de perfil (`/profile/:username`) utiliza renderizado híbrido por las siguientes razones:
- La información del perfil debe ser visible inmediatamente para el SEO.
- Las ideas y reseñas del usuario pueden cargarse progresivamente en el cliente.

Veamos cómo se puede implementar esto en nuestra aplicación.

##### Creación de una página de perfil híbrida
La página de perfil carga datos críticos en el servidor (información de perfil) y datos adicionales de ideas y reseñas que se pueden obtener en el lado del cliente.

Primero, necesitamos crear el módulo de ruta para la página de perfil:

```tsx
// src/app/routes/profile.tsx
import { data as routerData, Link } from 'react-router';
import { ErrorMessage } from '@/components/error-message';
import { Button } from '@/components/ui/button';
import { UserIdeas } from '@/features/ideas/components/user-ideas';
import { getProfileByUsername } from '@/features/profile/api/get-profile-by-username';
import { ProfileDetails } from '@/features/profile/components/profile-details';
import { UserReviews } from '@/features/reviews/components/user-reviews';
import type { Route } from './+types/profile';

export async function loader({ params }: Route.LoaderArgs) {
  const profile = await getProfileByUsername(params.username);

  return routerData({
    profile,
  });
}

export default function ProfilePage({
  params,
  loaderData,
}: Route.ComponentProps) {
  const profile = loaderData?.profile;

  return (
    <div className="container mx-auto px-4 py-8">
      <div className="max-w-4xl mx-auto">
        <ProfileDetails profile={profile} />
        <div className="mb-8">
          <UserIdeas username={params.username} />
        </div>
        <UserReviews username={params.username} />
      </div>
    </div>
  );
}
```

Como podemos ver, los datos del perfil se obtienen en la función loader en el lado del servidor y luego se pasan al componente a través de la prop `loaderData`.

Los componentes responsables de obtener y renderizar ideas y reseñas son componentes del lado del cliente:

```tsx
// src/features/ideas/components/user-ideas.tsx
import { useIdeasByUserQuery } from '../api/get-ideas-by-user';
import { IdeasList } from '@/features/ideas/components/ideas-list';

export function UserIdeas({ username }: { username: string }) {
  const ideasQuery = useIdeasByUserQuery({ username });
  const ideas = ideasQuery.data?.data;

  return (
    <div>
      <h2 className="text-xl font-semibold mb-6">
        Ideas by {username} ({ideas?.length || 0})
      </h2>
      <IdeasList
        ideas={ideas}
        isLoading={ideasQuery.isLoading}
        emptyMessage={`${username} hasn't shared any ideas yet.`}
        error={ideasQuery.error}
      />
    </div>
  );
}
```

Asimismo, el componente `UserReviews`:

```tsx
// src/features/reviews/components/user-reviews.tsx
import { useReviewsByUserQuery } from '../api/get-reviews-by-user';
import { ReviewsList } from '@/features/reviews/components/reviews-list';

export function UserReviews({ username }: { username: string }) {
  const reviewsQuery = useReviewsByUserQuery({ username });
  const reviews = reviewsQuery.data?.data;

  return (
    <div>
      <h2 className="text-xl font-semibold mb-6">
        Reviews by {username} ({reviews?.length || 0})
      </h2>
      <ReviewsList
        reviews={reviews}
        isLoading={reviewsQuery.isLoading}
        showIdeaTitle
        emptyMessage={`${username} hasn't written any reviews yet.`}
        error={reviewsQuery.error}
      />
    </div>
  );
}
```

Ambos componentes obtienen datos en el cliente mediante un hook personalizado. Muestran estados de carga mientras realizan la petición y se actualizan cuando llegan los datos. Esto es ideal, ya que queremos cargar los datos del perfil lo antes posible y luego cargar los datos de ideas y reseñas progresivamente en el lado del cliente.

Ahora que tenemos el módulo de ruta para esta página, debemos registrarlo en el archivo `src/app/routes.ts`:

```typescript
// src/app/routes.ts
export default [
  // ...
  route('/profile/:username', './routes/profile.tsx'),
] satisfies RouteConfig;
```

Si navegamos a `/profile/johndoe`, se renderizará el componente `ProfilePage` y se mostrarán los detalles del perfil.

> **Figura 4.8** – *Hybrid-rendered profile page*

Para verificar lo que se muestra inicialmente, podemos deshabilitar JavaScript en el navegador y recargar la página.

> **Figura 4.9** – *Hybrid-rendered profile page without JavaScript*

Como podemos ver, los datos del perfil son visibles, pero las ideas y reseñas no lo son, por lo que solo podemos ver los estados de carga. Una vez que los datos se obtienen en el lado del cliente, se actualiza el contenido de la página.

Pero, ¿qué pasa si tenemos páginas que son estáticas, por lo que el contenido de la página no debe generarse en cada solicitud? Ahí es donde entra el pre-renderizado estático.

#### Pre-renderizado estático (Static pre-rendering)

Las páginas pre-renderizadas estáticas son páginas que se generan en tiempo de compilación y se sirven como archivos HTML. Se cargan rápidamente, funcionan sin JavaScript y son excelentes para contenidos que no cambian con frecuencia.

Veamos cómo funciona visualmente el pre-renderizado estático:

> **Figura 4.10** – *Pre-rendering flow*

En el momento de la compilación (*build time*), obtenemos los datos (si es necesario) para la página y generamos el contenido de la página HTML, que se servirá como un archivo estático. Luego, el navegador cargará el archivo HTML y mostrará el contenido.

El pre-renderizado es ideal para páginas con contenido estático o que cambia rara vez y que se benefician de tiempos de carga rápidos y buen SEO. Estos son los casos de uso principales:
- Páginas de marketing y páginas de destino (*landing pages*) con contenido estático.
- Publicaciones de blog y documentación que no cambian con frecuencia.
- Páginas que no requieren datos específicos del usuario.
- Contenido que es el mismo para todos los visitantes.

Nuestras páginas de inicio y de información sobre nosotros (*home* y *about*) son candidatas perfectas para el pre-renderizado porque muestran contenido de marketing estático que es idéntico para todos los visitantes.

##### Creación de páginas home y about pre-renderizadas
Nuestras páginas de inicio y de acerca de son rutas estándar con un componente que renderiza la UI:

```tsx
// src/app/routes/home.tsx
export default function HomePage() {
  // ...
}
```

También la página de acerca de:

```tsx
// src/app/routes/about.tsx
export default function AboutPage() {
  // ...
}
```

Luego necesitamos registrar las rutas en el archivo `src/app/routes.ts`:

```typescript
// src/app/routes.ts
export default [
  // ...
  index('routes/home.tsx'),
  route('/about', './routes/about.tsx'),
] satisfies RouteConfig;
```

Para habilitar el pre-renderizado, configuramos React Router para generar HTML en tiempo de compilación en el archivo `react-router.config.ts`:

```typescript
// react-router.config.ts
import type { Config } from '@react-router/dev/config';

export default {
  ssr: true,
  appDirectory: 'src/app',
  async prerender() {
    return ['/', '/about'];
  },
} satisfies Config;
```

Le estamos indicando a React Router que pre-renderice las páginas de inicio y acerca de en el momento de la compilación. Esto generará los archivos HTML para las páginas de inicio y acerca de y los almacenará en el directorio de compilación, listos para ser servidos como archivos HTML pre-renderizados.

Si ejecutamos el comando `npm run build`, veremos que los archivos HTML para las páginas de inicio y acerca de se generan en el directorio de compilación.

> **Figura 4.11** – *Pre-rendered home and about page files*

Como podemos ver, los archivos HTML se generan en el directorio de compilación y están listos para ser servidos como archivos HTML pre-renderizados.

Ya hemos mencionado que renderizar el contenido de la página en el servidor es importante para el SEO, pero todavía nos falta una parte relacionada con el SEO: las meta tags.

---

### Sección 3: Adición de meta tags a las páginas

React Router admite dos formas de agregar meta tags a las páginas:
- Exportar la función `meta` desde el módulo de ruta.
- Usar la etiqueta `<meta>`.

La función `meta` es una función que se puede definir en el módulo de ruta. Devuelve una matriz de meta tags que se agregarán a la página.

```typescript
// src/app/routes/home.tsx
export function meta() {
  return [
    { title: 'AIdeas - Share and Discover AI Ideas' },
    {
      name: 'description',
      content:
        'AIdeas - A community platform for sharing, reviewing, and discovering innovative AI application ideas',
    },
  ];
}
```

Desde React 19, se recomienda utilizar el elemento `<meta>` nativo proporcionado por React en lugar de la función `meta`.

```tsx
// src/app/routes/home.tsx
export default function HomePage() {
  return (
    <div className="container mx-auto px-4 py-16">
      <title>AIdeas - Share and Discover AI Ideas</title>
      <meta
        name="description"
        content="AIdeas - A community platform for sharing, reviewing, and discovering innovative AI application ideas"
      />
      {/* ... */}
    </div>
  );
}
```

Podemos hacer esto para cada página. Siendo así, ¿no sería mejor crear un componente reutilizable para las meta tags?

Creemos el componente `Seo`, que se utilizará para agregar el título y las meta tags a la página. Para simplificar, solo agregaremos el título y la meta tag de descripción a la página, pero se puede ampliar para agregar más meta tags en el futuro.

```tsx
// src/components/seo.tsx
export function Seo({
  title,
  description,
}: {
  title: string;
  description: string;
}) {
  return (
    <>
      <title>{title}</title>
      <meta name="description" content={description} />
    </>
  );
}
```

Ahora podemos usar este componente en nuestras páginas:

```tsx
// src/app/routes/home.tsx
export default function HomePage() {
  return (
    <div className="container mx-auto px-4 py-16">
      <Seo
        title="AIdeas - Share and Discover AI Ideas"
        description="AIdeas - A community platform for sharing, reviewing, and discovering innovative AI application ideas"
      />
      {/* ... */}
    </div>
  );
}
```

Esto hace que nuestras páginas estén mucho mejor optimizadas para SEO, lo que nos ayudará a mejorar el posicionamiento en los motores de búsqueda de nuestra aplicación.

Casi estamos listos. La última pieza que falta en las páginas de nuestra aplicación es la navegación. No tenemos una forma clara de navegar entre las páginas. Dado que la navegación es un componente común que se renderiza en cada página, tendría sentido hacerla visible en todas partes.

---

### Sección 4: Adición de layouts a las páginas

Actualmente, las páginas de nuestra aplicación funcionan bien, pero no hay navegación presente, por lo que no hay una forma clara de navegar desde la página de inicio al panel. Ya tenemos disponible el componente de navegación en `src/components/navigation.tsx`. Aunque podríamos agregarlo a cada página por separado, es mejor agregarlo a los **layouts** porque los layouts evitan re-renderizados innecesarios al navegar entre páginas.

Los **layouts** son componentes que envuelven el contenido de las páginas y proporcionan una estructura común a su alrededor. Un caso de uso común para los layouts es la navegación. Queremos mantener la navegación visible en cada página para brindar una experiencia de usuario consistente. En nuestra aplicación, hay 2 niveles de navegación:
- La **navegación principal** es la que se renderiza en cada página.
- La **navegación del panel** es la que se renderiza en las páginas del panel (*dashboard*).

Para lograr esto, crearemos los componentes de layout que envolverán las rutas de la aplicación.

Primero crearemos el componente de layout principal que envolverá las rutas de la aplicación:

> **Figura 4.12** – *Root layout structure*

Como podemos ver, el layout principal debe mostrar la navegación en la parte superior de la página y el contenido de la página debajo de ella.

En React Router, un componente de layout renderiza elementos de UI compartidos e incluye un componente `<Outlet />` donde se renderizan las rutas hijas. Podemos pensar en el `Outlet` como el marcador de posición para las rutas que el layout está envolviendo. He aquí nuestro root layout:

```tsx
// src/app/routes/layout.tsx
import { Outlet } from 'react-router';
import { Navigation } from '@/components/navigation';

export default function Layout() {
  return (
    <div>
      <Navigation />
      <main className="min-h-screen bg-background">
        <Outlet />
      </main>
    </div>
  );
}
```

Como podemos ver, el componente de layout renderiza la navegación en la parte superior de la página y el contenido de la página debajo de ella.

Para que el layout envuelva nuestras páginas, debemos registrarlo en el archivo de configuración de rutas:

```typescript
// src/app/routes.ts
export default [
  layout('./routes/layout.tsx', [
    route('ideas/:id', './routes/ideas/idea.tsx'),
    route('ideas', './routes/ideas/ideas.tsx'),
    // ...
  ]),
] satisfies RouteConfig;
```

El layout envuelve las rutas donde la navegación debe ser visible. Cuando un usuario visita la página `/ideas/1`, el layout se renderizará y la navegación estará presente en la parte superior de la página.

> **Figura 4.13** – *Top-level navigation*

Ahora tenemos una forma clara de navegar entre la página de inicio, la página de ideas y el panel de control.

Nuestro panel también necesita navegación para desplazarse entre las páginas del panel.

> **Figura 4.14** – *Dashboard navigation*

Creemos el componente de layout del panel que envolverá las rutas del dashboard:

```tsx
// src/app/routes/dashboard/layout.tsx
import { LayoutDashboard, Home, MessageSquare } from 'lucide-react';
import { NavLink, Outlet } from 'react-router';
import { cn } from '@/lib/utils';

export default function DashboardLayout() {
  // ...
  return (
    <div className="container mx-auto px-4 py-8">
      <div className="max-w-4xl mx-auto">
        <nav className="mb-6">
          {/* ... */}
        </nav>
        <Outlet />
      </div>
    </div>
  );
}
```

Ahora necesitamos registrar el layout del dashboard en el archivo `src/app/routes.ts`:

```typescript
// src/app/routes.ts
export default [
  layout('./routes/layout.tsx', [
    route('ideas/:id', './routes/ideas/idea.tsx'),
    route('ideas', './routes/ideas/ideas.tsx'),
    layout('./routes/dashboard/layout.tsx', [
      route('dashboard', './routes/dashboard/dashboard.tsx'),
      route('dashboard/ideas', './routes/dashboard/ideas/ideas.tsx'),
      route('dashboard/reviews', './routes/dashboard/reviews.tsx'),
    ]),
    // ...
  ]),
] satisfies RouteConfig;
```

Ahora podemos navegar a `/dashboard` y ver la página del panel. Además, si navegamos a `/dashboard/ideas` o `/dashboard/reviews`, la navegación del panel también será visible, ya que es un layout anidado.

> **Figura 4.15** – *Dashboard page*

Como podemos ver, la navegación del panel es visible, así como la navegación de nivel superior.

Ahora tenemos una forma clara de navegar entre las páginas de nivel superior y del panel, lo que mejora la experiencia de usuario de nuestra aplicación.

La estructura de ruta final definida en el archivo `src/app/routes.ts` se ve así:

```typescript
// src/app/routes.ts
import {
  type RouteConfig,
  index,
  layout,
  prefix,
  route,
} from '@react-router/dev/routes';

export default [
  layout('./routes/layout.tsx', [
    index('routes/home.tsx'),
    route('about', './routes/about.tsx'),
    ...prefix('dashboard', [
      layout('./routes/dashboard/layout.tsx', [
        index('./routes/dashboard/dashboard.tsx'),
        route('ideas', './routes/dashboard/ideas/ideas.tsx'),
        route('reviews', './routes/dashboard/reviews.tsx'),
      ]),
    ]),
    route('profile/:username', './routes/profile.tsx'),
    route('ideas/:id', './routes/ideas/idea.tsx'),
    route('ideas', './routes/ideas/ideas.tsx'),
    route('*', './routes/not-found.tsx'),
  ]),
] satisfies RouteConfig;
```

La configuración es bastante sencilla, pero hay un par de cosas que no cubrimos antes:
- La función `prefix` se utiliza para agrupar rutas bajo un prefijo de ruta común. Todas las rutas dentro de `prefix('dashboard', [...])` comenzarán con `/dashboard`.
- La función `index` se utiliza para definir la ruta predeterminada para un path. Por ejemplo, `index('routes/home.tsx')` renderiza la página de inicio cuando la URL es `/`.
- La ruta `*` se utiliza para definir la ruta comodín (*catch-all*). Coincide con cualquier URL que no coincida con una ruta anterior y representa la página de no encontrado.

En caso de que tengamos demasiadas rutas y la configuración se vuelva compleja, podemos componerlas de la siguiente manera:

```typescript
const dashboardRoutes = [/* ... */];
const profileRoutes = [/* ... */];
const ideasRoutes = [/* ... */];

const rootRoutes = [
  index('routes/home.tsx'),
  route('about', './routes/about.tsx'),
  ...dashboardRoutes,
  ...profileRoutes,
  ...ideasRoutes,
  route('*', './routes/not-found.tsx'),
];
```

Ahora tenemos todas las páginas de la aplicación configuradas y listas para ser utilizadas.

---

### Sección: Resumen

En este capítulo, exploramos las estrategias de enrutamiento y renderizado en React Router, cubriendo las decisiones arquitectónicas esenciales para crear aplicaciones React modernas.

Comenzamos aprendiendo cómo configurar rutas usando la función `route` en `src/app/routes.ts`, incluidas las rutas dinámicas con parámetros. Luego cubrimos la navegación entre páginas utilizando los componentes `Link` y `NavLink` para la navegación declarativa, y el hook `useNavigate` para la navegación programática.

Exploramos cuatro estrategias de renderizado, cada una adecuada para diferentes casos de uso:
- **Server-side rendering (SSR)** genera el contenido de la página en el servidor para cada solicitud. Usamos SSR para la página de detalles de la idea porque necesita datos actualizados, buen SEO y visibilidad inmediata del contenido. Este enfoque es ideal para páginas públicas con contenido dinámico que cambia con frecuencia.
- **Client-side rendering (CSR)** carga un HTML mínimo y obtiene datos mediante JavaScript después de que se carga la página. Usamos CSR para las páginas del panel de control porque están detrás de la autenticación, no necesitan SEO y se benefician de una carga reducida del servidor. Este enfoque es perfecto para páginas autenticadas donde el SEO no importa.
- **Hybrid rendering (SSR + CSR)** combina ambas estrategias para obtener lo mejor de ambos mundos. Usamos el renderizado híbrido para la página de perfil, cargando datos críticos del perfil en el servidor para el SEO mientras se obtienen ideas y reseñas en el cliente para una mejora progresiva. Este enfoque funciona bien para páginas públicas que necesitan tanto contenido inmediato como interactividad adicional en el lado del cliente.
- **Static pre-rendering** genera HTML en tiempo de compilación para páginas con contenido estático. Configuramos las páginas de inicio y acerca de para que se pre-rendericen usando la función `prerender` en `react-router.config.ts`. Este enfoque es ideal para páginas de marketing y contenido que no cambia con frecuencia.

Luego agregamos optimización SEO mediante la creación de un componente `Seo` reutilizable que agrega etiquetas de título y meta a las páginas, mejorando las clasificaciones en los motores de búsqueda para nuestra aplicación.

Finalmente, implementamos layouts de página para proporcionar una navegación consistente en toda la aplicación. Creamos un layout raíz con navegación de nivel superior y un layout de panel con navegación específica del panel, usando la función `layout` y el componente `<Outlet />` para renderizar elementos de interfaz de usuario compartidos.

Al comprender estos patrones de enrutamiento y renderizado, podemos tomar decisiones arquitectónicas informadas sobre cómo crear aplicaciones React con buen rendimiento, optimizadas para SEO y fáciles de usar. La clave es hacer coincidir la estrategia de renderizado con los requisitos específicos de cada página: necesidades de SEO, requisitos de autenticación, frescura de los datos y objetivos de experiencia de usuario.
