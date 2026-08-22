# Parte 1: Fundamentos de Arquitectura en React

## Capítulo 2: Configuración y Visión General de la Estructura del Proyecto

### Sección: Introducción

Antes de escribir cualquier código de funcionalidad, vale la pena configurar correctamente nuestro proyecto. Las malas elecciones de herramientas y las estructuras de carpetas desordenadas son algunas de las razones más comunes por las que las bases de código se vuelven difíciles de trabajar con el tiempo. En este capítulo, configuraremos las herramientas y la estructura que previenen esos problemas: un meta-framework, verificación de tipos, linting, formateo, comprobaciones previas al commit y una estructura de proyecto basada en funcionalidades (*features*). Al final, tendremos una base sólida sobre la cual construir con confianza.

Cubriremos los siguientes temas:

- Elección de un meta-framework para el proyecto.
- Visión general de la configuración de la herramienta de construcción (*build tool*).
- Visión general de la configuración de verificación de tipos (*type-checking*).
- Visión general de la configuración de linting.
- Visión general de la configuración de formateo (*formatting*).
- Visión general de la configuración de comprobaciones previas al commit (*pre-commit checks*).
- Visión general de la estructura del proyecto.
- Visión general de la configuración de variables de entorno.

Al final de este capítulo, tendrá una buena comprensión de las herramientas que utilizaremos para la configuración del proyecto y de la estructura de proyecto basada en funcionalidades para hacer más manejable la organización de nuestro código.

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

Estamos trabajando en el Capítulo 2, así que navegue al directorio `chapter-02`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-02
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

Ahora, deberíamos tener el código del proyecto listo. Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: Elección de un meta-framework para el proyecto

Antes de sumergirnos en la configuración del meta-framework, debemos entender qué es un meta-framework y por qué lo necesitamos. En esta sección, cubriremos los siguientes temas:

- ¿Qué es un meta-framework y por qué lo necesitamos?
- El panorama de los meta-frameworks de React.
- Tomar la decisión correcta.
- Por qué estamos usando React Router.
- Cómo empezar con React Router.

#### ¿Qué es un meta-framework y por qué lo necesitamos?

Cuando comenzamos a crear aplicaciones web con bibliotecas como React, rápidamente nos damos cuenta de que estas herramientas solo resuelven una parte del problema. React, al ser una biblioteca de UI, maneja adecuadamente nuestros componentes y la gestión básica del estado, pero ¿qué pasa con el enrutamiento? ¿El renderizado en el lado del servidor (SSR)? ¿La optimización de compilación? ¿La integración de APIs? De repente, pasamos más tiempo configurando herramientas que creando funcionalidades.

Aquí es donde entran en juego los **meta-frameworks**. Son una capa que se asienta sobre nuestra biblioteca de UI o framework base, proporcionando toda la infraestructura a nivel de aplicación que necesitamos para nuestro proyecto.

##### Los problemas que resuelven

La creación de una aplicación web lista para producción implica muchas decisiones y configuraciones que no tienen nada que ver con nuestra lógica de negocio real. Necesitamos descubrir cómo manejar diferentes tipos de renderizado (del lado del cliente, del lado del servidor y estático), configurar el enrutamiento con división de código (*code splitting*), optimizar nuestros paquetes (*bundles*), configurar TypeScript, configurar el linting, gestionar la obtención de datos (*data fetching*) y desplegar todo de manera confiable.

Si intentáramos configurar todo esto desde cero, pasaríamos días (o semanas) solo configurando herramientas antes de escribir una sola línea de código de producto. Incluso entonces, probablemente terminaríamos con una configuración difícil de mantener, difícil de actualizar y llena de problemas sutiles que solo aparecen en producción.

Los meta-frameworks resuelven estos problemas directamente. El enrutamiento, los modos de renderizado (renderizado en el lado del cliente (CSR), SSR y estático), la división de código y los patrones de obtención de datos se manejan de fábrica (*out of the box*). En lugar de conectar todas estas piezas nosotros mismos, obtenemos un sistema bien pensado que funciona desde el primer día, dejándonos libres para concentrarnos en lo que realmente importa: crear funciones y resolver problemas para nuestros usuarios.

#### El panorama de los meta-frameworks de React

Dado que este libro trata sobre React, centrémonos en las principales opciones disponibles para nosotros en el ecosistema de React. El panorama ha madurado significativamente en los últimos años y ahora tenemos varias opciones sólidas según lo que necesite nuestro proyecto.

- **Next.js**: Next.js es la opción más popular en el mundo de React. Está respaldado por Vercel y tiene la comunidad más grande, lo que significa una excelente documentación, muchos tutoriales y una contratación más fácil. Viene con mucho integrado: optimización automática de imágenes, React Server Components, pre-renderizado parcial y más.
- **React Router (en modo framework)**: React Router ha existido durante mucho tiempo como una biblioteca de enrutamiento del lado del cliente, pero también se envía con un modo framework que es el sucesor de Remix. En el modo framework, actúa como un meta-framework completo con SSR y carga de datos integrada. Se centra en los estándares web y la mejora progresiva (*progressive enhancement*).
- **TanStack Start**: TanStack Start es el framework más nuevo en este espacio. Enfatiza la seguridad de tipos y la experiencia del desarrollador, adoptando un enfoque centrado en los tipos donde elementos como los parámetros de ruta, la carga de datos y la navegación están totalmente tipados de forma predeterminada. Aunque todavía está evolucionando, TanStack Start es prometedor para los equipos que priorizan una sólida integración con TypeScript.

#### Tomar la decisión correcta

Los tres frameworks son opciones sólidas y listas para producción con comunidades fuertes detrás de ellos. La elección correcta para un proyecto depende de la familiaridad del equipo, los requisitos de alojamiento y cuánta abstracción resulte cómoda. Para este libro, utilizaremos **React Router en modo framework**.

#### Por qué estamos usando React Router

Elegimos React Router por dos razones principales:
1. **Flexibilidad de despliegue**: React Router funciona de manera consistente en cualquier entorno de alojamiento sin preferencia por ninguna plataforma en particular, lo que nos brinda más libertad en la forma en que desplegamos nuestra aplicación.
2. **Enfoque de aprendizaje**: El modelo de carga de datos de React Router se asigna estrechamente a cómo funciona la plataforma web de forma nativa. Esto lo hace ideal para un libro enfocado en comprender cómo funcionan las aplicaciones React.

Cualquiera que sea el framework que elijamos, los conceptos que cubrimos en este libro son aplicables a todos ellos.

#### Cómo empezar con React Router

Para comenzar con un nuevo proyecto, podemos usar la CLI `create-react-router` y generar un nuevo proyecto con el siguiente comando:

```bash
npx create-react-router@latest my-app
```

