# Angular — 02. Detección de cambios, configuración avanzada y fundamentos internos

## 1. Detección de cambios en Angular (Change Detection)

La detección de cambios (_Change Detection_) es el mecanismo que utiliza Angular para identificar cuándo debe actualizar la vista de un componente según los cambios que ocurren en los datos de la aplicación.

Por ejemplo, si cambia el valor de una variable que se muestra en el HTML, Angular necesita detectar ese cambio y actualizar la vista.

Angular ha evolucionado en la manera de realizar este proceso:

1. Detección tradicional mediante `zone.js`.
2. Optimización mediante `ChangeDetectionStrategy.OnPush`.
3. Detección reactiva mediante Signals.
4. Arquitectura Zoneless (sin depender de `zone.js`).

### 1.1. zone.js: detección de cambios tradicional

`zone.js` es una biblioteca que permite a Angular interceptar determinadas operaciones asíncronas de JavaScript, como:

- `setTimeout()`.
- `setInterval()`.
- Eventos del navegador.
- Promesas.
- Algunas operaciones asíncronas del navegador.

Cuando termina una operación que puede afectar a la aplicación, Angular recibe una notificación y puede ejecutar la detección de cambios.

Tradicionalmente, Angular utiliza esta información para comprobar qué componentes necesitan actualizarse.

**Importante:** `zone.js` no recorre directamente todo el DOM. Angular realiza la detección sobre su propio árbol de vistas y componentes.

Una de las desventajas del modelo tradicional es que puede realizar comprobaciones innecesarias, incluso cuando determinados componentes no necesitan actualizarse.

### 1.2. ChangeDetectionStrategy.OnPush

`OnPush` es una estrategia de detección de cambios que permite optimizar cuándo Angular comprueba un componente.

En lugar de comprobarlo indiscriminadamente durante cada ciclo de detección, Angular limita las situaciones que hacen que el componente deba revisarse.

Se puede configurar en un componente:

```typescript
@Component({
  selector: 'app-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class ExampleComponent {}
```

**¿Cuándo puede comprobarse un componente con OnPush?**

- Cuando cambia la referencia de uno de sus inputs.
- Cuando ocurre un evento dentro de su vista, como un clic.
- Cuando una señal utilizada en su plantilla cambia.
- Cuando se marca explícitamente para comprobación mediante mecanismos como `markForCheck()`.
- Cuando un mecanismo integrado, como `AsyncPipe`, notifica una nueva emisión.

**Importante:** no cualquier operación asíncrona provoca automáticamente la comprobación de un componente `OnPush`. Depende de cómo se notifique el cambio a Angular.

### ¿Por qué utilizar OnPush?

- Reduce comprobaciones innecesarias.
- Facilita la optimización de aplicaciones grandes.
- Favorece el uso de datos inmutables y referencias controladas.
- Funciona muy bien junto con Signals.

### 1.3. Signals (Señales)

Signals es el sistema de reactividad de Angular.

Una Signal representa un valor que puede cambiar y que permite a Angular conocer qué partes de la aplicación dependen de él.

Podemos imaginarla como un canal de comunicación: los componentes que utilizan una señal quedan registrados como consumidores de ese dato.

Cuando cambia su valor, Angular puede identificar qué consumidores necesitan actualizarse.

**Ventajas:**

- Permite una reactividad más precisa.
- Facilita el seguimiento de dependencias.
- Reduce comprobaciones innecesarias.
- Se integra con componentes `OnPush`.
- Es una de las bases del modelo de detección de cambios moderno de Angular.

Ejemplo básico:

```typescript
import { signal } from '@angular/core';

export class CounterComponent {
  counter = signal(0);

  increment(): void {
    this.counter.update((value) => value + 1);
  }
}
```

En la plantilla:

```html
<p>Contador: {{ counter() }}</p>

<button (click)="increment()">Incrementar</button>
```

Para leer el valor de una Signal se utilizan paréntesis: `counter()`.

Para actualizarla podemos utilizar métodos como:

- `set()`: establece un nuevo valor.
- `update()`: calcula un nuevo valor a partir del anterior.

### 1.4. Zoneless (sin zone.js)

Zoneless es el modelo de Angular que permite trabajar sin depender de `zone.js` para detectar los cambios.

En este modelo, Angular utiliza notificaciones explícitas para saber cuándo debe actualizar las vistas.

Entre los mecanismos que pueden notificar cambios encontramos:

- Signals.
- Eventos de la plantilla.
- `ChangeDetectorRef`.
- `AsyncPipe`.
- Otros mecanismos de notificación reconocidos por Angular.

**Ventajas:**

- Evita la dependencia de `zone.js`.
- Reduce trabajo innecesario relacionado con la detección de cambios.
- Permite un modelo de reactividad más explícito.
- Puede mejorar el rendimiento y reducir el tamaño de la aplicación.

**Idea clave:** Signals y Zoneless están relacionados, pero no son lo mismo. Signals es un sistema de reactividad; Zoneless es una modalidad de funcionamiento de Angular que prescinde de `zone.js`.

---

## 2. Configuración avanzada del proyecto

Angular utiliza diferentes archivos para organizar la configuración de la aplicación.

En este bloque se estudian principalmente:

- `app.config.ts`
- `angular.json`
- `tsconfig.json`
- `server.ts`

Cada uno tiene una responsabilidad diferente.

### 2.1. app.config.ts

Es el archivo donde se configura parte del funcionamiento general de la aplicación mediante providers.

Por ejemplo, aquí podemos configurar el mecanismo de detección de cambios.

**Configuración tradicional con zone.js:**

```typescript
provideZoneChangeDetection({
  eventCoalescing: true,
});
```

Esta configuración mantiene la detección basada en Zone.js y activa la agrupación de determinados eventos.

**Configuración Zoneless:**

En versiones anteriores de Angular, se podía habilitar mediante:

```typescript
provideExperimentalZonelessChangeDetection();
```

Este provider pertenecía a la API experimental de versiones anteriores.

En versiones modernas de Angular se utiliza:

```typescript
provideZonelessChangeDetection();
```

La disponibilidad y el nombre del provider dependen de la versión de Angular.

### ¿Qué es eventCoalescing?

La coalescencia de eventos permite agrupar determinadas notificaciones de eventos para reducir la cantidad de ciclos de detección de cambios.

Por ejemplo, cuando un evento se propaga por diferentes elementos de una misma jerarquía, Angular puede agrupar las notificaciones relacionadas y evitar comprobaciones redundantes.

Se configura así:

```typescript
provideZoneChangeDetection({
  eventCoalescing: true,
});
```

**Importante:** `eventCoalescing` no impide que se ejecuten los eventos de los elementos anidados ni evita la propagación del evento DOM. Su función es optimizar la detección de cambios.

### 2.2. angular.json

`angular.json` es el archivo principal de configuración del proyecto Angular CLI.

Aquí se definen aspectos como:

- Configuración de compilación.
- Configuración del servidor de desarrollo.
- Estilos globales.
- Assets.
- Opciones de los proyectos.
- Schematics.
- Configuraciones de producción y desarrollo.

### ¿Qué son los Schematics?

Los Schematics son esquemas que indican a Angular CLI cómo generar automáticamente archivos y estructuras de código.

Podemos utilizarlos para establecer configuraciones predeterminadas al generar nuevos componentes, servicios y otros elementos.

Por ejemplo, podemos indicar que todos los componentes nuevos utilicen `OnPush` por defecto.

Configuración conceptual en `angular.json`:

```json
{
  "schematics": {
    "@schematics/angular:component": {
      "changeDetection": "OnPush",
      "style": "scss"
    }
  }
}
```

Con esta configuración, cuando ejecutemos:

```bash
ng generate component example
```

Angular CLI generará el componente utilizando `OnPush` y SCSS.

**Ventaja:** no necesitamos recordar configurar manualmente la estrategia de detección de cambios en cada componente nuevo.

### ¿Qué es architect?

Dentro de `angular.json` encontramos la propiedad `architect`, donde se configuran las tareas que Angular CLI puede ejecutar.

Por ejemplo:

- `build`: configuración de compilación.
- `serve`: configuración del servidor de desarrollo.
- `test`: configuración de pruebas.

### 2.3. tsconfig.json

`tsconfig.json` es el archivo de configuración del compilador de TypeScript.

Permite definir cómo se debe analizar y transformar el código TypeScript.

Entre sus configuraciones encontramos:

- Versión de JavaScript de salida.
- Resolución de módulos.
- Verificación estricta de tipos.
- Decoradores.
- Archivos incluidos y excluidos.
- Opciones de compilación.

También permite habilitar comprobaciones que ayudan a detectar errores antes de ejecutar la aplicación.

