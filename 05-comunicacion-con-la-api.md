# Parte 2: Gestión de Datos y Estado

## Capítulo 5: Comunicación con la API

### Sección: Introducción

Toda aplicación moderna necesita comunicarse con una API de backend para obtener datos, enviar formularios y mantener el contenido actualizado. Mientras que el enrutamiento muestra a los usuarios la página correcta, la capa de API proporciona el contenido real para esas páginas. Configurar esto con seguridad de tipos (*type safety*), almacenamiento en caché (*caching*) y manejo de errores hace que nuestra aplicación sea más fácil de desarrollar y mantener.

Cubriremos los siguientes temas:

- Creación de un cliente API.
- Generación de tipos de TypeScript y esquemas de validación a partir de especificaciones OpenAPI.
- Configuración de React Query.
- Creación de la capa de API para la aplicación.
- Integración con la aplicación.

Al final de este capítulo, tendremos una capa de API completa con seguridad de tipos automática, almacenamiento en caché e integración perfecta tanto con el renderizado en el lado del servidor como en el lado del cliente.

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

Estamos trabajando en el Capítulo 5, así que navegue al directorio `chapter-05`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-05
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

También necesitamos ejecutar el servidor API. Abra una nueva ventana de terminal y navegue al directorio `api`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/api
```

Ejecute el script de configuración para el Capítulo 5 para configurar todo:

```bash
npm run setup 05
```

Luego inicie el servidor API:

```bash
npm run dev
```

El servidor API ahora debería estar ejecutándose en [http://localhost:9999](http://localhost:9999/).

Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: Creación del cliente API

Toda aplicación necesita una forma de comunicarse con su API de backend. En los navegadores modernos, podemos usar la API `fetch` para realizar solicitudes HTTP y, aunque podríamos usar `fetch` directamente, eso significaría definir URLs base, encabezados, manejo de errores y formato de solicitudes en cada llamada. En lugar de hacer eso, crearemos un **cliente API centralizado** que define estas cosas una sola vez y proporciona una interfaz limpia para que se use en toda la aplicación.

Un cliente API es simplemente un envoltorio (*wrapper*) alrededor de la API `fetch` que proporciona una interfaz coherente para realizar solicitudes HTTP. Abstraerá algunas cosas repetitivas que debemos hacer para cada solicitud, como configurar la URL base, los encabezados y el manejo de errores.

Comencemos definiendo qué parámetros debemos pasar al cliente API:

```typescript
// src/lib/api.ts
type RequestOptions<TBody = unknown> = {
  method?: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE';
  headers?: Record<string, string>;
  body?: TBody;
  params?: Record<string, string | number | boolean | undefined | null>;
};
```

El wrapper esperará la URL de la solicitud y el objeto de opciones que contiene los siguientes parámetros:
- El método de la solicitud, que puede ser uno de los siguientes: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
- Los encabezados (*headers*) de la solicitud, que pueden ser un registro de pares clave-valor.
- El cuerpo (*body*) de la solicitud.
- Los parámetros de la solicitud, que pueden ser un registro de pares clave-valor. Estos son los parámetros de consulta o *query params* (por ejemplo, `?page=1&limit=10`).

Ahora veamos cómo se ve nuestro wrapper:

```typescript
// src/lib/api.ts
import { env } from '@/config/env';