Esto nos mostrará una lista de opciones para elegir. Podemos seleccionar las opciones predeterminadas y se generará el proyecto.

Así es como se ve la estructura inicial de nuestro proyecto:

```text
├── src/
│   └── app/
│       ├── app.css
│       ├── root.tsx
│       ├── routes/
│       │   └── home.tsx
│       ├── routes.ts
│       └── welcome/
│           ├── logo-dark.svg
│           ├── logo-light.svg
│           └── welcome.tsx
├── Dockerfile
├── node_modules/
├── package-lock.json
├── package.json
├── public/
│   └── favicon.ico
├── react-router.config.ts
├── README.md
├── tsconfig.json
└── vite.config.ts
```

La estructura del proyecto es la siguiente:
- `src/app`: Directorio de la aplicación.
- `src/app/root.tsx`: Raíz de la aplicación con estructura HTML y manejo de errores.
- `src/app/routes.ts`: Archivo de configuración de rutas que asigna URLs a componentes.
- `react-router.config.ts`: Archivo de configuración de React Router.
- `tsconfig.json`: Archivo de configuración de TypeScript.
- `vite.config.ts`: Archivo de configuración de Vite.

Una cosa que notaríamos si ejecutáramos la CLI es que la carpeta `app` se crea directamente en la raíz del proyecto, no en el directorio `src`. Esto se debe a que la CLI genera el proyecto en el directorio actual. Sin embargo, la mantendremos en el directorio `src` simplemente porque queremos hacer referencia a todo lo que está dentro del directorio `src` con el alias `@/`, el cual cubriremos en las siguientes secciones.

Cubriremos estos archivos a medida que avancemos en el libro, por lo que no debemos preocuparnos demasiado por ellos por ahora.

Ahora que tenemos nuestro meta-framework configurado, comprendamos la herramienta de compilación que lo impulsa y cómo podemos configurarla según nuestras necesidades.

---

### Sección 2: Visión general de la configuración de la herramienta de construcción (Build Tool)

React Router en modo framework utiliza **Vite** como su herramienta de compilación, lo que proporciona un desarrollo rápido y compilaciones de producción optimizadas. En esta sección, cubriremos los siguientes temas:

- ¿Qué es Vite y por qué lo necesitamos?
- Cómo funciona Vite con React Router.
- Nuestra configuración de Vite.
- Compilaciones de desarrollo frente a producción.

#### ¿Qué es Vite y por qué lo necesitamos?

Vite es una herramienta de construcción moderna que proporciona lo siguiente:
- **Desarrollo rápido**: Hot Module Replacement (HMR) para actualizaciones instantáneas durante el desarrollo.
- **Compilaciones optimizadas**: Tree shaking, división de código (*code splitting*) y optimización de activos para producción.
- **Agnóstico al framework**: Funciona con React, Vue, Svelte y más.
- **Estándares modernos**: Módulos ES nativos en desarrollo; paquetes optimizados para producción.

Cuando creamos aplicaciones React, necesitamos una herramienta que pueda:
- Empaquetar nuestro código de manera eficiente.
- Manejar diferentes tipos de archivos (TypeScript, JSX, CSS e imágenes).
- Proporcionar una experiencia de desarrollo rápida.
- Optimizar para el despliegue en producción.

Vite resuelve estos problemas con un enfoque moderno que es más rápido que los empaquetadores tradicionales como webpack.

#### Cómo funciona Vite con React Router

React Router está construido sobre Vite, lo que significa lo siguiente:
- El servidor de desarrollo se ejecuta en el servidor dev de Vite con HMR.
- El proceso de compilación utiliza las optimizaciones de Vite para producción.
- Las variables de entorno son manejadas por el sistema de Vite.

Esta integración significa que obtenemos lo mejor de ambos mundos: las capacidades de enrutamiento y carga de datos de React Router con el rápido sistema de compilación de Vite.

#### Nuestra configuración de Vite

Estamos usando Vite para manejar nuestro proceso de compilación, y nuestra configuración está establecida en `vite.config.ts`:

```typescript
// vite.config.ts
import { reactRouter } from "@react-router/dev/vite";
import tailwindcss from "@tailwindcss/vite";
import { defineConfig } from "vite";
import tsconfigPaths from "vite-tsconfig-paths";

export default defineConfig({
  plugins: [tailwindcss(), reactRouter(), tsconfigPaths()],
});
```

Esto es lo que se configura aquí:
- **El plugin `tailwindcss()`**: Este es el plugin de Tailwind CSS que maneja la capa de CSS de la aplicación.
- **El plugin `reactRouter()`**: Este es el plugin de React Router que maneja el enrutamiento, SSR y otras características específicas del framework.
- **El plugin `tsconfigPaths()`**: Este plugin nos permite usar `@/` como un alias para nuestro directorio `src` en archivos TypeScript, de modo que podemos escribir `@/components/button` en lugar de `../../../components/button`. No se preocupe por TypeScript por ahora; lo cubriremos en la siguiente sección.

---

### Sección 3: Visión general de la configuración de verificación de tipos (Type-Checking)

Ahora que entendemos nuestra herramienta de compilación, necesitamos configurar **TypeScript** para la verificación de tipos. En esta sección, cubriremos los siguientes temas:

- ¿Qué es TypeScript y por qué lo necesitamos?
- Cómo funciona TypeScript.
- Nuestra configuración de TypeScript.
- Ejecución de comprobaciones de TypeScript.

TypeScript es una herramienta muy valiosa en el desarrollo moderno de React. Veamos por qué y cómo podemos configurarla según nuestras necesidades.

#### ¿Qué es TypeScript y por qué lo necesitamos?

TypeScript es un lenguaje de programación que extiende JavaScript agregando definiciones de tipos estáticos. Piense en él como JavaScript con una red de seguridad: nos ayuda a detectar errores antes de que ocurran en producción.

Cuando creamos una aplicación React, o cualquier otra aplicación JavaScript en general, a menudo nos encontramos con problemas como los siguientes:
- Pasar una cadena de texto donde esperábamos un número.
- Llamar a una función que no existe o con los argumentos equivocados.
- Acceder a propiedades en objetos que podrían ser `undefined` o que no existen.
- Olvidar manejar todos los casos posibles en nuestro código.

TypeScript detecta estos problemas en tiempo de compilación, antes de que nuestros usuarios los vean.

TypeScript es especialmente útil para aplicaciones grandes creadas por equipos grandes. El código escrito en TypeScript está mucho mejor documentado que el código escrito en JavaScript estándar. Al mirar las definiciones de tipos, podemos entender cómo se supone que funciona un fragmento de código.

Otra razón es que TypeScript facilita mucho la refactorización porque la mayoría de los problemas se pueden detectar antes de ejecutar la aplicación.

