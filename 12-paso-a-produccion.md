# Parte 4: Pruebas y Despliegue en Producción

## Capítulo 12: Paso a Producción

### Sección: Introducción

Nuestra aplicación finalmente está lista para conocer a sus primeros usuarios. Hemos creado todas las funcionalidades, configurado el linting, escrito pruebas unitarias y de integración, y agregado pruebas de extremo a extremo (*End-to-End*). Todo eso nos da la certeza de que el código funciona. Pero ahora mismo, cada una de esas comprobaciones tiene que ejecutarse manualmente en nuestra máquina local. Cada vez que queremos hacer un cambio en la aplicación, tenemos que ejecutar todos los scripts nosotros mismos y luego activar el despliegue manualmente. Eso es lento, propenso a errores y, sinceramente, bastante tedioso.

Lo que realmente queremos es que todo esto suceda automáticamente. Cada vez que enviamos cambios de código (*push*), un pipeline debería ejecutar las comprobaciones y, si todo pasa, desplegar la nueva versión sin pasos manuales. Eso es exactamente lo que nos brinda **CI/CD**.

Cubriremos los siguientes temas:

- Qué es CI/CD.
- Uso de GitHub Actions.
- Configuración del pipeline para integración continua (*Continuous Integration*).
- Configuración del pipeline para despliegue continuo (*Continuous Deployment*).

Al final de este capítulo, tendremos un pipeline de CI/CD totalmente automatizado que ejecutará nuestras comprobaciones en cada push y desplegará la aplicación en Render siempre que pasen todas las pruebas.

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

Estamos en el Capítulo 12, por lo que debemos navegar al directorio `chapter-12`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-12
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

Ahora debemos ejecutar el script de configuración para el Capítulo 12 para configurar todo por nosotros:

```bash
npm run setup 12
```

Luego debemos ejecutar el servidor API:

```bash
npm run dev
```

