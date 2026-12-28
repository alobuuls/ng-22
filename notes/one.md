# Angular — 01. Introducción y configuración del entorno de desarrollo

## 1. Introducción al curso

El objetivo del curso es aprender Angular comprendiendo sus fundamentos, su funcionamiento interno y las herramientas que forman parte de su ecosistema.

El enfoque no consiste únicamente en memorizar comandos o copiar soluciones, sino en desarrollar la capacidad de comprender los problemas y resolverlos utilizando buenas prácticas.

**Idea principal:** aprender a pensar como desarrollador, entender por qué se utiliza cada herramienta y saber cuándo aplicarla.

## 2. Angular CLI (Command Line Interface)

Angular CLI es la interfaz de línea de comandos oficial de Angular.

Permite trabajar con proyectos Angular directamente desde la terminal, evitando tener que realizar manualmente muchas tareas de configuración.

### ¿Para qué sirve?

- Crear proyectos nuevos.
- Generar componentes, servicios, módulos y otras estructuras.
- Ejecutar aplicaciones durante el desarrollo.
- Compilar aplicaciones para producción.
- Administrar configuraciones del proyecto.

**Documentación oficial:** https://angular.dev

### Instalación global

Angular CLI se instala globalmente para poder utilizar sus comandos desde cualquier ubicación de la computadora.

```bash
npm install -g @angular/cli
```

La opción `-g` significa _global_.

### Configuración del gestor de paquetes

Angular CLI permite seleccionar qué gestor de paquetes utilizará al instalar las dependencias de los proyectos.

Por ejemplo, para configurar Bun globalmente:

```bash
ng config -g cli.packageManager bun
```

- `ng config`: modifica la configuración de Angular CLI.
- `-g`: indica que el cambio será global.
- `cli.packageManager`: propiedad que define el gestor de paquetes.
- `bun`: gestor de paquetes seleccionado.

Si se omite `-g`, la configuración se aplica únicamente al proyecto actual.

## 3. Bun: gestor de paquetes

Bun es una herramienta moderna para JavaScript y TypeScript que integra diferentes funcionalidades:

- **Package manager:** instala y administra dependencias.
- **Runtime:** permite ejecutar código JavaScript y TypeScript.
- **Bundler:** agrupa archivos y dependencias.
- **Transpiler:** transforma código para hacerlo compatible con los entornos de ejecución.

En este curso se utiliza principalmente como gestor de paquetes por su velocidad de instalación.

### Bun frente a otros gestores de paquetes

Tradicionalmente se utilizan herramientas como:

- npm
- Yarn
- pnpm

Bun es una alternativa que destaca por la rapidez con la que instala las dependencias.

### Instalar dependencias

```bash
bun install
```

Este comando instala los paquetes definidos en `package.json`.

### Eliminar e instalar nuevamente las dependencias

```bash
rm -rf node_modules
bun install
```

- `rm -rf node_modules`: elimina la carpeta donde se encuentran las dependencias instaladas.
- `bun install`: vuelve a instalar todas las dependencias.

En la demostración del curso, la instalación tardó aproximadamente 500 milisegundos.

### ¿Puedo volver a utilizar npm o Yarn?

Sí. Utilizar Bun no significa que el proyecto quede vinculado permanentemente a esta herramienta.

Se puede cambiar de gestor de paquetes eliminando el archivo `bun.lock` y utilizando el gestor deseado, teniendo en cuenta que cada gestor puede generar su propio archivo de bloqueo de versiones.

## 4. Creación de un proyecto Angular

Angular CLI proporciona el comando `ng new` para crear un proyecto desde cero.

```bash
ng new curso-bigote-angular
```

Durante la creación, Angular CLI puede realizar preguntas para configurar el proyecto.

Entre las opciones mencionadas en el curso:

- **Estilos:** permite seleccionar CSS, SCSS, entre otros.
- **Server-Side Rendering (SSR):** permite habilitar el renderizado del lado del servidor.

### ¿Qué es SCSS?

SCSS es una sintaxis de Sass que amplía las posibilidades de CSS.

Permite utilizar funcionalidades como:

- Variables.
- Anidamiento de selectores.
- Mixins.
- Funciones.
- Organización y reutilización de estilos.

### ¿Qué es Server-Side Rendering (SSR)?

SSR es una técnica en la que el HTML de una aplicación se genera inicialmente en el servidor, en lugar de depender exclusivamente del navegador.

Entre sus beneficios se encuentran:

- Mejorar la carga inicial de la página.
- Facilitar la indexación por motores de búsqueda.
- Mostrar contenido renderizado antes de que se complete la inicialización de JavaScript en el navegador.

Angular permite combinar el renderizado del servidor con la hidratación en el cliente.

**Nota:** el curso menciona una optimización del procesamiento SSR que permite compartir parte del flujo de compilación entre las versiones de servidor y cliente, evitando trabajo duplicado.

## 5. Anatomía de package.json

`package.json` es uno de los archivos fundamentales de un proyecto JavaScript o Angular.