TypeScript también ayuda dentro de nuestro IDE con autocompletado, información sobre el cursor (*hover*) e información de firmas, lo que acelera nuestra productividad.

#### Cómo funciona TypeScript

TypeScript funciona analizando nuestro código y comprendiendo los tipos de datos con los que estamos trabajando. He aquí un ejemplo:

```typescript
// Function expects a number
function double(value: number) {
  return value * 2;
}

// TypeScript is happy - we passed a number
double(21); // Works fine, returns 42

// TypeScript catches the error - we passed a string
double("21"); // TypeScript error: Argument of type 'string' is not assignable to parameter of type 'number'
```

El beneficio clave es que TypeScript detecta estos errores en tiempo de compilación, antes de que nuestros usuarios los experimenten.

#### Nuestra configuración de TypeScript

Estamos usando TypeScript para detectar errores antes de que lleguen a producción, y nuestra configuración está diseñada para ser estricta pero práctica. Veamos cómo lo hemos configurado en nuestro archivo `tsconfig.json`:

```json
{
  "include": [
    "**/*",
    "**/.server/**/*",
    "**/.client/**/*",
    ".react-router/types/**/*"
  ],
  "compilerOptions": {
    "lib": ["DOM", "DOM.Iterable", "ES2022"],
    "types": ["node", "vite/client"],
    "target": "ES2022",
    "module": "ES2022",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "rootDirs": [".", "./.react-router/types"],
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    },
    "esModuleInterop": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "resolveJsonModule": true,
    "skipLibCheck": true,
    "strict": true
  }
}
```

Estas son las partes más importantes de la configuración anterior:
- `"strict": true`: Esto habilita todas las opciones estrictas de verificación de tipos. Puede parecer agresivo, pero detecta muchos errores potenciales a tiempo.
- `"jsx": "react-jsx"`: Esto le dice a TypeScript cómo manejar nuestros componentes React. Ya no necesitamos importar React en cada archivo.
- `"noEmit": true`: Dejamos que Vite se encargue de la compilación real, por lo que TypeScript solo realiza la verificación de tipos.
- `"paths": { "@/*": ["./src/*"] }`: Esto nos permite usar `@/` como un alias para nuestro directorio `src`, de modo que podamos escribir rutas absolutas a nuestros archivos, como `@/components/button` en lugar de `../../../components/button`. ¿Recuerda `tsconfigPaths()`? Permite a Vite resolver las rutas que se definen aquí.

También tenemos un script `typecheck` en nuestro archivo `package.json` que ejecuta tanto la generación de tipos de React Router como la compilación de TypeScript:

```json
"typecheck": "react-router typegen && tsc"
```

Esto garantiza que nuestros tipos estén siempre actualizados con nuestras rutas antes de ejecutar el verificador de tipos.

#### Generación de tipos de React Router

El comando `react-router typegen` permite a React Router generar tipos de TypeScript para nuestras rutas en función de la estructura de archivos y las exportaciones en nuestros archivos de ruta. Esto nos proporciona lo siguiente:
- **Parámetros de ruta con seguridad de tipos**: Obtenemos autocompletado y verificación de tipos para los parámetros de ruta.
- **Loaders y actions con seguridad de tipos**: Nuestras funciones de carga de datos están completamente tipadas.
- **Navegación con seguridad de tipos**: Al navegar entre rutas, obtenemos seguridad de tipos para los parámetros y los parámetros de búsqueda (*search params*).

Estos tipos generados se colocan en el directorio `.react-router/types` (que está incluido en nuestro `tsconfig.json`), y se regeneran cada vez que ejecutamos el comando `typecheck`. Esto significa que nuestros tipos de ruta están siempre sincronizados con nuestros archivos de ruta reales.

#### Ejecución de comprobaciones de TypeScript

Podemos ejecutar la verificación de tipos utilizando nuestros scripts configurados:

```bash
# Run type checking once (includes React Router type generation)
npm run typecheck

# Run type checking in watch mode (reruns on file changes)
npx tsc --watch

# Run type checking for specific files
npx tsc --noEmit src/features/ideas/api/create-idea.ts
```

TypeScript detecta errores de tipo, pero hay otros problemas que pueden ocurrir. Ahí es donde entra el linting.

---

### Sección 4: Visión general de la configuración de Linting

El sistema de tipos de TypeScript es muy potente para detectar errores en tiempo de compilación, pero no impone estándares de codificación ni detecta todos los problemas potenciales. Por ejemplo, TypeScript no se quejará si declaramos variables que nunca usamos, escribimos funciones demasiado complejas o usamos un formato inconsistente. Para mantener una base de código limpia, consistente y de alta calidad en todo nuestro equipo, necesitamos un linter. En esta sección, cubriremos los siguientes temas:

- ¿Qué es el linting y por qué lo necesitamos?
- Visión general de ESLint.
- Nuestra configuración de ESLint.
- Ejecución de comprobaciones de ESLint.

#### ¿Qué es el linting y por qué lo necesitamos?

El **linting** es el proceso de analizar nuestro código fuente para encontrar posibles errores, bugs, errores estilísticos y construcciones sospechosas. Piense en él como una revisión de código automatizada que se ejecuta cada vez que escribimos código.

Cuando trabajamos en equipo, todos tendrán diferentes estilos de codificación y preferencias. Algunos pueden preferir comillas simples y otros comillas dobles. Algunos pueden olvidar manejar casos límite o escribir código que sea difícil de leer.

Un linter nos ayuda mediante:
- **Detección temprana de errores**: Encontrar problemas potenciales antes de que se conviertan en problemas reales.
- **Imposición de un estilo consistente**: Asegurarse de que todo nuestro código tenga el mismo aspecto.
- **Enseñanza de mejores prácticas**: Mostrarnos mejores formas de escribir código.
- **Prevención de errores comunes**: Detectar cosas que podríamos pasar por alto.

#### Visión general de ESLint

ESLint es el linter de JavaScript/TypeScript más popular. Funciona analizando nuestro código y luego ejecutando reglas contra él para encontrar problemas.

Por ejemplo, podríamos escribir lo siguiente:

```javascript
const unusedVariable = "hello";
console.log("This is fine");
```

ESLint puede detectar que `unusedVariable` está declarada pero nunca se usa y advertirnos al respecto.

#### Nuestra configuración de ESLint

Nuestra configuración de ESLint es bastante completa y nos ayuda a mantener la calidad del código en todo el equipo.

Analicemos lo que hemos configurado en `eslint.config.js`:

```javascript
import js from '@eslint/js';
import typescript from '@typescript-eslint/eslint-plugin';
import typescriptParser from '@typescript-eslint/parser';
import { defineConfig } from 'eslint/config';
import prettierConfig from 'eslint-config-prettier';
import checkFile from 'eslint-plugin-check-file';
import importPlugin from 'eslint-plugin-import';
import prettier from 'eslint-plugin-prettier';
import react from 'eslint-plugin-react';
import reactHooks from 'eslint-plugin-react-hooks';
import globals from 'globals';

... the rest of the configuration
```

Estamos utilizando el formato de configuración plana (*flat config*, el nuevo estilo de configuración de ESLint) y tenemos varios plugins clave que vale la pena mencionar:
- `@typescript-eslint`: Reglas de linting específicas de TypeScript.
- `eslint-plugin-react`: Reglas específicas de React.
- `eslint-plugin-react-hooks`: Reglas para hooks de React.
- `eslint-plugin-prettier`: Integra Prettier con ESLint, lo cual cubriremos en un momento.
- `eslint-plugin-import`: Linting de importaciones y exportaciones.
- `eslint-plugin-check-file`: Convenciones de nomenclatura de archivos.

Estas son algunas de las reglas importantes que hemos configurado:

```javascript
rules: {
  'prettier/prettier': 'error',
  'react/react-in-jsx-scope': 'off',
  'react/prop-types': 'off',
  '@typescript-eslint/no-unused-vars': 'warn',
  '@typescript-eslint/no-explicit-any': 'warn',
  'import/order': [
    'error',
    {
      groups: ['builtin', 'external', 'internal', 'parent', 'sibling', 'index'],
      'newlines-between': 'always',
      alphabetize: {
        order: 'asc',
        caseInsensitive: true
      },
    },
  ],
  'import/no-cycle': ['error', { maxDepth: Infinity }],
  'check-file/filename-naming-convention': [
    'error',
    {
      '**/*.{js,jsx,ts,tsx}': 'KEBAB_CASE',
    },
  ],
}
```

Esto es lo que hace cada regla:
- `prettier/prettier`: Trata cualquier problema de formato de Prettier como un error de ESLint, de modo que los problemas de formato aparezcan junto con los problemas de linting en una sola pasada.
- `react/react-in-jsx-scope`: En versiones anteriores de React, teníamos que importar React en la parte superior de cada archivo JSX. El React moderno ya no requiere esto, por lo que desactivamos esta regla.
- `react/prop-types`: En proyectos de JavaScript, se usaba `prop-types` para validar las props de los componentes en tiempo de ejecución. Dado que usamos TypeScript, nuestras props ya están tipadas estáticamente, por lo que esta regla es innecesaria.
- `@typescript-eslint/no-unused-vars`: Nos advierte cuando declaramos variables que nunca se usan, manteniendo el código limpio y evitando confusiones.
- `@typescript-eslint/no-explicit-any`: Nos advierte cuando usamos el tipo `any`. El uso de `any` anula el propósito de la seguridad de tipos de TypeScript, por lo que esto nos obliga a usar tipos adecuados en su lugar.
- `import/order`: Aplica un orden coherente para las importaciones: primero los módulos integrados, luego los paquetes externos, luego las importaciones internas, con cada grupo separado por una línea en blanco y ordenado alfabéticamente. Esto hace que las importaciones sean más fáciles de escanear de un vistazo.
- `import/no-cycle`: Previene dependencias circulares entre archivos. Las importaciones circulares pueden causar problemas difíciles de depurar y generalmente son un signo de un problema arquitectónico.
- `check-file/filename-naming-convention`: Aplica la nomenclatura kebab-case para todos los archivos JavaScript/TypeScript (por ejemplo, `my-component.tsx` en lugar de `MyComponent.tsx`). Esto mantiene consistente la nomenclatura de archivos en todo el proyecto sin tener que pensar en ello cada vez que creamos un archivo nuevo.

También tenemos algunas reglas de importación personalizadas que ayudan a hacer cumplir la estructura de nuestro proyecto; las cubriremos en detalle cuando hablemos de la organización de nuestro proyecto.

Qué reglas estamos utilizando es algo que debe decidir todo el equipo u organización. Una vez decididas, debemos agregarlas al archivo de configuración de ESLint y apegarnos a ellas.

#### Ejecución de ESLint

Podemos ejecutar el linting utilizando nuestros scripts configurados:

```bash
# Run linting on all files
npm run lint

# Run linting and automatically fix what can be fixed
npm run lint:fix

# Run linting on specific files or directories
npx eslint src/features/ideas/
npx eslint src/components/button.tsx
```

ESLint nos mostrará errores y advertencias, y con la bandera `--fix`, puede corregir automáticamente muchos problemas, como el formato, las importaciones no utilizadas y los problemas simples de estilo de código.

---

### Sección 5: Visión general de la configuración de formateo (Formatting)

Ahora que hemos cubierto el linting, veamos el formateo de código. En esta sección, cubriremos los siguientes temas:

- ¿Qué es el formateo de código y por qué lo necesitamos?
- Cómo funciona Prettier.
- Configuración de Prettier.
- Ejecución de comprobaciones de Prettier.

#### ¿Qué es el formateo de código y por qué lo necesitamos?

El **formateo de código** consiste en hacer que nuestro código luzca consistente y legible. Cuando trabajamos en equipo, todos tenemos diferentes preferencias sobre cómo debe verse el código: a algunos les gustan los puntos y comas mientras que a otros no; algunos prefieren comillas simples mientras que otros prefieren comillas dobles.

El problema es que estas diferencias pueden dificultar las revisiones de código y crear diferencias (*diffs*) y conflictos innecesarios. Cuando nos concentramos en la lógica de nuestro código, no queremos distraernos con inconsistencias de formato.

#### Cómo funciona Prettier

Prettier es un formateador de código que formatea automáticamente nuestro código según un conjunto de reglas. Es genial porque no tenemos que debatir si usar punto y coma o no; Prettier lo maneja por nosotros.

Prettier funciona mediante:
- **Análisis de nuestro código**: Comprender la estructura de nuestro JavaScript, TypeScript, CSS, etcétera.
- **Aplicación de reglas de formato**: Hacer que luzca consistente.
- **Salida de código formateado**: Devolvernos código limpio y legible.

La belleza de Prettier es que es coherente en todo el equipo. El código de todos tiene el mismo aspecto, independientemente de sus preferencias personales.

#### Configuración de Prettier

Prettier tiene algunos valores predeterminados con opiniones fijas, pero podemos configurarlo según nuestras necesidades. Podemos encontrar el archivo de configuración en `.prettierrc`, que ya está configurado para nosotros:

```json
{
  "semi": true,
  "trailingComma": "all",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false
}
```