**Idea clave:** mientras `angular.json` configura el proyecto para Angular CLI, `tsconfig.json` configura el comportamiento del compilador de TypeScript.

### 2.4. server.ts y SSR

Cuando habilitamos Server-Side Rendering (SSR), Angular puede generar HTML desde el servidor antes de enviarlo al navegador.

En los proyectos que utilizan el servidor integrado basado en Express, `server.ts` contiene parte de la configuración necesaria para atender las solicitudes.

De manera simplificada, el proceso funciona así:

1. El navegador solicita una URL.
2. El servidor recibe la solicitud.
3. Angular determina qué contenido corresponde a esa ruta.
4. Se renderiza el HTML en el servidor.
5. El servidor envía el HTML al navegador.
6. Angular se inicializa en el cliente y puede hidratar el contenido existente.

**Recomendación:** no modificar `server.ts` sin comprender primero qué responsabilidad tiene cada parte. La configuración generada por Angular suele ser suficiente para comenzar.

---

## 3. Eliminación de código no utilizado (Tree Shaking)

Durante la compilación de producción, Angular utiliza herramientas de optimización para reducir el código final.

Una de estas técnicas es el **Tree Shaking**.

Consiste en identificar código que no se utiliza y eliminarlo del resultado final cuando es posible demostrar que no es necesario.

Por ejemplo, imaginemos que tenemos un archivo:

```typescript
// pepito.ts

export class Pepito {
  sayHello(): void {
    console.log('Hola');
  }
}
```

Si esta clase no se importa ni se utiliza en ninguna parte de la aplicación, el proceso de optimización puede eliminarla del bundle final.

**Beneficios:**

- Reduce el tamaño de los archivos.
- Evita incluir código innecesario.
- Mejora los tiempos de descarga.
- Optimiza la aplicación para producción.

**Importante:** no todo código que aparentemente no se utiliza puede eliminarse automáticamente. Depende de cómo esté estructurado el código y de si existen efectos secundarios.

---

## 4. Decoradores en TypeScript

Los decoradores son una característica de TypeScript que permite añadir metadatos o modificar el comportamiento de determinadas declaraciones.

Se identifican porque comienzan con el símbolo `@`.

Ejemplos en Angular:

- `@Component`
- `@Injectable`
- `@Input`
- `@Output`
- `@Pipe`
- `@Directive`

### ¿Qué es un decorador?

Es una función especial que se aplica a una clase, método, propiedad o accessor, según el tipo de decorador utilizado.

Su finalidad es proporcionar información adicional o modificar determinados aspectos de la declaración decorada.

Por ejemplo:

```typescript
@Component({
  selector: 'app-example',
  template: '<h1>Hola Angular</h1>',
})
export class ExampleComponent {}
```

El decorador `@Component` proporciona a Angular los metadatos necesarios para reconocer esa clase como un componente.

Sin él, la clase sería simplemente una clase normal de TypeScript.

### 4.1. ¿Cómo funciona @Component por detrás?

Para comprenderlo mejor, podemos crear un decorador simplificado utilizando TypeScript.

Primero creamos una clase normal:

```typescript
class MyComponent {
  title = 'Soy un componente';
}
```

Esta clase no tiene ninguna característica especial de Angular.

Ahora imaginemos que creamos nuestra propia función `Component`:

```typescript
function Component(config: { selector: string; template: string }) {
  return function (target: any) {
    target.prototype.selector = config.selector;
    target.prototype.template = config.template;
  };
}
```

Después aplicamos el decorador:

```typescript
@Component({
  selector: 'app-example',
  template: '<h1>Hola mundo</h1>',
})
class MyComponent {
  title = 'Soy un componente';
}
```

### Explicación paso a paso

**1. `function Component(config)`**

Recibe un objeto con la configuración del componente.

En este ejemplo:

- `selector`: nombre con el que se identificaría el componente.
- `template`: contenido HTML del componente.

**2. `return function(target)`**

Devuelve una función decoradora que recibe la clase sobre la que se aplica el decorador.

En este caso, recibe `MyComponent`.

**3. `target.prototype`**

Permite acceder al prototipo de la clase.

El prototipo es el objeto del que heredan las instancias de esa clase.

**4. Asignación de propiedades**

```typescript
target.prototype.selector = config.selector;
target.prototype.template = config.template;
```

Se agregan las propiedades `selector` y `template` al prototipo.

**5. Aplicación de @Component**

```typescript
@Component({...})
class MyComponent {}
```

