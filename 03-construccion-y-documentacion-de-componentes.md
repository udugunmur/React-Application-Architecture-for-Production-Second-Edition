# Parte 1: Fundamentos de Arquitectura en React

## Capítulo 3: Construcción y Documentación de Componentes

### Sección: Introducción

En React, todo es un componente. Este paradigma nos permite dividir las interfaces de usuario en partes más pequeñas, lo que facilita el desarrollo de interfaces y aplicaciones más grandes. También se adhiere al principio DRY (*Don't Repeat Yourself* / No te repitas) al permitir la reutilización de componentes, ya que podemos reutilizar los mismos componentes en múltiples lugares.

En este capítulo, aprenderemos cómo construir los componentes fundamentales para el sistema de diseño de nuestra aplicación. Esto hará que la interfaz de usuario de la aplicación sea más consistente y más fácil de entender y mantener. También aprenderemos a documentar estos componentes con **Storybook**, una excelente herramienta que sirve como catálogo para todos nuestros elementos de UI reutilizables.

Cubriremos los siguientes temas:

- Anatomía de un componente.
- Creación de nuestra biblioteca de componentes.
- Documentación de componentes.

Al final de este capítulo, tendremos una sólida comprensión de la arquitectura de componentes y una biblioteca de componentes reutilizables documentada con Storybook que podremos usar en toda nuestra aplicación.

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

Estamos trabajando en el Capítulo 3, así que navegue al directorio `chapter-03`:

```bash
cd React-Application-Architecture-for-Production-Second-Edition/chapter-03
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

Ahora deberíamos tener el código del proyecto listo. Para obtener más información sobre los detalles de configuración, consulte el archivo `README.md`.

---

### Sección 1: Anatomía de un componente

Antes de comenzar a construir nuestra biblioteca de componentes, debemos comprender qué es un componente y cómo funciona. En esta sección, cubriremos lo siguiente:

- ¿Qué es un componente?
- Props del componente.
- Estado del componente.
- Manejadores de eventos (*event handlers*).
- TypeScript y componentes.

Exploremos cada uno de estos conceptos utilizando un ejemplo práctico.

#### ¿Qué es un componente?

Un componente es una pieza de interfaz de usuario reutilizable y autónoma que encapsula su propia estructura, comportamiento y estilo. Los componentes se combinan para formar interfaces de usuario completas.

He aquí un ejemplo sencillo:

```tsx
// src/components/counter.tsx
import { useState } from 'react';

export type CounterProps = {
  initialValue: number;
  label: string;
  onIncrement?: (newValue: number) => void;
  onDecrement?: (newValue: number) => void;
};

export function Counter(props: CounterProps) {
  const [value, setValue] = useState(props.initialValue);

  const handleIncrement = () => {
    const newValue = value + 1;
    setValue(newValue);
    props.onIncrement?.(newValue);
  };

  const handleDecrement = () => {
    const newValue = value - 1;
    setValue(newValue);
    props.onDecrement?.(newValue);
  };

  return (
    <div>
      <label>{props.label}</label>
      <div className="flex items-center gap-2">
        <button onClick={handleDecrement}>-</button>
        <p>{value}</p>
        <button onClick={handleIncrement}>+</button>
      </div>
    </div>
  );
}
```

Este componente demuestra las partes clave de un componente React:
- **La función del componente**: En esencia, un componente es solo una función de JavaScript que devuelve JSX (JavaScript XML), que se parece a HTML pero en realidad es JavaScript. La función describe lo que debe aparecer en pantalla. Por debajo, el compilador de JSX transforma el marcado en llamadas simples a `React.createElement`, por lo que `<button onClick={fn}>Click</button>` se convierte en: `React.createElement('button', { onClick: fn }, 'Click')`.
- **Props (propiedades)**: El parámetro `props` es la forma en que pasamos datos a los componentes. Las props pueden ser cualquier cosa: cadenas, números, funciones, objetos, arrays o incluso otros componentes. Hacen que los componentes sean dinámicos y reutilizables.
- **Tipos de TypeScript**: Observe la definición del tipo `CounterProps`. TypeScript evitará que pasemos una cadena donde necesitamos un número o que olvidemos props obligatorias. También nos brinda un excelente IntelliSense en nuestro IDE.
- **Estado (*State*)**: El hook `useState` permite al componente recordar valores entre renderizados. Cuando llamamos a `setValue`, React vuelve a renderizar el componente con el nuevo valor, actualizando lo que los usuarios ven en pantalla.
- **Manejadores de eventos (*Event handlers*)**: Funciones como `handleIncrement` responden a las interacciones del usuario. Cuando alguien hace clic en el botón de incremento, actualizamos el estado y, opcionalmente, llamamos a una prop de devolución de llamada (*callback prop*).

#### Uso del componente

Una vez que hemos definido un componente, podemos usarlo en cualquier lugar de nuestra aplicación:

```tsx
// src/app/routes/home.tsx
import { Counter } from '@/components/counter';

export default function HomePage() {
  return (
    <div>
      <h1>Home</h1>
      <Counter
        initialValue={0}
        label="Click Counter"
        onIncrement={(newValue) => {
          console.log(`Incremented to ${newValue}`);
        }}
        onDecrement={(newValue) => {
          console.log(`Decremented to ${newValue}`);
        }}
      />
    </div>
  );
}
```

Cuando esto se renderiza, los usuarios verán una etiqueta "Click Counter", el valor del conteo actual y dos botones. Al hacer clic en los botones, se actualiza el número mostrado y se registran mensajes en la consola.

Podríamos usar este mismo componente `Counter` varias veces en una página, cada uno con diferentes props `initialValue` y `label`, y todos funcionarían de forma independiente.

Ahora que entendemos los conceptos básicos de los componentes, creemos una biblioteca de componentes que servirá como base para nuestra aplicación.

---

### Sección 2: Creación de nuestra biblioteca de componentes

Al crear una aplicación de producción, necesitamos un conjunto consistente de componentes de interfaz de usuario: botones, campos de entrada, cuadros de diálogo, formularios y más. Tenemos varias opciones sobre cómo obtener estos componentes. En esta sección, cubriremos lo siguiente:

- ¿Qué es una biblioteca de componentes y por qué la necesitamos?
- Diferentes enfoques para las bibliotecas de componentes.
- ¿Qué es Shadcn UI y por qué lo elegimos?
- Cómo configurar Shadcn UI.

Comencemos por entender qué es una biblioteca de componentes y por qué la necesitamos.

#### ¿Qué es una biblioteca de componentes y por qué la necesitamos?

Sin una biblioteca de componentes, construiríamos cada botón, entrada o modal desde cero cada vez que lo necesitáramos. Esto conduce a lo siguiente:
- **UI inconsistente**: Diferentes botones estilizados de manera diferente en toda la aplicación.
- **Código repetido**: Los mismos componentes construidos varias veces.
- **Mantenimiento más difícil**: Necesidad de actualizar el mismo componente en muchos lugares.
- **Problemas de accesibilidad**: Es fácil pasar por alto la navegación por teclado, los lectores de pantalla y los atributos ARIA.
- **Desarrollo más lento**: Construir todo desde cero lleva tiempo.

Una biblioteca de componentes resuelve estos problemas al proporcionar un conjunto de componentes prediseñados, probados y accesibles que podemos reutilizar en toda nuestra aplicación.

#### Diferentes enfoques para las bibliotecas de componentes

Hay varias formas de obtener una biblioteca de componentes para nuestra aplicación React:

##### Opción 1: Instalar un paquete (Material-UI, Ant Design, Chakra UI, Mantine)
Instalamos una biblioteca mediante npm e importamos los componentes:

```tsx
import Button from '@mui/material/Button';

<Button variant="contained">Click me</Button>
```

**Ventajas**:
- Rápido para comenzar.
- Bien probado y mantenido.
- Buena documentación y comunidad.

**Desventajas**:
- Tamaños de paquete (*bundle sizes*) grandes (enviamos toda la biblioteca incluso si solo usamos unos pocos componentes).
- Personalización limitada (siguiendo el sistema de diseño de la biblioteca).
- Las actualizaciones pueden romper cosas.

En el otro extremo del espectro, tenemos la opción de construir todo nosotros mismos.

##### Opción 2: Construir desde cero
Creamos todos los componentes nosotros mismos a partir de elementos HTML básicos.

**Ventajas**:
- Control total sobre todo.
- Sin dependencias adicionales.
- Exactamente lo que necesitamos.

**Desventajas**:
- Lleva mucho tiempo construirlo.
- Necesidad de manejar la accesibilidad nosotros mismos.
- Necesidad de probar todo.
- Reinventar la rueda.

También hay un término medio que combina los beneficios de ambos enfoques.

##### Opción 3: Shadcn UI (componentes de copiar y pegar)
Shadcn UI adopta un enfoque diferente: no es un paquete npm. En cambio, es una colección de componentes accesibles que copiamos directamente en nuestro proyecto. Los componentes están construidos con Radix UI o Base UI (que son bibliotecas de componentes headless para la accesibilidad y el comportamiento) y estilizados con Tailwind CSS. Usaremos **Base UI** para nuestro proyecto, ya que se mantiene de forma más activa al momento de escribir este libro, lo cual siempre es algo a considerar al elegir una biblioteca de componentes.

**Ventajas**:
- Los componentes viven en nuestra base de código (control total y personalización).
- Sin dependencias de tiempo de ejecución que gestionar.
- Tamaños de paquete más pequeños (solo instalamos y enviamos lo que usamos).
- Construido sobre Base UI para funcionalidad y accesibilidad.
- Fácil de modificar y extender.

**Desventajas**:
- Necesidad de actualizar manualmente los componentes si Shadcn UI lanza mejoras o en caso de actualizaciones posteriores de Base UI o Tailwind.
- Requiere configuración inicial.

Para este proyecto, utilizaremos Shadcn UI. Veamos por qué se ajusta a nuestras necesidades.

#### Por qué elegimos Shadcn UI

Para este proyecto, elegimos Shadcn UI por las siguientes razones:
- **Propiedad (*Ownership*)**: Los componentes pasan a formar parte de nuestra base de código, por lo que podemos personalizarlos como queramos sin preocuparnos por las restricciones de la biblioteca o los cambios importantes de versiones externas.
- **Stack moderno**: Utiliza Tailwind CSS para el estilo, lo que se alinea con las prácticas modernas de desarrollo de React y hace que el estilizado sea intuitivo y rápido.
- **Accesibilidad**: Construido sobre Base UI, que maneja requisitos de accesibilidad complejos (navegación por teclado, gestión del foco, atributos ARIA) que nos llevaría un tiempo considerable implementar correctamente por nuestra cuenta.
- **Tamaño del bundle**: Solo incluimos componentes que realmente usamos, manteniendo nuestra aplicación ligera.
- **Experiencia de desarrollo**: La CLI simplifica la adición de componentes y, como están en nuestra base de código, podemos ver exactamente cómo funcionan.

#### Configuración de Shadcn UI

Los componentes de Shadcn UI se pueden agregar a nuestro proyecto mediante la CLI o manualmente. Veamos ambos enfoques.

##### Uso de la CLI
La CLI de Shadcn configura todos los archivos y ajustes necesarios por nosotros si ejecutamos lo siguiente:

```bash
npx shadcn@latest init --base=base --preset=vega
```

Elegimos **Base UI** como la biblioteca de componentes y **Vega** como el ajuste predeterminado (*preset*). Este comando hará lo siguiente:
- Instalar las dependencias necesarias.
- Crear archivos de configuración.
- Configurar estilos de Tailwind CSS.
- Configurar alias de rutas.

La CLI genera un archivo `components.json` que contiene la configuración para generar componentes:

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "base-vega",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "src/app/app.css",
    "baseColor": "neutral",
    "cssVariables": true,
    "prefix": ""
  },
  "iconLibrary": "lucide",
  "rtl": false,
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "menuColor": "default",
  "menuAccent": "subtle",
  "registries": {}
}
```

Esto es lo que hace esta configuración:
- `style`: El estilo de diseño a utilizar (`base-vega` para usar Base UI como biblioteca de componentes con el preset Vega).
- `tailwind.css`: Dónde encontrar nuestro archivo Tailwind CSS.
- `aliases`: Asignaciones de rutas que coinciden con nuestra configuración de TypeScript, que Shadcn UI necesita conocer porque utilizará estas carpetas para almacenar los componentes y utilidades necesarios.
- `iconLibrary`: Biblioteca de iconos a utilizar (`lucide-react`).

##### Añadir componentes
Ahora podemos agregar componentes utilizando la CLI:

```bash
npx shadcn@latest add button
```

Este comando generará y agregará el componente a nuestra base de código. El componente de botón generado se ve así:

```tsx
// src/components/ui/button.tsx
import { Button as ButtonPrimitive } from '@base-ui/react/button';
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

const buttonVariants = cva(
  "group/button inline-flex shrink-0 items-center justify-center rounded-md border border-transparent bg-clip-padding text-sm font-medium whitespace-nowrap transition-all outline-none select-none focus-visible:border-ring focus-visible:ring-3 focus-visible:ring-ring/50 disabled:pointer-events-none disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-3 aria-invalid:ring-destructive/20 dark:aria-invalid:border-destructive/50 dark:aria-invalid:ring-destructive/40 [&_svg]:pointer-events-none [&_svg]:shrink-0 [&_svg:not([class*='size-'])]:size-4",
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/80',
        outline:
          'border-border bg-background shadow-xs hover:bg-muted hover:text-foreground aria-expanded:bg-muted aria-expanded:text-foreground dark:border-input dark:bg-input/30 dark:hover:bg-input/50',
        secondary:
          'bg-secondary text-secondary-foreground hover:bg-secondary/80 aria-expanded:bg-secondary aria-expanded:text-secondary-foreground',
        ghost:
          'hover:bg-muted hover:text-foreground aria-expanded:bg-muted aria-expanded:text-foreground dark:hover:bg-muted/50',
        destructive:
          'bg-destructive/10 text-destructive hover:bg-destructive/20 focus-visible:border-destructive/40 focus-visible:ring-destructive/20 dark:bg-destructive/20 dark:hover:bg-destructive/30 dark:focus-visible:ring-destructive/40',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      size: {
        default:
          'h-9 gap-1.5 px-2.5 in-data-[slot=button-group]:rounded-md has-data-[icon=inline-end]:pr-2 has-data-[icon=inline-start]:pl-2',
        xs: "h-6 gap-1 rounded-[min(var(--radius-md),8px)] px-2 text-xs in-data-[slot=button-group]:rounded-md has-data-[icon=inline-end]:pr-1.5 has-data-[icon=inline-start]:pl-1.5 [&_svg:not([class*='size-'])]:size-3",
        sm: 'h-8 gap-1 rounded-[min(var(--radius-md),10px)] px-2.5 in-data-[slot=button-group]:rounded-md has-data-[icon=inline-end]:pr-1.5 has-data-[icon=inline-start]:pl-1.5',
        lg: 'h-10 gap-1.5 px-2.5 has-data-[icon=inline-end]:pr-3 has-data-[icon=inline-start]:pl-3',
        icon: 'size-9',
        'icon-xs':
          "size-6 rounded-[min(var(--radius-md),8px)] in-data-[slot=button-group]:rounded-md [&_svg:not([class*='size-'])]:size-3",
        'icon-sm':
          'size-8 rounded-[min(var(--radius-md),10px)] in-data-[slot=button-group]:rounded-md',
        'icon-lg': 'size-10',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'default',
    },
  },
);

function Button({
  className,
  variant = 'default',
  size = 'default',
  ...props
}: ButtonPrimitive.Props & VariantProps<typeof buttonVariants>) {
  return (
    <ButtonPrimitive
      data-slot="button"
      className={cn(buttonVariants({ variant, size, className }))}
      {...props}
    />
  );
}

export { Button, buttonVariants };
```

Estas son las características clave del componente generado:
- **Seguridad de tipos**: Utiliza TypeScript para la validación de props.
- **Variantes**: Múltiples estilos visuales (`default`, `destructive`, `outline`, `secondary`, `ghost`, `link`).
- **Tamaños**: Diferentes tamaños (`default`, `sm`, `lg`, `icon`).
- **Extensible**: Puede anular estilos con la prop `className`.
- **Accesible**: Construido sobre primitivas de Base UI.

Podemos generar varios componentes a la vez pasando varios nombres al comando `add`:

```bash
npx shadcn@latest add button card
```

##### Creación de componentes manualmente
También podemos agregar componentes manualmente visitando el sitio web de Shadcn UI:

> **Figura 3.1** – *Installing Shadcn UI components manually*

El proceso manual implica lo siguiente:
1. Crear el archivo del componente en `src/components/ui/`.
2. Copiar el código del componente desde el sitio web al archivo del componente.
3. Instalar manualmente las dependencias requeridas.

Si bien la CLI es más rápida, el enfoque manual nos brinda más control sobre lo que se agrega a nuestro proyecto.

Ahora que tenemos nuestros componentes, necesitamos una forma de documentarlos y probarlos.

Para obtener las instrucciones de configuración más recientes, consulte siempre la documentación oficial de Shadcn UI en [https://ui.shadcn.com/](https://ui.shadcn.com/).

---

### Sección 3: Documentación de componentes

Nuestro componente `Button` tiene diferentes variantes y tamaños. Necesitamos una forma de documentar y probar estos diferentes estados. En esta sección, exploraremos dos enfoques:
- Crear una ruta dedicada en nuestra aplicación.
- Usar Storybook para la documentación de componentes.

Podemos comenzar con el enfoque más simple.

#### Creación de una ruta de componentes

Una forma sencilla de ver nuestros componentes es crear una ruta dedicada. Podemos crear una ruta de componentes en nuestra aplicación:

```tsx
// src/app/routes/components.tsx
import { Button } from '@/components/ui/button';

export default function Components() {
  return (
    <div className="container mx-auto py-8 space-y-12">
      <div>
        <h1 className="text-3xl font-bold mb-8">Components in Action</h1>
        <section className="space-y-6">
          <h2 className="text-2xl font-semibold">Button Component</h2>
          <div className="space-y-4">
            <h3 className="text-lg font-medium">Variants</h3>
            <div className="flex flex-wrap gap-4">
              <Button variant="default">Default</Button>
              <Button variant="destructive">Destructive</Button>
              <Button variant="outline">Outline</Button>
              <Button variant="secondary">Secondary</Button>
              <Button variant="ghost">Ghost</Button>
              <Button variant="link">Link</Button>
            </div>
          </div>
          <div className="space-y-4">
            <h3 className="text-lg font-medium">Sizes</h3>
            <div className="flex flex-wrap items-center gap-4">
              <Button size="sm">Small</Button>
              <Button size="default">Default</Button>
              <Button size="lg">Large</Button>
              <Button size="icon-sm">⌕</Button>
              <Button size="icon">⌕ </Button>
              <Button size="icon-lg">⌕ </Button>
            </div>
          </div>
        </section>
      </div>
    </div>
  );
}
```

Esto renderiza todas las variantes de botones:

> **Figura 3.2** – *Documenting components on a dedicated application route*

Este enfoque funciona sin mucha configuración adicional, pero tiene varios problemas:
- **Expone componentes en la aplicación**: Nuestras rutas de aplicación deben centrarse en funcionalidades, no en la documentación de componentes.
- **Difícil de mantener**: Agregar cada componente y variante a una ruta se vuelve abrumador.
- **Sin interactividad**: No podemos probar fácilmente diferentes combinaciones de props.
- **Sin aislamiento**: Los componentes no se desarrollan de forma aislada de la aplicación.

Necesitamos una solución mejor. Ahí es donde entra Storybook.

#### ¿Qué es Storybook?

**Storybook** es una herramienta para desarrollar y probar componentes de interfaz de usuario de forma aislada. Sirve como catálogo de los componentes de nuestra aplicación.

Estos son los beneficios de usar Storybook:
- **Aislamiento de componentes**: Desarrolle y pruebe componentes sin ejecutar la aplicación completa.
- **Pruebas visuales**: Vea todas las variantes de un componente en un solo lugar.
- **Entorno interactivo (*Playground*)**: Experimente con diferentes combinaciones de props en tiempo real.
- **Documentación viva**: Las historias se mantienen actualizadas con nuestro código.
- **Colaboración en equipo**: Los diseñadores y gerentes de producto pueden revisar componentes sin configuración técnica.
- **Pruebas de regresión**: Detecte errores visuales comparando capturas de pantalla de historias. Si desea profundizar en las pruebas de regresión con Storybook, consulte sus documentos en [https://storybook.js.org/docs/writing-tests/visual-testing](https://storybook.js.org/docs/writing-tests/visual-testing).

Veamos cómo podemos configurar Storybook para que funcione con nuestro proyecto.

#### Configuración de Storybook

Podemos usar la CLI de Storybook para instalar y configurar todo automáticamente.

Storybook se inicializa en el proyecto con el siguiente comando:

```bash
npm create storybook@latest
```

Este comando hará lo siguiente:
- Instalar Storybook y sus dependencias.
- Crear un directorio `.storybook` con archivos de configuración.
- Agregar scripts de Storybook a nuestro `package.json`.
- Detectar la configuración de nuestro proyecto (React, Vite, TypeScript) y configurarlo en consecuencia.

Hay algunas cosas que debemos configurar para que Storybook funcione con nuestro proyecto.

#### Configuración de Vite para Storybook

Dado que estamos usando React Router con Vite, debemos hacer un pequeño ajuste en nuestra configuración de Vite. El plugin de React Router solo debe ejecutarse cuando estemos compilando nuestra aplicación, no cuando estemos ejecutando Storybook.

Necesitamos actualizar nuestro `vite.config.ts`:

```typescript
// vite.config.ts
import { reactRouter } from "@react-router/dev/vite";
import tailwindcss from "@tailwindcss/vite";
import { defineConfig } from "vite";
import tsconfigPaths from "vite-tsconfig-paths";

const isStorybook = process.env.STORYBOOK === 'true';

export default defineConfig({
  plugins: [tailwindcss(), !isStorybook && reactRouter(), tsconfigPaths()],
});
```

Esto es lo que cambiamos:
- `const isStorybook = process.env.STORYBOOK === 'true';`: Detecta si estamos ejecutando Storybook.
- `!isStorybook && reactRouter()`: Solo carga el plugin de React Router cuando no estamos ejecutando Storybook. No lo necesitamos en Storybook; por eso lo estamos deshabilitando.

Esto evita conflictos entre React Router y Storybook en la configuración de Vite.

#### Configuración de la vista previa de Storybook

El archivo `.storybook/preview.ts` controla cómo se muestran nuestras historias. Necesitamos importar los estilos de nuestra aplicación para que nuestros componentes se vean igual en Storybook que en nuestra aplicación:

```typescript
// .storybook/preview.ts
import type { Preview } from '@storybook/react-vite'
import '../src/app/app.css';

const preview: Preview = {
  parameters: {
    controls: {
      matchers: {
        color: /(background|color)$/i,
        date: /Date$/i,
      },
    },
  },
};

export default preview;
```

Esto es lo que hace esta configuración:
- `import '../src/app/app.css'`: Importa nuestros estilos de Tailwind CSS para que los componentes se rendericen con el estilo adecuado.
- `parameters.controls.matchers`: Le dice a Storybook que proporcione selectores de color para props de color y selectores de fecha para props de fecha.

#### Ejecución de Storybook

La CLI agregó dos nuevos scripts a nuestro `package.json`:

```json
{
  "scripts": {
    "storybook": "STORYBOOK=true storybook dev -p 6006",
    "build-storybook": "STORYBOOK=true storybook build"
  }
}
```

Ahora podemos ejecutar Storybook con lo siguiente:

```bash
# Start Storybook development server
npm run storybook

# Build static Storybook for deployment
npm run build-storybook
```

El comando `storybook` inicia un servidor de desarrollo en el puerto 6006. Cuando abrimos [http://localhost:6006](http://localhost:6006/) en nuestro navegador, veremos la interfaz de Storybook con todos nuestros componentes documentados.

#### Documentación de componentes con Storybook

Ahora que tenemos Storybook configurado, creemos nuestra primera historia. Las historias son ejemplos de cómo se puede usar un componente con diferentes props.

##### Creación de un archivo de historia
Los archivos de historias utilizan la convención de nomenclatura `NombreComponente.stories.tsx`. Usaremos **Component Story Format versión 3 (CSF3)**, que es la forma moderna de escribir historias de Storybook. Creemos una historia para nuestro componente `Button`:

```tsx
// src/components/ui/button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react-vite';
import { Button } from './button';

const meta = {
  title: 'UI/Button',
  component: Button,
  parameters: {
    layout: 'centered',
  },
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: 'select',
      options: [
        'default',
        'destructive',
        'outline',
        'secondary',
        'ghost',
        'link',
      ],
    },
    size: {
      control: 'select',
      options: ['default', 'sm', 'lg', 'icon'],
    },
    disabled: {
      control: 'boolean',
    },
  },
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Default: Story = {
  args: {
    children: 'Button',
    variant: 'default',
  },
};

export const Destructive: Story = {
  args: {
    children: 'Delete',
    variant: 'destructive',
  },
};

// ... more stories ...
```

Analicemos qué hace cada parte:

###### Configuración de Meta
El objeto `meta` define la configuración para todas las historias de este componente:
- `title: 'UI/Button'`: Organiza la historia en la barra lateral de Storybook en UI > Button.
- `component: Button`: Le dice a Storybook para qué componente son estas historias.
- `parameters: { layout: 'centered' }`: Centra el componente en el lienzo (*canvas*).
- `tags: ['autodocs']`: Genera automáticamente documentación a partir de las props y las historias del componente.
- `argTypes`: Define controles interactivos para las props del componente en el panel de controles de Storybook.

###### Configuración de ArgTypes
La sección `argTypes` crea controles interactivos en Storybook:
- `variant`: Crea un menú desplegable con todas las opciones de variantes.
- `size`: Crea un menú desplegable con todas las opciones de tamaño.
- `asChild` y `disabled`: Crean interruptores para props booleanas.

###### Historias individuales
Cada historia exportada representa un estado o variación diferente del componente:
- `Default`: Muestra el botón predeterminado.
- `Destructive`: Muestra la variante destructiva (para acciones de eliminación).
- `Outline`, `Secondary`, `Ghost`, `Link`: Muestran diferentes estilos visuales.
- `Small` y `Large`: Muestra diferentes tamaños.
- `Disabled`: Muestra el estado deshabilitado.

Cada historia tiene un objeto `args` que define las props pasadas al componente. Estas se pueden modificar en el panel de controles de Storybook para ver cómo responde el componente a diferentes entradas.

#### Visualización de historias en Storybook

Cuando ejecutamos `npm run storybook` y abrimos [http://localhost:6006](http://localhost:6006/), veremos la interfaz de Storybook:

> **Figura 3.3** – *Viewing documented components in Storybook*

La interfaz de Storybook tiene varias áreas clave:
- **Barra lateral (izquierda)**: Enumera todos nuestros componentes y sus historias.
- **Lienzo / Canvas (centro)**: Muestra el componente renderizado.
- **Panel de controles (abajo)**: Controles interactivos para modificar las props del componente.
- **Pestaña Docs**: Documentación generada automáticamente que muestra todas las variantes y descripciones de las props.

Podemos hacer lo siguiente:
- Hacer clic en diferentes historias para ver diferentes estados.
- Utilizar el panel de controles para cambiar las props de forma interactiva.
- Cambiar a la pestaña Docs para ver todas las variantes a la vez.
- Copiar ejemplos de código sobre cómo usar el componente.

Con nuestra biblioteca de componentes y nuestro sistema de documentación en su lugar, podemos crear la interfaz de usuario de nuestra aplicación con confianza.

---

### Sección: Resumen

En este capítulo, construimos las bases para la interfaz de usuario de nuestra aplicación.

Comenzamos por comprender qué son los componentes: piezas autónomas de interfaz de usuario que usan props para la entrada, estado para administrar valores, manejadores de eventos para interacciones y TypeScript para la seguridad de tipos.

A continuación, evaluamos diferentes enfoques para las bibliotecas de componentes. Elegimos **Shadcn UI** porque nos brinda control total al copiar componentes directamente en nuestra base de código, al tiempo que nos beneficiamos de **Base UI** para la accesibilidad y **Tailwind CSS** para el estilo. Podemos usar la CLI de shadcn para agregar componentes o podemos copiar el código manualmente.

Finalmente, configuramos **Storybook** para la documentación de componentes. Configuramos Storybook para que funcione con React Router y Vite, creamos archivos de historias que muestran diferentes estados de los componentes y aprendimos cómo Storybook proporciona un entorno aislado para desarrollar y probar componentes. Esto nos brinda un catálogo vivo al que pueden hacer referencia diseñadores, desarrolladores y partes interesadas.

Con nuestra biblioteca de componentes y nuestro sistema de documentación listos, estamos preparados para comenzar a crear las funcionalidades de nuestra aplicación.