Las configuraciones clave aquí son las siguientes:
- `"trailingComma": "all"`: Esto agrega comas finales en todos los lugares posibles, lo que hace que los diffs de Git sean más limpios cuando agregamos nuevos elementos a arrays u objetos.
- `"singleQuote": true`: Usamos comillas simples para cadenas de texto, lo cual es una preferencia común en la comunidad de React.
- `"printWidth": 80`: Mantenemos las líneas por debajo de 80 caracteres, lo que hace que el código sea más legible en pantallas más pequeñas.

Prettier está integrado con ESLint a través del plugin `eslint-plugin-prettier`, por lo que los problemas de formato se muestran como errores de linting. Esto garantiza que nuestro código esté formateado correctamente y siga nuestras reglas de linting.

Prettier formateará automáticamente nuestro código de acuerdo con nuestra configuración y, dado que está integrado con ESLint, los problemas de formato también aparecerán cuando ejecutemos `npm run lint`.

Con nuestras herramientas de verificación de tipos, linting y formateo configuradas, debemos asegurarnos de que realmente se ejecuten antes de que el código ingrese a nuestro repositorio. Veremos cómo en la siguiente sección.

---

### Sección 6: Visión general de la configuración de comprobaciones previas al commit (Pre-commit checks)

Tener herramientas de análisis de código estático como TypeScript, ESLint y Prettier es genial; las hemos configurado y podemos ejecutar scripts individuales cada vez que hacemos cambios para asegurarnos de que todo esté en el mejor orden.

Sin embargo, existen algunos inconvenientes. Los desarrolladores pueden olvidar ejecutar todas las comprobaciones antes de hacer commit en el repositorio, lo que aún puede llevar código problemático e inconsistente a producción.

Afortunadamente, existe una solución que puede solucionar este problema: cada vez que intentamos hacer commit en el repositorio, queremos ejecutar todas las comprobaciones de forma automatizada. Aquí es donde entran los **pre-commit hooks**.

#### ¿Qué son los pre-commit hooks y por qué los necesitamos?

Los **pre-commit hooks** son scripts que se ejecutan automáticamente antes de que podamos hacer commit de nuestro código en el repositorio. Actúan como una red de seguridad, asegurando que solo código de alta calidad ingrese a nuestra base de código.

Sin pre-commit hooks, podríamos accidentalmente hacer commit de lo siguiente:
- Código que no compila.
- Código que tiene errores de linting.
- Código que no está formateado adecuadamente.
- Código que rompe nuestras pruebas.

Los pre-commit hooks detectan estos problemas antes de que terminen en un pull request o, peor aún, en producción.

#### Cómo funcionan los pre-commit hooks

Los Git hooks son scripts que Git ejecuta en ciertos puntos del flujo de trabajo de Git. El hook de pre-commit se ejecuta justo antes de que se cree un commit y, si sale con un estado distinto de cero, el commit se bloquea.

Consulte el siguiente diagrama para comprender cómo funcionan los pre-commit hooks:

> **Figura 2.1** – *How pre-commit hooks work*

Esto significa que no podemos hacer commit de código defectuoso; primero tenemos que solucionar los problemas. Puede parecer molesto al principio, pero evita que rompamos accidentalmente la compilación o introduzcamos errores o inconsistencias.

#### Nuestro flujo de trabajo de pre-commit

Como podemos ver, cada vez que intentamos hacer commit en el repositorio, el hook de pre-commit de Git se ejecutará y ejecutará los scripts que realizarán la verificación. Si pasan todas las comprobaciones, los cambios se enviarán al repositorio; de lo contrario, tendremos que solucionar los problemas y volver a intentarlo.

Para habilitar este flujo, utilizaremos **husky** y **lint-staged**:
- **husky**: es una herramienta que nos permite ejecutar Git hooks. Queremos ejecutar el pre-commit hook para ejecutar las comprobaciones antes de confirmar nuestros cambios.
- **lint-staged**: es una herramienta que nos permite ejecutar esas comprobaciones solo en los archivos que están en el área de preparación (*staging area*) de Git. Esto mejora la velocidad de comprobación del código, ya que hacerlo en toda la base de código podría ser demasiado lento.

Antes de comenzar, debemos asegurarnos de que el repositorio de Git esté inicializado si aún no lo está. Luego podemos instalar husky y lint-staged con los siguientes comandos:

```bash
npm install --save-dev husky lint-staged
```

Luego, necesitaríamos inicializar husky para habilitar los Git hooks:

```bash
npx husky init
```

Se creará una nueva carpeta llamada `.husky` con un archivo llamado `pre-commit` que contendrá el siguiente contenido:

```bash
npm test
```

Modifiquemos el archivo para ejecutar el script `lint-staged`:

```bash
npm run lint-staged
```

El hook de pre-commit de husky ejecutará `lint-staged`, por lo que debemos definir qué comandos debe ejecutar `lint-staged` dentro del archivo `lint-staged.config.js`:

```javascript
// infra/lint-staged.config.js
export default {
  '*.{js,jsx,ts,tsx}': ['eslint --fix'],
  '*.{json,md,css,scss,html}': ['prettier --write'],
  '*.{ts,tsx}': ['bash -c "npm run typecheck"'],
};
```

Esto significa lo siguiente:
- Los archivos JavaScript/TypeScript se analizan con el linter y se corrigen.
- Otros archivos solo se formatean con Prettier.
- Los archivos TypeScript también se someten a comprobación de tipos.

La belleza de esta configuración es que es rápida (solo comprueba los archivos modificados) y completa (detecta problemas de formato, linting y tipos).

#### Ejecución de comprobaciones de pre-commit

Podemos ejecutar nuestras comprobaciones de pre-commit manualmente:

```bash
# Run all pre-commit checks (linting, formatting, type checking)
npm run pre-commit

# Run only lint-staged (checks only changed files)
npm run lint-staged

# Run individual checks
npm run lint
npm run format
npm run typecheck
```

Estas comprobaciones también se ejecutan automáticamente cuando intentamos hacer commit de código, pero podemos ejecutarlas manualmente para detectar problemas antes de confirmar.

Vale la pena señalar que, dado que ahora estamos en el directorio `chapters/chapter-02`, el pre-commit hook no funcionará si intentamos ejecutarlo desde la configuración actual. La carpeta `.husky` debería estar en la raíz del repositorio para funcionar.

Con nuestras herramientas de desarrollo en su lugar, veamos cómo organizamos nuestros archivos y carpetas de código en nuestro proyecto para que podamos mantener nuestra base de código escalable y mantenible.

---

### Sección 7: Visión general de la estructura del proyecto

La forma en que organizamos nuestros archivos y carpetas tiene un impacto enorme en lo fácil que resulta navegar y mantener nuestra base de código. Exploremos diferentes enfoques y comprendamos por qué elegimos una estructura basada en funcionalidades para nuestra aplicación.

#### ¿Qué es la estructura del proyecto y por qué importa?