async function fetchApi<T, TBody = unknown>(
  url: string,
  options: RequestOptions<TBody> = {},
): Promise<T> {
  const { method = 'GET', headers = {}, body, params } = options;

  const fullUrl = new URL(url, env.API_URL);

  if (params) {
    Object.entries(params).forEach(([key, value]) => {
      if (value != null) {
        fullUrl.searchParams.set(key, String(value));
      }
    });
  }

  const makeRequest = async (): Promise<Response> => {
    try {
      return await fetch(fullUrl, {
        method,
        headers: {
          Accept: 'application/json',
          ...(body ? { 'Content-Type': 'application/json' } : {}),
          ...headers,
        },
        body: body ? JSON.stringify(body) : undefined,
      });
    } catch (error) {
      if (error instanceof TypeError) {
        const networkError = new Error(
          'Network error. Please check your connection.',
        );
        throw networkError;
      }
      throw error;
    }
  };

  let response = await makeRequest();
  // ...
}
```

Enviar la solicitud es bastante sencillo. Usamos `params` (si se proporcionan) para formar la URL completa de la solicitud agregando los parámetros de consulta a la URL base. También establecemos algunos encabezados predeterminados como `Accept: application/json` y `Content-Type: application/json` si el cuerpo está presente. También nos aseguramos de que el cuerpo se convierta a una cadena (*stringified*) antes de enviarse a la API porque el servidor API espera que sea un objeto JSON.

Ahora veamos cómo manejamos la respuesta:

```typescript
// src/lib/api.ts
// ...
async function fetchApi<T, TBody = unknown>(
  url: string,
  options: RequestOptions<TBody> = {},
): Promise<T> {
  // ...
  let response = await makeRequest();

  if (!response.ok) {
    let message = response.statusText;

    try {
      const errorData = await response.json();
      message = errorData.message || message;
    } catch {
      // response body may not be JSON, use the statusText as the message instead
    }

    throw new Error(message);
  }

  try {
    return await response.json();
  } catch {
    throw new Error('Invalid response from server');
  }
}
```

Si la respuesta no es exitosa, la manejamos adecuadamente. Si todo está bien, devolvemos la respuesta JSON.

La función `fetchApi` es el núcleo de nuestro cliente API. Maneja la solicitud y respuesta HTTP real, el manejo de errores, etc., pero no la usaremos directamente en nuestra aplicación. En su lugar, utilizaremos una interfaz más conveniente que sea más fácil de usar y entender:

```typescript
// src/lib/api.ts
export const api = {
  get<T>(url: string, options?: RequestOptions): Promise<T> {
    return fetchApi<T>(url, { ...options, method: 'GET' });
  },

  post<T, TBody = unknown>(
    url: string,
    body?: TBody,
    options?: RequestOptions,
  ): Promise<T> {
    return fetchApi<T, TBody>(url, { ...options, method: 'POST', body });
  },

  put<T, TBody = unknown>(
    url: string,
    body?: TBody,
    options?: RequestOptions,
  ): Promise<T> {
    return fetchApi<T, TBody>(url, { ...options, method: 'PUT', body });
  },

  patch<T, TBody = unknown>(
    url: string,
    body?: TBody,
    options?: RequestOptions,
  ): Promise<T> {
    return fetchApi<T, TBody>(url, { ...options, method: 'PATCH', body });
  },

  delete<T>(url: string, options?: RequestOptions): Promise<T> {
    return fetchApi<T>(url, { ...options, method: 'DELETE' });
  },
};
```

Este objeto proporciona una interfaz simple con métodos para cada verbo HTTP: `get`, `post`, `put`, `patch` y `delete`. Cada método envuelve la función `fetchApi` y pasa el método HTTP apropiado. Esto hace que nuestras llamadas a la API sean más limpias y legibles en toda la aplicación.

Ahora, si queremos usar el cliente API en nuestra aplicación, podemos hacerlo de esta manera:

```typescript
import { api } from '@/lib/api';