El decorador se ejecuta sobre la clase y agrega la información indicada.

**Importante:** este ejemplo es didáctico. El decorador real de Angular realiza un proceso mucho más complejo: registra metadatos que Angular utiliza para compilar y gestionar el componente. No se limita a agregar propiedades al prototipo.

---

## 5. Decoradores sobre getters y setters (Accessors)

En TypeScript podemos utilizar decoradores sobre determinados elementos de una clase, incluidos los accessors.

Los accessors son métodos especiales que permiten controlar cómo se obtiene o modifica el valor de una propiedad.

Se identifican mediante:

- `get`: permite obtener un valor.
- `set`: permite asignar un valor.

### Ejemplo de getter y setter

```typescript
class Person {
  private _name = '';

  get name(): string {
    return this._name;
  }

  set name(value: string) {
    this._name = value;
  }
}
```

Podemos utilizarlos como si fueran propiedades normales:

```typescript
const person = new Person();

person.name = 'alondra';

console.log(person.name);
```

### Decorador @mayus

En el curso se muestra un ejemplo didáctico de un decorador llamado `@mayus`, cuya finalidad es transformar el valor de una propiedad a mayúsculas.

La idea es que cuando se asigna un nombre, automáticamente se convierta a mayúsculas.

```typescript
function mayus(target: any, context: ClassAccessorDecoratorContext) {
  return {
    get(this: any) {
      return target.get.call(this);
    },

    set(this: any, value: string) {
      target.set.call(this, value.toUpperCase());
    },
  };
}
```

Este ejemplo representa el concepto de los decoradores de accessors de TypeScript, utilizando el modelo moderno de decoradores.

**Idea clave:** los decoradores permiten intervenir en el comportamiento de determinados elementos de una clase sin tener que modificar directamente toda su implementación.

---

## 6. Interfaces y ciclo de vida de los componentes

En Angular, los componentes tienen diferentes momentos durante su existencia. A estos momentos se les conoce como ciclo de vida (_Lifecycle_).

Angular proporciona hooks o métodos que permiten ejecutar código cuando ocurren determinados eventos.

Uno de los más conocidos es `ngOnInit()`.

### 6.1. ¿Qué es OnInit?

`OnInit` es una interfaz de Angular que define el contrato del método `ngOnInit()`.

Se utiliza para ejecutar lógica de inicialización cuando Angular termina de inicializar las propiedades de entrada del componente.

Ejemplo:

```typescript
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-example',
  template: '<p>Hola Angular</p>',
})
export class ExampleComponent implements OnInit {
  ngOnInit(): void {
    console.log('El componente se ha inicializado');
  }
}
```

### ¿Qué significa implements OnInit?

`implements` es una palabra reservada de TypeScript que permite indicar que una clase cumple con el contrato definido por una interfaz.

En este caso:

```typescript
export class ExampleComponent implements OnInit
```

Significa que la clase se compromete a implementar el método requerido por `OnInit`.

### ¿Es obligatorio utilizar implements OnInit?

No.

Angular puede ejecutar `ngOnInit()` aunque no escribamos `implements OnInit`.

Sin embargo, se recomienda implementar la interfaz porque TypeScript puede comprobar que el método esté correctamente declarado.

Por ejemplo, si escribimos incorrectamente:

```typescript
ngOnit(): void {
  console.log('Hola');
}
```

Sin `implements OnInit`, TypeScript no necesariamente detectará que queríamos implementar el hook `ngOnInit`.

Con `implements OnInit`, el compilador puede avisarnos de que falta la implementación correcta.

**Importante:** un componente Angular no necesita heredar de otra clase mediante `extends` para funcionar. Puede ser una clase normal que utiliza el decorador `@Component` y las interfaces que necesite.

---

## 7. Configuración práctica: OnPush y Zoneless

A partir de los conceptos estudiados, podemos establecer algunas configuraciones para trabajar con una detección de cambios más moderna.

### Paso 1. Configurar la detección de cambios

Abrir:

```text
src/app/app.config.ts
```

En versiones antiguas del curso, se muestra la configuración tradicional:

```typescript
provideZoneChangeDetection({
  eventCoalescing: true,
});
```

Para habilitar Zoneless, en versiones modernas se utiliza:

```typescript
provideZonelessChangeDetection();
```

En versiones anteriores puede aparecer el provider experimental:

```typescript
provideExperimentalZonelessChangeDetection();
```

