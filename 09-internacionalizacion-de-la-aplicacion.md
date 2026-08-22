# Parte 3: Seguridad, Rendimiento e Internacionalización

## Capítulo 9: Internacionalización de la Aplicación

### Sección: Introducción

Si queremos que nuestra aplicación llegue a usuarios de todo el mundo, debemos admitir múltiples idiomas. Aquí es donde entra en juego la **internacionalización**. Es posible que la vea abreviada como **i18n**, ya que hay 18 letras entre la "i" y la "n" en "internationalization".

Cuando los usuarios pueden interactuar con una aplicación en su propio idioma, se sienten más cómodos y es más probable que sigan utilizándola. Pero la internacionalización es más que simplemente traducir texto: también debemos pensar en cómo se formatean las fechas, cómo se muestran los números, cómo funciona la pluralización (un elemento frente a dos elementos) e incluso la dirección en la que fluye el texto. Algunos idiomas, como el árabe y el hebreo, se leen de derecha a izquierda.

Si configuramos la internacionalización correctamente desde el principio, agregar nuevos idiomas más adelante se vuelve sencillo: agregamos archivos de traducción y la aplicación simplemente funciona.

Cubriremos los siguientes temas:

- Comprensión de la arquitectura de internacionalización.
- Configuración de i18n en nuestra aplicación.
- Uso de traducciones en la aplicación.
- Cambio entre idiomas en la aplicación.

Al final de este capítulo, tendremos una aplicación completamente internacionalizada que admite múltiples idiomas, con traducciones seguras en cuanto a tipos (*type-safe*) y una experiencia de usuario fluida al cambiar de idioma.

---

### Sección: Requisitos técnicos

Antes de comenzar, necesitamos configurar nuestro proyecto. Para desarrollar nuestro proyecto, necesitamos las siguientes herramientas instaladas en nuestra computadora:

- **Node.js versión 24 o superior**: npm versión 11 o superior se incluye con Node. Podemos confirmar esto ejecutando `node -v` y `npm -v` en la terminal. Hay múltiples formas de instalar Node.js y npm. Aquí hay un artículo útil que entra en más detalles: [https://www.nodejsdesignpatterns.com/blog/5-ways-to-install-node-js](https://www.nodejsdesignpatterns.com/blog/5-ways-to-install-node-js).
- **VS Code** (opcional): un editor popular para JavaScript y TypeScript. Es de código abierto, tiene un sólido soporte para TypeScript y ofrece muchas extensiones. Se puede descargar desde [https://code.visualstudio.com](https://code.visualstudio.com/).

El código de este libro está disponible en [https://github.com/PacktPublishing/React-Application-Architecture-for-Production-Second-Edition](https://github.com/PacktPublishing/React-Application-Architecture-for-Production-Second-Edition) en GitHub. Clónelo e ingrese a la raíz del repositorio:

```bash
git clone https://github.com/PacktPublishing/React-Application-Architecture-for-Production-Second-Edition.git
```

El repositorio contiene carpetas de capítulos con el código para cada capítulo, junto con una carpeta compartida `api` que incluye el servidor API utilizado en todos los capítulos.

Estamos trabajando en el Capítulo 9, así que navegue al directorio `chapter-09`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-09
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

Ejecute el script de configuración para el Capítulo 9 para configurar todo:

```bash
npm run setup 09
```

Luego inicie el servidor API:

```bash
npm run dev
```

El servidor API ahora debería estar ejecutándose en [http://localhost:9999](http://localhost:9999/).

Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: Comprensión de la arquitectura de internacionalización

La idea central detrás de la internacionalización es simple: **separamos el contenido de texto del código**. En lugar de escribir "Welcome" directamente en un componente, usamos una clave como `welcome` y el sistema i18n busca el texto apropiado según el idioma del usuario.

¿Por qué hacemos esto? Piense en lo que sucede sin esta separación. Si codificamos "Welcome" de forma fija (*hardcoded*) en nuestro componente y luego necesitamos admitir español, tendríamos que revisar cada componente, encontrar cada cadena y agregar lógica condicional para mostrar la versión en español. O tener una versión separada de la aplicación para cada idioma. Eso sería desordenado, propenso a errores y no tendría ningún sentido.

Con i18n, el componente siempre usa claves de traducción como `t('welcome')`. El sistema de traducción se encarga del resto. Cuando agregamos español, simplemente creamos un archivo de traducción al español con las mismas claves. Los componentes no cambian en absoluto.

#### Dónde almacenar las traducciones

Antes de construir nuestro sistema i18n, debemos decidir dónde residirán nuestras traducciones. Esta elección afecta cómo trabajan los traductores, cómo implementamos las actualizaciones y qué herramientas podemos usar.

Hay dos enfoques principales:
- **Traducciones en el código base (*In-codebase translations*)**: Almacenan los archivos de traducción directamente en el repositorio de código fuente, normalmente como archivos JSON, YAML o TypeScript. Este enfoque es simple y funciona bien para la mayoría de los proyectos. Las traducciones se controlan por versiones junto con el código, por lo que cuando agrega una función, agrega sus traducciones en la misma solicitud de extracción (*pull request*). Los cambios en las traducciones pasan por el mismo proceso de revisión que los cambios de código. La principal limitación es que actualizar una traducción requiere una implementación de código; no puede corregir un error tipográfico sin publicar una nueva versión.
- **Servicios de traducción externos**: Plataformas como Lokalise, Crowdin o Phrase separan las traducciones del código. Estas plataformas proporcionan interfaces web donde los traductores trabajan sin tocar el código base. Son valiosas para equipos más grandes, especialmente cuando trabajan con traductores profesionales que no deberían necesitar acceso al código base. Muchas ofrecen características como memoria de traducción, sugerencias automatizadas y gestión del flujo de trabajo. Sin embargo, añaden complejidad, costes y sobrecarga de integración que pueden no estar justificados para proyectos más pequeños.

Para nuestra aplicación, utilizamos **traducciones dentro del código base almacenadas como archivos TypeScript**. Esto nos brinda seguridad de tipos (TypeScript puede validar nuestras claves de traducción), simplicidad (sin dependencias externas) y una estrecha integración con nuestro flujo de trabajo de desarrollo. A medida que nuestro proyecto crezca, podríamos migrar a un servicio externo si fuera necesario, pero empezar de forma sencilla tiene sentido.

#### Cómo funciona nuestro sistema i18n

Ahora comprendamos el flujo completo de cómo funciona la internacionalización en nuestra aplicación React renderizada en el servidor. Esto le ayudará a ver cómo encajan todas las piezas que construiremos.

> **Figura 9.1** – *i18n system flow*

El diagrama muestra cómo fluyen las traducciones a través de nuestra aplicación:

##### 1. Detección y almacenamiento de idiomas
Cuando un usuario visita nuestra aplicación, debemos saber qué idioma mostrarle. La detección es sencilla: verificamos si existe una cookie de preferencia de idioma. Si la cookie existe, usamos ese idioma. Si no existe, usamos el inglés por defecto.

Los usuarios eligen explícitamente su idioma mediante el selector de idiomas que crearemos. Cuando realizan una selección, la almacenamos en una cookie segura `httpOnly`. Esto significa que su elección persiste en todas las sesiones del navegador y recargas de página. Tanto el servidor como el cliente leen esta misma cookie, lo que garantiza una detección de idioma coherente en ambos entornos.

##### 2. Renderizado del lado del servidor con traducciones
Cuando el servidor recibe una solicitud, lee la cookie de idioma antes de renderizar la página. El servidor tiene acceso a todos los archivos de traducción, por lo que puede renderizar inmediatamente toda la página en el idioma correcto. Esto es importante para el SEO ya que los motores de búsqueda ven contenido traducido. También es importante para el rendimiento, ya que los usuarios ven el contenido en su idioma al instante, sin esperar a que JavaScript se cargue y se ejecute.

El servidor envía HTML completamente traducido al navegador. Si un usuario español solicita la página de inicio, recibe un HTML con "Bienvenido" ya incluido, no una clave como `welcome` que deba traducirse en el lado del cliente.

##### 3. Hidratación del lado del cliente
Cuando JavaScript se carga en el navegador, React necesita "hidratarse": adjuntar detectores de eventos y hacer que la página sea interactiva. Para que esto funcione sin parpadeos ni re-renderizados, el cliente necesita las mismas traducciones que utilizó el servidor.

Empaquetamos las traducciones más utilizadas directamente en el JavaScript. Estas son traducciones que aparecen en cada página, como navegación, elementos comunes, etc. Están disponibles inmediatamente cuando se inicializa JavaScript.

El cliente detecta el idioma actual a partir del atributo `lang`, que se establece en el servidor, y carga esas traducciones empaquetadas. Ahora, cuando React se hidrata, usa las mismas claves de traducción y obtiene el mismo texto que renderizó el servidor. Sin parpadeos ni cambios de diseño.

##### 4. Carga dinámica de traducciones
No todas las traducciones están empaquetadas con JavaScript. Si empaquetáramos cada traducción para cada funcionalidad en cada idioma, la descarga inicial sería enorme. La mayoría de los usuarios nunca visitan todas las páginas, por lo que descargarían traducciones que nunca usan.

En cambio, cargamos las traducciones a petición. Cuando un usuario navega a las páginas de autenticación, el cliente obtiene el espacio de nombres (*namespace*) `auth` de nuestra API. Cuando visitan la sección de ideas, obtiene el espacio de nombres `ideas`. Esto sucede automáticamente. Configuramos qué espacios de nombres necesita cada ruta y `react-i18next` se encarga de la obtención.

Estos archivos de traducción se almacenan en caché de forma agresiva, por lo que después de la primera visita a una sección, las visitas posteriores son instantáneas.

##### 5. Cambio de idiomas
Cuando un usuario cambia de idioma, actualizamos la cookie a través de una llamada a la API y le decimos al sistema i18n del lado del cliente que cambie de idioma. Si las traducciones del nuevo idioma aún no están cargadas, se obtienen de la API. Una vez que todo está listo, toda la interfaz de usuario se vuelve a renderizar en el nuevo idioma. La cookie garantiza que si el usuario recarga la página o regresa más tarde, verá el mismo idioma.

Esta arquitectura nos brinda lo mejor de ambos mundos: páginas rápidas renderizadas por el servidor con traducciones completas para SEO y carga inicial, y actualizaciones eficientes del lado del cliente que solo cargan lo necesario. Los mismos componentes funcionan en ambos entornos porque siempre usan claves de traducción, nunca cadenas codificadas de forma fija.

Ahora construyamos este sistema pieza por pieza.

---

### Sección 2: Configuración de i18n en nuestra aplicación

Ahora que entendemos la arquitectura, implementémosla. Esto implica organizar las traducciones con espacios de nombres, configurar `react-i18next`, servir traducciones a través de una API, agregar seguridad de tipos y configurar los atributos de idioma y dirección.

#### Organización de traducciones con espacios de nombres (Namespaces)

A medida que agregamos más funciones, nuestros archivos de traducción podrían crecer fácilmente a miles de líneas. Encontrar y actualizar traducciones se volvería difícil. Los **espacios de nombres** resuelven este problema permitiéndonos dividir las traducciones en grupos lógicos.

En lugar de un archivo masivo que contenga cada traducción, creamos archivos más pequeños organizados por función o página. La página de inicio tiene sus propias traducciones, la autenticación tiene las suyas, y así sucesivamente. Esto hace que las traducciones sean más fáciles de encontrar y mantener. También ayuda con el rendimiento, ya que solo podemos cargar las traducciones que realmente necesitamos para la página actual.

Organizamos nuestras traducciones en dos niveles: traducciones a nivel de aplicación para cosas que se usan en todas partes y traducciones con ámbito de función (*feature-scoped*) que residen junto a sus funciones.

##### Traducciones a nivel de aplicación
Para las traducciones utilizadas en toda la aplicación, creamos archivos en el directorio `app/locales`:

```typescript
// src/app/locales/en/common.ts
export default {
  cancel: 'Cancel',
  delete: 'Delete',
  deleting: 'Deleting...',
  // ...
};
```

Este espacio de nombres `common` contiene traducciones que aparecen en muchas páginas.

También podemos crear archivos de espacios de nombres para páginas específicas:

```typescript
// src/app/locales/en/home.ts
export default {
  meta: {
    description:
      'A community platform for sharing and discovering AI ideas',
    title: 'AIdeas - Share and Discover AI Ideas',
  },
  subtitle:
    'A community platform for sharing and discovering AI ideas',
  title: 'AIdeas - Share and Discover AI Ideas',
  // ...
};
```

Anidamos traducciones relacionadas juntas para agruparlas. El objeto `meta` agrupa todas las traducciones relacionadas con metadatos. Cuando necesitamos encontrar una traducción, el anidamiento hace que sea obvio dónde buscar.

##### Traducciones con ámbito de función
Para funciones más grandes, mantenemos las traducciones cerca del código de la función en sí. Este es el mismo principio que usamos para organizar componentes y hooks:

```typescript
// src/features/auth/locales/en.ts
export default {
  alreadyHaveAccount: 'Already have an account?',
  creatingAccount: 'Creating account...',
  dontHaveAccount: "Don't have an account?",
  // ...
};
```

Al colocar las traducciones de funciones en `features/auth/locales`, hacemos que la función de autenticación sea autónoma. Si alguna vez necesitamos extraer esta función en un paquete separado o reutilizarla en otro lugar, todas sus traducciones vienen con ella.

##### Combinación de traducciones
Todos estos archivos de traducción separados deben unirse para que el sistema i18n pueda acceder a ellos. Creamos un archivo de índice que combina todo:

```typescript
// src/app/locales/en/index.ts
import type { ResourceLanguage } from 'i18next';
import authTranslations from '@/features/auth/locales/en';
import ideasTranslations from '@/features/ideas/locales/en';
import profileTranslations from '@/features/profile/locales/en';
import reviewsTranslations from '@/features/reviews/locales/en';
import about from './about';
import common from './common';
import components from './components';
import dashboard from './dashboard';
import home from './home';
import navigation from './navigation';
import notFound from './not-found';

export default {
  common,
  notFound,
  home,
  about,
  dashboard,
  navigation,
  components,
  auth: authTranslations,
  ideas: ideasTranslations,
  reviews: reviewsTranslations,
  profile: profileTranslations,
} satisfies ResourceLanguage;
```

Esto nos da espacios de nombres claros: `common`, `home`, `auth`, `ideas`, etc. Cuando usamos traducciones en componentes, las referenciamos como `common:cancel` o `auth:loginTitle`. El prefijo del espacio de nombres deja claro de dónde proviene cada traducción.

#### Configuración de React-i18next

`react-i18next` es la integración de React para `i18next`, que es una biblioteca i18n muy popular en el ecosistema JavaScript. Nos proporciona hooks y componentes que facilitan el trabajo con traducciones en React.

Para comenzar, creamos un archivo de configuración centralizado que define nuestros idiomas admitidos y cómo debe comportarse el sistema:

```typescript
// src/config/i18n.ts
export const languages = {
  en: 'English',
  es: 'Español',
} as const;

export type Language = keyof typeof languages;

const supportedLanguages = Object.keys(languages) as Language[];

export const i18nConfig = {
  defaultNS: 'common' as const,
  fallbackLng: 'en' as const,
  supportedLanguages,
  backend: {
    loadPath: '/api/locales/{{lng}}/{{ns}}',
  },
  detection: {
    order: ['htmlTag'],
    caches: [],
  },
  cookieName: 'lng' as const,
};
```

Analicemos qué hace cada configuración:
- `languages`: Asigna códigos de idioma a nombres para mostrar. `as const` hace que TypeScript los trate como tipos literales para una mejor seguridad de tipos.
- `supportedLanguages`: La lista de códigos de idioma que admitimos, extraída del objeto `languages`.
- `defaultNS`: El espacio de nombres que se utilizará cuando no especifiquemos uno. Dado que `common` contiene traducciones de uso frecuente, es un valor predeterminado sensato.
- `fallbackLng`: El idioma que se utilizará si el idioma preferido del usuario no está disponible. El valor predeterminado es el inglés (`'en'`).
- `backend.loadPath`: Patrón de URL para cargar traducciones que no están empaquetadas. Los marcadores de posición `{{lng}}` y `{{ns}}` se reemplazan con el idioma y el espacio de nombres. Crearemos este endpoint de API en breve.
- `detection.order`: Cómo detecta el cliente el idioma del usuario. Lo configuramos para leer desde el atributo HTML `lang`, que el servidor establece en función de la cookie.
- `cookieName`: El nombre de la cookie que almacena la preferencia de idioma del usuario.

Ahora usemos esta configuración en nuestra aplicación.

#### Creación del middleware de i18next

Dado que estamos utilizando el renderizado del lado del servidor, necesitamos un middleware que configure i18n antes de renderizar las páginas:

```typescript
// src/app/middleware/i18next.ts
import { createCookie } from 'react-router';
import { createI18nextMiddleware } from 'remix-i18next/middleware';
import { resources } from '@/app/locales';
import { i18nConfig } from '@/config/i18n';

export const localeCookie = createCookie(i18nConfig.cookieName, {
  path: '/',
  sameSite: 'lax',
  secure: process.env.NODE_ENV === 'production',
  httpOnly: true,
});

export const [i18nextMiddleware, getLocale, getInstance] =
  createI18nextMiddleware({
    detection: {
      supportedLanguages: i18nConfig.supportedLanguages,
      fallbackLanguage: i18nConfig.fallbackLng,
      cookie: localeCookie,
    },
    i18next: {
      resources,
      defaultNS: i18nConfig.defaultNS,
    },
  });
```

Este middleware realiza tres cosas importantes: crea una cookie segura para recordar la preferencia de idioma del usuario, detecta el idioma del usuario a partir de la cookie e inicializa una instancia de `i18next` con todas nuestras traducciones para que podamos representar páginas en el idioma correcto en el servidor.

#### Inicialización en el servidor

El servidor tiene acceso a todos los archivos de traducción a través del middleware que acabamos de configurar. El middleware lee la cookie de idioma e inicializa `i18next` con el idioma apropiado antes de renderizar.

En nuestro punto de entrada del servidor, envolvemos la aplicación con el proveedor de i18next para que todos los componentes puedan acceder a las traducciones:

```tsx
// src/app/entry.server.tsx
import { I18nextProvider } from 'react-i18next';
import { ServerRouter } from 'react-router';
import type { EntryContext } from 'react-router';
import { getInstance } from './middleware/i18next';

export default function handleRequest(
  request: Request,
  responseStatusCode: number,
  responseHeaders: Headers,
  routerContext: EntryContext,
  loadContext: RouterContextProvider,
) {
  // ...
  const { pipe, abort } = renderToPipeableStream(
    <I18nextProvider i18n={getInstance(loadContext)}>
      <ServerRouter
        context={routerContext}
        url={request.url}
        nonce={nonce}
      />
    </I18nextProvider>,
    {
      // ...
    },
  );
  // ...
}
```

El `I18nextProvider` hace que la instancia de `i18next` esté disponible para todos los componentes del árbol, de forma similar a como funciona React Context.

También debemos establecer los atributos `lang` y `dir` en el elemento HTML durante el renderizado del servidor. Estos atributos son importantes ya que los navegadores, los motores de búsqueda y los lectores de pantalla dependen de ellos:
- El atributo `lang` le dice a los lectores de pantalla cómo pronunciar el texto, ayuda a los motores de búsqueda a ofrecer contenido a los usuarios adecuados e informa a los navegadores sobre las opciones de traducción.
- El atributo `dir` controla la dirección del texto para idiomas que se leen de derecha a izquierda como el árabe y el hebreo.

Establecemos ambos atributos en el componente de layout raíz, que se procesa en el servidor:

```tsx
// src/app/root.tsx
import { useTranslation } from 'react-i18next';
import { useLoaderData } from 'react-router';
import { i18nextMiddleware } from '@/app/middleware/i18next';

export const middleware = [
  nonceMiddleware,
  userMiddleware,
  i18nextMiddleware,
];

export async function loader({ context }: Route.LoaderArgs) {
  // ...
}

export function Layout({ children }: { children: React.ReactNode }) {
  const { nonce } = useLoaderData<typeof loader>();
  const { i18n } = useTranslation();

  return (
    <html lang={i18n.language} dir={i18n.dir(i18n.language)}>
      {/* ... */}
    </html>
  );
}
```

Las partes clave aquí son:
- Matriz `middleware`: Incluye `i18nextMiddleware` para que se ejecute en cada solicitud y configure i18n antes de renderizar.
- Componente `Layout`: Obtiene la instancia de `i18n` de `useTranslation()` y la usa para establecer `i18n.language` en el atributo `lang` y `i18n.dir()` para el atributo `dir`. El middleware ya ha inicializado `i18next` con el idioma correcto de la cookie.

El método `i18n.dir()` devuelve `'ltr'` para idiomas de izquierda a derecha como el inglés y `'rtl'` para idiomas de derecha a izquierda como el árabe. Cuando establecemos `dir="rtl"`, el navegador maneja la mayoría de los cambios de diseño automáticamente.

Con el servidor configurado, el middleware se ejecuta en cada solicitud, detecta el idioma de la cookie y representa HTML completamente traducido con los atributos `lang` y `dir` correctos.

#### Inicialización en el cliente

Ahora que el servidor ha renderizado la página con el idioma correcto y ha establecido el atributo `lang`, el cliente debe inicializar `i18next` para que coincida. El cliente lee el idioma del atributo `lang` y utiliza complementos para cargar traducciones adicionales a petición.

Utilizamos **empaquetado parcial** (*partial bundling*): empaquetamos solo los espacios de nombres `common` y `navigation` (utilizados en cada página) y obtenemos otros espacios de nombres a petición. He aquí cómo configuramos esto:

```tsx
// src/app/entry.client.tsx
import i18next from 'i18next';
import I18nextBrowserLanguageDetector from 'i18next-browser-languagedetector';
import Fetch from 'i18next-fetch-backend';
import { startTransition, StrictMode } from 'react';
import { hydrateRoot } from 'react-dom/client';
import { I18nextProvider, initReactI18next } from 'react-i18next';
import { HydratedRouter } from 'react-router/dom';
import { i18nConfig } from '@/config/i18n';
import { resources } from './locales';

async function main() {
  await i18next
    .use(initReactI18next)
    .use(Fetch)
    .use(I18nextBrowserLanguageDetector)
    .init({
      defaultNS: i18nConfig.defaultNS, // common
      partialBundledLanguages: true,
      resources: {
        en: {
          common: resources.en.common,
          navigation: resources.en.navigation,
        },
        es: {
          common: resources.es.common,
          navigation: resources.es.navigation,
        },
      },
      ns: ['common', 'navigation'],
      fallbackLng: i18nConfig.fallbackLng, // en
      detection: i18nConfig.detection, // order: ['htmlTag'], caches: []
      backend: i18nConfig.backend, // loadPath: '/api/locales/{{lng}}/{{ns}}'
    });

  startTransition(() => {
    hydrateRoot(
      document,
      <I18nextProvider i18n={i18next}>
        <StrictMode>
          <HydratedRouter />
        </StrictMode>
      </I18nextProvider>,
    );
  });
}

main().catch((error) => console.error(error));
```

Analicemos lo que está sucediendo aquí:
- `use(initReactI18next)`: Conecta `i18next` a React para que funcione el hook `useTranslation`.
- `use(Fetch)`: Permite cargar traducciones desde nuestra API cuando sea necesario.
- `use(I18nextBrowserLanguageDetector)`: Proporciona el mecanismo de detección. Lo configuramos para leer desde el atributo HTML `lang`.
- `partialBundledLanguages: true`: Le dice a `i18next` que algunas traducciones están empaquetadas mientras que otras se cargarán más adelante. Sin este indicador, `i18next` pensaría que falta cualquier espacio de nombres que no esté en el paquete.
- `resources`: Incluye solo los espacios de nombres `common` y `navigation`. Aparecen en todas las páginas, por lo que los incluimos en el bundle. Otros espacios de nombres se cargan cuando es necesario.
- `ns: ['common', 'navigation']`: Precarga estos espacios de nombres al iniciar.
- `fallbackLng`: El idioma que se utilizará cuando el idioma solicitado no esté disponible. Establecido en `'en'` como nuestro valor predeterminado.
- `detection`: Configura cómo detectar el idioma del usuario. Leemos desde el atributo HTML `lang` (establecido por el servidor) y no almacenamos en caché el resultado de la detección ya que dependemos de la cookie establecida por el servidor.
- `backend`: Configura cómo obtener espacios de nombres que no están empaquetados. Apunta a nuestro endpoint de API en `/api/locales/{{lng}}/{{ns}}`.

Inicializamos `i18next` antes de hidratar React para asegurarnos de que las traducciones estén listas cuando los componentes se rendericen. Sin embargo, antes de hacer eso, necesitamos crear un endpoint de API que sirva las traducciones a petición.

#### Servir traducciones a través de la API

Para que la carga dinámica funcione, necesitamos un endpoint de API que sirva traducciones a petición:

```typescript
// src/app/routes/api/locales.ts
import { cacheHeader } from 'pretty-cache-header';
import { data } from 'react-router';
import { z } from 'zod';
import { resources } from '@/app/locales';
import type { Language } from '@/config/i18n';
import type { Route } from './+types/locales';

export async function loader({ params }: Route.LoaderArgs) {
  const lng = z
    .enum(Object.keys(resources) as Array<Language>)
    .safeParse(params.lng);

  if (lng.error) return data({ error: lng.error }, { status: 400 });

  const namespaces = resources[lng.data];
  const ns = z
    .enum(Object.keys(namespaces) as Array<keyof typeof namespaces>)
    .safeParse(params.ns);

  if (ns.error) return data({ error: ns.error }, { status: 400 });

  const headers = new Headers();
  if (process.env.NODE_ENV === 'production') {
    headers.set(
      'Cache-Control',
      cacheHeader({
        maxAge: '5m',
        sMaxage: '1d',
        staleWhileRevalidate: '7d',
        staleIfError: '7d',
      }),
    );
  }

  return data(namespaces[ns.data], { headers });
}
```

Este endpoint coincide con el patrón de URL `/api/locales/{{lng}}/{{ns}}` que configuramos anteriormente. Valida ambos parámetros mediante Zod y devuelve las traducciones solicitadas como JSON.

Dado que las traducciones no cambian con frecuencia, las almacenamos en caché de forma agresiva. Esto significa que los usuarios rara vez esperan solicitudes de traducción después de la primera carga.

#### Agregar seguridad de tipos a las claves de traducción

Las claves de traducción son cadenas, lo que significa que TypeScript no puede detectar errores tipográficos de forma predeterminada. Si escribimos `t('welcom')` en lugar de `t('welcome')`, no lo sabremos hasta que veamos la traducción rota en el navegador.

Podemos solucionar esto informando a TypeScript sobre nuestra estructura de traducción:

```typescript
// src/app/types/i18next.d.ts
import 'i18next';
import type { resources } from '@/app/locales';
import { i18nConfig } from '@/config/i18n';

declare module 'i18next' {
  interface CustomTypeOptions {
    defaultNS: typeof i18nConfig.defaultNS;
    resources: typeof resources.en;
  }
}
```

Esto le dice a TypeScript que nuestras traducciones siguen la estructura de `resources.en`. Ahora, cuando escribimos `t('`, nuestro editor muestra todas las claves disponibles. Los errores tipográficos se detectan en tiempo de compilación con un subrayado rojo, no en tiempo de ejecución cuando un usuario informa del error.

Utilizamos las traducciones al inglés como fuente de verdad. Si existe una clave en inglés, TypeScript la espera. Si hacemos referencia a una clave que no existe, TypeScript nos avisa. Esto también garantiza que no nos falte ninguna traducción en otros idiomas; de lo contrario, TypeScript nos avisará.

Con nuestro sistema i18n completamente configurado, estamos listos para usar traducciones en los componentes de nuestra aplicación.

---

### Sección 3: Uso de traducciones en la aplicación

`react-i18next` proporciona el hook `useTranslation` para acceder a las traducciones. Así es como reemplazamos las cadenas fijas con texto traducido.

Veamos un ejemplo simple de nuestra página de inicio:

```tsx
// src/app/routes/home.tsx
import { useTranslation } from 'react-i18next';
import { Link } from 'react-router';
import { Button } from '@/components/ui/button';

export default function HomePage() {
  const { t } = useTranslation(['home']);

  return (
    <div className="container mx-auto px-4 py-16">
      <Seo title={t('meta.title')} description={t('meta.description')} />
      <div className="text-center mb-16">
        <h1 className="text-4xl md:text-6xl font-bold mb-6">
          {t('title')}
        </h1>
        <p className="text-xl text-muted-foreground mb-8 max-w-2xl mx-auto">
          {t('subtitle')}
        </p>
        {/* ... */}
      </div>
      {/* ... */}
    </div>
  );
}
```

Pasamos `['home']` a `useTranslation` para indicarle qué espacio de nombres cargar. El hook devuelve una función `t` que usamos para obtener traducciones.

Cuando llamamos a `t('home:title')`, solicitamos la clave `title` del espacio de nombres `home`. Los dos puntos separan el espacio de nombres de la clave. Para traducciones anidadas como `t('home:meta.title')`, usamos la notación de puntos para navegar en el objeto `meta` y obtener la clave `title`.

#### Uso del espacio de nombres predeterminado

Dado que configuramos `common` como nuestro espacio de nombres predeterminado, podemos acceder a sus traducciones sin el prefijo del espacio de nombres:

```tsx
import { useTranslation } from 'react-i18next';

function DeleteButton() {
  const { t } = useTranslation();
  return <button>{t('delete')}</button>;
}
```

Aquí, `t('delete')` busca la clave `delete` en el espacio de nombres `common` automáticamente. Esto ahorra tener que escribir el prefijo para las traducciones que usamos con frecuencia.

#### Interpolación (Interpolation)

Las traducciones estáticas solo nos llevan hasta cierto punto. Las aplicaciones reales necesitan insertar valores dinámicos como nombres de usuario y recuentos.

La **interpolación** nos permite insertar variables en cadenas de traducción. Usamos llaves dobles como marcadores de posición:

```typescript
// src/app/locales/en/common.ts
export default {
  welcome: 'Welcome, {{username}}!',
  // ...
};
```

Para usar esto, pasamos un objeto con los valores de las variables:

```tsx
function WelcomeMessage({ username }: { username: string }) {
  const { t } = useTranslation();
  return <h1>{t('welcome', { username })}</h1>;
}
```

Cuando se procesa con `username="John"`, esto muestra "Welcome, John!". El marcador de posición `{{username}}` se reemplaza con cualquier valor que pasemos.

Esto es poderoso porque los traductores pueden colocar la variable en cualquier lugar de la oración. En algunos idiomas, el saludo puede estar estructurado de manera diferente, como "John, ¡bienvenido!". El traductor controla el orden de las palabras y el desarrollador solo proporciona los valores.

#### Pluralización (Pluralization)

Diferentes cantidades a menudo requieren diferentes redacciones. "1 idea" frente a "2 ideas" en inglés. `react-i18next` maneja esto con los sufijos `_one` y `_other`:

```typescript
// src/features/ideas/locales/en.ts
export default {
  ideasBy_one: '{{count}} Idea by {{username}}',
  ideasBy_other: '{{count}} Ideas by {{username}}',
  // ...
};
```

Cuando llamamos a la traducción con una variable `count`, `i18next` elige automáticamente la forma correcta:

```tsx
function UserIdeas({ count, username }: { count: number; username: string }) {
  const { t } = useTranslation(['ideas']);
  return <p>{t('ideas:ideasBy', { count, username })}</p>;
}
```

Si `count` es 1, `i18next` usa `ideasBy_one` y muestra "1 Idea by John". Para cualquier otro número, usa `ideasBy_other` y muestra "5 Ideas by John".

Para español:

```typescript
// src/features/ideas/locales/es.ts
export default {
  ideasBy_one: '{{count}} Idea de {{username}}',
  ideasBy_other: '{{count}} Ideas de {{username}}',
  // ...
};
```

El código sigue siendo el mismo; solo se diferencian los archivos de traducción.

#### Formateo de fechas

Las fechas son complicadas porque las diferentes regiones las formatean de manera diferente. El 15 de enero de 2024 en EE. UU. se convierte en 15/01/2024 en muchos países europeos. Incluso los nombres de los meses cambian; "January" en inglés es "enero" en español.

JavaScript tiene soporte integrado para esto a través de la API `Intl.DateTimeFormat`:

```typescript
// src/lib/date.ts
export function formatDate(
  date: string | Date,
  locale: string = 'en',
): string {
  const d = date instanceof Date ? date : new Date(date);
  if (isNaN(d.getTime())) {
    console.error(`Invalid date: "${date}"`);
    return '';
  }

  return new Intl.DateTimeFormat(locale, {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    timeZone: 'UTC',
  }).format(d);
}
```

Esta función formatea las fechas según la configuración regional (*locale*). Para inglés, podríamos obtener "Jan 15, 2024". Para español, podríamos obtener "15 ene 2024".

Para usar esto en componentes, obtenemos el idioma actual de la instancia de `i18n`:

```tsx
// src/features/ideas/components/idea-card.tsx
import { useTranslation } from 'react-i18next';
import { formatDate } from '@/lib/date';

export function IdeaCard({ idea }: IdeaCardProps) {
  const { i18n } = useTranslation();

  return (
    <div>
      <h2>{idea.title}</h2>
      <p>Created: {formatDate(idea.createdAt, i18n.language)}</p>
    </div>
  );
}
```

El hook `useTranslation` nos proporciona tanto la función `t` como la instancia `i18n`. Pasamos `i18n.language` a nuestra función `formatDate`, y las fechas se muestran en el formato correcto para el idioma del usuario.

---

### Sección 4: Cambio de idioma en la aplicación

Los usuarios necesitan una forma de cambiar su preferencia de idioma. Esto requiere tanto un componente de interfaz de usuario para que el usuario seleccione su idioma como un endpoint de API para persistir esa elección. Construyamos ambas piezas.

#### El componente selector de idiomas (LanguageSwitcher)

El selector es un menú desplegable que muestra los idiomas disponibles y permite a los usuarios elegir uno:

```tsx
// src/components/language-switcher.tsx
import { Check, Globe } from 'lucide-react';
import { useTranslation } from 'react-i18next';
import { Button } from '@/components/ui/button';
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu';
import { i18nConfig, languages, type Language } from '@/config/i18n';
import { useNotificationActions } from '@/stores/notifications';

export function LanguageSwitcher() {
  const { t, i18n } = useTranslation(['components', 'common']);
  const { showNotification } = useNotificationActions();

  const handleLanguageChange = async (language: Language) => {
    const formData = new FormData();
    formData.append(i18nConfig.cookieName, language);

    try {
      const response = await fetch('/api/set-language', {
        method: 'POST',
        body: formData,
      });

      if (response.ok) {
        await i18n.changeLanguage(language);
        showNotification({
          type: 'success',
          title: t('common:languageChanged', {
            lng: language,
          }),
        });
      }
    } catch (error) {
      console.error('Failed to change language:', error);
    }
  };

  return (
    <DropdownMenu>
      <DropdownMenuTrigger
        render={
          <Button variant="ghost" size="sm" className="h-8 w-8 p-0">
            <Globe className="h-4 w-4" />
            <span className="sr-only">
              {t('components:languageSwitcher.switchLanguage')}
            </span>
          </Button>
        }
      />
      <DropdownMenuContent align="end">
        {Object.entries(languages).map(([key, value]) => (
          <DropdownMenuItem
            key={key}
            onClick={() => handleLanguageChange(key as Language)}
            className="cursor-pointer"
          >
            <span className="flex items-center gap-2">
              {i18n.language === key && <Check className="h-4 w-4" />}
              <span className={i18n.language === key ? '' : 'ml-6'}>
                {value}
              </span>
            </span>
          </DropdownMenuItem>
        ))}
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```

El cambio de idioma ocurre en dos pasos:
1. Le decimos al servidor que actualice la cookie para que la preferencia persista.
2. Actualizamos la instancia de `i18n` del lado del cliente para que la interfaz de usuario se actualice de inmediato.

Sin ambos pasos, el cambio no persistiría tras las recargas de la página o no sería visible hasta que se actualizara el navegador.

#### El endpoint de la API

Para que el componente funcione, necesitamos un endpoint de API que establezca la cookie de idioma:

```typescript
// src/app/routes/api/set-language.ts
import { data } from 'react-router';
import z from 'zod';
import { localeCookie } from '@/app/middleware/i18next';
import { i18nConfig, languages, type Language } from '@/config/i18n';
import type { Route } from './+types/set-language';

const languageSchema = z.enum(
  Object.keys(languages) as [Language, ...Language[]],
);

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  const language = languageSchema.safeParse(
    formData.get(i18nConfig.cookieName),
  );

  if (!language.success) {
    return data({ success: false }, { status: 400 });
  }

  return data(
    { success: true },
    {
      headers: {
        'Set-Cookie': await localeCookie.serialize(language.data),
      },
    },
  );
}
```

Este endpoint valida que el idioma solicitado sea uno de los que admitimos y luego establece la cookie. La próxima vez que el usuario cargue una página, el servidor detectará su preferencia a partir de esta cookie y procesará la página en el idioma correcto.

---

### Sección: Resumen

En este capítulo, creamos un sistema de internacionalización completo para nuestra aplicación. Comenzamos entendiendo por qué separar el texto del código hace que las traducciones sean manejables.

Organizamos las traducciones utilizando **espacios de nombres** para mantener los archivos pequeños y enfocados. Los espacios de nombres a nivel de aplicación como `common` contienen traducciones compartidas, mientras que las traducciones con ámbito de función residen junto al código de su funcionalidad. Esta organización hace que las traducciones sean fáciles de encontrar y mantener.

Configuramos `react-i18next` con inicialización tanto en el servidor como en el cliente. El servidor procesa páginas con las traducciones correctas y el cliente se hidrata sin problemas. Creamos un endpoint de API para servir traducciones a petición, lo que permite el empaquetado parcial (*partial bundling*), manteniendo pequeño el paquete inicial de JavaScript.

La **seguridad de tipos** detecta errores de traducción de forma temprana. Al informar a TypeScript sobre nuestra estructura de traducción, obtenemos autocompletado y verificación en tiempo de compilación para las claves de traducción. También configuramos los atributos de idioma y dirección (`lang` y `dir`) para que los navegadores, los lectores de pantalla y los motores de búsqueda entiendan nuestro contenido.

Aprendimos a usar el hook `useTranslation` para acceder a traducciones en componentes, y cómo la **interpolación** y la **pluralización** manejan contenido dinámico. Implementamos el formato de fechas localizado utilizando la API `Intl` integrada en el navegador.

Finalmente, creamos un selector de idiomas que persiste la elección del usuario en una cookie. La preferencia se aplica en todas las sesiones, lo que brinda a los usuarios una experiencia coherente.

Con la internacionalización implementada, nuestra aplicación puede servir a usuarios de todo el mundo en sus idiomas preferidos.