const idea = await api.get<Idea>('/ideas/1');
const newIdea = await api.post<Idea>('/ideas', { title: 'New Idea' });
```

Lo fantástico de este enfoque es que podemos controlar qué parámetros pasamos a `fetchApi` para cada método. Por ejemplo, no tiene mucho sentido pasar el cuerpo al método `get`, ya que no debería tener un cuerpo. De esta manera, cada método es seguro en cuanto a tipos y no podemos pasar parámetros incorrectos.

Con nuestro cliente API en su lugar, debemos asegurarnos de que los datos que enviamos y recibimos coincidan con lo que espera el backend. Veamos cómo podemos generar tipos de TypeScript a partir de la especificación de la API para mantener todo sincronizado.

---

### Sección 2: Generación de tipos de TypeScript y esquemas de validación a partir de especificaciones OpenAPI

Cuando nuestros datos provienen de la API, no hay forma de que TypeScript sepa qué son los datos. Si bien podríamos definir tipos manualmente para lo que devuelve la API, no hay garantía de que los datos sean siempre correctos. Por ejemplo, si se agrega o elimina una propiedad de un objeto de respuesta de la API, nuestra aplicación frontend no lo sabría, lo que podría romper la aplicación.

Para que nuestras llamadas a la API sean seguras respecto a tipos, debemos proporcionar los tipos adecuados para los datos de solicitud y respuesta.

#### ¿Qué es OpenAPI y por qué generar tipos?

**OpenAPI** es un formato estándar para describir APIs REST. Nuestro backend proporciona una especificación OpenAPI en el endpoint `${API_URL}/doc` que enumera cada endpoint, los datos que acepta y lo que devuelve.

En lugar de escribir y mantener tipos manualmente para cada endpoint, los generamos a partir de la especificación OpenAPI. Esto mantiene los tipos de nuestro frontend sincronizados con el backend automáticamente. Cuando la API cambia, regeneramos los tipos y TypeScript nos dirá exactamente qué debe actualizarse.

Esto nos proporciona un contrato entre el backend y el frontend que mantiene nuestros tipos de frontend sincronizados con el backend automáticamente. Cuando la API cambia, regeneramos los tipos y TypeScript nos dirá exactamente qué necesita actualizarse.

Sin embargo, este contrato es tan confiable como la propia especificación. Es importante que el backend mantenga la especificación OpenAPI precisa y actualizada; de lo contrario, los tipos generados serán engañosos.

#### Configuración de la generación de tipos

Para generar tipos a partir de la especificación OpenAPI, usamos el paquete `@hey-api/openapi-ts`. Primero, configuremos los ajustes para la herramienta generadora en `openapi-ts.config.ts`:

```typescript
// openapi-ts.config.ts
export default {
  input: `${process.env.VITE_API_URL}/doc`,
  output: {
    format: 'prettier', // Run prettier to format the generated code.
    path: './src/types/generated', // Output directory for the generated types.
  },
  plugins: [
    {
      name: '@hey-api/typescript', // Generate TypeScript types.
      exportFromIndex: false,
    },
    'zod', // We can also generate runtime validation schemas with Zod.
  ],
};
```

Para ejecutar el generador, podemos usar el siguiente comando:

```bash
npm run generate:openapi
```

Está definido en el archivo `package.json` de la siguiente manera:

```json
// package.json
"generate:openapi": "dotenv -e .env -- openapi-ts"
```

Una vez que ejecutamos el comando, podemos encontrar los tipos de TypeScript generados en el archivo `src/types/generated/types.gen.ts`:

```typescript
// src/types/generated/types.gen.ts
// ...
export type User = {
  id: string;
  email: string;
  username: string;
  bio: string;
  createdAt: string;
  updatedAt: string;
};

export type Idea = {
  id: string;
  title: string;
  shortDescription: string;
  description: string;
  tags: Array<string>;
  authorId: string;
  author: UserSummary;
  reviewsCount: number;
  avgRating: number | null;
  createdAt: string;
  updatedAt: string;
};

export type Review = {
  id: string;
  content: string;
  rating: number;
  authorId: string;
  author: UserSummary;
  ideaId: string;
  idea?: IdeaSummary;
  createdAt: string;
  updatedAt: string;
};
// ...
```

Estos tipos generados describen las estructuras de datos que devuelve nuestra API. El generador crea un tipo para cada cuerpo de solicitud, respuesta y modelo de datos definido en la especificación OpenAPI.

Además de los tipos de TypeScript, también podemos generar esquemas de validación con **Zod** que se pueden usar para validar los datos en tiempo de ejecución.

Podemos encontrar los esquemas de Zod generados en el archivo `src/types/generated/zod.gen.ts`:

```typescript
// src/types/generated/zod.gen.ts
// ...
export const zUser = z.object({
  id: z.string(),
  email: z.string(),
  username: z.string(),
  bio: z.string(),
  createdAt: z.string(),
  updatedAt: z.string(),
});