Cuando creamos una aplicación React, tenemos que decidir cómo organizar lo siguiente:
- **Componentes**: piezas de UI reutilizables.
- **Páginas**: pantallas completas.
- **Llamadas a la API**: obtención de datos.
- **Gestión de estado**: datos de la aplicación.
- **Utilidades**: funciones auxiliares.
- **Pruebas**: aseguramiento de la calidad.

Una estructura incorrecta puede hacer que nuestra base de código sea difícil de navegar, lo que genera:
- Dificultad para encontrar código relacionado.
- Dependencias poco claras entre diferentes partes.
- Revisiones de código más complejas.
- Desarrollo más lento a medida que el proyecto crece.

#### Diferentes enfoques para la estructura del proyecto

Existen varios enfoques comunes para organizar aplicaciones React, cada uno con sus propias ventajas y desventajas. Los revisaremos a continuación.

##### Estructura por tipo de archivo

Así es como se ve normalmente una estructura basada en tipos de archivo en un proyecto:

```text
src/
├── components/
├── pages/
├── hooks/
├── utils/
└── types/
```

Las siguientes son las ventajas de este enfoque:
- Simple para comenzar.
- Fácil de encontrar todos los componentes en un solo lugar.
- Clara separación por tipo de archivo (componentes, páginas, hooks, utilidades y tipos).

Las siguientes son las desventajas de este enfoque:
- Difícil encontrar código relacionado al trabajar en una funcionalidad.
- Los componentes quedan estrechamente acoplados entre diferentes funciones.
- Difícil de escalar a medida que la aplicación crece, ya que la base de código se vuelve demasiado grande para navegar.
- Las revisiones de código se vuelven más difíciles (es necesario buscar en múltiples carpetas).
- Difícil eliminar una funcionalidad cuando ya no se usa porque está dispersa por todas partes.

##### Estructura basada en funcionalidades (*Feature-based structure*)

Así es como se ve típicamente una estructura basada en funcionalidades en un proyecto:

```text
src/
├── app/
├── components/
├── features/
│   ├── auth/
│   ├── ideas/
│   ├── profile/
│   └── reviews/
└── lib/
```

Las siguientes son las ventajas de este enfoque:
- Fácil de encontrar todo el código relacionado con una funcionalidad.
- Las funcionalidades se pueden desarrollar de forma independiente.
- Los límites claros evitan el acoplamiento estrecho.
- Escala bien a medida que la aplicación crece.
- Los miembros del equipo pueden trabajar en diferentes funciones sin conflictos.

Las siguientes son las desventajas de este enfoque:
- Ligeramente más complejo de configurar inicialmente.
- Necesidad de pensar a dónde pertenece el código compartido.
- Requiere disciplina para mantener los límites, pero esto se resuelve mediante reglas de ESLint.

#### Por qué elegimos la estructura basada en funcionalidades

He aquí por qué esta es la opción correcta para nuestra aplicación:
- **Límites de funcionalidad claros**: Nuestra aplicación tiene funcionalidades distintas, como autenticación, gestión de ideas, perfiles de usuario y reseñas. Cada función tiene sus propios componentes, llamadas a la API y lógica.
- **Flujo de código claro**: El flujo de código es claro y fácil de entender.
- **Colaboración en equipo**: Diferentes desarrolladores pueden trabajar en diferentes funciones (autenticación, ideas y reseñas) sin interferir entre sí.
- **Escalabilidad**: A medida que agregamos nuevas funciones, podemos agregarlas como nuevas carpetas de funcionalidades sin afectar el código existente.
- **Revisiones de código**: Al revisar una funcionalidad, solo necesitamos mirar los archivos en esa carpeta de funcionalidad, lo que hace que las revisiones sean más enfocadas y eficientes.
- **Despliegue**: En el futuro, podríamos potencialmente dividir funcionalidades en repositorios separados o micro-frontends o desplegarlas de forma independiente.
- **Facilidad de eliminación**: Si una funcionalidad ya no se utiliza, se puede eliminar fácilmente sin afectar al resto de la base de código.

La ligera complejidad de establecer límites vale la pena porque rinde frutos a medida que nuestra aplicación crece y nuestro equipo se expande.

Así es como estructuraremos nuestro directorio `src`:

```text
src/
├── app/          # Core application setup and entry points
├── components/   # Reusable UI components (not feature-specific)
├── config/       # Configuration files
├── features/     # Feature-based modules
│   ├── auth/     # Authentication feature
│   ├── ideas/    # Ideas management feature
│   ├── profile/  # User profile feature
│   └── reviews/  # Reviews feature
├── hooks/        # Custom React hooks (shared across features)
├── lib/          # Utility functions and third-party integrations
├── stores/       # Global state management
├── types/        # TypeScript type definitions
```

Cada carpeta de funcionalidad contiene todo lo relacionado con esa característica:

```text
features/ideas/
├── api/          # API calls for this feature
├── components/   # Feature-specific components
├── config/       # Feature configuration (query keys, etc.)
├── hooks/        # Feature-specific hooks
└── locales/      # Internationalization for this feature
```

Esta estructura tiene varios beneficios:
- **Código fácil de encontrar**: Cuando necesitamos trabajar en ideas, sabemos exactamente dónde buscar.
- **Límites claros**: Cada funcionalidad es autónoma con sus propios componentes, llamadas a la API y lógica.
- **Escalable**: Agregar nuevas funciones no afecta a las existentes.
- **Amigable para el equipo**: Diferentes desarrolladores pueden trabajar en diferentes funciones sin conflictos.
- **Modular**: Las funciones se pueden desarrollar, probar y desplegar de forma independiente.

#### Cómo fluye el código

Echemos un vistazo a cómo fluye el código en nuestra aplicación:

> **Figura 2.2** – *Code flow in our code base*

El código fluye de forma clara y unidireccional. A continuación, repasaremos cada nivel:

##### Aplicación (nivel superior / top-level)
El directorio `app` está en la parte superior de la jerarquía de nuestra base de código:
- Puede importar desde cualquier lugar: `features`, `components`, `hooks`, `lib`, `stores` y `types`.
- Ejemplo: Una ruta en `app/routes/dashboard/ideas/ideas.tsx` puede importar desde `features/ideas/components/idea-list.tsx`.
- Aquí es donde se compone la mayor parte del código para formar la aplicación.

##### Funcionalidades (nivel medio / mid-level)
Las características se ubican en el medio de la jerarquía:
- Pueden importar desde utilidades compartidas (`components`, `hooks`, `lib`, `stores` y `types`).
- Pueden importar desde otras funcionalidades solo si está explícitamente permitido.
- No pueden importar desde el directorio `app`.
- Ejemplo: La función `ideas` puede importar desde `features/auth/hooks/use-user` porque `auth` es una dependencia permitida.
- Ejemplo: La función `ideas` no puede importar desde `features/profile` ni de `features/reviews`.