Hay que comprobar siempre la API correspondiente a la versión de Angular instalada.

### Paso 2. Configurar OnPush por defecto

Abrir:

```text
angular.json
```

Buscar la sección `schematics` y configurar:

```json
{
  "schematics": {
    "@schematics/angular:component": {
      "changeDetection": "OnPush",
      "style": "scss"
    }
  }
}
```

De esta manera, los nuevos componentes generados por Angular CLI utilizarán `OnPush` por defecto.

### Paso 3. Mantener la configuración SSR

Evitar modificar `server.ts` si no existe una necesidad concreta.

La configuración inicial generada por Angular suele ser suficiente para comenzar a trabajar con SSR.

---

## 8. Archivos de configuración: diferencias

Es importante no confundir la responsabilidad de cada archivo.

| Archivo         | Responsabilidad                                                    |
| --------------- | ------------------------------------------------------------------ |
| `app.config.ts` | Configuración de providers y servicios generales de la aplicación. |
| `angular.json`  | Configuración del proyecto y de Angular CLI.                       |
| `tsconfig.json` | Configuración del compilador TypeScript.                           |
| `server.ts`     | Configuración del servidor utilizado para SSR.                     |
| `package.json`  | Dependencias, información y scripts del proyecto.                  |

---

## 9. Errores comunes y buenas prácticas

### Errores de concepto

- Pensar que `zone.js` recorre directamente todo el DOM. En realidad, notifica a Angular sobre determinadas operaciones asíncronas y Angular comprueba su árbol de vistas.
- Pensar que `OnPush` impide que un componente se actualice. Su función es controlar cuándo se comprueba.
- Confundir Signals con Zoneless. Son conceptos relacionados, pero diferentes.
- Pensar que todos los componentes necesitan heredar de una clase base. No es necesario.
- Pensar que `implements OnInit` es obligatorio para ejecutar `ngOnInit()`. No lo es.

### Buenas prácticas

- Utilizar `OnPush` para controlar y optimizar la detección de cambios.
- Aprender Signals y comprender su modelo de reactividad.
- Implementar las interfaces de ciclo de vida como `OnInit` para obtener comprobaciones de TypeScript.
- Configurar los Schematics para mantener criterios consistentes al generar componentes.
- Comprender los archivos de configuración antes de modificarlos.
- No alterar la configuración SSR sin conocer sus consecuencias.

---

## 10. Conceptos que debo recordar

| Concepto         | Idea principal                                                                   |
| ---------------- | -------------------------------------------------------------------------------- |
| Change Detection | Mecanismo que actualiza las vistas cuando cambian los datos.                     |
| zone.js          | Detecta determinadas operaciones asíncronas y notifica a Angular.                |
| OnPush           | Estrategia que limita cuándo se comprueba un componente.                         |
| Signals          | Sistema reactivo que permite rastrear dependencias entre valores y consumidores. |
| Zoneless         | Modelo de Angular que funciona sin depender de zone.js.                          |
| eventCoalescing  | Agrupa determinadas notificaciones para reducir ciclos de detección.             |
| Schematics       | Esquemas que controlan cómo Angular CLI genera código.                           |
| Decoradores      | Añaden metadatos o modifican elementos de una clase.                             |
| @Component       | Decorador que proporciona los metadatos de un componente Angular.                |
| Accessors        | Métodos `get` y `set` que permiten controlar el acceso a propiedades.            |
| OnInit           | Interfaz asociada al hook `ngOnInit()`.                                          |
| Tree Shaking     | Técnica que elimina código que no se necesita del resultado de compilación.      |

---

## 11. Resumen del bloque

En este bloque se estudia cómo Angular detecta los cambios que ocurren en una aplicación y cómo ha evolucionado este mecanismo desde el modelo tradicional basado en `zone.js` hasta estrategias más eficientes como `OnPush`, Signals y Zoneless.

También se profundiza en los archivos de configuración del proyecto: `app.config.ts`, `angular.json`, `tsconfig.json` y `server.ts`, comprendiendo qué responsabilidad tiene cada uno.

Finalmente, se estudian conceptos fundamentales de TypeScript y Angular, como los decoradores, los accessors, las interfaces y los hooks del ciclo de vida.

**Lo más importante:** Angular no es magia. Detrás de sus componentes existen clases de TypeScript, decoradores, metadatos y mecanismos de detección de cambios que podemos comprender para desarrollar aplicaciones más eficientes y organizadas.
