# Parte 4: Pruebas y Despliegue en Producción

## Capítulo 11: Pruebas de la Aplicación

### Sección: Introducción

Las pruebas son lo que nos da la confianza de que nuestra aplicación funciona correctamente. Cuando creamos funcionalidades, corregimos errores o refactorizamos código, necesitamos saber que nuestros cambios no rompen la funcionalidad existente. Sin pruebas, cada cambio se vuelve riesgoso y terminamos dedicando más tiempo a comprobar manualmente que todo sigue funcionando.

En este capítulo, aprenderemos cómo probar nuestra aplicación utilizando diferentes enfoques de prueba. Cada enfoque tiene un propósito diferente y, juntos, crean una estrategia de pruebas integral que detecta errores de forma temprana y mantiene nuestra aplicación confiable.

Cubriremos los siguientes temas:

- Comprensión de por qué las pruebas son importantes.
- Pruebas unitarias (*Unit testing*).
- Pruebas de integración (*Integration testing*).
- Pruebas de extremo a extremo (*End-to-end testing*).

Al final de este capítulo, tendremos una sólida estrategia de pruebas que nos dará la confianza necesaria para publicar cambios de manera rápida y segura.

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

Estamos en el Capítulo 11, por lo que debemos navegar al directorio `chapter-11`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-11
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

Ahora debemos ejecutar el script de configuración para el Capítulo 11 para configurar todo por nosotros:

```bash
npm run setup 11
```

Luego debemos ejecutar el servidor API:

```bash
npm run dev
```