##### Utilidades compartidas (nivel inferior / bottom-level)
Las utilidades compartidas están en la parte inferior de la jerarquía:
- Solo pueden importar unas de otras.
- No pueden importar desde `features` ni desde `app`.
- Ejemplo: Un componente en `components` puede usar un hook de `hooks` o una utilidad de `lib`.
- Ejemplo: Un hook en `hooks` no puede importar desde `features/auth`.

#### Por qué esto es importante

Veamos un ejemplo real. Imagine que estamos mostrando una lista de ideas:

```typescript
// ALLOWED: App imports from feature
// app/routes/dashboard/ideas/ideas.tsx
import { IdeaList } from '@/features/ideas/components/idea-list';

// ALLOWED: Feature imports from auth feature (explicit dependency)
// features/ideas/components/idea-list.tsx
import { useUser } from '@/features/auth/hooks/use-user';

// ALLOWED: Feature imports from shared utilities
// features/ideas/components/idea-list.tsx
import { Button } from '@/components/ui/button';
import { formatDate } from '@/lib/date';

// FORBIDDEN: Feature cannot import from app
// features/ideas/api/get-ideas.ts
import { loader } from '@/app/routes/dashboard/ideas/ideas'; // ESLint error!

// FORBIDDEN: Feature cannot import from non-allowed feature
// features/ideas/components/idea-list.tsx
import { ProfileCard } from '@/features/profile/components/profile-card'; // ESLint error!

// FORBIDDEN: Shared utility cannot import from feature
// components/idea-card.tsx
import { useUser } from '@/features/auth/hooks/use-user'; // ESLint error!
```

Este flujo unidireccional asegura lo siguiente:
- Las utilidades compartidas siguen siendo verdaderamente reutilizables y no tienen dependencias ocultas.
- Las funcionalidades permanecen independientes y pueden desarrollarse y probarse de forma aislada.
- La capa de aplicación orquesta todo sin ser importada por capas inferiores.
- Las dependencias son explícitas y controladas.

#### Imponer la estructura del proyecto con ESLint

Tener tal estándar es genial y el flujo de código es claro, pero ¿cómo lo hacemos cumplir? Si dejamos que nuestros desarrolladores sigan las reglas por su cuenta, tendremos que confiar en que hagan lo correcto. Los humanos cometen errores. No deberían tener que preocuparse por este tipo de cosas mientras crean funciones y resuelven problemas reales. Aquí es donde ESLint entra en escena.

Usaremos `import/no-restricted-paths` de `eslint-plugin-import` para establecer estas restricciones.

Para mantener limpio el archivo `eslint.config.js`, usaremos el archivo `infra/eslint-import-rules.js` para generar las reglas para las restricciones de importación.

Si abrimos el archivo `eslint.config.js`, veremos la siguiente configuración:

```javascript
// eslint.config.js
import { importRules } from './infra/eslint-import-rules.js';

export default [
  // ... other config
  {
    rules: {
      'import/no-restricted-paths': [
        'error',
        {
          zones: importRules, // Our custom rules are applied here
        },
      ],
    },
  },
];
```

Cada entrada en `zones` define una restricción: un destino (`target`, los archivos protegidos) y un origen (`from`, los archivos desde los cuales no tienen permitido importar).

Ahora repasemos cada restricción definida en `infra/eslint-import-rules.js`.

##### Restricción 1: Las utilidades compartidas deben permanecer independientes
Para hacer cumplir esto, definimos la siguiente regla:

```javascript
// infra/eslint-import-rules.js
zones.push({
  target: [
    './src/components/**',
    './src/config/**',
    './src/hooks/**',
    './src/lib/**',
    './src/stores/**',
    './src/types/**',
    './src/utils/**',
  ],
  from: ['./src/features/**', './src/app/**'],
  message: 'Shared utilities should not import from features or app directories.',
});
```

Esta regla garantiza que las carpetas compartidas (`components`, `config`, `hooks`, `lib`, `stores`, `types` y `utils`) no puedan importar desde `features` o `app`. Esto mantiene nuestro código compartido verdaderamente reutilizable. Si una utilidad necesita lógica específica de una funcionalidad, debe aceptar esa lógica como parámetro o trasladarse a la funcionalidad.

##### Restricción 2: Las funcionalidades no pueden importar desde la aplicación
Para mantener este límite, definimos otra regla:

```javascript
zones.push({
  target: `./src/features/**/**`,
  from: `./src/app/**/**`,
  message: `Features should not import from app directory.`,
});
```

Esto mantiene un flujo unidireccional donde las funciones no pueden importar desde `app`. Esto mantiene las características independientes de cómo se utilizan en las rutas, lo que permite reutilizarlas en toda la aplicación.

##### Restricción 3: Las dependencias de las funcionalidades son explícitas y controladas
Esto se configura con la siguiente regla:

```javascript
// infra/eslint-import-rules.js
const features = [
  { name: 'auth', allowedFeatures: [] },
  { name: 'ideas', allowedFeatures: ['auth'] },
  { name: 'profile', allowedFeatures: ['auth'] },
  { name: 'reviews', allowedFeatures: ['auth'] },
];
```

Esto crea una configuración de dependencias donde tenemos lo siguiente:
- `auth` es la base; no puede importar de otras funcionalidades.
- `ideas`, `profile` y `reviews` solo pueden importar de `auth`.
- Ninguna funcionalidad puede importar de funcionalidades en el mismo nivel (por ejemplo, `ideas` no puede importar de `profile`).

Esto evita dependencias circulares y mantiene las funciones independientes. Si necesitamos código compartido entre funciones, lo movemos al directorio `components` o `lib`.

#### Por qué esto es importante

Estas reglas de ESLint previenen problemas comunes en bases de código grandes:
- **Previene dependencias circulares**: Una jerarquía clara hace imposibles las importaciones circulares.
- **Reduce el acoplamiento estrecho**: Las funciones permanecen independientes con interfaces bien definidas.
- **Detiene la desviación arquitectónica**: Las infracciones se detectan de inmediato, evitando atajos.
- **Hace que las dependencias sean explícitas**: No hay dependencias ocultas en las utilidades compartidas.
- **Permite pruebas aisladas**: Cada función se puede probar de forma independiente.
- **Mejora la incorporación (*onboarding*)**: La arquitectura se autodocumenta a través de la configuración de ESLint.

#### ESLint en acción

Cuando violamos estas reglas, ESLint nos da mensajes de error claros:

```typescript
// src/features/profile/components/profile-stats.tsx
import { IdeaCard } from '@/features/ideas/components/idea-card';
// ESLint Error: profile feature should not import from ideas features.
```