export const zReview = z.object({
  id: z.string(),
  content: z.string(),
  rating: z.number(),
  authorId: z.string(),
  author: zUserSummary,
  ideaId: z.string(),
  idea: z.optional(zIdeaSummary),
  createdAt: z.string(),
  updatedAt: z.string(),
});
// ...
```

Estos esquemas reflejan los tipos de TypeScript pero proporcionan validación en tiempo de ejecución. Podemos usarlos para verificar que los datos que recibimos de la API coincidan con lo que esperamos, detectando problemas que TypeScript por sí solo no puede detectar en tiempo de ejecución.

Se pueden utilizar para validar los datos en tiempo de ejecución de la siguiente manera:

```typescript
const idea = zIdea.parse(idea);
```

Si los datos no son válidos, el esquema de Zod arrojará un error de validación. No tenemos que preocuparnos por esto todavía; veremos cómo se utilizan estos esquemas de validación cuando comencemos a construir la capa de API y los formularios.

> [!NOTE]
> Todavía debemos acordarnos de ejecutar el comando generador manualmente para generar los tipos, ya que los tipos podrían desincronizarse si la API cambia y nos olvidamos de regenerarlos. Podríamos resolver esto con la ayuda de un pipeline de **CI/CD**. Cubriremos CI/CD en capítulos futuros, pero aquí hay una breve descripción general de cómo podemos resolver este problema:

- Si las aplicaciones de frontend y backend están en el mismo repositorio, podemos configurar nuestro pipeline de CI/CD para generar tipos automáticamente cada vez que cambie la especificación de la API. El paso `typecheck` en CI verificará luego que el código del frontend sea compatible con los nuevos tipos. Si los cambios en la API rompen el código de frontend existente, la verificación de tipos fallará, lo que evitará la fusión (*merge*) y nos alertará para corregir los cambios problemáticos.

> **Figura 5.1** – *Flow when backend and frontend are in the same repository*

- Si están en repositorios diferentes, podemos configurar un pipeline de CI/CD en el repositorio de backend para activar el CI/CD en el repositorio de frontend cada vez que cambie la especificación de la API. Este flujo de trabajo generaría los tipos de TypeScript actualizados y crearía un pull request. Luego, el pipeline de CI del frontend ejecutará la verificación de tipos y las pruebas en este PR, detectando cualquier cambio importante. Podemos revisar el PR para ver los cambios y corregir cualquier cambio problemático antes de fusionar.

> **Figura 5.2** – *Flow when backend and frontend are in different repositories*

Con nuestros tipos y esquemas de validación generados y siempre sincronizados con el backend, tenemos una buena base para crear llamadas a la API validadas y seguras en cuanto a tipos. A continuación, debemos configurar React Query para administrar cómo obtenemos y almacenamos en caché estos datos.

---

### Sección 3: Configuración de React Query

Al realizar llamadas a la API en aplicaciones React, tenemos muchas cosas que manejar, como estados de carga, manejo de errores, almacenamiento en caché, deduplicación de solicitudes y más.

Aquí es donde entra **React Query** para simplificar el proceso de manejo del estado del servidor.

#### ¿Por qué React Query?

React Query es una biblioteca que gestiona el estado asincrónico en aplicaciones React. Sin ella, tendríamos que rastrear manualmente los estados de carga, manejar errores, implementar el almacenamiento en caché, evitar solicitudes duplicadas y decidir cuándo volver a obtener datos. React Query maneja todo esto por nosotros automáticamente, permitiéndonos concentrarnos en crear funciones en lugar de reinventar la rueda con nuestra propia solución.

#### Configuración de React Query para la aplicación

React Query necesita una instancia de `QueryClient` para administrar las consultas. Crearemos una función que configure el cliente con valores predeterminados sensatos para nuestra aplicación:

```typescript
// src/lib/react-query.ts
import { QueryClient, type QueryClientConfig } from '@tanstack/react-query';

export function createQueryClient(config: Partial<QueryClientConfig> = {}) {
  return new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 60 * 1000,
      },
    },
    ...config,
  });
}
```

Establecemos un tiempo de caducidad (*stale time*) de 60 segundos, lo que significa que los datos se mantienen frescos durante un minuto antes de que React Query considere volver a obtenerlos.

Ahora necesitamos hacer que el `QueryClient` esté disponible para toda nuestra aplicación envolviendo nuestras rutas en el `QueryClientProvider`:

```tsx
// src/app/root.tsx
import { QueryClientProvider } from '@tanstack/react-query';
import { useState } from 'react';
import { Outlet } from 'react-router';
import { createQueryClient } from '@/lib/react-query';

export default function App() {
  const [queryClient] = useState(() => createQueryClient());

  return (
    <QueryClientProvider client={queryClient}>
      <Outlet />
    </QueryClientProvider>
  );
}
```

Creamos la instancia de `QueryClient` una sola vez usando el hook `useState` con un inicializador diferido (*lazy initializer*). Esto garantiza que el cliente se cree solo una vez y persista durante toda la vida útil de la aplicación. El `QueryClientProvider` hace que el cliente esté disponible dentro de la aplicación a través del hook `useQueryClient`.

Con React Query configurado, nuestra aplicación ahora tiene la infraestructura para manejar el estado del servidor de manera eficiente. El siguiente paso es construir nuestra capa de API: las funciones y los hooks que obtendrán y mutarán datos en toda nuestra aplicación.

---

### Sección 4: Creación de la capa de API para la aplicación

Ahora que tenemos nuestro cliente API y React Query configurados, podemos construir la capa de API real que utilizará nuestra aplicación.

Antes de comenzar a construir la capa de API, necesitamos organizar las query keys.

#### Organización de query keys

React Query utiliza **query keys** para identificar y almacenar en caché las consultas. Cada clave única representa una pieza única de datos en la caché.

Podríamos definir estas claves en línea (*inline*) en cada consulta, pero organizarlas en un solo lugar hace que sean más fáciles de administrar y reutilizar. Veamos las query keys para la funcionalidad de ideas:

```typescript
// src/features/ideas/config/query-keys.ts
import type { GetAllIdeasData } from '@/types/generated/types.gen';