Deberíamos ver el servidor API ejecutándose en [http://localhost:9999](http://localhost:9999/).

Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: Por qué las pruebas son importantes

Imagine hacer un pequeño cambio en su lógica de autenticación y romper accidentalmente el flujo de inicio de sesión para todos los usuarios. O refactorizar un componente y, sin saberlo, eliminar una funcionalidad de la que dependen los usuarios. Sin pruebas, estos errores solo se descubren en producción cuando los usuarios los reportan.

Las pruebas actúan como una red de seguridad. Verifican que nuestro código funcione como se espera y nos alertan de inmediato cuando algo se rompe. Esto significa que podemos refactorizar con confianza, agregar nuevas funciones sin temor y detectar errores antes de que lleguen a nuestros usuarios.

Pero no todas las pruebas son igualmente valiosas. Necesitamos pensar estratégicamente sobre qué probar y cómo probarlo. Estos son los tres tipos principales de pruebas que usaremos:

- **Pruebas unitarias (*Unit tests*)**: Verifican piezas individuales de código de forma aislada. Son rápidas de ejecutar y fáciles de escribir, pero no pueden decirnos si las diferentes partes de nuestra aplicación funcionan juntas correctamente. Usamos pruebas unitarias para funciones de utilidad, hooks personalizados y componentes reutilizables que tienen entradas y salidas claras.
- **Pruebas de integración (*Integration tests*)**: Verifican cómo funcionan juntas varias partes. Son más valiosas que las pruebas unitarias porque verifican que nuestros componentes, hooks y llamadas a la API se integren correctamente. La mayoría de nuestras pruebas deberían ser pruebas de integración porque nos brindan más confianza y al mismo tiempo se ejecutan con relativa rapidez.
- **Pruebas de extremo a extremo (*End-to-end tests*)**: Verifican toda la aplicación desde la perspectiva del usuario. Ejecutan el sistema completo con el frontend y el backend, simulando interacciones reales del usuario. Estas pruebas son más lentas y más costosas de mantener, por lo que las usamos selectivamente para verificar que los recorridos críticos del usuario funcionen de principio a fin.

Podemos usar el enfoque del **trofeo de pruebas** (*testing trophy*) para decidir qué pruebas escribir. Escribiremos principalmente pruebas de integración, algunas pruebas de extremo a extremo para rutas críticas y pruebas unitarias para lógica de negocios compleja.

> **Figura 11.1** – *Testing trophy*

La idea detrás del trofeo de pruebas es centrarse en las pruebas de integración para la mayor parte de la funcionalidad, utilizar pruebas unitarias para la lógica compleja que es difícil de probar de otra manera y reservar pruebas de extremo a extremo para los flujos de usuarios más importantes. Esto nos brinda una buena cobertura sin ralentizar nuestro flujo de trabajo de desarrollo.

Ahora veamos cómo implementar cada tipo de prueba en nuestra aplicación.

---

### Sección 2: Pruebas unitarias (Unit testing)

Las pruebas unitarias son un método de prueba en el que piezas individuales de código (funciones, hooks, componentes) se prueban de forma aislada. Las dependencias externas se reemplazan con simulacros (*mocks*) o fragmentos auxiliares (*stubs*), lo que garantiza que las pruebas sean rápidas, deterministas y se centren únicamente en la propia lógica de la unidad.

El siguiente diagrama muestra cómo funcionan las pruebas unitarias. Probamos una sola pieza de código de forma aislada, proporcionando entradas y verificando las salidas sin involucrar ningún sistema externo:

> **Figura 11.2** – *Unit testing*

Para escribir pruebas unitarias, podemos usar **Vitest** como nuestro ejecutor de pruebas y **React Testing Library** para probar componentes y hooks de React. Vitest es rápido, tiene una excelente experiencia de desarrollador y se integra perfectamente con nuestra aplicación basada en Vite.

Veamos cómo probar unitariamente diferentes partes de nuestra aplicación. Las funciones de utilidad son candidatas perfectas para las pruebas unitarias: tienen entradas y salidas claras, no tienen efectos secundarios y no dependen de un estado externo. Por ejemplo, nuestras políticas de autorización tienen más lógica y casos extremos que cubrir, por lo que se benefician de pruebas unitarias exhaustivas:

```typescript
// src/features/auth/lib/__tests__/authorization-policies.test.ts
const createUser = (id: string): CurrentUser => ({
  // ...
});

const createIdea = (authorId: string): Idea => ({
  // ...
});

const createReview = (authorId: string): Review => ({
  // ...
});

describe('IdeaPolicies', () => {
  describe('canCreate', () => {
    it('should return true for authenticated users', () => {
      expect(IdeaPolicies.canCreate(createUser('1'))).toBe(true);
    });

    it('should return false for unauthenticated users', () => {
      expect(IdeaPolicies.canCreate(null)).toBe(false);
    });
  });

  describe('canEdit', () => {
    it('should return true when user is the author', () => {
      const user = createUser('1');
      const idea = createIdea('1');
      expect(IdeaPolicies.canEdit(user, idea)).toBe(true);
    });

    it('should return false when user is not the author', () => {
      const user = createUser('2');
      const idea = createIdea('1');
      expect(IdeaPolicies.canEdit(user, idea)).toBe(false);
    });

    it('should return false when user is null', () => {
      const idea = createIdea('1');
      expect(IdeaPolicies.canEdit(null, idea)).toBe(false);
    });
  });

  describe('canDelete', () => {
    it('should return true when user is the author', () => {
      const user = createUser('1');
      const idea = createIdea('1');
      expect(IdeaPolicies.canDelete(user, idea)).toBe(true);
    });

    it('should return false when user is not the author', () => {
      const user = createUser('2');
      const idea = createIdea('1');
      expect(IdeaPolicies.canDelete(user, idea)).toBe(false);
    });
  });
});

describe('ReviewPolicies', () => {
  // ...
});
```

Este conjunto de pruebas verifica que nuestras `IdeaPolicies` y `ReviewPolicies` devuelvan los valores correctos en diferentes escenarios: usuarios autenticados vs. no autenticados, autores vs. no autores y diferentes tipos de recursos. Cada prueba se centra en un comportamiento único y específico.

Las funciones de utilidad como estas son lo más fácil de probar unitariamente porque son pura lógica sin dependencias. Pero, ¿qué pasa con la prueba de componentes React? Veamos eso a continuación.

---

### Sección 3: Pruebas de integración (Integration testing)

Las pruebas unitarias deben ser rápidas y específicas. Deben verificar que las piezas individuales funcionen correctamente de forma aislada. Pero no pueden decirnos si conectamos todo correctamente y si nuestra aplicación funciona cuando todas estas piezas se unen. Ahí es donde entran las pruebas de integración.

Nuestras pruebas unitarias pueden pasar, pero nuestra aplicación aún puede romperse. Las pruebas de integración detectan estas brechas al probar varias partes de la aplicación trabajando juntas. En lugar de probar una parte de la aplicación de forma aislada, probamos cómo funciona en el contexto de la aplicación y todas sus partes. Lo único que simulamos (*mock*) es la capa de la API.

Este es el tipo de prueba más valioso para la mayoría de las aplicaciones. Un buen enfoque para las pruebas de integración es probar páginas individuales. Esto garantiza que probemos el flujo completo de una ruta, incluidos los cargadores (*loaders*), los límites de error (*error boundaries*) y las interacciones del usuario dentro de esa página.

El siguiente diagrama ilustra cómo las pruebas de integración cubren una mayor parte de la pila de la aplicación en comparación con las pruebas unitarias:

> **Figura 11.3** – *Integration testing*

Como muestra el diagrama, las pruebas de integración cubren el árbol de componentes completo de una página, incluido el enrutamiento y la carga de datos. El único límite que simulamos es la capa de API, lo que nos da control sobre los datos sin necesidad de un backend en ejecución.

Tenemos dos opciones de herramientas a utilizar para las pruebas de integración:

- **Vitest y React Testing Library con solicitudes de API simuladas**: Sin embargo, esto se vuelve complicado cuando se prueban páginas renderizadas del lado del servidor y el paso de datos del servidor al cliente. React Testing Library puede renderizar componentes, pero no puede probar cómo los cargadores obtienen y pasan datos a los componentes de ruta.
- **Playwright con solicitudes de API simuladas**: Este enfoque es poderoso porque probamos nuestra aplicación exactamente como la experimentan los usuarios: en un navegador real con interacciones reales, pero sin depender de un servidor backend. Al simular solicitudes de API, podemos controlar exactamente qué datos recibe nuestra aplicación y probar diferentes escenarios como éxito, errores y casos extremos. Esto nos da el punto óptimo entre velocidad y confianza.

Dado que nuestra aplicación utiliza React Router con renderizado del lado del servidor, la segunda opción encaja mejor. Si bien Playwright es principalmente una herramienta de prueba de extremo a extremo, también funciona bien para pruebas de integración. Playwright tiene un mecanismo de simulación `page.route()` incorporado, pero solo puede interceptar solicitudes realizadas por el navegador. En una aplicación SSR, el servidor también realiza solicitudes de API desde los cargadores, y esas solicitudes evitan la interceptación del lado del cliente de Playwright. Hasta que Playwright admita eso de forma nativa, podemos usar la biblioteca **Mocky Balboa** para simular solicitudes de API a través de `mocky.route()` tanto durante el renderizado del lado del servidor como durante la navegación del lado del cliente. Intercepta solicitudes en ambos entornos, por lo que se utilizan los mismos datos simulados independientemente de si la página se renderiza en el servidor en la primera carga o en el cliente durante la navegación. Esto nos brinda un comportamiento de prueba consistente y confiable independientemente de cómo se cargue la página.

Probemos la página de ideas para ver cómo funciona esto en la práctica:

```typescript
// src/app/routes/ideas/__tests__/ideas.integration.test.ts
import { test, expect } from 'testing/fixtures/integration.fixture';
import { generateIdea } from 'testing/test-data';

test.describe('Ideas page', () => {
  test.beforeEach(async ({ mocky, API_URL }) => {
    const tags = ['technology', 'design', 'business', 'health'];

    mocky.route(`${API_URL}/ideas/tags`, (route) => {
      return route.fulfill({
        body: JSON.stringify({ data: tags }),
        status: 200,
      });
    });
  });

  test.describe('Display', () => {
    test('displays ideas list', async ({ page, mocky, API_URL }) => {
      const ideas = [generateIdea(), generateIdea()];

      mocky.route(`${API_URL}/ideas**`, async (route) => {
        return route.fulfill({
          body: JSON.stringify({
            data: ideas,
            pagination: {
              page: 1,
              limit: 10,
              total: ideas.length,
              totalPages: 1,
              prevPage: null,
              nextPage: null,
            },
          }),
          status: 200,
        });
      });

      await page.goto('/ideas');

      await expect(page.getByTestId('idea-list-item').first()).toContainText(
        ideas[0].title,
      );
      await expect(page.getByTestId('idea-list-item').nth(1)).toContainText(
        ideas[1].title,
      );
    });
  });

  test.describe('Error handling', () => {
    test('shows error when ideas fail to load', async ({
      page,
      mocky,
      API_URL,
    }) => {
      mocky.route(`${API_URL}/ideas**`, (route) => {
        return route.fulfill({
          body: JSON.stringify({ message: 'Failed to fetch ideas' }),
          status: 500,
        });
      });

      await page.goto('/ideas');

      await expect(page.getByTestId('ideas-skeleton')).not.toBeVisible();
      await expect(page.getByText('Failed to fetch ideas')).toBeVisible({
        timeout: 10000,
      });
    });
  });

  test.describe('Search and filter', () => {
    // ...
  });

  test.describe('Pagination', () => {
    // ...
  });
});
```

Esta prueba de integración verifica que nuestra página de ideas funcione correctamente probándola en un navegador real con diferentes respuestas de API. Analicemos los conceptos clave:

- **Simulación de rutas de API (*Mocking API routes*)**: La función `mocky.route()` intercepta solicitudes de red y devuelve datos simulados. Esto nos da un control total sobre qué datos recibe nuestra aplicación. Podemos probar escenarios de éxito, escenarios de error, estados vacíos y casos extremos sin necesidad de un backend real. Todo lo que necesitamos es simular las rutas de la API utilizadas en la aplicación y realizar aserciones en la página.
- **Prueba de interacciones del usuario**: Interactuamos con la página exactamente como lo haría un usuario: completando entradas de búsqueda, haciendo clic en botones de filtro, cambiando opciones de ordenación. Las pruebas verifican que estas interacciones produzcan los resultados esperados.
- **Organización descriptiva de las pruebas**: Organizamos las pruebas en bloques `describe` por área de funcionalidad: `Display`, `Error handling`, `Search and filter` y `Pagination`. Esto hace que sea fácil entender qué estamos probando y encontrar pruebas específicas más adelante.

El poder de las pruebas de integración radica en que prueban escenarios realistas. No estamos probando si un componente se representa correctamente de forma aislada, estamos probando si los usuarios pueden buscar ideas, filtrar por etiquetas y cargar más resultados. Estos son los comportamientos que les importan a nuestros usuarios.

Las pruebas de integración nos dan la confianza de que las funcionalidades funcionan correctamente sin la carga de mantenimiento de las pruebas de extremo a extremo. Pero las cosas aún pueden salir mal, por lo que todavía hay valor en probar el sistema completo tanto con el frontend como con el backend.

---

### Sección 4: Pruebas de extremo a extremo (End-to-end testing)

Las pruebas de extremo a extremo (*End-to-End* o E2E) son donde probamos la aplicación completa con el frontend y el backend ejecutándose juntos. A diferencia de las pruebas de integración en las que simulamos la API, las pruebas de extremo a extremo se ejecutan en un entorno similar a la producción donde acceden a la API, interactúan con la base de datos y verifican que todo el sistema funcione como un todo cohesivo.

Estas pruebas son las más costosas de escribir y mantener. Son más lentas de ejecutar, más propensas a ser inestables (*flaky*) y requieren más infraestructura. Pero también son las más realistas, ya que prueban exactamente lo que los usuarios experimentarán en producción.

Debido a su coste, utilizamos pruebas de extremo a extremo de forma selectiva. Nos centramos en los **recorridos críticos del usuario** (*critical user journeys*), los flujos centrales que deben funcionar para que nuestra aplicación sea útil. Para nuestra aplicación, los recorridos críticos son la autenticación de usuarios, crear una idea, revisar la idea de otra persona y administrar el perfil de un usuario.

El siguiente diagrama muestra cómo interactúan las pruebas de extremo a extremo con el sistema completo:

> **Figura 11.4** – *End-to-end testing*

A diferencia de las pruebas de integración en las que simulamos la API, las pruebas de extremo a extremo pasan por toda la pila. El navegador realiza solicitudes a nuestro frontend, que se comunica con la API real, que lee y escribe en la base de datos real. No se simula nada y se prueba todo el flujo.

Usaremos **Playwright** para ejecutar estas pruebas en un navegador sin interfaz gráfica (*headless browser*), simulando interacciones de usuarios reales:

```typescript
// testing/e2e/smoke.spec.ts
import { test, expect } from '../fixtures/e2e.fixture';
import { generateIdea, generateReview, generateUser } from '../test-data';

test.describe('Smoke Test', () => {
  const testUser = {
    ...generateUser(),
    password: 'password123',
  };
  const testIdea = generateIdea();
  const testReview = generateReview();
  const updatedReviewContent = 'Updated review content';

  test('Complete User Journey', async ({ page }) => {
    await test.step('register a new user', async () => {
      await page.goto('/auth/register');
      await page
        .getByRole('textbox', { name: 'Username' })
        .fill(testUser.username);
      await page.getByRole('textbox', { name: 'Email' }).fill(testUser.email);
      await page.getByLabel('Password').fill(testUser.password);
      await page.getByRole('button', { name: 'Register' }).click();
      await expect(page).toHaveURL('/dashboard');
    });

    await test.step('log out the user', async () => {
      await page.getByRole('button', { name: 'Logout' }).click();
      await expect(page).toHaveURL('/');
    });

    await test.step('login with the same user', async () => {
      await page.getByRole('link', { name: 'Login' }).click();
      await expect(page).toHaveURL('/auth/login');
      await page.getByRole('textbox', { name: 'Email' }).fill(testUser.email);
      await page.getByLabel('Password').fill(testUser.password);
      await page.getByRole('button', { name: 'Login' }).click();
      await expect(page).toHaveURL('/dashboard');
    });

    await test.step('create a new idea', async () => {
      // ...
    });

    await test.step('edit the idea', async () => {
      // ...
    });

    await test.step('delete the idea', async () => {
      // ...
    });

    await test.step('discover ideas', async () => {
      // ...
    });

    await test.step('write a review for an idea of someone else', async () => {
      // ...
    });

    await test.step('edit the review', async () => {
      // ...
    });

    await test.step('delete the review', async () => {
      // ...
    });

    await test.step('update the user profile', async () => {
      // ...
    });
  });
});
```

Esta prueba de humo (*smoke test*) recorre todo el flujo del usuario desde el registro hasta las actualizaciones de perfil. Se llama "prueba de humo" porque verifica que nada esté ardiendo y que la funcionalidad central funcione de extremo a extremo.

Veamos qué hace que esta prueba sea efectiva:

- **Pasos de prueba para mayor claridad**: Usamos `test.step()` para dividir la prueba en secciones lógicas. Esto hace que la prueba sea más fácil de entender y nos ayuda a identificar exactamente qué paso falló si algo sale mal.
- **Recorrido completo del usuario**: Cubre todo lo que un usuario puede hacer: registrarse, cerrar sesión, iniciar sesión, crear contenido, editarlo, eliminarlo, descubrir otro contenido, interactuar con él y actualizar su perfil. Este es un uso realista.
- **Sin simulaciones (*No mocking*)**: A diferencia de las pruebas de integración, no simulamos ninguna llamada a la API. Esta prueba llega al backend real, crea registros de bases de datos reales y verifica que todo el sistema funcione en conjunto.

Las pruebas de extremo a extremo como esta son nuestra red de seguridad final. Si esta prueba pasa, tenemos una gran confianza en que nuestra aplicación funciona en producción. Pero generalmente no necesitamos muchas de estas pruebas, ya que son más caras y complejas de configurar y ejecutar, por lo que una o dos pruebas de humo exhaustivas que cubran las rutas críticas suelen ser suficientes según la complejidad de la aplicación.

Con pruebas unitarias para lógica compleja, pruebas de integración para funciones y pruebas de extremo a extremo para recorridos críticos, tenemos una estrategia de pruebas que detecta errores en múltiples niveles mientras mantiene nuestro conjunto de pruebas rápido y fácil de mantener.

---

### Sección: Resumen

En este capítulo, aprendimos cómo probar nuestra aplicación utilizando tres enfoques complementarios. Cada tipo de prueba sirve para un propósito diferente y, juntos, crean una estrategia de prueba integral.

Comenzamos con las **pruebas unitarias**, que verifican que las funciones individuales, los hooks y los componentes funcionen correctamente de forma aislada. Estas pruebas son rápidas y enfocadas, lo que las hace perfectas para probar funciones de utilidad y lógica compleja que de otro modo sería difícil de probar.

Luego pasamos a las **pruebas de integración**, que prueban cómo funcionan juntas varias partes de nuestra aplicación. Estas son las pruebas más valiosas para la mayoría de las aplicaciones porque verifican escenarios realistas sin la sobrecarga de mantenimiento de las pruebas de extremo a extremo. Al simular solo la capa de API, podemos probar nuestra aplicación exactamente como la experimentan los usuarios mientras mantenemos pruebas rápidas y confiables.

Finalmente, cubrimos las **pruebas de extremo a extremo** que verifican que todo el sistema funcione de principio a fin. Estas pruebas son costosas de mantener, por lo que las usamos selectivamente para recorridos críticos del usuario. Cuando pasan, nos dan la certeza de que nuestra aplicación funciona en producción.

La idea clave es centrar la mayor parte de nuestro esfuerzo de prueba en pruebas de integración, utilizar pruebas unitarias para lógica aislada compleja y reservar pruebas de extremo a extremo para los flujos de usuario más importantes. Este enfoque equilibrado nos brinda una gran confianza sin ralentizar nuestro desarrollo.

Con una sólida estrategia de pruebas implementada, podemos refactorizar código, agregar nuevas funciones y corregir errores sabiendo que nuestras pruebas detectarán cualquier regresión. Esto es lo que nos permite avanzar rápido manteniendo nuestra aplicación confiable.