Deberíamos ver el servidor API ejecutándose en [http://localhost:9999](http://localhost:9999/). Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: ¿Qué es CI/CD?

La **integración continua / despliegue continuo (CI/CD)** es la práctica de entregar cambios en las aplicaciones a los usuarios de manera automatizada y confiable. En lugar de ejecutar comprobaciones y hacer clic en desplegar manualmente, el pipeline lo hace por nosotros cada vez.

Las dos partes tienen un propósito diferente:

- **Integración Continua (*Continuous Integration* - CI)**: Es el proceso automatizado de verificar que los cambios de código sean correctos antes de fusionarlos (*merge*). Esto significa ejecutar compilaciones, pruebas y cualquier otra verificación de calidad que nos importe.
- **Despliegue Continuo (*Continuous Deployment* - CD)**: Es el proceso automatizado de enviar esos cambios verificados a un servidor de producción para que los usuarios obtengan la versión más reciente sin que nadie tenga que activar manualmente una versión.

Para nuestra aplicación, el proceso se verá así:
1. Ejecutar todas las comprobaciones de calidad del código, como linting, verificación de tipos y verificación de formato.
2. Ejecutar pruebas unitarias.
3. Ejecutar pruebas de integración.
4. Ejecutar pruebas de extremo a extremo.
5. Si todo lo anterior pasa en la rama `main`, desplegar la aplicación en producción.

El siguiente diagrama muestra cómo encajan todos estos pasos:

> **Figura 12.1** – *Pipeline overview*

Este tipo de configuración realmente vale la pena a medida que el equipo crece. En lugar de depender de que cada desarrollador recuerde ejecutar comprobaciones y desplegar correctamente, el pipeline lo maneja de manera consistente cada vez que se envía código.

Ahora que entendemos qué es CI/CD, veamos la herramienta que utilizaremos para construir nuestro pipeline.

---

### Sección 2: Uso de GitHub Actions

Para automatizar nuestro pipeline de CI/CD, utilizaremos **GitHub Actions**, una plataforma integrada directamente en GitHub. Definimos flujos de trabajo automatizados (*workflows*) que se ejecutan en respuesta a cosas que suceden en nuestro repositorio, como un push o una pull request, y GitHub se encarga de ejecutarlos. No hay ningún servidor de CI externo que configurar o mantener.

Antes de escribir nuestro primer flujo de trabajo, familiaricémonos con los conceptos clave para comprender la terminología utilizada en GitHub Actions:

- **Flujos de trabajo (*Workflows*)**: Un flujo de trabajo es un proceso automatizado compuesto por uno o más trabajos (*jobs*). Definimos flujos de trabajo como archivos YAML dentro de la carpeta `.github/workflows` de nuestro repositorio. Un flujo de trabajo se ejecuta cada vez que se activa un evento específico, como un push o un pull request. También podemos activar uno manualmente desde la interfaz de usuario de GitHub mediante el evento `workflow_dispatch`. Un repositorio puede tener tantos flujos de trabajo como necesitemos.
- **Eventos (*Events*)**: Un evento es lo que inicia un flujo de trabajo. Puede ser enviar código al repositorio, abrir un pull request o incluso una hora programada. Los eventos también se pueden activar externamente a través de una solicitud HTTP, lo que resulta útil para configuraciones más avanzadas.
- **Trabajos (*Jobs*)**: Un trabajo es un conjunto de pasos que se ejecutan juntos como parte de un flujo de trabajo. Cada paso es un comando de shell que escribimos o una acción preconstruida. De forma predeterminada, todos los trabajos de un flujo de trabajo se ejecutan en paralelo, aunque podemos configurar un trabajo para que espere a que otro termine primero.
- **Pasos (*Steps*)**: Un paso es una unidad individual de trabajo dentro de un trabajo: un comando de shell que escribimos o una acción del mercado (*Marketplace*). Los pasos dentro de un trabajo siempre se ejecutan secuencialmente y cada paso comparte el mismo entorno que los anteriores.
- **Acciones (*Actions*)**: Una acción es una pieza de trabajo reutilizable que maneja una tarea común. El GitHub Actions Marketplace ([https://github.com/marketplace?type=actions](https://github.com/marketplace?type=actions)) tiene muchas acciones prediseñadas. Piense en ellas como paquetes npm, pero para pipelines de CI. Usaremos algunas de ellas, como acciones para descargar código, configurar Node.js y desplegar en una plataforma como Render.
- **Ejecutores (*Runners*)**: Un ejecutor es el servidor que realmente ejecuta un flujo de trabajo cuando se activa. GitHub proporciona ejecutores alojados en Ubuntu, macOS y Windows. Si necesitamos algo más personalizado, también podemos configurar nuestros propios ejecutores autoalojados (*self-hosted runners*).

Ahora que estamos familiarizados con los bloques de construcción, unámoslos y construyamos el pipeline de CI/CD. Comencemos con el pipeline de CI.

---

### Sección 3: Configuración del pipeline para integración continua (CI)

Nuestro pipeline de CI tendrá cuatro trabajos ejecutándose en paralelo: comprobaciones de calidad del código, pruebas unitarias, pruebas de integración y pruebas de extremo a extremo. Ejecutarlos en paralelo significa que obtenemos resultados más rápido, ya que no hay que esperar a que termine un trabajo antes de que comience el siguiente.

Creemos el archivo `.github/workflows/ci.yml` y comencemos con la definición del flujo de trabajo de nivel superior:

```yaml
# .github/workflows/ci.yml
name: Continuous Integration

on:
  - push
  - pull_request

jobs:
  # We will define the jobs here
```

Analicemos lo que hemos definido aquí:
- `name`: El nombre para mostrar del flujo de trabajo que se muestra en la interfaz de usuario de GitHub Actions.
- `on`: Los eventos que desencadenan este flujo de trabajo. Estamos escuchando `push` y `pull_request`, por lo que el pipeline se ejecuta cada vez que se envía código a cualquier rama o se abre un pull request.
- `jobs`: El contenedor donde residirán todos nuestros trabajos.

Ahora agreguemos el primer trabajo, que maneja las comprobaciones de calidad del código:

```yaml
# .github/workflows/ci.yml
# ...
jobs:
  code-checks:
    name: Code Checks
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./chapter-12
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run format:check
```

Analicemos cómo funciona este trabajo:
- `runs-on: ubuntu-latest`: Ejecuta este trabajo en el último ejecutor de Ubuntu, que es la opción estándar para proyectos de Node.js.
- `defaults.run.working-directory`: Establece el directorio de trabajo para todos los pasos de ejecución en `./chapter-12`. Nuestro repositorio contiene varios capítulos, por lo que debemos asegurarnos de que los comandos se ejecuten en la carpeta correcta.
- `actions/checkout@v6`: Utiliza una acción de GitHub del mercado que descarga el código de nuestro repositorio en el ejecutor para que los siguientes pasos puedan acceder a él.
- `actions/setup-node@v6`: Utiliza una acción de GitHub del mercado que instala la versión 24 de Node.js en el ejecutor.
- `npm ci`: Instala las dependencias de `package-lock.json` exactamente como están sin actualizar nada, lo que lo hace más rápido y produce una instalación limpia y reproducible, que es exactamente lo que queremos en CI.
- `npm run lint`, `npm run typecheck`, `npm run format:check`: Ejecuta cada control de calidad en secuencia. Si alguno de ellos falla, el trabajo se detiene y todo el pipeline se marca como fallido.

Ahora agreguemos el trabajo de pruebas unitarias:

```yaml
# .github/workflows/ci.yml
# ...
jobs:
  # ...
  unit-tests:
    name: Unit Tests
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./chapter-12
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
      - run: npm ci
      - run: cp .env.example .env
      - run: npm run test:unit
```

Esto sigue el mismo patrón que antes, con una pequeña adición: copiamos `.env.example` a `.env` antes de ejecutar las pruebas. Nuestra aplicación necesita variables de entorno para ejecutarse, y `.env.example` tiene todas las claves requeridas con valores de marcador de posición seguros que funcionan en CI.

A continuación, el trabajo de pruebas de integración:

```yaml
# .github/workflows/ci.yml
# ...
jobs:
  # ...
  integration-tests:
    name: Integration Tests
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./chapter-12
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: cp .env.example .env
      - run: npm run test:integration
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report-integration
          path: chapter-12/playwright-report/
          retention-days: 30
```

Dado que nuestras pruebas de integración utilizan Playwright, necesitamos instalar sus navegadores con `npx playwright install --with-deps` antes de ejecutar las pruebas. El último paso es interesante: carga el informe HTML de Playwright como un artefacto descargable, pero solo cuando el trabajo falla (`if: failure()`). No tiene sentido cargarlo en cada ejecución exitosa, pero cuando algo se rompe, tener el informe disponible hace que la depuración sea mucho más fácil. GitHub lo conserva durante 30 días antes de limpiarlo automáticamente.

Y finalmente, el trabajo de pruebas de extremo a extremo:

```yaml
# .github/workflows/ci.yml
# ...
jobs:
  # ...
  e2e-tests:
    name: E2E Tests
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./chapter-12
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: cp .env.example .env
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report-e2e
          path: chapter-12/playwright-report/
          retention-days: 30
```

Esto es casi idéntico al trabajo de pruebas de integración. Las diferencias son el comando de prueba (`npm run test:e2e`) y el nombre del artefacto (`playwright-report-e2e`). Mantener los nombres separados nos permite saber de un vistazo si un fallo se originó en las pruebas de integración o en las pruebas de extremo a extremo.

Una vez que confirmamos el archivo `ci.yml` y lo enviamos con `git push`, GitHub lo detecta automáticamente y comienza a ejecutar el pipeline. Podemos ver los cuatro trabajos ejecutándose en la pestaña Acciones:

> **Figura 12.2** – *Continuous Integration pipeline*

Los cuatro trabajos se ejecutan al mismo tiempo. El pipeline se marca como exitoso solo cuando pasa cada trabajo. Si alguno de ellos falla, GitHub nos notifica para que podamos solucionarlo antes de que llegue a producción.

Con CI resuelto, pasemos al lado del despliegue.

---

### Sección 4: Configuración del pipeline para despliegue continuo (CD)

Hay muchas opciones diferentes para desplegar una aplicación React Router, como plataformas sin servidor (Vercel, Netlify y Cloudflare Pages), plataformas de servidores de larga duración (Fly.io, Render, Railway) o soluciones autohospedadas en un VPS. Para nuestra aplicación, usaremos **Render** para desplegar nuestra aplicación, ya que es fácil de usar y tiene un nivel gratuito generoso.

Nuestro pipeline de despliegue tiene un solo trabajo que activa un despliegue, pero solo después de que pasa CI y solo para envíos a la rama `main`. Definitivamente no queremos que se active un despliegue cada vez que alguien envía cambios a una rama de funcionalidad.

#### Creación del flujo de trabajo de despliegue

Creemos un nuevo archivo en `.github/workflows/cd.yml`:

```yaml
# .github/workflows/cd.yml
name: Continuous Deployment
run-name: ${{ github.event.workflow_run.head_commit.message }}

on:
  workflow_run:
    workflows: [Continuous Integration]
    branches: [main]
    types: [completed]

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: github.event.workflow_run.conclusion == 'success' && github.event.workflow_run.event == 'push'
    env:
      RENDER_SERVICE_ID: ${{ secrets.RENDER_SERVICE_ID }}
      RENDER_API_KEY: ${{ secrets.RENDER_API_KEY }}
    steps:
      - if: env.RENDER_SERVICE_ID != '' && env.RENDER_API_KEY != ''
        uses: JorgeLNJunior/render-deploy@v1.5.0
        with:
          service_id: ${{ secrets.RENDER_SERVICE_ID }}
          api_key: ${{ secrets.RENDER_API_KEY }}
          wait_deploy: true
```

Analicemos las partes clave:
- `run-name`: Establece el nombre de cada ejecución de flujo de trabajo en el mensaje de confirmación (*commit message*) que lo activó. Esto facilita ver de un vistazo lo que se está implementando sin tener que profundizar en los detalles.
- `workflow_run`: Este disparador se activa cada vez que se completa otro flujo de trabajo con nombre. En lugar de activarse en un evento específico, observamos que finalice la Integración Continua en la rama `main`.
- `if: conclusion == 'success' && event == 'push'`: Esta es la puerta crítica. El trabajo de despliegue solo se ejecuta si CI finaliza exitosamente y solo si fue activado por un push.
- `JorgeLNJunior/render-deploy@v1.5.0`: Una acción preconstruida que maneja la implementación de Render por nosotros. Necesita nuestro ID de servicio y clave API, que pasamos como secretos del repositorio para que nunca aparezcan en el código.
- `wait_deploy: true`: Mantiene el trabajo en ejecución hasta que Render finaliza el despliegue. Esto significa que el flujo de trabajo refleja con precisión si la implementación realmente tuvo éxito en lugar de simplemente indicar que se envió la solicitud.

Antes de que este flujo de trabajo pueda implementar algo, necesitamos crear un servicio en Render y obtener las credenciales que necesita.

#### Configuración de Render

Para comenzar, vaya a [https://dashboard.render.com](https://dashboard.render.com/) e inicie sesión en el panel de Render. Haga clic en **New** y seleccione **Web Service** en el menú desplegable.

> **Figura 12.3** – *Creating a new service on Render*

Esto nos lleva a una página donde conectamos Render a nuestro repositorio de GitHub. Elegimos el repositorio que contiene el código de nuestra aplicación.

> **Figura 12.4** – *Connect the service to the repository*

Una vez conectado el repositorio, Render nos pide que configuremos el servicio. Aquí configuramos el nombre del servicio, la rama desde la que desplegar, el comando de compilación (*build command*) y el comando de inicio (*start command*).

> **Figura 12.5** – *Configure new service*

Al desplazarnos hacia abajo, también podemos elegir el tipo de instancia y agregar las variables de entorno que la aplicación necesita en tiempo de ejecución.

> **Figura 12.6** – *Configure instance and environment*

De forma predeterminada, Render implementa automáticamente en cada push a la rama configurada. No queremos eso porque queremos que GitHub Actions sea lo único que active los despliegues. Expandamos la sección **Advanced** y desactivemos **Auto-Deploy** poniéndolo en **Off** para deshabilitar las implementaciones automáticas.

> **Figura 12.7** – *Disable automatic deployments*

Con eso desactivado, Render esperará hasta que nuestro flujo de trabajo de CD le indique que se despliegue.

#### Obtención del ID de servicio y la clave API

Ahora necesitamos dos cosas de Render: el **ID de servicio** y una **clave API**. Nuestro flujo de trabajo los usará para autenticarse con la API de Render e iniciar el despliegue.

El ID del servicio se encuentra directamente en la página de configuración del servicio.

> **Figura 12.8** – *Get the service ID*

Para la clave API, nos dirigimos a **Account Settings** y luego a la sección **API Keys** para crear una nueva clave.

> **Figura 12.9** – *Get the API key*

Ahora debemos darle acceso a nuestro flujo de trabajo de GitHub a estas credenciales.

#### Agregar secretos al repositorio

Proporcionamos estas credenciales al flujo de trabajo de GitHub a través de los secretos del repositorio, que son valores cifrados que los flujos de trabajo pueden leer en tiempo de ejecución pero que nunca aparecen en nuestro código o registros.

Vaya a la pestaña **Settings** del repositorio, navegue a **Secrets and Variables → Actions** y agregue dos secretos: `RENDER_SERVICE_ID` y `RENDER_API_KEY`.

> **Figura 12.10** – *Add the service ID and API key to the repository secrets*

Estos nombres coinciden exactamente con lo que referenciamos en `cd.yml` con `${{ secrets.RENDER_SERVICE_ID }}` y `${{ secrets.RENDER_API_KEY }}`. Cuando se ejecuta el flujo de trabajo, GitHub inyecta automáticamente los valores.

#### Verificación del despliegue

Hagamos un push de un nuevo commit a `main` y veamos todo el proceso en acción. El pipeline de CI se ejecuta primero y, una vez que pasa, el flujo de trabajo de CD se inicia automáticamente:

> **Figura 12.11** – *Continuous Deployment pipeline*

Podemos ver el progreso del despliegue en tiempo real. En el panel de Render, podemos ver que se ha activado la nueva implementación:

> **Figura 12.12** – *Deployment status on Render*

Y una vez que finaliza, nuestra aplicación está activa.

> **Figura 12.13** – *Live application*

A partir de ahora, cada push a `main` que pase CI resultará automáticamente en un nuevo despliegue. Ya no es necesario ejecutar scripts a mano ni activar versiones manualmente: el pipeline se encarga de todo.

---

### Sección: Resumen

En este capítulo, configuramos un pipeline completo de CI/CD utilizando **GitHub Actions** y **Render**.

Comenzamos entendiendo qué es CI/CD y por qué es importante. En lugar de ejecutar comprobaciones e implementar manualmente cada vez, un pipeline lo hace de manera confiable y consistente en cada push. Luego repasamos los conceptos centrales de GitHub Actions: flujos de trabajo, eventos, trabajos, acciones, ejecutores y pasos, lo que nos dio el vocabulario necesario para entender lo que estábamos construyendo.

A partir de ahí, creamos el flujo de trabajo de CI con cuatro trabajos paralelos que cubren comprobaciones de calidad del código, pruebas unitarias, pruebas de integración y pruebas de extremo a extremo. Configuramos cargas de informes de Playwright que solo se activan en caso de fallo para que siempre tengamos información para depurar cuando las cosas salgan mal.

Finalmente, construimos el flujo de trabajo de CD que observa que CI pase en `main` y se despliega automáticamente en Render. Configuramos el servicio Render, desactivamos su auto-despliegue incorporado y conectamos las credenciales a través de los secretos del repositorio de GitHub.