export const ideasQueryKeys = {
  all: ['ideas'] as const,
  lists: () => [...ideasQueryKeys.all, 'list'] as const,
  list: (params?: GetAllIdeasData['query']) =>
    [...ideasQueryKeys.lists(), params] as const,
  details: () => [...ideasQueryKeys.all, 'detail'] as const,
  detail: (id: string) => [...ideasQueryKeys.details(), id] as const,
  current: () => [...ideasQueryKeys.all, 'current'] as const,
  byUser: (username: string) =>
    [...ideasQueryKeys.all, 'user', username] as const,
  tags: () => [...ideasQueryKeys.all, 'tags'] as const,
} as const;
```

Esta estructura sigue un patrón en el que comenzamos desde una clave raíz (`ideas`) y componemos claves más específicas para diferentes tipos de consultas. Por ejemplo, `detail(id)` crea una clave como `['ideas', 'detail', '123']`. Esto facilita la invalidación de consultas relacionadas: podemos invalidar todas las listas de ideas apuntando a `ideasQueryKeys.lists()`, o simplemente un detalle específico apuntando a `ideasQueryKeys.detail(id)`.

Ahora estamos listos para definir nuestras queries.

#### Definición de queries

Cada consulta sigue el mismo patrón: una función fetcher que realiza la llamada a la API, opciones de consulta que configuran la consulta y un custom hook que facilita su uso. Veamos este patrón en acción obteniendo una idea por su ID:

```typescript
// src/features/ideas/api/get-idea-by-id.ts
import { queryOptions, useQuery } from '@tanstack/react-query';
import { api } from '@/lib/api';
import type { GetIdeaByIdResponse } from '@/types/generated/types.gen';
import {
  zGetIdeaByIdData,
  zGetIdeaByIdResponse,
} from '@/types/generated/zod.gen';
import { ideasQueryKeys } from '../config/query-keys';

// Fetcher function for making API call to fetch an idea by its ID
export async function getIdeaById(id: string): Promise<GetIdeaByIdResponse> {
  // Validate input data using the Zod schema
  // In this example, we need to validate the path parameter `id`
  // If it is not provided, the Zod schema will throw a validation error.
  const validatedData = zGetIdeaByIdData.parse({ path: { id } });

  // Make the API request
  const response = await api.get<GetIdeaByIdResponse>(
    `/ideas/${validatedData.path.id}`,
  );

  // Validate response data using the Zod schema
  // In this example, we need to validate the response data
  return zGetIdeaByIdResponse.parse(response);
}

// Query options factory for the query
export function getIdeaByIdQueryOptions(id: string) {
  return queryOptions({
    queryKey: ideasQueryKeys.detail(id), // Use the query key from the query keys
    queryFn: () => getIdeaById(id), // Use the fetcher function to fetch the data
  });
}

// Custom hook for fetching an idea by ID that returns the query
export function useIdeaByIdQuery({
  id,
  options,
}: {
  id: string;
  options?: Omit<
    ReturnType<typeof getIdeaByIdQueryOptions>,
    'queryKey' | 'queryFn'
  >;
}) {
  return useQuery({
    ...getIdeaByIdQueryOptions(id), // Using the query options factory to create the query
    ...options, // Allowing to override the query options
  });
}
```

Este patrón nos brinda tres cosas: una función fetcher que maneja la llamada a la API y la validación, una factoría de opciones de consulta que configura la query y un hook personalizado que nos permite usar la query en los componentes. El parámetro `options` permite que los componentes anulen configuraciones específicas, como habilitar o deshabilitar la consulta.

Ahora veamos cómo funcionan las mutaciones para operaciones que modifican datos en el servidor.

#### Definición de mutaciones

Las mutaciones son para operaciones que modifican datos en el servidor. Siguen el mismo patrón que las queries: una función fetcher, opciones de mutación y un hook personalizado. He aquí cómo creamos una nueva idea:

```typescript
// src/features/ideas/api/create-idea.ts
import {
  mutationOptions,
  useMutation,
  type UseMutationOptions,
} from '@tanstack/react-query';
import { api } from '@/lib/api';
import type {
  CreateIdeaData,
  CreateIdeaResponse,
} from '@/types/generated/types.gen';
import {
  zCreateIdeaData,
  zCreateIdeaResponse,
} from '@/types/generated/zod.gen';