Contiene información sobre el proyecto, sus dependencias y los comandos que se pueden ejecutar.

Entre sus principales propiedades encontramos:

- `name`: nombre del proyecto.
- `version`: versión del proyecto.
- `scripts`: comandos disponibles.
- `dependencies`: dependencias necesarias durante la ejecución.
- `devDependencies`: dependencias utilizadas durante el desarrollo.

### 5.1. dependencies

Contiene los paquetes que la aplicación necesita durante su ejecución.

Por ejemplo, Angular utiliza dependencias como Zone.js para determinadas funcionalidades relacionadas con la detección de cambios.

### 5.2. devDependencies

Contiene herramientas necesarias durante el desarrollo, pero que no forman parte de la ejecución de la aplicación final.

Por ejemplo:

- Herramientas de compilación.
- Herramientas de pruebas.
- Linters.
- Utilidades de desarrollo.

**Diferencia principal:**

| dependencies                                               | devDependencies                                              |
| ---------------------------------------------------------- | ------------------------------------------------------------ |
| Dependencias de ejecución.                                 | Dependencias de desarrollo.                                  |
| Necesarias para ejecutar la aplicación cuando corresponda. | Necesarias para desarrollar, probar o construir el proyecto. |

**Importante:** no significa que todas las `devDependencies` desaparezcan automáticamente de cualquier instalación de producción. Su instalación depende de la configuración del entorno y del gestor de paquetes.

## 6. Transpilación y compilación

Los navegadores no ejecutan directamente TypeScript como lo hacen con JavaScript.

Por eso, Angular utiliza herramientas de compilación para transformar el código fuente y preparar los archivos que necesita la aplicación.

### ¿Qué es la transpilación?

Es el proceso de transformar código escrito en un lenguaje o una versión de lenguaje en otra representación compatible.

Por ejemplo:

```typescript
const greeting: string = 'Hello Angular';
```

Puede transformarse en JavaScript:

```javascript
const greeting = 'Hello Angular';
```

Durante la compilación de Angular también se realizan otros procesos de optimización y generación de archivos.

**Idea clave:** TypeScript es el lenguaje en el que escribimos gran parte del código Angular, mientras que JavaScript es el lenguaje que ejecuta el navegador.

## 7. Scripts y comandos principales

En `package.json` encontramos la propiedad `scripts`, donde se definen comandos para realizar tareas habituales.

Los comandos principales de Angular CLI son:

| Comando       | Función                           |
| ------------- | --------------------------------- |
| `ng serve`    | Inicia el servidor de desarrollo. |
| `ng build`    | Compila la aplicación.            |
| `ng generate` | Genera elementos del proyecto.    |
| `ng g`        | Abreviatura de `ng generate`.     |

### Ejemplos

Iniciar la aplicación:

```bash
ng serve
```

Compilar el proyecto:

```bash
ng build
```

Generar un componente:

```bash
ng generate component components/example
```

También podemos utilizar su forma abreviada:

```bash
ng g component components/example
```

### Scripts habituales en package.json

Un proyecto Angular puede incluir scripts como:

- `start`: inicia la aplicación.
- `build`: construye la aplicación.
- `watch`: recompila cuando detecta cambios.
- `test`: ejecuta las pruebas.

Los comandos concretos dependen de cómo estén definidos en `package.json`.

## 8. Conceptos que debo recordar

| Concepto          | ¿Qué debo recordar?                                                               |
| ----------------- | --------------------------------------------------------------------------------- |
| Angular CLI       | Herramienta oficial para crear, generar, configurar y ejecutar proyectos Angular. |
| Bun               | Herramienta que puede utilizarse como gestor de paquetes, entre otras funciones.  |
| `package.json`    | Archivo que contiene scripts y dependencias del proyecto.                         |
| `dependencies`    | Paquetes necesarios para la ejecución de la aplicación.                           |
| `devDependencies` | Paquetes utilizados durante el desarrollo.                                        |
| SCSS              | Sintaxis de Sass que amplía las funcionalidades de CSS.                           |
| SSR               | Renderizado inicial del HTML en el servidor.                                      |
| Transpilación     | Transformación del código para hacerlo compatible con el entorno de ejecución.    |
| `node_modules`    | Carpeta donde se almacenan las dependencias instaladas.                           |

## 9. Resumen del bloque

En este primer bloque se presenta el entorno de desarrollo que se utilizará durante el curso y las herramientas fundamentales para comenzar a trabajar con Angular.

Se estudia Angular CLI como herramienta principal para crear y administrar proyectos, Bun como alternativa rápida para instalar dependencias y `package.json` como archivo encargado de organizar los paquetes y scripts.

También se introducen conceptos importantes como SCSS, Server-Side Rendering, `dependencies`, `devDependencies` y la transpilación de TypeScript a JavaScript.

**Lo más importante:** antes de comenzar a desarrollar componentes y funcionalidades, debemos comprender cómo se crea, configura, ejecuta y compila un proyecto Angular.
