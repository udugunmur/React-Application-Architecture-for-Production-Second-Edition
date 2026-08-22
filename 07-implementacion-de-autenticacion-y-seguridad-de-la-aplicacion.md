# Parte 3: Autenticación, Seguridad y Rendimiento

## Capítulo 7: Implementación de Autenticación y Seguridad de la Aplicación

### Sección: Introducción

La autenticación y la autorización son fundamentales para crear aplicaciones seguras. Piense en la autenticación como el registro en un hotel; verifica quién es el usuario confirmando su identidad mediante credenciales de inicio de sesión. La autorización es como la tarjeta llave que recibe; determina qué puede hacer el usuario una vez dentro. En el contexto de nuestra aplicación, la autenticación confirma que alguien es un usuario registrado, mientras que la autorización garantiza que solo el autor de una idea pueda editarla o eliminarla.

Más allá de la autenticación y la autorización, necesitamos proteger nuestra aplicación y a sus usuarios de vulnerabilidades de seguridad evitando que se ejecute código malicioso en nombre del usuario.

Cubriremos los siguientes temas:

- Comprensión de la autenticación y autorización.
- Implementación de autenticación con cookies `httpOnly`.
- Protección de partes de la aplicación con políticas de autorización.
- Creación de flujos de registro, inicio de sesión y cierre de sesión.
- Protección de rutas autenticadas.
- Prevención de ataques XSS con sanitización de contenido.
- Aseguramiento de la aplicación con encabezados de seguridad (*security headers*).

Al final de este capítulo, tendremos un sistema de autenticación seguro implementado que protege la aplicación y aplica prácticas de seguridad para mantener seguros tanto a nuestra aplicación como a los usuarios.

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

Estamos trabajando en el Capítulo 7, así que navegue al directorio `chapter-07`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-07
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

Ejecute el script de configuración para el Capítulo 7 para configurar todo:

```bash
npm run setup 07
```

Luego inicie el servidor API:

```bash
npm run dev
```