// Fetcher function for making API call to create an idea
export async function createIdea(
  data: CreateIdeaData['body'],
): Promise<CreateIdeaResponse> {
  // Validate input data using the Zod schema
  // In this example, we need to validate the body of the request
  // If it is not provided, the Zod schema will throw a validation error.
  const validatedData = zCreateIdeaData.parse({ body: data });

  // Make the API request
  const response = await api.post<CreateIdeaResponse>(
    '/ideas',
    validatedData.body,
  );

  // Validate response data using the Zod schema
  // In this example, we need to validate the response data
  return zCreateIdeaResponse.parse(response);
}

// Mutation options factory for the mutation
export function getCreateIdeaMutationOptions() {
  return mutationOptions({
    mutationFn: createIdea,
  });
}

// Custom hook for creating an idea that returns the mutation
export function useCreateIdeaMutation({
  options,
}: {
  options?: Omit<
    UseMutationOptions<CreateIdeaResponse, Error, CreateIdeaData['body']>,
    'mutationFn'
  >;
}) {
  return useMutation({
    ...getCreateIdeaMutationOptions(), // Using the mutation options factory to create the mutation
    ...options, // Allowing to override the mutation options
  });
}
```

El patrón de mutación sigue la misma estructura que las consultas: una función fetcher, una factoría de opciones de mutación y un hook personalizado. La diferencia clave es que las mutaciones son para operaciones que cambian datos, como crear, actualizar o eliminar recursos. A diferencia de las consultas, las mutaciones no se ejecutan automáticamente. Las activamos llamando al método `mutate`, que veremos en acción en un momento.

Ahora que tenemos definida nuestra capa de API, podemos integrarla en nuestra aplicación.

---

### Sección 5: Integración con la aplicación

Hemos construido todas las piezas: el cliente API, los tipos generados, la configuración de React Query y nuestra capa de API. Ahora es el momento de ponerlo todo junto y ver cómo funcionan estas piezas en diferentes escenarios de renderizado.

#### Consultas (Queries)

Podemos utilizar nuestra capa de API en el lado del cliente o en el del servidor. Exploremos cómo.

##### Uso en el lado del cliente
La forma más sencilla de utilizar React Query es en el lado del cliente. Llamamos a un hook personalizado en nuestro componente, y React Query obtiene los datos, gestiona la caché y proporciona estados de carga y error. He aquí cómo obtenemos las ideas del usuario actual:

```tsx
// src/app/routes/dashboard/ideas/ideas.tsx
import { useCurrentUserIdeasQuery } from '@/features/ideas/api/get-current-user-ideas';
import { IdeasList } from '@/features/ideas/components/ideas-list';

export default function MyIdeasPage() {
  const ideasQuery = useCurrentUserIdeasQuery(); // Use the custom hook to use the query
  const ideas = ideasQuery.data?.data;

  return (
    <div className="container mx-auto px-4 py-8">
      <div className="max-w-4xl mx-auto space-y-6">
        {/* More UI code here */}
        <IdeasList
          ideas={ideas}
          isLoading={ideasQuery.isLoading} // Show loading state while the query is loading
          emptyMessage="You haven't created any ideas yet."
          error={ideasQuery.error} // Show error state if the query fails
        />
      </div>
    </div>
  );
}
```

El hook devuelve un objeto de consulta que contiene las propiedades `data`, `isLoading` y `error`. React Query maneja toda la complejidad: obtiene los datos, gestiona el estado de carga, almacena en caché el resultado y maneja los errores. Solo necesitamos mostrar los datos en nuestro componente.

Esto funciona muy bien para la obtención de datos del lado del cliente. Pero, ¿qué pasa si necesitamos obtener datos en el servidor y enviarlos al cliente para mejorar el rendimiento y el SEO?

##### Uso en el lado del servidor
Para el renderizado del lado del servidor, obtenemos datos en la función loader y los pasamos a la consulta como datos iniciales (*initial data*). Esto nos brinda los beneficios de SSR sin dejar de usar React Query. He aquí cómo obtenemos una idea y sus reseñas en el servidor:

```tsx
// src/app/routes/ideas/idea.tsx
import {
  getReviewsByIdea,
  useReviewsByIdeaQuery,
} from '@/features/reviews/api/get-reviews-by-idea';
import type { Route } from './+types/idea';

