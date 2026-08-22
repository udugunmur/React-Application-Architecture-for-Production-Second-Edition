# Parte 2: Gestión de Datos y Estado

## Capítulo 6: Gestión del Estado de la Aplicación

### Sección: Introducción

La gestión del estado es un aspecto importante de toda aplicación web interactiva. Determina cómo fluyen los datos a través de nuestra aplicación, cómo responde la UI a las interacciones del usuario y cómo mantener la aplicación sincronizada con la API. Sin una gestión de estado adecuada, nuestras aplicaciones serían difíciles de mantener y propensas a errores.

El **estado** se refiere a los datos de la aplicación que cambian con el tiempo y afectan lo que se renderiza en la UI. Cuando el estado cambia, React vuelve a renderizar los componentes que dependen de ese estado, actualizando la UI para reflejar los nuevos datos. Este mecanismo es lo que hace que las aplicaciones web interactivas sean receptivas y dinámicas.

En las aplicaciones React, existen diferentes tipos de estado según de dónde provengan los datos, cuánto tiempo deban persistir y qué componentes necesiten acceder a ellos. Comprender estos diferentes tipos de estado nos ayuda a tomar mejores decisiones arquitectónicas y escribir código más fácil de mantener.

Cubriremos los siguientes temas:

- Gestión del estado local.
- Compartir estado globalmente entre componentes.
- Manejo de datos asíncronos desde el servidor.
- Gestión del estado de formularios con validación.
- Uso del estado de la URL para persistencia y compartición.

Al final de este capítulo, comprenderemos los diferentes tipos de estado en las aplicaciones React y cuándo utilizar cada enfoque. Veremos ejemplos prácticos de nuestra aplicación que demuestran patrones de gestión de estado del mundo real.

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

Estamos trabajando en el Capítulo 6, así que navegue al directorio `chapter-06`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-06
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

Ejecute el script de configuración para el Capítulo 6 para configurar todo:

```bash
npm run setup 06
```

Luego inicie el servidor API:

```bash
npm run dev
```