El servidor API ahora debería estar ejecutándose en [http://localhost:9999](http://localhost:9999/).

Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: Autenticación

La **autenticación** es el proceso de verificar quién es un usuario. Cuando un usuario inicia sesión en nuestra aplicación, debemos verificar su identidad y luego recordar quién es mientras navega por diferentes páginas y realiza solicitudes a nuestra API. Esto es fundamental para crear aplicaciones que sirvan contenido personalizado y protejan datos confidenciales.

Sin autenticación, no podemos distinguir entre diferentes usuarios ni restringir el acceso a ciertas funciones. Cada usuario vería el mismo contenido y cualquiera podría acceder a cualquier dato. Esto funciona para sitios web públicos, pero la mayoría de las aplicaciones necesitan saber quién las está utilizando.

Implementaremos la autenticación mediante un enfoque basado en **tokens**. Cuando los usuarios inicien sesión con sus credenciales, nuestra API las verificará y devolverá tokens de autenticación. Estos tokens se almacenarán en cookies `httpOnly`, que son cookies a las que JavaScript no puede acceder. Esto es importante porque protege los tokens para que no sean robados por scripts maliciosos que puedan ejecutarse en nuestra página, ya que JavaScript del lado del cliente no puede acceder a las cookies `httpOnly`.

Vale la pena señalar que, si bien las cookies `httpOnly` reducen el riesgo de que los ataques de secuencias de comandos en sitios cruzados (*Cross-Site Scripting* o XSS) roben nuestros tokens, no protegen contra los ataques de falsificación de solicitudes en sitios cruzados (*Cross-Site Request Forgery* o CSRF) por sí solas. Para ayudar a mitigar CSRF, se puede usar el atributo de cookie `SameSite`; establecerlo en `Lax` o `Strict` indica a los navegadores que limiten cuándo se envía la cookie con solicitudes de origen cruzado. Para obtener más información sobre `SameSite`, puede consultar [https://web.dev/articles/samesite-cookies-explained](https://web.dev/articles/samesite-cookies-explained).

El siguiente diagrama muestra cómo funciona el flujo de autenticación:

> **Figura 7.1** – *The authentication flow*

En este flujo, el usuario envía sus credenciales a la API, que las valida y devuelve tokens de autenticación. Estos tokens se almacenan como cookies `httpOnly` en el navegador y se envían automáticamente con solicitudes posteriores para identificar al usuario.

Nuestra API utiliza dos tipos de tokens para manejar la autenticación:
- **Access tokens** (Tokens de acceso): Tokens de vida corta (generalmente 15 minutos) que demuestran la identidad del usuario para cada solicitud. Estos se envían con cada llamada a la API para identificar al usuario.
- **Refresh tokens** (Tokens de actualización): Tokens de mayor duración (generalmente 7 días) que pueden generar nuevos tokens de acceso cuando expiran los antiguos. Esto permite que los usuarios permanezcan conectados sin tener que volver a ingresar sus credenciales cada 15 minutos.

Este sistema de dos tokens equilibra la seguridad y la experiencia del usuario. Los tokens de acceso caducan rápidamente para limitar el daño si son interceptados, mientras que los tokens de actualización permiten a los usuarios permanecer conectados durante períodos más prolongados sin comprometer la seguridad.

Para admitir este flujo de autenticación, debemos ampliar nuestro cliente de API para manejar tokens, implementar páginas de registro e inicio de sesión y proteger las rutas que requieren autenticación.

#### Extensión del cliente API

Cuando expira nuestro token de acceso, la API responderá con un estado `401 Unauthorized`. En lugar de desconectar al usuario inmediatamente, deberíamos intentar obtener un nuevo token de acceso utilizando el token de actualización. De esta manera, los usuarios pueden permanecer conectados sin darse cuenta de que su token expiró.

Primero, actualicemos el cliente para enviar siempre cookies automáticamente en el lado del cliente:

```typescript
// src/lib/api.ts
async function fetchApi<T, TBody = unknown>(
  url: string,
  options: RequestOptions<TBody> = {},
): Promise<T> {
  // ...
  const makeRequest = async (accessToken?: string): Promise<Response> => {
    try {
      return await fetch(fullUrl, {
        // ...
        credentials: typeof window !== 'undefined' ? 'include' : undefined,
      });
    } catch (error) {
      // ...
    }
  };
}
```

Enviamos cookies automáticamente en el lado del cliente configurando la opción `credentials` en `include`. El valor predeterminado es `same-origin`, lo que significa que las cookies solo se envían para solicitudes al mismo origen. Pero nuestra API se ejecuta en un origen diferente, por lo que debemos enviar cookies explícitamente. En el lado del servidor, tendremos que pasar las cookies explícitamente en los encabezados de esta manera:

```typescript
const response = await api.get<GetCurrentUserResponse>('/auth/me', {
  headers: {
    Cookie: cookieHeader ?? '',
  },
});
```

También queremos admitir la actualización del token de acceso:

```typescript
// src/lib/api.ts
async function fetchApi<T, TBody = unknown>(
  url: string,
  options: RequestOptions<TBody> = {},
): Promise<T> {
  // ...
  // Handle 401 errors with automatic token refresh
  const isAuthenticationError =
    !response.ok &&
    response.status === 401 &&
    !url.endsWith('/auth/login') &&
    !url.endsWith('/auth/register');

  if (isAuthenticationError) {
    // Extract cookie header from options for server-side requests
    // On client-side, this will be undefined and credentials: 'include' will be used
    const cookieHeader = headers.Cookie;

    try {
      // Attempt to refresh the token
      const { accessToken } = await refreshToken(cookieHeader);
      // Retry the original request with the new token
      response = await makeRequest(accessToken);
    } catch (refreshError) {
      // If refresh fails, the original 401 error will be handled below
      console.warn('Token refresh failed:', refreshError);
    }
  }
  // ...
}
```

Cuando una solicitud falla con un estado 401, intentamos automáticamente actualizar el token y reintentar la solicitud original con el nuevo token de acceso.

Esta configuración garantiza que los usuarios permanezcan conectados sin problemas incluso cuando caducan sus tokens de acceso, y funciona correctamente tanto en el navegador como en el servidor.

El siguiente diagrama ilustra el proceso de actualización del token:

> **Figura 7.2** – *The refresh token flow*

Cuando una solicitud de API falla con un estado 401, el cliente llama automáticamente al endpoint de actualización utilizando la cookie del token de actualización. Si el token de actualización es válido, la API devuelve un nuevo token de acceso y el cliente reintenta la solicitud original. Todo esto sucede en segundo plano sin que el usuario se dé cuenta.

Ahora que tenemos el cliente de API listo para manejar la autenticación, necesitamos una forma para que los usuarios obtengan esos tokens en primer lugar. Los usuarios pueden registrarse como nuevos usuarios o iniciar sesión con credenciales existentes.

#### Página de registro

Para registrar un nuevo usuario, debemos crear una nueva ruta y un componente de formulario que, al enviarse, llamará al endpoint de registro que creará un nuevo usuario y devolverá los tokens de autenticación en las cookies.

```tsx
// src/app/routes/auth/register.tsx
export default function RegisterPage() {
  const navigate = useNavigate();
  const registerUserMutation = useRegisterUserMutation();

  const onSubmit = (data: RegisterUserData['body']) => {
    registerUserMutation.mutate(data, {
      onSuccess: () => {
        navigate('/dashboard');
      },
    });
  };

  return (
    <div className="container mx-auto px-4 py-16">
      <div className="max-w-md mx-auto">
        <Card>
          <CardHeader>
            <CardTitle className="text-2xl text-center">Register</CardTitle>
          </CardHeader>
          <CardContent>
            <RegisterForm
              onSubmit={onSubmit}
              error={registerUserMutation.error}
              isPending={registerUserMutation.isPending}
            />
            <div className="text-center mt-4">
              <p className="text-sm text-muted-foreground">
                Already have an account?{' '}
                <Link to="/auth/login" className="text-primary hover:underline">
                  Log In
                </Link>
              </p>
            </div>
          </CardContent>
        </Card>
      </div>
    </div>
  );
}
```

La página de registro se ve así:

> **Figura 7.3** – *The registration page*

Esta página de registro es sencilla. Renderiza un formulario dentro de un componente de tarjeta y maneja el envío llamando a la mutación de registro. Cuando el registro se realiza correctamente, dirigimos al usuario al panel de control. El componente de formulario recibe los estados de error y de carga de la mutación para que pueda mostrar mensajes de error y deshabilitar los campos de entrada mientras la solicitud está en curso.

La lógica de registro real reside en el hook de mutación:

```typescript
// src/features/auth/api/register.ts
export async function registerUser(
  data: RegisterUserData['body'],
): Promise<RegisterUserResponse> {
  const response = await api.post<RegisterUserResponse>('/auth/register', {
    body: data,
  });
  return zRegisterUserResponse.parse(response);
}

export function getRegisterUserMutationOptions() {
  return mutationOptions({
    mutationFn: registerUser,
  });
}

export function useRegisterUserMutation({
  options,
}: {
  options?: Omit<
    UseMutationOptions<RegisterUserResponse, Error, RegisterUserData['body']>,
    'mutationFn'
  >;
} = {}) {
  return useMutation({
    ...getRegisterUserMutationOptions(),
    ...options,
  });
}
```

La función de registro envía las credenciales del usuario al endpoint `/auth/register`. Cuando el registro se realiza correctamente, la API establece automáticamente los tokens de autenticación en cookies `httpOnly` en la respuesta, de modo que el usuario inicia sesión inmediatamente sin ningún paso adicional.

Ahora necesitamos configurar la ruta para renderizar la página de registro. Esto se hace en el archivo `routes.ts`:

```typescript
// src/app/routes.ts
export default [
  route('auth/register', './routes/auth/register.tsx'),
  // ...
];
```

Con el registro implementado, también necesitamos una forma para que los usuarios existentes vuelvan a iniciar sesión en la aplicación.

#### Página de inicio de sesión (Login page)

El flujo de inicio de sesión es muy similar al registro. Necesitamos una página con un formulario donde los usuarios puedan ingresar sus credenciales y, cuando envíen el formulario, llamamos al endpoint de inicio de sesión para autenticarlos.

```tsx
// src/app/routes/auth/login.tsx
export default function LoginPage() {
  const navigate = useNavigate();
  const loginUserMutation = useLoginUserMutation();

  const onSubmit = (data: LoginUserData['body']) => {
    loginUserMutation.mutate(data, {
      onSuccess: () => {
        navigate('/dashboard');
      },
    });
  };

  return (
    <div className="container mx-auto px-4 py-16">
      <div className="max-w-md mx-auto">
        <Card>
          <CardHeader>
            <CardTitle className="text-2xl text-center">Log In</CardTitle>
          </CardHeader>
          <CardContent>
            <LoginForm
              onSubmit={onSubmit}
              error={loginUserMutation.error}
              isPending={loginUserMutation.isPending}
            />
            <div className="text-center mt-4">
              <p className="text-sm text-muted-foreground">
                Don't have an account?{' '}
                <Link
                  to="/auth/register"
                  className="text-primary hover:underline"
                >
                  Register
                </Link>
              </p>
            </div>
          </CardContent>
        </Card>
      </div>
    </div>
  );
}
```

La página de inicio de sesión se ve así:

> **Figura 7.4** – *The login page*

La página de inicio de sesión sigue el mismo patrón que el registro. Maneja el envío de formularios con una mutación y navega al panel de control en caso de éxito.

La mutación llama al endpoint de inicio de sesión para verificar las credenciales del usuario:

```typescript
// src/features/auth/api/login.ts
export async function loginUser(
  data: LoginUserData['body'],
): Promise<LoginUserResponse> {
  const response = await api.post<LoginUserResponse>('/auth/login', {
    body: data,
  });
  return zLoginUserResponse.parse(response);
}

export function getLoginUserMutationOptions() {
  return mutationOptions({
    mutationFn: loginUser,
  });
}

export function useLoginUserMutation({
  options,
}: {
  options?: Omit<
    UseMutationOptions<LoginUserResponse, Error, LoginUserData['body']>,
    'mutationFn'
  >;
} = {}) {
  return useMutation({
    ...getLoginUserMutationOptions(),
    ...options,
  });
}
```

Al igual que el registro, el endpoint de inicio de sesión establece tokens de autenticación en cookies `httpOnly` cuando las credenciales son válidas. Luego, el usuario queda autenticado y puede acceder a las áreas protegidas de la aplicación.

También necesitamos configurar la ruta para renderizar la página de inicio de sesión. Esto se hace en el archivo `routes.ts`:

```typescript
// src/app/routes.ts
export default [
  route('auth/login', './routes/auth/login.tsx'),
  // ...
];
```

Ahora que los usuarios pueden registrarse e iniciar sesión, debemos proporcionarles una forma de cerrar sesión.

#### Cerrar sesión de usuario (Logout)

Cerrar sesión es diferente del registro y del inicio de sesión porque los usuarios no completan un formulario. En cambio, hacen clic en el botón "Logout" en la navegación y llamamos inmediatamente al endpoint de cierre de sesión para borrar sus tokens de autenticación.

Nuestro componente de navegación tiene un botón de cierre de sesión que llama a una función de callback `onLogout`. Implementaremos este callback en el componente de layout que envuelve nuestra aplicación:

```tsx
// src/app/routes/layout.tsx
import { Outlet, useNavigate } from 'react-router';
import { Navigation } from '@/components/navigation';
import { useLogoutUserMutation } from '@/features/auth/api/logout';
import { useUser } from '@/features/auth/hooks/use-user';

export default function Layout() {
  const user = useUser();
  const navigate = useNavigate();
  const logoutUserMutation = useLogoutUserMutation({
    options: {
      onSuccess: () => navigate('/'),
    },
  });

  const handleLogout = async () => {
    logoutUserMutation.mutate();
  };

  return (
    <div>
      <Navigation user={user} onLogout={handleLogout} />
      <main className="min-h-screen bg-background">
        <Outlet />
      </main>
    </div>
  );
}
```

El componente de layout utiliza el hook `useUser` para obtener el usuario actual y lo pasa a la navegación. Cuando el usuario hace clic en el botón de cierre de sesión, se llama a la función `handleLogout`, lo que activa la mutación de cierre de sesión. Después de un cierre de sesión exitoso, dirigimos al usuario de regreso a la página de inicio.

Ahora implementemos la mutación de cierre de sesión:

```typescript
// src/features/auth/api/logout.ts
export async function logoutUser(): Promise<LogoutUserResponse> {
  const response = await api.post<LogoutUserResponse>('/auth/logout', {
    body: {},
  });
  return zLogoutUserResponse.parse(response);
}

export function getLogoutUserMutationOptions() {
  return mutationOptions({
    mutationFn: logoutUser,
  });
}

export function useLogoutUserMutation({
  options,
}: {
  options?: Omit<
    UseMutationOptions<LogoutUserResponse, Error, void>,
    'mutationFn'
  >;
} = {}) {
  return useMutation({
    ...getLogoutUserMutationOptions(),
    ...options,
  });
}
```

La función de cierre de sesión llama al endpoint `/auth/logout`, que borra los tokens de autenticación de las cookies. Después de esto, el usuario ya no está autenticado y deberá iniciar sesión nuevamente para acceder a las páginas protegidas.

Pero, ¿cómo sabe nuestra aplicación si estamos autenticados o no? Necesitamos una forma de acceder a la información del usuario actual en toda nuestra aplicación.

#### Acceso al usuario en la aplicación

Por lo general, necesitamos acceder a la información del usuario actual en muchas partes de nuestra aplicación. La navegación muestra el nombre del usuario, el panel muestra datos específicos del usuario y debemos decidir qué características mostrar según los permisos del usuario. En lugar de obtener el usuario en cada componente, lo obtendremos una vez y lo pondremos a disposición en toda la aplicación.

Usaremos el **middleware** de React Router para cargar al usuario en el servidor y ponerlo a disposición de todos los componentes. Primero, necesitamos una función que obtenga los datos del usuario actual de la API:

```typescript
// src/features/auth/api/get-me.ts
export async function getMe(
  cookieHeader?: string,
): Promise<GetCurrentUserResponse> {
  const response = await api.get<GetCurrentUserResponse>('/auth/me', {
    headers: {
      Cookie: cookieHeader ?? '',
    },
  });
  return zGetCurrentUserResponse.parse(response);
}
```

Esta función llama al endpoint `/auth/me` para obtener los datos del usuario actual. Acepta un parámetro opcional `cookieHeader` porque lo llamaremos en el servidor, donde las cookies deben pasarse explícitamente.

Ahora necesitamos obtener estos datos de usuario y ponerlos a disposición en toda nuestra aplicación mediante middleware. Primero, debemos habilitar el middleware en nuestra aplicación:

```typescript
// react-router.config.ts
import type { Config } from '@react-router/dev/config';

export default {
  // ...
  future: {
    v8_middleware: true,
  },
} satisfies Config;
```

Esto es requerido por React Router, ya que es una característica nueva que estará disponible de forma predeterminada en la próxima versión principal de React Router.

Ahora creemos el middleware de usuario:

```typescript
// src/app/middleware/user.ts
import { createContext, type MiddlewareFunction } from 'react-router';
import { getMe } from '@/features/auth/api/get-me';
import type { CurrentUser } from '@/types/generated/types.gen';

export const userContext = createContext<CurrentUser | null>();

function hasAuthCookies(request: Request): boolean {
  const cookieHeader = request.headers.get('Cookie');
  if (!cookieHeader) return false;
  return (
    cookieHeader.includes('accessToken=') ||
    cookieHeader.includes('refreshToken=')
  );
}

export const userMiddleware: MiddlewareFunction = async (
  { request, context },
  next,
) => {
  try {
    const existingUser = context.get(userContext);
    if (existingUser !== undefined) {
      return next();
    }
  } catch {}

  if (!hasAuthCookies(request)) {
    context.set(userContext, null);
    return next();
  }

  try {
    const cookieHeader = request.headers.get('Cookie') || '';
    const user = await getMe(cookieHeader);
    context.set(userContext, user);
  } catch {
    context.set(userContext, null);
  }

  return next();
};
```

Este middleware se ejecuta en cada solicitud y obtiene el usuario actual si las cookies de autenticación están presentes. Analicemos cómo funciona:
1. **Comprobar si existe un usuario**: Si el usuario ya está en el contexto, omitimos la búsqueda para evitar solicitudes duplicadas.
2. **Comprobar cookies de autenticación**: Solo intentamos obtener el usuario si las cookies de autenticación están presentes en la solicitud.
3. **Obtener y almacenar usuario**: Si existen cookies, obtenemos los datos del usuario y los almacenamos en el contexto.
4. **Manejar errores con elegancia**: Si la obtención falla (token no válido, error de red, etc.), establecemos el usuario en `null` en lugar de bloquear la aplicación.

El middleware almacena el objeto de usuario o `null` en el contexto de solicitud de React Router (que no debe confundirse con la Context API de React), por lo que el código posterior siempre sabe si un usuario está autenticado.

Para activar este middleware, debemos agregarlo a la matriz de middleware en nuestro archivo raíz:

```typescript
// src/app/root.tsx
export const middleware = [userMiddleware];
// ...
```

Al agregar `userMiddleware` a la matriz de middleware, se ejecutará en cada solicitud antes de que se ejecute cualquier loader. Esto garantiza que el usuario esté disponible en el contexto cuando lo necesitemos.

Ahora podemos acceder al usuario desde el contexto en nuestro root loader:

```typescript
// src/app/root.tsx
export async function loader({ context }: Route.LoaderArgs) {
  const user = context.get(userContext);
  return data({ user });
}
```

El loader raíz obtiene el usuario del contexto y lo devuelve. Esto hace que los datos del usuario estén disponibles para todos los componentes a través del mecanismo de datos del loader de React Router.

Con los datos del usuario cargados en la raíz, podemos crear un custom hook para acceder a ellos desde cualquier componente:

```typescript
// src/features/auth/hooks/use-user.ts
import { useRouteLoaderData } from 'react-router';
import type { RootLoaderData } from '@/types/app-context';

export function useUser() {
  const rootData = useRouteLoaderData<RootLoaderData>('root');
  return rootData?.user ?? null;
}
```

El hook `useUser` obtiene los datos del loader raíz y extrae el usuario de ellos. Este hook se puede llamar desde cualquier componente de nuestra aplicación para acceder al usuario actual.

He aquí cómo lo usamos en la práctica:

```tsx
// src/app/routes/layout.tsx
import { useUser } from '@/features/auth/hooks/use-user';

export default function Layout() {
  const user = useUser();
  // ...
}
```

Cualquier componente ahora puede llamar a `useUser()` para obtener el usuario actual. Si el usuario está autenticado, devuelve sus datos. Si no, devuelve `null`.

Tenemos la autenticación funcionando y podemos acceder al usuario en toda nuestra aplicación, pero aún debemos proteger ciertas rutas para que solo los usuarios autenticados puedan acceder a ellas.

#### Protección de rutas

Algunas rutas de nuestra aplicación solo deberían ser accesibles para usuarios autenticados. Por ejemplo, las páginas del panel no tienen sentido para los usuarios que no han iniciado sesión. Necesitamos una forma de proteger estas rutas y redirigir a los usuarios no autenticados a la página de inicio de sesión.

Podemos crear un middleware que verifique si un usuario está autenticado. De lo contrario, los redirige a la página de inicio de sesión antes de que se cargue la ruta:

```typescript
// src/app/middleware/protected.ts
import { redirect, type MiddlewareFunction } from 'react-router';
import { userContext } from './user';

export const protectedMiddleware: MiddlewareFunction = async (
  { context },
  next,
) => {
  const user = context.get(userContext);

  if (!user) {
    throw redirect('/auth/login');
  }

  return next();
};
```

Este middleware es simple pero poderoso. Obtiene el usuario del contexto y comprueba si está autenticado. Si no hay ningún usuario, lanza una redirección a la página de inicio de sesión, lo que detiene la continuación de la solicitud. Si hay un usuario, llama a `next()` para continuar procesando la solicitud.

El orden de ejecución del middleware es importante: el middleware de usuario debe ejecutarse antes del middleware protegido porque el middleware protegido necesita acceder al usuario que fue cargado por el middleware de usuario.

Ahora podemos aplicar este middleware para proteger rutas específicas. Dado que nuestras rutas del panel están todas anidadas bajo el layout del panel, podemos agregar el middleware allí para protegerlas todas a la vez:

```tsx
// src/app/routes/dashboard/layout.tsx
export const middleware = [protectedMiddleware];

export default function DashboardLayout() {
  // ...
}
```

Al agregar `protectedMiddleware` al layout del panel, todas las rutas anidadas debajo del panel verificarán la autenticación. Si un usuario intenta acceder al panel sin haber iniciado sesión, será redirigido a la página de inicio de sesión.

Con la autenticación en su lugar, sabemos quiénes son nuestros usuarios y podemos proteger rutas completas. Sin embargo, saber quién es un usuario no nos dice qué se le permite hacer en la aplicación. Aquí es donde entra en juego la autorización.

---

### Sección 2: Autorización

La autenticación nos dice quiénes son los usuarios, pero la **autorización** determina qué pueden hacer. Estos son dos conceptos diferentes que trabajan juntos. La autenticación responde a "¿Eres quien dices ser?", mientras que la autorización responde a "¿Tienes permiso para realizar esta acción?".

Por ejemplo, la autenticación nos permite saber que un usuario ha iniciado sesión como John. Luego, la autorización determina si John puede editar una idea en particular. Quizás John solo pueda editar sus propias ideas, no las creadas por otros usuarios. Este tipo de verificación de permisos es la autorización.

Sin autorización, los usuarios autenticados podrían realizar cualquier acción en la aplicación. Podrían eliminar el contenido de otros usuarios, modificar datos que no poseen o acceder a funciones a las que no deberían tener acceso. Las reglas de autorización definen los límites de lo que cada usuario puede hacer.

En nuestra aplicación, necesitamos autorización para varios escenarios:
- Los usuarios solo pueden editar y eliminar sus propias ideas.
- Los usuarios no pueden opinar sobre sus propias ideas.
- Los usuarios solo pueden revisar cada idea una vez.
- Los usuarios solo pueden editar su propio perfil.

Implementaremos la autorización mediante un enfoque basado en **políticas** (*policies*). Las políticas son funciones que toman al usuario actual y a un recurso, y luego devuelven si el usuario tiene permiso para realizar una acción en ese recurso.

Creemos políticas de autorización para los diferentes recursos en nuestra aplicación:

```typescript
// src/features/auth/lib/authorization-policies.ts
import type {
  CurrentUser,
  Idea,
  Review,
  User,
} from '@/types/generated/types.gen';

export const IdeaPolicies = {
  canCreate: (currentUser: CurrentUser | null): boolean => {
    const isAuthenticated = !!currentUser;
    return isAuthenticated;
  },
  canEdit: (currentUser: CurrentUser | null, idea: Idea): boolean => {
    const isIdeaAuthor = currentUser?.id === idea.authorId;
    return isIdeaAuthor;
  },
  canDelete: (currentUser: CurrentUser | null, idea: Idea): boolean => {
    const isIdeaAuthor = currentUser?.id === idea.authorId;
    return isIdeaAuthor;
  },
};

export const ReviewPolicies = {
  canCreate: (
    currentUser: CurrentUser | null,
    idea: Idea,
    existingReviews?: Review[],
  ): boolean => {
    const isAuthenticated = !!currentUser;
    if (!isAuthenticated) return false;

    const isIdeaAuthor = currentUser.id === idea.authorId;
    if (isIdeaAuthor) return false;

    const hasAlreadyReviewed = existingReviews?.some(
      (review) => review.authorId === currentUser.id,
    );
    if (hasAlreadyReviewed) return false;

    return true;
  },
  canEdit: (currentUser: CurrentUser | null, review: Review): boolean => {
    const isReviewAuthor = currentUser?.id === review.authorId;
    return isReviewAuthor;
  },
  canDelete: (currentUser: CurrentUser | null, review: Review): boolean => {
    const isReviewAuthor = currentUser?.id === review.authorId;
    return isReviewAuthor;
  },
};

export const ProfilePolicies = {
  canEdit: (currentUser: CurrentUser | null, user: User): boolean => {
    const isUserAuthor = currentUser?.id === user.id;
    return isUserAuthor;
  },
};
```

Estas políticas de autorización encapsulan nuestras reglas comerciales sobre quién puede hacer qué. Cada política es una función simple que devuelve `true` o `false` según el usuario actual y el recurso al que se accede.

Las políticas siguen un patrón claro:
- **Políticas de ideas**: Los usuarios deben haber iniciado sesión para crear ideas y solo pueden editar o eliminar las ideas de las que son autores.
- **Políticas de reseñas**: Los usuarios deben iniciar sesión, no pueden opinar sobre sus propias ideas y no pueden opinar sobre la misma idea dos veces.
- **Políticas de perfil**: Los usuarios solo pueden editar su propio perfil.

Al centralizar estas reglas en un solo lugar, las hacemos fáciles de actualizar y mantener. Si necesitamos cambiar quién puede hacer qué, simplemente actualizamos las funciones de política.

Ahora necesitamos una forma de usar estas políticas en nuestros componentes. Crearemos un hook que envuelva las políticas de autorización y las haga fáciles de usar en toda nuestra aplicación:

```typescript
// src/features/auth/hooks/use-authorization.ts
import type { Idea, Review, User } from '@/types/generated/types.gen';
import {
  IdeaPolicies,
  ProfilePolicies,
  ReviewPolicies,
} from '../lib/authorization-policies';
import { useUser } from './use-user';

export function useAuthorization() {
  const currentUser = useUser();

  return {
    // Ideas
    canCreateIdea: () => IdeaPolicies.canCreate(currentUser),
    canEditIdea: (idea: Idea) => IdeaPolicies.canEdit(currentUser, idea),
    canDeleteIdea: (idea: Idea) => IdeaPolicies.canDelete(currentUser, idea),

    // Reviews
    canCreateReview: (idea: Idea, reviews?: Review[]) =>
      ReviewPolicies.canCreate(currentUser, idea, reviews),
    canEditReview: (review: Review) =>
      ReviewPolicies.canEdit(currentUser, review),
    canDeleteReview: (review: Review) =>
      ReviewPolicies.canDelete(currentUser, review),

    // Profile
    canEditProfile: (user: User) => ProfilePolicies.canEdit(currentUser, user),
  };
}
```

El hook `useAuthorization` proporciona una forma conveniente de verificar permisos en nuestros componentes. Obtiene el usuario actual con el hook `useUser` y lo pasa a las funciones de política correspondientes. Esto nos da una API limpia para las comprobaciones de autorización en toda nuestra aplicación.

En lugar de importar funciones de política y el usuario actual en cada componente, simplemente podemos llamar a `useAuthorization()` y obtener todas las comprobaciones de permisos que necesitamos.

Veamos cómo usamos este hook en un componente real:

```tsx
// src/app/routes/dashboard/ideas/ideas.tsx
import { Plus } from 'lucide-react';
import { Link } from 'react-router';
import { Button } from '@/components/ui/button';
import { useAuthorization } from '@/features/auth/hooks/use-authorization';
import { useCurrentUserIdeasQuery } from '@/features/ideas/api/get-current-user-ideas';
import { IdeasList } from '@/features/ideas/components/ideas-list';
import type { Route } from './+types/ideas';

export default function MyIdeasPage() {
  const ideasQuery = useCurrentUserIdeasQuery();
  const ideas = ideasQuery.data?.data;
  const { canCreateIdea } = useAuthorization();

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
          {canCreateIdea() && (
            <Link to="/dashboard/ideas/new">
              <Button>
                <Plus className="mr-2 h-4 w-4" /> New Idea
              </Button>
            </Link>
          )}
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

En este ejemplo, usamos el hook `useAuthorization` para verificar si el usuario actual puede crear ideas. Según esa verificación, renderizamos condicionalmente el botón "New Idea". Si el usuario no tiene permiso, el botón simplemente no aparece en la interfaz de usuario.

Este patrón funciona en toda nuestra aplicación: verificamos los permisos antes de mostrar los botones de acción, antes de navegar a las páginas de edición y en los formularios antes de habilitar los botones de envío. La interfaz de usuario se adapta a lo que cada usuario puede hacer.

> [!IMPORTANT]
> Es importante tener en cuenta que las comprobaciones de autorización en la interfaz de usuario tienen que ver con la **experiencia del usuario**, no con la **seguridad**. Evitan que los usuarios vean botones para acciones que no pueden realizar, lo que evita confusiones y mensajes de error. Sin embargo, también debemos hacer cumplir la autorización en el lado del servidor en nuestra API. Un usuario malintencionado podría eludir las comprobaciones del lado del cliente, por lo que el backend debe verificar los permisos antes de permitir cualquier acción en el lado del servidor.

Con la autenticación y la autorización implementadas, los usuarios pueden iniciar sesión y la aplicación sabe qué puede hacer cada usuario. Pero aún debemos protegernos contra las amenazas de seguridad que pueden afectar a cualquier aplicación web, independientemente de la autenticación.

---

### Sección 3: Seguridad de la aplicación

La autenticación nos dice quiénes son los usuarios, pero la seguridad se trata de protegerlos a ellos y a nuestra aplicación de ataques maliciosos. Incluso con una autenticación perfecta, nuestra aplicación puede ser vulnerable a ataques que roban datos, secuestran sesiones de usuarios o ejecutan código malicioso.

Las aplicaciones web enfrentan muchas amenazas de seguridad, pero dos de las más comunes son los ataques de **Cross-Site Scripting (XSS)** y la falta de **encabezados de seguridad**. Los ataques XSS inyectan scripts maliciosos en nuestra aplicación, mientras que la falta de encabezados de seguridad deja a nuestra aplicación vulnerable a varios ataques basados en el navegador. Veamos cómo protegernos contra estas amenazas.

#### Sanitización de contenido

El Cross-Site Scripting (XSS) es una de las vulnerabilidades de seguridad web más comunes. Ocurre cuando un atacante inyecta código JavaScript malicioso en nuestra aplicación, que luego se ejecuta en los navegadores de otros usuarios. Por ejemplo, si un usuario puede enviar contenido que incluye etiquetas `<script>` y mostramos ese contenido sin sanitizarlo, el script se ejecutará en el navegador de cada usuario que lo vea.

Esto es particularmente peligroso porque el script malicioso se ejecuta con los mismos permisos que nuestra aplicación. Puede leer cookies, acceder al almacenamiento local (*local storage*), realizar solicitudes de API en nombre del usuario o redirigir a los usuarios a sitios maliciosos. Aunque estamos usando cookies `httpOnly` para la autenticación (a las que JavaScript no puede acceder), los ataques XSS aún pueden realizar acciones como el usuario que ha iniciado sesión.

En nuestra aplicación, los usuarios pueden crear ideas con descripciones en formato markdown. Markdown se convierte a HTML para su visualización, lo que significa que estamos renderizando HTML que proviene de la entrada del usuario. Si no sanitizamos este HTML, los usuarios podrían inyectar scripts maliciosos en su contenido de markdown.

Usaremos **DOMPurify** para sanitizar el HTML antes de renderizarlo. DOMPurify elimina cualquier contenido potencialmente peligroso como etiquetas `<script>`, controladores de eventos en línea y atributos peligrosos, mientras mantiene elementos HTML seguros como encabezados, listas y enlaces:

```tsx
// src/components/markdown-renderer.tsx
import DOMPurify from 'isomorphic-dompurify';
import { useMemo } from 'react';
import { remark } from 'remark';
import remarkGfm from 'remark-gfm';
import remarkHtml from 'remark-html';

export type MarkdownRendererProps = {
  content: string;
  className?: string;
};

export function MarkdownRenderer({
  content,
  className = '',
}: MarkdownRendererProps) {
  const htmlContent = useMemo(() => {
    try {
      // Process markdown to HTML
      const result = remark()
        .use(remarkGfm) // GitHub Flavored Markdown
        .use(remarkHtml, { sanitize: false })
        .processSync(content);

      const sanitizedHtml = DOMPurify.sanitize(result.toString(), {
        ALLOWED_TAGS: [
          'p',
          'br',
          'strong',
          'em',
          'u',
          's',
          'code',
          'pre',
          'h1',
          'h2',
          'h3',
          'h4',
          'h5',
          'h6',
          'ul',
          'ol',
          'li',
          'blockquote',
          'a',
          'table',
          'thead',
          'tbody',
          'tr',
          'th',
          'td',
          'hr',
        ],
        ALLOWED_ATTR: ['href', 'title', 'class'],
        ALLOW_DATA_ATTR: false,
        ALLOWED_URI_REGEXP:
          /^(?:(?:(?:f|ht)tps?|mailto):|[^a-z]|[a-z+.-]+(?:[^a-z+.-:]|$))/i,
      });

      return sanitizedHtml;
    } catch (error) {
      console.error('Error processing markdown:', error);
      return `<p>Error rendering markdown content</p>`;
    }
  }, [content]);

  return (
    <div
      className={`prose prose-sm max-w-none dark:prose-invert ${className}`}
      dangerouslySetInnerHTML={{ __html: htmlContent }}
    />
  );
}
```

Analicemos cómo este componente protege contra XSS:
- **Procesamiento en dos pasos**: Primero, convertimos markdown a HTML usando `remark`. Luego, sanitizamos el HTML con `DOMPurify`. Deshabilitamos intencionalmente la sanitización integrada de remark porque DOMPurify hace un mejor trabajo.
- **Lista de permitidos estricta (*Strict allowlist*)**: Solo permitimos etiquetas HTML específicas que sean seguras y necesarias para el contenido de texto. Etiquetas como `<script>`, `<iframe>` y `<object>` se bloquean automáticamente.
- **Atributos limitados**: Solo permitimos atributos seguros como `href`, `title` y `class`. Se bloquean los controladores de eventos como `onclick`.
- **Protocolos seguros**: Para los enlaces, solo permitimos protocolos `http:`, `https:` y `mailto:`. Esto evita enlaces `javascript:` que podrían ejecutar código.

El resultado es que los usuarios pueden escribir contenido markdown enriquecido con formato, enlaces y listas, pero no pueden inyectar scripts maliciosos ni elementos HTML peligrosos.

La sanitización de contenido protege contra ataques XSS, pero hay otra capa de seguridad que necesitamos: los encabezados de seguridad.

#### Encabezados de seguridad (Security headers)

Los **encabezados de seguridad** son encabezados HTTP especiales que le dicen al navegador cómo comportarse al manejar nuestra aplicación. Son como reglas que sigue el navegador para proteger a los usuarios de diversos ataques. Sin estos encabezados, los navegadores utilizan comportamientos predeterminados que no siempre son seguros.

Los navegadores modernos admiten muchos encabezados de seguridad que pueden prevenir ataques como el *clickjacking*, el análisis indebido de tipos MIME (*MIME-type sniffing*) y las secuencias de comandos en sitios cruzados. Al configurar estos encabezados en todas nuestras respuestas, creamos múltiples capas de defensa que trabajan juntas para proteger nuestra aplicación y a los usuarios.

Implementemos una función que aplique todos los encabezados de seguridad necesarios a nuestras respuestas:

```typescript
// src/lib/security-headers.ts
export function applySecurityHeaders(
  responseHeaders: Headers,
  nonce: string,
): void {
  const isProd = (process.env.NODE_ENV as string) === 'production';
  const apiUrl = process.env.VITE_API_URL as string | undefined;

  const securityHeaders = getSecurityHeaders(isProd, apiUrl, nonce);

  Object.entries(securityHeaders).forEach(([key, value]) => {
    responseHeaders.set(key, value);
  });
}

function getSecurityHeaders(
  isProd: boolean,
  apiUrl?: string,
  nonce?: string,
): Record<string, string> {
  return {
    'X-Frame-Options': 'DENY',
    'X-Content-Type-Options': 'nosniff',
    'Referrer-Policy': 'strict-origin-when-cross-origin',
    ...(isProd
      ? {
          'Strict-Transport-Security':
            'max-age=63072000; includeSubDomains',
        }
      : {}),
    'Content-Security-Policy': [
      "default-src 'self'",
      `script-src 'self' 'nonce-${nonce}'`,
      "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com",
      "font-src 'self' https://fonts.gstatic.com",
      "img-src 'self' data: https:",
      `connect-src 'self' ${apiUrl}`,
    ].join('; '),
  };
}
```

Esto es lo que hace cada encabezado de seguridad:
- **`X-Frame-Options: DENY`**: Evita que nuestro sitio se incruste en un iframe. Esto detiene los ataques de clickjacking en los que los atacantes superponen iframes invisibles encima de los botones para engañar a los usuarios para que hagan clic en ellos.
- **`X-Content-Type-Options: nosniff`**: Evita que los navegadores adivinen el tipo de contenido de los archivos. Sin esto, los navegadores podrían ejecutar un archivo como JavaScript incluso si dijéramos que era una imagen, lo que podría provocar ataques XSS.
- **`Referrer-Policy: strict-origin-when-cross-origin`**: Controla qué información se envía en el encabezado `Referer`. Esto equilibra la privacidad (no filtrar URLs completas a otros sitios) con la funcionalidad (permitir análisis en el mismo origen).
- **`Strict-Transport-Security`**: Obliga a los navegadores a utilizar únicamente conexiones HTTPS a nuestro sitio. Esto evita que los atacantes intercepten el tráfico degradando a los usuarios a HTTP. Solo habilitamos esto en producción ya que usamos HTTP en desarrollo.
- **`Content-Security-Policy`**: Este es el encabezado de seguridad más potente. Controla de dónde puede cargar recursos el navegador, lo que explicaremos en detalle a continuación.

El encabezado **Content-Security-Policy (CSP)** le dice al navegador qué fuentes son seguras para cargar recursos. Sin CSP, el navegador cargará scripts, estilos, imágenes y otros recursos desde cualquier lugar. CSP crea una lista de permitidos de fuentes confiables.

Nuestra CSP tiene varias directivas:
- `default-src 'self'`: Por defecto, solo carga recursos de nuestro propio origen.
- `script-src 'self' 'nonce-...'`: Solo carga scripts de nuestro origen o scripts con un nonce coincidente.
- `style-src 'self' 'unsafe-inline' https://fonts.googleapis.com`: Carga estilos desde nuestro origen, permite estilos en línea (necesarios para algunas bibliotecas) y permite Google Fonts.
- `font-src 'self' https://fonts.gstatic.com`: Carga fuentes desde nuestro origen y la CDN de Google Fonts.
- `img-src 'self' data: https:`: Carga imágenes de nuestro origen, URIs de datos (para imágenes en línea) y cualquier fuente HTTPS.
- `connect-src 'self' [API_URL]`: Solo realiza solicitudes de API a nuestro origen y a nuestro servidor de API.

El **nonce** (*number used once*) en la directiva `script-src` es fundamental. En lugar de permitir todos los scripts en línea con `unsafe-inline`, generamos un valor aleatorio único para cada solicitud y solo permitimos scripts con ese nonce específico. Esto evita que los scripts inyectados se ejecuten incluso si un atacante logra insertarlos en nuestro HTML. Para obtener más información sobre el nonce en CSP, puede consultar [https://content-security-policy.com/nonce](https://content-security-policy.com/nonce).

Para implementar nonces, necesitamos generar un nuevo nonce aleatorio para cada solicitud y usarlo tanto en el encabezado CSP como en nuestras etiquetas de script. Creemos un middleware que genere nonces:

```typescript
// src/app/middleware/nonce.ts
import { randomBytes } from 'node:crypto';
import { createContext, type MiddlewareFunction } from 'react-router';

export function generateNonce(): string {
  return randomBytes(16).toString('base64');
}

export const nonceContext = createContext<string>();

export const nonceMiddleware: MiddlewareFunction = async (
  { context },
  next,
) => {
  const nonce = generateNonce();
  context.set(nonceContext, nonce);
  return next();
};
```

Este middleware genera un nonce aleatorio para cada solicitud y lo almacena en el contexto. El nonce se utilizará tanto en el encabezado CSP como en nuestras etiquetas de script para que el navegador sepa que nuestros scripts son legítimos.

Ahora debemos aplicar los encabezados de seguridad a cada respuesta que envíe nuestra aplicación:

```tsx
// src/app/entry.server.tsx
import { applySecurityHeaders } from '@/lib/security-headers';
import { nonceContext } from './middleware/nonce';

export const streamTimeout = 5_000;

export default function handleRequest(
  request: Request,
  responseStatusCode: number,
  responseHeaders: Headers,
  routerContext: EntryContext,
  loadContext: RouterContextProvider,
) {
  return new Promise((resolve, reject) => {
    // ...
    const nonce = loadContext.get(nonceContext);
    applySecurityHeaders(responseHeaders, nonce);
    // ...
    const { pipe, abort } = renderToPipeableStream(
      <ServerRouter
        context={routerContext}
        url={request.url}
        nonce={nonce}
      />,
      {
        nonce,
        // ...
      },
    );
  });
}
```

En el archivo `entry.server.tsx`, manejamos el renderizado del lado del servidor de nuestra aplicación React. Aquí es donde tenemos acceso a los encabezados de respuesta antes de enviarlos al navegador, lo que lo convierte en el lugar perfecto para aplicar nuestros encabezados de seguridad.

Los cambios clave son:
1. **Obtener el nonce**: Recuperamos el nonce del contexto establecido por nuestro middleware de nonce.
2. **Aplicar encabezados de seguridad**: Llamamos a `applySecurityHeaders` para agregar todos los encabezados de seguridad a la respuesta.
3. **Pasar nonce a React**: Pasamos el nonce al componente `ServerRouter` para que pueda usarse en etiquetas de script en toda nuestra aplicación.

El nonce se pasa a la función de renderizado de React, que lo agregará automáticamente a las etiquetas de script que genera React. Esto garantiza que el JavaScript de nuestra aplicación se pueda ejecutar mientras se bloquea cualquier script inyectado.

Finalmente, debemos hacer que el nonce esté disponible en nuestro layout raíz para que podamos agregarlo a los componentes `Scripts` y `ScrollRestoration` que proporciona React Router:

```tsx
// src/app/root.tsx
import { QueryClientProvider } from '@tanstack/react-query';
import { NuqsAdapter } from 'nuqs/adapters/react-router/v7';
import { useState } from 'react';
import {
  data,
  isRouteErrorResponse,
  Links,
  Meta,
  Outlet,
  Scripts,
  ScrollRestoration,
  useLoaderData,
} from 'react-router';
import { Notifications } from '@/components/notifications';
import { createQueryClient } from '@/lib/react-query';
import type { Route } from './+types/root';
import './app.css';
import { nonceContext, nonceMiddleware } from './middleware/nonce';
import { userContext, userMiddleware } from './middleware/user';

export const middleware = [nonceMiddleware, userMiddleware];

export async function loader({ context }: Route.LoaderArgs) {
  const user = context.get(userContext);
  const nonce = context.get(nonceContext);

  return data({ user, nonce });
}

// ...

export function Layout({ children }: { children: React.ReactNode }) {
  const { nonce } = useLoaderData<typeof loader>();

  return (
    <html lang="en">
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <Meta />
        <Links />
      </head>
      <body>
        {children}
        <ScrollRestoration nonce={nonce} />
        <Scripts nonce={nonce} />
      </body>
    </html>
  );
}
```

En el root layout, cargamos el nonce desde los datos del loader y lo pasamos a los componentes `ScrollRestoration` y `Scripts`. Estos componentes agregarán el atributo `nonce` a sus etiquetas de script, lo que les permitirá ejecutarse bajo nuestra Política de Seguridad de Contenido.

El middleware se ejecuta en orden: primero `nonceMiddleware` genera el nonce, luego `userMiddleware` carga el usuario. Ambos valores se almacenan en el contexto y se cargan en el loader raíz, haciéndolos disponibles para toda la aplicación.

Con estas medidas de seguridad implementadas, nuestra aplicación está protegida contra las vulnerabilidades web más comunes. La combinación de cookies `httpOnly`, sanitización de contenido y encabezados de seguridad crea múltiples capas de defensa que trabajan juntas para mantener a nuestros usuarios seguros.

---

### Sección: Resumen

En este capítulo, implementamos un sistema completo de autenticación y autorización y protegimos nuestra aplicación contra amenazas comunes.

Comenzamos extendiendo nuestro cliente de API para manejar tokens de autenticación automáticamente, incluida la actualización automática de tokens cuando vencen los tokens de acceso. Esto proporciona una experiencia de usuario perfecta donde los usuarios permanecen conectados sin interrupciones.

Construimos flujos de registro, inicio de sesión y cierre de sesión que utilizan cookies `httpOnly` para almacenar tokens de autenticación de forma segura. JavaScript no puede acceder a estas cookies, lo que las protege de ataques XSS. Creamos un middleware para cargar el usuario actual en cada solicitud y pusimos el usuario a disposición de toda la aplicación con un sencillo hook `useUser`.

Para proteger las rutas confidenciales, implementamos un middleware protegido que redirige a los usuarios no autenticados a la página de inicio de sesión. Al agregar este middleware a los componentes de layout, podemos proteger secciones enteras de nuestra aplicación con una sola línea de código.

Implementamos políticas de autorización para controlar lo que pueden hacer los usuarios autenticados. Estas políticas definen quién puede crear, editar y eliminar diferentes recursos en nuestra aplicación. El hook `useAuthorization` hace que estas políticas sean fáciles de usar en componentes, lo que nos permite mostrar u ocultar elementos de la interfaz de usuario en función de los permisos del usuario.

Más allá de la autenticación y la autorización, implementamos medidas de seguridad para protegernos contra ataques. Usamos DOMPurify para sanitizar el contenido HTML generado por el usuario, evitando ataques XSS y permitiendo al mismo tiempo a los usuarios crear contenido markdown enriquecido. Agregamos encabezados de seguridad integrales, incluida la Política de Seguridad de Contenido (CSP) con nonces, para crear múltiples capas de defensa contra varios ataques basados en el navegador.

Estas prácticas de seguridad no son solo opcionales: son esenciales para cualquier aplicación en producción. La autenticación nos dice quiénes son los usuarios, la autorización controla lo que pueden hacer y las medidas de seguridad protegen tanto a nuestros usuarios como a nuestra aplicación de actores maliciosos.