// We are using the loader function to fetch the data on the server side
export async function loader({ params }: Route.LoaderArgs) {
  const [idea, reviews] = await Promise.all([
    getIdeaById(params.id),
    getReviewsByIdea(params.id),
  ]);

  return routerData({
    idea,
    reviews,
    error: null,
    meta: {
      title: idea.title,
      description: idea.shortDescription,
    },
  });
}

export default function IdeaDetailPage({
  params,
  loaderData, // We are receiving the data from the loader function
}: Route.ComponentProps) {
  const ideaId = params.id as string;
  const user = useUser();

  const ideaQuery = useIdeaByIdQuery({
    id: ideaId,
    options: {
      // Use the data from the loader function as initial data
      ...(loaderData?.idea && { initialData: loaderData.idea }),
    },
  });
  const idea = ideaQuery?.data;

  const reviewsQuery = useReviewsByIdeaQuery({
    id: ideaId,
    options: {
      // Use the data from the loader function as initial data
      ...(loaderData?.reviews && { initialData: loaderData.reviews }),
    },
  });

  // more code here...
}

export function ErrorBoundary({ error }: { error: Error }) {
  // ...
}
```

En este enfoque, obtenemos los datos en la función `loader` y los pasamos como `initialData` a la consulta. Esto nos proporciona renderizado del lado del servidor sin dejar de usar React Query para todos sus beneficios. La consulta utiliza los datos iniciales de inmediato, luego React Query se hace cargo de cualquier revalidación o actualización. Si alguna de las consultas falla, podemos manejar los errores en el componente `ErrorBoundary`.

Esto funciona bien cuando la consulta se usa directamente en el componente de la página. Pero, ¿qué pasa si un componente ubicado en una parte profunda del árbol de componentes necesita los datos? Podríamos pasarlo hacia abajo a través de props, pero eso conduce al *prop drilling*. Hay una forma mejor.

##### Uso del lado del servidor mediante HydrationBoundary
React Query proporciona un componente `HydrationBoundary` que resuelve el problema del prop drilling. En lugar de pasar datos como props, precargamos (*prefetch*) consultas en el servidor, deshidratamos la caché y la rehidratamos en el cliente. Cualquier componente puede luego usar las consultas y obtener los datos precargados.

Así es como funciona:

```tsx
// src/app/routes/ideas/ideas.tsx
import { dehydrate, HydrationBoundary } from '@tanstack/react-query';
import {
  getIdeasQueryOptions,
  useIdeasQuery,
} from '@/features/ideas/api/get-ideas';
import { createQueryClient } from '@/lib/react-query';
import type { Route } from './+types/ideas';

// We are using the loader function to prefetch the query on the server side
// and return the dehydrated state to the component
export async function loader() {
  const queryClient = createQueryClient();

  // But we are not fetching the data directly.
  // Instead, we are prefetching the query using the query options factory.
  // This will populate the cache with the data from the server side.
  await queryClient.prefetchQuery(getIdeasQueryOptions());

  return routerData({
    meta: {
      title: 'AIdeas - Discover AI Ideas',
      description:
        'AIdeas - Browse and explore innovative AI application ideas from the community',
    },
    // Dehydrate the query client state which will be used to hydrate the component on the client side
    dehydratedState: dehydrate(queryClient),
  });
}

// Component that uses the hydrated data
export default function IdeasPage({ loaderData }: Route.ComponentProps) {
  return (
    // Wrap the component in the HydrationBoundary component to hydrate the component on the client side
    <HydrationBoundary state={loaderData.dehydratedState}>
      <Ideas />
    </HydrationBoundary>
  );
}

// This component could be rendered anywhere in the application
// Queries used here will always have access to the initial data
// from the server side because of dehydrated state
function Ideas() {
  const ideasQuery = useIdeasQuery({});
  const allIdeas = ideasQuery.data?.data || [];

  // more code here...
}