El servidor API ahora debería estar ejecutándose en [http://localhost:9999](http://localhost:9999/).

Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: Gestión del estado local

El **estado local** es el tipo de estado más simple y fundamental en React. Vive dentro de un solo componente y solo es accesible para ese componente y sus hijos si se transmite como props. Esta encapsulación hace que el estado local sea fácil de razonar y mantener.

Debemos intentar mantener el estado lo más cerca posible del componente que lo necesita. Si solo se necesita un fragmento de estado dentro de una pequeña porción de la aplicación y no es necesario persistirlo, no hay razón para complicarlo más. Este principio de mantener el estado colocado (*colocated*) nos ayuda a evitar una complejidad innecesaria y hace que nuestros componentes sean más reutilizables.

Veamos un ejemplo práctico de nuestra aplicación. Cuando intentamos crear una nueva reseña desde la página de detalles de la idea, necesitamos rastrear si el modal de reseña está abierto o cerrado.

Primero, debemos hacer clic en el botón "Write Review":

> **Figura 6.1** – *Write Review button*

Al hacer clic en el botón, se debería abrir el modal de reseña:

> **Figura 6.2** – *Review modal in action*

Aquí está el código para el componente `CreateReview`:

```tsx
// src/features/reviews/components/create-review.tsx
import { useState } from 'react';
import { Button } from '@/components/ui/button';
import { ReviewFormModal } from '@/features/reviews/components/review-form-modal';

export function CreateReview({ ideaId }: { ideaId: string }) {
  const [isReviewModalOpen, setIsReviewModalOpen] = useState(false);

  const createReviewMutation = useCreateReviewMutation({
    options: {
      onSuccess: () => {
        setIsReviewModalOpen(false);
      },
    },
  });

  const handleOpenReviewModalForCreate = () => {
    setIsReviewModalOpen(true);
  };

  const handleCloseReviewModal = () => {
    setIsReviewModalOpen(false);
    createReviewMutation.reset();
  };

  // ...

  return (
    <>
      <Button
        onClick={handleOpenReviewModalForCreate}
        disabled={createReviewMutation.isPending}
      >
        Write Review
      </Button>

      <ReviewFormModal
        isOpen={isReviewModalOpen}
        onClose={handleCloseReviewModal}
        onSubmit={handleReviewSubmit}
        isSubmitting={createReviewMutation.isPending}
        ideaId={ideaId}
        error={createReviewMutation.error}
      />
    </>
  );
}
```

En este ejemplo, usamos el hook `useState` para administrar el estado abierto/cerrado del modal. El booleano `isReviewModalOpen` rastrea si el modal se muestra actualmente, y tenemos dos funciones de controlador para abrirlo y cerrarlo. Este es un buen ejemplo del uso del estado local porque:
- El estado del modal solo se necesita dentro de este componente.
- Ningún otro componente de nuestra aplicación necesita saber si este modal está abierto.
- El estado no necesita persistir cuando el componente se desmonta.
- La lógica es autónoma y fácil de entender.

Cuando el usuario hace clic en el botón "Write Review", llamamos a `handleOpenReviewModalForCreate`, que establece el estado en `true`, abriendo el modal. Cuando el usuario cierra el modal o envía la reseña, llamamos a `handleCloseReviewModal`, que vuelve a establecer el estado en `false`.

Este patrón funciona muy bien para el estado de la UI que está aislado en un solo componente. Sin embargo, a medida que nuestra aplicación crece, encontraremos situaciones en las que varios componentes necesitan acceder al mismo estado o necesitamos actualizar el estado desde múltiples partes de la aplicación. Ahí es donde entra el estado global.

---

### Sección 2: Compartir estado globalmente

El **estado global** es el estado de la aplicación al que se puede acceder o modificar desde cualquier componente de la aplicación que esté suscrito a los cambios, independientemente de dónde se encuentre en el árbol de componentes. A diferencia del estado local, que está encapsulado dentro de un solo componente, el estado global se comparte entre múltiples partes de nuestra aplicación.

Los casos de uso más comunes para el estado global son las funciones que deben activarse o a las que se debe acceder desde cualquier lugar de la aplicación. Por ejemplo, mostrar notificaciones, administrar las preferencias de tema o rastrear el carrito de compras del usuario actual.

En nuestra aplicación, usamos el estado global para el sistema de notificaciones. Cuando un usuario crea una reseña, actualiza su perfil o encuentra un error, queremos mostrar una notificación emergente (*toast notification*). Dado que estas acciones pueden ocurrir desde cualquier página o componente, necesitamos una forma de activar notificaciones globalmente.

Existen varios enfoques para administrar el estado global en React:
- **Prop drilling**: Pasar el estado a través de muchos niveles de componentes, pero se vuelve difícil de administrar rápidamente a medida que la aplicación crece. Los componentes intermedios deben aceptar y reenviar props que nunca leen, por lo que quedan acoplados a datos que no usan, lo que también dificulta el mantenimiento de la aplicación.
- **Context API**: La solución integrada de React para compartir estado. Vale la pena señalar que la Context API es solo un mecanismo para pasar datos hacia abajo a través del árbol de componentes, no una solución completa de gestión de estado, y puede causar problemas de rendimiento si no se usa con cuidado, ya que todos los consumidores se vuelven a renderizar cuando cambia el valor del proveedor.
- **Redux**: Una biblioteca de gestión de estado potente pero verbosa. Añade código repetitivo (*boilerplate*), pero es muy popular.
- **Zustand**: Una biblioteca de gestión de estado liviana con un boilerplate mínimo, que es nuestra elección para este proyecto.

Elegimos **Zustand** para nuestra aplicación porque proporciona una API simple, un buen soporte para TypeScript y un buen rendimiento sin la complejidad de soluciones más grandes como Redux. Esto es exactamente lo que necesitamos.

Veamos cómo implementamos nuestro almacén (*store*) de notificaciones usando Zustand:

```typescript
// src/stores/notifications.ts
import { create } from 'zustand';
import { uid } from '@/lib/uid';

export type NotificationType = 'info' | 'warning' | 'success' | 'error';

export type Notification = {
  id: string;
  type: NotificationType;
  title?: string;
  duration?: number;
  message?: string;
};

type NotificationsStore = {
  notifications: Notification[];
  actions: {
    showNotification: (notification: Omit<Notification, 'id'>) => void;
    dismissNotification: (id: string) => void;
  };
};

const useNotificationsStore = create<NotificationsStore>((set, get) => ({
  notifications: [],
  actions: {
    showNotification: (notification) => {
      const id = uid();
      const duration = notification.duration ?? 5000;

      set((state) => ({
        notifications: [
          ...state.notifications,
          { id, duration, ...notification },
        ],
      }));

      if (duration > 0) {
        setTimeout(() => {
          get().actions.dismissNotification(id);
        }, duration);
      }
    },
    dismissNotification: (id) => {
      set((state) => ({
        notifications: state.notifications.filter(
          (notification) => notification.id !== id,
        ),
      }));
    },
  },
}));

export const useNotifications = () =>
  useNotificationsStore((state) => state.notifications);

export const useNotificationActions = () =>
  useNotificationsStore((state) => state.actions);
```

Este store demuestra varios patrones importantes para la gestión del estado global. Estamos creando un store de Zustand con la función `create`, que toma una función de callback que define nuestra estructura de estado. El store contiene una matriz `notifications` para contener todas las notificaciones activas y un objeto `actions` con métodos para mostrar y descartar notificaciones.

La acción `showNotification` genera un ID único para cada notificación, la agrega a la matriz `notifications` y configura un descarte automático después de la duración especificada (por defecto, 5 segundos). La acción `dismissNotification` elimina una notificación de la matriz filtrándola según su ID.

Una optimización de rendimiento importante que utilizamos aquí es separar el estado y las acciones en diferentes hooks selectores. En lugar de exportar el store directamente, exportamos dos hooks personalizados: `useNotifications` para acceder a la matriz de notificaciones y `useNotificationActions` para acceder a los métodos de acción. Esta separación significa que los componentes que usan solo las acciones no se volverán a renderizar cuando cambie la matriz de notificaciones, lo que mejora el rendimiento.

Con nuestro store definido, necesitamos un componente para mostrar las notificaciones a los usuarios:

```tsx
// src/components/notifications.tsx
import {
  useNotifications,
  useNotificationActions,
  type Notification,
} from '@/stores/notifications';

type NotificationItemProps = {
  notification: Notification;
};

export function NotificationItem({ notification }: NotificationItemProps) {
  // ...
}

export function Notifications() {
  const notifications = useNotifications();

  return (
    <div
      aria-live="assertive"
      className="pointer-events-none fixed inset-0 z-50 flex items-end px-4 py-6 sm:items-start sm:p-6"
    >
      <div className="flex w-full flex-col items-center space-y-4 sm:items-end">
        {notifications.map((notification) => (
          <NotificationItem
            key={notification.id}
            notification={notification}
          />
        ))}
      </div>
    </div>
  );
}
```

El componente `Notifications` es sencillo. Utiliza el hook `useNotifications` para acceder a la matriz de notificaciones desde nuestro store global y renderiza un `NotificationItem` para cada notificación para mostrárselas al usuario.

Para que las notificaciones estén disponibles en toda nuestra aplicación, debemos renderizar este componente en el nivel raíz. Esto garantiza que no importa en qué página se encuentre el usuario, las notificaciones aparecerán:

```tsx
// src/app/root.tsx
import { Notifications } from '@/components/notifications';

export default function App() {
  const [queryClient] = useState(() => createQueryClient());

  return (
    <QueryClientProvider client={queryClient}>
      <Notifications />
      <Outlet />
    </QueryClientProvider>
  );
}
```

Al colocar el componente `Notifications` en la raíz de nuestra aplicación, se renderizará desde cada página. El componente `<Outlet />` renderiza el contenido de nuestra página, mientras que el componente `Notifications` se ubica encima de él, listo para mostrar notificaciones activadas desde cualquier lugar de la aplicación.

Ahora viene el poder real del estado global: podemos mostrar notificaciones desde cualquier componente sin prop drilling ni paso de estado complejo.

He aquí cómo podemos notificar al usuario cuando se crea una reseña:

```tsx
// src/features/reviews/components/create-review.tsx
import { useState } from 'react';
import { useCreateReviewMutation } from '@/features/reviews/api/create-review';
import { useNotificationActions } from '@/stores/notifications';

export function CreateReview({ ideaId }: { ideaId: string }) {
  const [isReviewModalOpen, setIsReviewModalOpen] = useState(false);
  const { showNotification } = useNotificationActions();

  const createReviewMutation = useCreateReviewMutation({
    options: {
      onSuccess: () => {
        // trigger the notification to be shown
        showNotification({
          type: 'success',
          title: 'Review created',
        });
        setIsReviewModalOpen(false);
      },
    },
  });

  // ...
}
```

En el componente `CreateReview`, usamos el hook `useNotificationActions` para obtener acceso a la acción `showNotification`. Cuando la reseña se crea con éxito, llamamos a esta acción con los detalles de la notificación. La notificación aparece en la esquina superior derecha de la pantalla, desaparece automáticamente después de 5 segundos y el usuario puede descartarla, como se muestra en la Figura 6.3:

> **Figura 6.3** – *Notifications in action*

Este es el beneficio de la gestión del estado global. No necesitamos pasar el sistema de notificaciones a través de props ni preocuparnos por en qué parte del árbol de componentes nos encontramos. Cualquier componente puede mostrar una notificación simplemente llamando a `showNotification`. Esto hace que nuestro código sea más limpio y nuestras funciones más fáciles de implementar.

Ahora bien, ¿qué pasa si tenemos un estado que proviene del servidor? Por ejemplo, queremos obtener las reseñas del usuario actual del servidor y mostrarlas en la página de reseñas del panel. Aquí es donde entra en juego el estado asíncrono.

---

### Sección 3: Manejo del estado asíncrono

El **estado asíncrono** es el estado que proviene de fuentes externas, como las solicitudes de API. A diferencia del estado local o global que controlamos por completo en el cliente, el estado asíncrono es un poco más desafiante porque se carga de forma asíncrona, por lo que puede estar cargando, fallando con errores, volviéndose obsoleto y necesitando sincronizarse entre la fuente y la aplicación.

Administrar el estado asíncrono manualmente con `useState` y `useEffect` se vuelve complejo rápidamente. Necesitamos rastrear los estados de carga, manejar errores, evitar condiciones de carrera (*race conditions*), implementar el almacenamiento en caché y administrar las nuevas solicitudes (*refetching*). Aquí es donde **React Query** se vuelve sumamente útil. Proporciona una forma potente y declarativa de gestionar todos los aspectos de los datos asíncronos.

Ya exploramos React Query en el capítulo anterior, pero veamos cómo encaja una vez más en nuestra estrategia general de gestión de estado.

Imaginemos que tenemos este componente:

```tsx
const loadData = () => api.get('/data');

const DataComponent = () => {
  const [data, setData] = useState();
  const [error, setError] = useState();
  const [isLoading, setIsLoading] = useState();

  useEffect(() => {
    setIsLoading(true);
    loadData()
      .then((data) => {
        setData(data);
      })
      .catch((error) => {
        setError(error);
      })
      .finally(() => {
        setIsLoading(false);
      });
  }, []);

  if (isLoading) return <div>Loading</div>;
  if (error) return <div>{error}</div>;

  return <div>{data}</div>;
};
```

Esto está bien si obtenemos datos de una API solo una vez, pero en la mayoría de los casos, necesitamos obtenerlos de muchos endpoints diferentes. Podemos ver que hay una cierta cantidad de código repetitivo (*boilerplate*) aquí:
- Es necesario definir las mismas piezas de estado `data`, `error` e `isLoading`.
- Las diferentes piezas de estado deben actualizarse en consecuencia.
- Los datos se descartan tan pronto como nos alejamos del componente.

Ahí es donde entra React Query. Podemos actualizar nuestro componente a lo siguiente:

```tsx
import { useQuery } from '@tanstack/react-query';

const loadData = () => api.get('/data');

const DataComponent = () => {
  const { data, error, isLoading } = useQuery({
    queryKey: ['data'],
    queryFn: loadData,
  });

  if (isLoading) return <div>Loading</div>;
  if (error) return <div>{error}</div>;

  return <div>{data}</div>;
};
```

Esto es mucho más limpio y fácil de mantener. No necesitamos definir las mismas piezas de estado una y otra vez. Simplemente podemos usar el hook `useQuery` para obtener los datos y React Query se encarga del resto.

Veamos cómo funciona esto en la práctica. Cuando creamos reseñas en nuestra aplicación, deberíamos verlas en la página de reseñas del dashboard:

> **Figura 6.4** – *Dashboard reviews page*

Veamos el código responsable de obtener las reseñas del usuario actual:

```typescript
// src/features/reviews/api/get-current-user-reviews.ts
import { queryOptions, useQuery } from '@tanstack/react-query';
import { api } from '@/lib/api';
import type { GetReviewsByUserResponse } from '@/types/generated/types.gen';
import { zGetReviewsByUserResponse } from '@/types/generated/zod.gen';
import { reviewsQueryKeys } from '../config/query-keys';

export async function getCurrentUserReviews(): Promise<GetReviewsByUserResponse> {
  const response = await api.get<GetReviewsByUserResponse>('/reviews/current');
  return zGetReviewsByUserResponse.parse(response);
}

export function getCurrentUserReviewsQueryOptions() {
  return queryOptions({
    queryKey: reviewsQueryKeys.current(),
    queryFn: () => getCurrentUserReviews(),
  });
}

export function useCurrentUserReviewsQuery({
  options,
}: {
  options?: Omit<
    ReturnType<typeof getCurrentUserReviewsQueryOptions>,
    'queryKey' | 'queryFn'
  >;
} = {}) {
  return useQuery({
    ...getCurrentUserReviewsQueryOptions(),
    ...options,
  });
}
```

Este código demuestra nuestro patrón para la gestión del estado asíncrono. Creamos tres partes:
- **Función fetcher** (`getCurrentUserReviews`): La llamada a la API real con validación de entrada y salida.
- **Factoría de opciones de consulta** (`getCurrentUserReviewsQueryOptions`): Configuración para React Query que incluye la clave de caché, la función fetcher y cualquier condición.
- **Custom hook** (`useCurrentUserReviewsQuery`): Un hook conveniente que envuelve el `useQuery` de React Query con nuestras opciones.

Este patrón proporciona varios beneficios. La función fetcher se puede utilizar de forma independiente para la obtención de datos del lado del servidor o para pruebas. Las opciones de consulta se pueden utilizar para precargar datos (*prefetching*), y el hook personalizado proporciona una API limpia para que la utilicen los componentes.

Ahora veamos cómo usamos esto en un componente:

```tsx
// src/app/routes/dashboard/reviews.tsx
import { Seo } from '@/components/seo';
import { useCurrentUserReviewsQuery } from '@/features/reviews/api/get-current-user-reviews';
import { ReviewsList } from '@/features/reviews/components/reviews-list';

export default function MyReviewsPage() {
  const reviewsQuery = useCurrentUserReviewsQuery();
  const reviews = reviewsQuery.data?.data;

  return (
    <div className="container mx-auto px-4 py-8">
      <Seo
        title="My Reviews | AIdeas"
        description="View and manage all reviews you've written for AI application ideas"
      />
      <div className="max-w-4xl mx-auto space-y-6">
        <div>
          <h1 className="text-3xl font-bold mb-2">My Reviews</h1>
          <p className="text-muted-foreground">
            View and manage all reviews you've written
          </p>
        </div>

        <ReviewsList
          reviews={reviews}
          isLoading={reviewsQuery.isLoading}
          showIdeaTitle
          emptyMessage="You haven't written any reviews yet. Explore ideas and share your feedback!"
          error={reviewsQuery.error}
        />
      </div>
    </div>
  );
}
```

El componente `MyReviewsPage` demuestra lo simple que se vuelve la gestión del estado asíncrono con React Query. Llamamos a nuestro custom hook, y React Query maneja todo lo demás con el hook `useQuery` internamente. Obtenemos los datos, el estado de carga y el estado de error automáticamente. Cuando se renderiza el componente, React Query obtiene los datos. Si otro componente ya ha obtenido reseñas para el usuario actual, React Query devuelve los datos en caché inmediatamente sin duplicar la solicitud.

React Query también maneja muchos escenarios complejos por nosotros:
- **Almacenamiento en caché automático**: Los datos se almacenan en caché y se reutilizan en todos los componentes.
- **Revalidación en segundo plano**: Los datos obsoletos se actualizan automáticamente en segundo plano.
- **Deduplicación**: Múltiples componentes que solicitan los mismos datos activan solo una solicitud de red.
- **Manejo de errores**: Las solicitudes fallidas se reintentan automáticamente.
- **Estados de carga**: Obtenemos un control granular sobre los estados de carga para una mejor experiencia de usuario.

Por eso tratamos el estado asíncrono de forma diferente a otros tipos de estado. Las bibliotecas como React Query están diseñadas específicamente para manejar las complejidades de los datos del servidor, y lo hacen mucho mejor de lo que podríamos hacerlo con la gestión manual del estado.

Vale la pena señalar que el estado asíncrono no es solo para los datos que provienen de la API, sino para cualquier dato que se cargue de forma asíncrona. Por ejemplo, podemos usar React Query para obtener datos de una API del navegador como la API de Geolocalización o la API de Web Speech.

---

### Sección 4: Gestión del estado de formularios

Los formularios se utilizan para recopilar información del usuario en aplicaciones web. Ya sea que los usuarios estén creando contenido, actualizando su perfil o enviando reseñas, están usando formularios. Administrar el estado del formulario de manera efectiva es importante para una buena experiencia de usuario.

Podríamos usar el estado local para rastrear los valores del formulario, pero el estado del formulario incluye no solo los valores actuales de las entradas, sino también errores de validación, estado de envío, qué campos se han tocado (*touched*) y más. Gestionar todo esto manualmente se vuelve propenso a errores y repetitivo. Ahí es donde entran bibliotecas como **React Hook Form**.

React Hook Form proporciona una forma flexible y de alto rendimiento de manejar formularios con re-renderizados mínimos. Combinado con **Zod** para la validación de esquemas, nos brinda formularios seguros en cuanto a tipos con validación automática. Veamos nuestro formulario de reseñas como ejemplo. Este formulario demuestra varios conceptos clave de la gestión del estado de los formularios:

```tsx
// src/features/reviews/components/review-form.tsx
export function ReviewForm({
  onSubmit,
  isSubmitting,
  onModalClose,
  initialReview,
  error,
  ideaId,
}: ReviewFormProps) {
  const form = useForm<CreateReviewData['body']>({
    resolver: zodResolver(zCreateReviewData.shape.body),
    defaultValues: {
      content: initialReview?.content || '',
      rating: initialReview?.rating || 5,
      ideaId: initialReview?.ideaId || ideaId || '',
    },
  });

  const handleClose = () => {
    form.reset();
    onModalClose();
  };

  return (
    <Form {...form}>
      <form
        onSubmit={form.handleSubmit(onSubmit)}
        className="space-y-4 py-4"
      >
        {/* ... */}
      </form>
    </Form>
  );
}
```

Primero, inicializamos el formulario con el hook `useForm` de React Hook Form. Le pasamos un `zodResolver` con nuestro esquema Zod para obtener la validación del campo. Observe cómo proporcionamos el mismo esquema que valida el cuerpo de la solicitud en nuestra API. Este esquema se genera automáticamente a partir de la especificación OpenAPI, lo que garantiza que la validación de frontend y backend se mantenga sincronizada.

Los `defaultValues` pueden ser de una reseña existente que estamos editando o valores vacíos para crear una nueva reseña.

El formulario gestiona toda la complejidad del estado del formulario por nosotros:
- **Valores de campo**: Los valores de entrada actuales se rastrean automáticamente.
- **Validación**: Los esquemas de Zod validan al perder el foco (*on blur*) y al enviar (*submit*).
- **Mensajes de error**: Los errores de validación se muestran junto a los campos.
- **Envío de formulario**: El wrapper `handleSubmit` previene el comportamiento predeterminado y valida antes de llamar a nuestra función de callback.
- **Funcionalidad de reinicio**: Podemos restablecer el formulario a los valores iniciales con `form.reset()`.

Ahora veamos cómo agregar campos al formulario:

```tsx
// src/features/reviews/components/review-form.tsx
export function ReviewForm({
  // ...
  return (
    <Form {...form}>
      <form {/* ... */}>
        <FormField
          control={form.control}
          name="rating"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Rating</FormLabel>
              <FormControl>
                <div className="flex space-x-1 mt-2">
                  {Array.from({ length: 5 }).map((_, i) => (
                    <Star
                      key={i}
                      className={`h-6 w-6 cursor-pointer ${
                        i < field.value
                          ? 'fill-yellow-400 text-yellow-400'
                          : 'text-gray-300'
                      }`}
                      onClick={() => field.onChange(i + 1)}
                    />
                  ))}
                </div>
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <FormField
          control={form.control}
          name="content"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Review</FormLabel>
              <FormControl>
                <Textarea
                  placeholder="Write your review here..."
                  rows={4}
                  disabled={isSubmitting}
                  {...field}
                />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        {error && <ErrorMessage error={error} />}
        <div className="flex justify-end space-x-2">
          <Button
            type="button"
            variant="outline"
            onClick={handleClose}
            disabled={isSubmitting}
          >
            Cancel
          </Button>
          <Button type="submit" disabled={isSubmitting}>
            {isSubmitting ? 'Submitting...' : 'Submit Review'}
          </Button>
        </div>
      </form>
    </Form>
  );
}
```

Los componentes `FormField` conectan React Hook Form con nuestros componentes de UI. Cada campo utiliza el patrón *render prop* para acceder al valor del campo, al controlador de cambios y al estado de validación. Esto nos brinda un control completo sobre cómo se procesa cada campo mientras React Hook Form maneja la gestión del estado tras bambalinas.

Así es como se ve el formulario en acción:

> **Figura 6.5** – *Review form in action*

Con el estado de los formularios cubierto, exploremos el tipo final de estado que discutiremos en este capítulo: el estado de la URL.

---

### Sección 5: Persistencia del estado en la URL

El **estado de la URL** (*URL state*), también llamado parámetros de búsqueda de la URL o *query parameters*, es un tipo especial de estado que reside en la barra de direcciones del navegador. Es uno de los tipos de estado más infrautilizados pero muy potentes en las aplicaciones web.

¿Por qué querríamos almacenar el estado en la URL? El estado de la URL tiene ventajas únicas:
- **Persistente**: El estado de la URL persiste a través de las recargas de la página.
- **Compartible**: Los usuarios pueden compartir URLs que preservan el estado exacto de la página.
- **Guardable en marcadores**: Los usuarios pueden guardar URLs en marcadores y volver exactamente a la misma vista.
- **Navegación del navegador**: Los botones atrás y adelante funcionan naturalmente con el estado de la URL.
- **Renderizado en el lado del servidor**: El estado de la URL está disponible en el servidor para la obtención inicial de datos.

En nuestra aplicación, usamos el estado de la URL para filtros de búsqueda y ordenación en la página de ideas. Cuando un usuario busca ideas, filtra por etiquetas o cambia el orden de clasificación, estas preferencias se reflejan en la URL. Esto significa que pueden compartir un enlace a una vista filtrada o actualizar la página sin perder sus filtros.

Si bien React Router tiene una funcionalidad integrada para administrar parámetros de consulta a través del hook `useSearchParams`, existe una biblioteca llamada **nuqs** que proporciona una forma más agradable de administrar el estado de la URL con hooks de React. Para comenzar, debemos envolver nuestra aplicación con el adaptador de nuqs:

```tsx
// src/app/root.tsx
import { NuqsAdapter } from 'nuqs/adapters/react-router/v7';

export default function App() {
  const [queryClient] = useState(() => createQueryClient());

  return (
    <QueryClientProvider client={queryClient}>
      <NuqsAdapter>
        <Notifications />
        <Outlet />
      </NuqsAdapter>
    </QueryClientProvider>
  );
}
```

El `NuqsAdapter` proporciona el contexto necesario para que nuqs funcione con React Router. Ahora veamos cómo lo usamos para administrar el estado de búsqueda y filtrado:

```typescript
// src/features/ideas/hooks/use-search-and-filters.ts
import { useQueryState, parseAsArrayOf, parseAsString } from 'nuqs';

export function useSearchAndFilters() {
  const [urlSearchTerm, setUrlSearchTerm] = useQueryState(
    'search',
    parseAsString.withDefault(''),
  );
  const [selectedTags, setSelectedTags] = useQueryState(
    'tags',
    parseAsArrayOf(parseAsString).withDefault([]),
  );
  const [sortBy, setSortBy] = useQueryState(
    'sortBy',
    parseAsString.withDefault(''),
  );

  const toggleTag = (tag: string) => {
    setSelectedTags((currentTags) => {
      const newTags = currentTags.includes(tag)
        ? currentTags.filter((t) => t !== tag)
        : [...currentTags, tag];
      return newTags.length > 0 ? newTags : null;
    });
  };

  const clearFilters = () => {
    setUrlSearchTerm('');
    setSelectedTags(null);
    setSortBy(null);
  };

  const hasActiveFilters =
    selectedTags.length > 0 || urlSearchTerm.length > 0 || sortBy.length > 0;

  return {
    searchTerm: urlSearchTerm,
    urlSearchTerm,
    selectedTags,
    sortBy,
    params: {
      ...(selectedTags.length > 0 && { tags: selectedTags.join(',') }),
      ...(urlSearchTerm && { search: urlSearchTerm }),
      ...(sortBy && { sortBy }),
    },
    hasActiveFilters,
    setSearchTerm: setUrlSearchTerm,
    setSelectedTags,
    toggleTag,
    setSortBy,
    clearFilters,
  };
}
```

Este custom hook demuestra el poder de la gestión del estado de la URL. Analicemos lo que está sucediendo:
Usamos `useQueryState` de nuqs para cada fragmento de estado de filtro: término de búsqueda, etiquetas seleccionadas, criterio de ordenación y página actual. Cada llamada a `useQueryState` devuelve el valor actual de la URL y una función setter que actualiza tanto la URL como el estado. Las funciones `parseAs` garantizan la seguridad de tipos y la serialización adecuada.

El hook incluye varias funciones útiles:
- **Sincronización automática de URL**: Cuando llamamos a las funciones setter, la URL se actualiza automáticamente.
- **Análisis seguro de tipos**: Las funciones `parseAs` convierten cadenas de URL a los tipos correctos.
- **Valores predeterminados**: Cada parámetro tiene un valor predeterminado sensato si no está presente en la URL.
- **Parámetros calculados**: Construimos un objeto `params` listo para pasar a nuestras consultas de API.
- **Funciones auxiliares**: Funciones como `toggleTag` y `clearFilters` hacen que la API sea cómoda de usar.

Un detalle importante es el `useEffect` que restablece la página a 1 cuando cambian los filtros. Esto evita que los usuarios terminen en la página 10 de un conjunto de resultados filtrados que solo tiene 2 páginas.

Ahora veamos cómo usamos este hook en el componente de UI de búsqueda y filtros:

```tsx
// src/features/ideas/components/idea-search-and-filters.tsx
import { useSearchAndFilters } from '@/features/ideas/hooks/use-search-and-filters';

export function IdeaSearchAndFilters() {
  const {
    searchTerm,
    selectedTags,
    sortBy,
    hasActiveFilters,
    setSearchTerm,
    toggleTag,
    setSortBy,
    clearFilters,
  } = useSearchAndFilters();

  const tagsQuery = useTagsQuery();
  const availableTags = tagsQuery.data?.data || [];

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
      <div className="flex flex-wrap items-center gap-2">
        <span className="text-sm font-medium">Filter by tags:</span>
        {availableTags.map((tag) => (
          <Badge
            key={tag}
            variant={selectedTags.includes(tag) ? 'default' : 'outline'}
            className="cursor-pointer"
            onClick={() => toggleTag(tag)}
          >
            {tag}
          </Badge>
        ))}
      </div>
      {/* ... */}
    </div>
  );
}
```

El componente `IdeaSearchAndFilters` utiliza nuestro hook personalizado para proporcionar una interfaz de filtrado interactiva. Los usuarios pueden buscar por texto, filtrar por etiquetas y cambiar el orden de clasificación. Todos estos cambios se reflejan inmediatamente en la URL, lo que significa:
- Escribir en el cuadro de búsqueda actualiza la URL con `?search=text`.
- Hacer clic en una etiqueta la agrega a la URL con `?tags=tag1,tag2`.
- Cambiar el orden de clasificación actualiza la URL con `?sortBy=rating`.
- Todos los parámetros se pueden combinar: `?search=ai&tags=ml,nlp&sortBy=rating&page=2`.

La belleza de este enfoque es que cada acción del usuario crea una URL compartible. Los usuarios pueden marcar sus vistas filtradas favoritas o compartir enlaces con otros usuarios. El botón Atrás y el botón Adelante del navegador funcionan de forma natural, lo que permite a los usuarios navegar por su historial de filtros.

Ahora veamos cómo se usa esto en nuestra aplicación en la página de ideas:

```tsx
// src/app/routes/ideas/ideas.tsx
export async function loader({ request }: Route.LoaderArgs) {
  const url = new URL(request.url);
  const searchParams = url.searchParams;
  const ideasParams = {
    search: searchParams.get('search') || undefined,
    tags: searchParams.get('tags') || undefined,
    sortBy: searchParams.get('sortBy') || undefined,
  } as GetAllIdeasData['query'];

  const queryClient = createQueryClient();

  await Promise.all([
    queryClient.prefetchQuery(getIdeasQueryOptions(ideasParams)),
    queryClient.prefetchQuery(getTagsQueryOptions()),
  ]);

  return routerData({
    dehydratedState: dehydrate(queryClient),
  });
}

export default function IdeasPage({ loaderData }: Route.ComponentProps) {
  return (
    <HydrationBoundary state={loaderData.dehydratedState}>
      <Ideas />
    </HydrationBoundary>
  );
}

function Ideas() {
  const { params } = useSearchAndFilters();
  const ideasQuery = useIdeasQuery({
    params: params as GetAllIdeasData['query'],
  });
  const allIdeas = ideasQuery.data?.data || [];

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
        isLoading={ideasQuery.isLoading && allIdeas.length === 0}
        emptyMessage={'No ideas available yet'}
        error={ideasQuery.error}
      />
    </div>
  );
}
```

Esta página reúne múltiples tipos de gestión de estado en un ejemplo cohesivo. Rastreemos cómo funcionan juntos los diferentes tipos de estado:
1. La función `loader` se ejecuta en el servidor antes de que se renderice la página. Lee los parámetros de búsqueda de la URL y los utiliza para precargar datos con React Query. Esto garantiza que la página se cargue con los datos filtrados correctamente en el renderizado inicial del lado del servidor.
2. El componente `Ideas` utiliza nuestro hook `useSearchAndFilters` para acceder al estado actual de la URL y construir el objeto `params`. Estos parámetros se pasan a `useIdeasQuery`, que obtiene las ideas de la API en el lado del cliente.
3. Cuando los usuarios interactúan con la búsqueda y los filtros, la URL se actualiza automáticamente. Debido a que pasamos los parámetros de la URL a la clave de consulta de React Query, cualquier cambio en los filtros activa una nueva obtención de datos. React Query es lo suficientemente inteligente como para mostrar los datos almacenados en caché mientras obtiene los resultados actualizados en segundo plano, lo que proporciona una experiencia de usuario fluida.
4. El componente de paginación actualiza el parámetro `page` en la URL, lo que activa una nueva consulta para la siguiente página de resultados. Todo esto sucede sin problemas, y la URL siempre refleja el estado actual de la página.

Así es como se usa el estado de la URL en la página de ideas:

> **Figura 6.6** – *URL state usage in ideas page*

Observe que los parámetros de la URL se reflejan en la UI: el término de búsqueda se muestra en el campo de entrada de búsqueda, las etiquetas seleccionadas se muestran como insignias (*badges*) y el orden de clasificación se muestra en el menú desplegable de selección.

Este ejemplo demuestra cómo funcionan juntos diferentes tipos de estado en una aplicación real: el estado de la URL determina qué datos obtenemos, el estado asíncrono gestiona los datos del servidor y el estado local maneja las interacciones de la UI. Cada tipo de estado tiene su función, y utilizar el enfoque correcto para cada fragmento de estado crea una aplicación mantenible y de alto rendimiento.

---

### Sección: Resumen

En este capítulo, exploramos los cinco tipos principales de estado en aplicaciones React y aprendimos cuándo y cómo utilizar cada enfoque.

Comenzamos con el **estado local**, la forma más simple de gestión de estado utilizando el hook `useState` de React. El estado local es perfecto para el estado de la UI que es autónomo dentro de un solo componente, como si un modal está abierto o cerrado. Aprendimos a comenzar siempre con el estado local y solo pasar a soluciones más complejas cuando sea necesario.

A continuación, examinamos la **gestión del estado global** con Zustand. El estado global es útil para datos a los que se debe acceder desde múltiples componentes en toda la aplicación, como notificaciones o estado de autenticación. Implementamos un sistema de notificaciones que se puede activar desde cualquier componente, lo que demuestra cómo el estado global permite características que trascienden los límites de los componentes.

Luego analizamos la **gestión del estado asíncrono** con React Query. El estado del servidor presenta desafíos únicos, incluidos estados de carga, errores, almacenamiento en caché y sincronización. React Query maneja todas estas complejidades por nosotros, proporcionando una API declarativa para obtener, almacenar en caché y actualizar datos del servidor. Vimos cómo se integra esto con nuestra capa de API para crear una estrategia sólida de obtención de datos.

La **gestión del estado de formularios** fue nuestro siguiente tema, utilizando React Hook Form combinado con Zod para la validación de esquemas. Los formularios requieren la gestión de múltiples partes del estado, incluidos los valores de los campos, los errores de validación, los campos tocados y el estado de envío. React Hook Form maneja todo esto de manera eficiente con re-renderizados mínimos, mientras que Zod proporciona validación segura para tipos.

Finalmente, exploramos la **gestión del estado de la URL** con nuqs. El estado de la URL es especial porque se puede compartir, guardar en marcadores y funciona de forma natural con la navegación del navegador. Implementamos un sistema completo de búsqueda y filtrado donde todas las preferencias del usuario se almacenan en la URL, lo que hace que cada vista filtrada sea compartible y persistente en todas las recargas de la página.

A lo largo del capítulo, vimos cómo interactúan estos diferentes tipos de estado en una aplicación real. La página de ideas lo demuestra a la perfección: el estado de la URL define qué datos obtener, el estado asíncrono gestiona los datos del servidor, el estado del formulario maneja la entrada del usuario, el estado global muestra notificaciones y el estado local administra las interacciones de la UI. Comprender cuándo utilizar cada tipo de estado es crucial para crear aplicaciones React fáciles de mantener.