La solución depende de nuestro caso de uso:
- **Mover a compartido**: Si varias funciones usan un componente o un hook, o cualquier elemento que deba usarse en varias funciones, muévalo a una de las carpetas compartidas, como `src/components` o `src/lib`. Ejemplo: Un componente `Card` genérico utilizado tanto por `ideas` como por `profile`.
- **Pasar como props**: Si el componente es específico de una función, manténgalo allí y pase los datos a través de props. Ejemplo: Un perfil que muestra el recuento de ideas al recibirlo como prop.
- **Agregar dependencia**: Solo si existe una razón arquitectónica legítima para que una función dependa de otra, actualice `allowedFeatures` en `infra/eslint-import-rules.js`. Ejemplo: `profile` legítimamente necesita usar la verificación de sesión de `auth`.

Estas reglas verifican automáticamente que estemos siguiendo la arquitectura. Cuando intentamos importar desde el lugar equivocado, ESLint nos lo dirá de inmediato. Esto mantiene nuestras funciones independientes y nuestro código fácil de entender.

Ahora que tenemos la estructura de nuestro proyecto y las herramientas de calidad de código en su lugar, queda una pieza final de nuestra configuración: manejar la configuración que cambia entre entornos. Las variables de entorno nos permiten configurar nuestra aplicación sin codificar valores fijos.

---

### Sección 8: Visión general de la configuración de variables de entorno

Nuestra aplicación necesita diferentes configuraciones para desarrollo, pruebas (*staging*) y producción. Las variables de entorno nos permiten gestionar estas configuraciones sin cambiar nuestro código. Veamos cómo configurarlas correctamente con seguridad de tipos y validación.

#### ¿Qué son las variables de entorno y por qué las necesitamos?

Sin variables de entorno, tendríamos que codificar valores de configuración fijos (*hardcoded*) en nuestro código:

```javascript
// Bad: hardcoded values
const API_URL = "https://api.production.com";
const API_KEY = "1234567890";
```

Esto crea varios problemas:
- No podemos usar diferentes APIs para diferentes entornos.
- Confirmaríamos accidentalmente información confidencial en nuestro repositorio.
- Tendríamos que cambiar el código cada vez que queramos cambiar de entorno.

#### Nuestro sistema de variables de entorno

Hemos configurado un sistema robusto de variables de entorno que valida nuestra configuración al inicio. Así es como funciona:

```typescript
// src/config/env.ts
const envMapping = {
  API_URL: 'VITE_API_URL',
} as const;

export const envSchema = z.object({
  API_URL: z.url('API_URL must be a valid URL'),
});

const parseEnv = () => {
  const rawEnv: Record<string, string | undefined> = {};

  for (const [cleanKey, viteKey] of Object.entries(envMapping)) {
    rawEnv[cleanKey] = import.meta.env[viteKey];
  }

  try {
    return envSchema.parse(rawEnv);
  } catch (error) {
    // ... error handling
  }
};

export const env = parseEnv();
```

He aquí por qué lo hemos configurado de esta manera:
- **Nombres de variables limpios**: Usamos `envMapping` para asignar los nombres de las variables de entorno a nombres de variables limpios, como `API_URL`, internamente en lugar de `VITE_API_URL`. Necesitamos hacer esto porque Vite antepone a los nombres de las variables de entorno el prefijo `VITE_`.
- **Seguridad de tipos**: Zod valida que nuestras variables de entorno sean del tipo correcto.
- **Mensajes de error claros**: Si una variable falta o no es válida, obtenemos un mensaje de error útil.

Tenga en cuenta que no solo estamos leyendo variables de entorno; las estamos validando y proporcionando una interfaz limpia y tipada para que la utilice el resto de nuestra aplicación.

Ahora podemos importar y usar variables de entorno de la siguiente manera:

```typescript
import { env } from '@/config/env';

console.log(env.API_URL);
```

Este enfoque evita errores en tiempo de ejecución causados por variables de entorno faltantes o no válidas, y deja claro qué configuración necesita nuestra aplicación para ejecutarse, ya que toda la configuración está centralizada.

#### Configuración de variables de entorno

En nuestro proyecto, proporcionamos un archivo `.env.example` que enumera todas las variables de entorno que necesita nuestra aplicación:

```bash
# .env.example
VITE_API_URL=http://localhost:9999
```

Para configurar nuestro entorno de desarrollo local, copiamos este archivo a `.env`:

```bash
cp .env.example .env
```

Luego actualizamos los valores en `.env` para que coincidan con nuestra configuración local. El archivo `.env` está ignorado por git, por lo que podemos agregar de manera segura nuestros propios valores sin enviarlos al repositorio.

Si intentamos ejecutar la aplicación sin configurar las variables de entorno, obtendremos el siguiente error:

```text
3:10:35 PM [vite] Internal server error: Environment validation failed:
API_URL (VITE_API_URL): API_URL must be a valid URL
Please check your .env file and ensure all required variables are set.
```

Esto es excelente porque evita que despleguemos la aplicación con variables de entorno faltantes. El mensaje de error muestra claramente qué variable falta y cuál es el formato esperado.

Con todas estas herramientas y estructuras en su lugar (nuestro meta-framework, TypeScript, linting, formateo, pre-commit hooks, organización del proyecto y configuración del entorno), tenemos una base sólida para crear aplicaciones React mantenibles.

---

### Sección: Resumen

En este capítulo, establecimos las bases para crear una aplicación React lista para producción.

Comenzamos eligiendo **React Router** como nuestro meta-framework por su flexibilidad para admitir tanto CSR como SSR sin atarnos a un proveedor de alojamiento específico.

También cubrimos **Vite** como nuestra herramienta de compilación y cómo podemos configurarla según nuestras necesidades.

Luego configuramos nuestro flujo de trabajo de desarrollo con **TypeScript** para la seguridad de tipos, **ESLint** para la calidad del código, **Prettier** para un formateo consistente y **pre-commit hooks** para detectar problemas automáticamente antes de que lleguen a nuestro repositorio.

La decisión arquitectónica más importante fue adoptar una **estructura de proyecto basada en funcionalidades**. En lugar de agrupar archivos por tipo (componentes, hooks y utilidades), los organizamos por funcionalidad (autenticación, ideas, perfiles y reseñas). Aplicamos los límites de las características con reglas de ESLint, evitando dependencias circulares y manteniendo nuestra base de código modular a medida que crece.

Finalmente, implementamos la validación de variables de entorno usando **Zod** para garantizar que nuestra configuración sea correcta antes de que la aplicación comience, detectando errores de configuración a tiempo.

Con estas herramientas y patrones en su lugar, tenemos todo lo que necesitamos para crear aplicaciones React escalables y fáciles de mantener.