export function ErrorBoundary({ error }: { error: Error }) {
  // ...
}
```

Así es como funciona esto:
1. La función `loader` precarga la consulta en el servidor usando `queryClient.prefetchQuery()`. Esto puebla la caché de React Query con datos del servidor.
2. Deshidratamos el estado del cliente de consulta utilizando la función `dehydrate`. Esto serializa la caché en un formato que se puede enviar al cliente.
3. El componente de página envuelve su contenido en un componente `HydrationBoundary`, pasando el estado deshidratado.
4. En el cliente, `HydrationBoundary` rehidrata la caché con los datos del servidor. Cualquier componente que use la misma consulta tendrá acceso inmediatamente a esos datos.

Este enfoque es muy potente porque los componentes en cualquier lugar del árbol pueden usar la consulta sin prop drilling. El componente `Ideas` no necesita recibir los datos como props: simplemente usa el hook de consulta y obtiene los datos precargados por el servidor desde la caché.

Ahora veamos cómo funcionan las mutaciones en nuestra aplicación.

#### Mutaciones

Veamos cómo podemos usar el hook `useCreateIdeaMutation` para crear una nueva idea:

```tsx
// src/app/routes/dashboard/ideas/new.tsx
import { useQueryClient } from '@tanstack/react-query';
import { useNavigate } from 'react-router';
import { ErrorMessage } from '@/components/error-message';
import { useCreateIdeaMutation } from '@/features/ideas/api/create-idea';
import { IdeaForm } from '@/features/ideas/components/idea-form';
import { ideasQueryKeys } from '@/features/ideas/config/query-keys';

export default function NewIdeaPage() {
  const navigate = useNavigate();
  const queryClient = useQueryClient();

  // We are using the mutation hook to get the mutation object:
  const createIdeaMutation = useCreateIdeaMutation({
    options: {
      onSuccess: () => {
        // We are using the query keys to invalidate the queries and refresh the data
        queryClient.invalidateQueries({
          queryKey: ideasQueryKeys.lists(),
        });
        queryClient.invalidateQueries({
          queryKey: ideasQueryKeys.current(),
        });
        navigate('/dashboard/ideas');
      },
    },
  });

  return (
    <div>
      <div className="space-y-6">
        <div>
          <h1 className="text-3xl font-bold mb-2">Create New Idea</h1>
          <p className="text-muted-foreground">
            Share your AI idea with the community
          </p>
        </div>

        {/* We are displaying the error state if the mutation fails */}
        {createIdeaMutation.error && (
          <ErrorMessage error={createIdeaMutation.error} />
        )}

        <IdeaForm
          // We are using mutate method to trigger the mutation
          onSubmit={createIdeaMutation.mutate}
          onCancel={() => navigate('/dashboard/ideas')}
          // We are showing the loading state if the mutation is pending
          isSubmitting={createIdeaMutation.isPending}
        />
      </div>
    </div>
  );
}
```

El hook de mutación proporciona un método `mutate` que pasamos al `onSubmit` del formulario. Cuando se envía el formulario, se ejecuta la mutación. Usamos `isPending` para mostrar el estado de carga y `error` para mostrar cualquier error. Cuando la mutación tiene éxito, invalidamos las consultas relacionadas para que se vuelvan a obtener con los datos actualizados y luego navegamos a la lista de ideas.

Este patrón mantiene nuestra lógica de mutación limpia y separada de la UI. El formulario simplemente llama a `mutate` con los datos y React Query se encarga del resto.

---

### Sección: Resumen

En este capítulo, creamos una capa de API completa para nuestra aplicación.

Comenzamos creando un cliente API que envuelve la API `fetch` con manejo de errores y una configuración consistente. Esto nos da un solo lugar para administrar cómo nos comunicamos con nuestro backend.

A continuación, configuramos la generación de tipos a partir de nuestra especificación OpenAPI. Ahora podemos ejecutar un comando para generar tipos de TypeScript y esquemas de validación de Zod que coincidan con nuestro backend. Esto detecta cambios problemáticos en tiempo de compilación y proporciona validación en tiempo de ejecución.

Luego configuramos React Query para administrar el estado del servidor. React Query maneja el almacenamiento en caché, los estados de carga, el manejo de errores y la deduplicación de solicitudes automáticamente, por lo que no tenemos que administrarlos manualmente.

Con la base lista, construimos nuestra capa de API siguiendo un patrón consistente: función fetcher, factoría de opciones y custom hook. Cada función de API valida la entrada y la salida mediante esquemas de Zod para lograr una seguridad de tipos de extremo a extremo.

Finalmente, exploramos tres formas de integrar consultas: obtención en el lado del cliente con hooks, obtención en el lado del servidor con datos iniciales y precarga en el lado del servidor con límites de hidratación (*Hydration Boundaries*). Cada enfoque se adapta a diferentes casos de uso y todos funcionan a la perfección con React Query.

Nuestra capa de API garantiza que los datos sean seguros en cuanto a tipos, se almacenen en caché de manera eficiente y estén siempre actualizados, ya sea que estemos renderizando en el servidor o en el cliente.
