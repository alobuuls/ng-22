# Angular — 03. Standalone Components, arquitectura, directivas e inyección de dependencias

## 1. Evolución de la arquitectura: NgModule y Standalone Components

Angular ha evolucionado en la manera de organizar sus aplicaciones.

Tradicionalmente, los proyectos utilizaban módulos mediante `@NgModule`. Sin embargo, las versiones modernas permiten trabajar directamente con **Standalone Components**, simplificando la estructura y reduciendo la necesidad de módulos.

### 1.1. ¿Qué es NgModule?

`NgModule` es un mecanismo tradicional de Angular que permite agrupar y organizar componentes, directivas, pipes y otros módulos.

Se define mediante el decorador `@NgModule`.

Ejemplo:

```typescript
@NgModule({
  declarations: [AppComponent, UserComponent],
  imports: [BrowserModule, ReactiveFormsModule],
  providers: [UserService],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

Sus principales propiedades son:

| Propiedad      | Función                                                            |
| -------------- | ------------------------------------------------------------------ |
| `declarations` | Registra componentes, directivas y pipes que pertenecen al módulo. |
| `imports`      | Importa otros módulos o dependencias disponibles para el módulo.   |
| `providers`    | Registra proveedores de dependencias.                              |
| `exports`      | Permite que otros módulos utilicen determinados elementos.         |
| `bootstrap`    | Indica el componente inicial de la aplicación.                     |

### ¿Qué problema tenían los NgModules?

En aplicaciones grandes, podían generar bastante configuración y dependencias innecesarias.

Por ejemplo, si un componente necesitaba utilizar `ReactiveFormsModule`, había que asegurarse de que estuviera disponible mediante el módulo correspondiente.

Esto podía dificultar la organización y reutilización del código.

### 1.2. ¿Qué son los Standalone Components?

Son componentes que pueden utilizarse sin tener que declararlos dentro de un `NgModule`.

Permiten que cada componente gestione directamente sus dependencias mediante la propiedad `imports`.

Ejemplo:

```typescript
@Component({
  selector: 'app-user',
  standalone: true,
  imports: [ReactiveFormsModule],
  templateUrl: './user.component.html',
})
export class UserComponent {}
```

**Características:**

- No necesitan declararse en `declarations` de un módulo.
- Pueden importar directamente componentes, directivas, pipes y módulos.
- Facilitan la organización de dependencias.
- Simplifican la arquitectura de las aplicaciones.
- Permiten construir aplicaciones sin utilizar `NgModule`.

**Importante:** desde Angular 19, los componentes, directivas y pipes son standalone por defecto. En versiones anteriores era necesario indicar `standalone: true`.

### ¿Desaparecieron los NgModules?

No. Angular sigue permitiendo utilizarlos por compatibilidad y para determinados casos.

Sin embargo, para desarrollar aplicaciones nuevas se recomienda utilizar la arquitectura standalone.

### 1.3. Migración de NgModule a Standalone

Angular CLI proporciona una herramienta de migración automática.

```bash
ng generate @angular/core:standalone
```

La migración se realiza en varias etapas:

1. Convertir los componentes, directivas y pipes a standalone.
2. Eliminar los `NgModules` que ya no sean necesarios.
3. Cambiar la estructura de arranque de la aplicación para utilizar standalone.

Es importante revisar los cambios y ejecutar las pruebas después de cada etapa.

---

## 2. Patrón Contenedor / Presentacional

El patrón _Container / Presentational_ es una forma de organizar los componentes de Angular separando sus responsabilidades.

Su objetivo es evitar que un mismo componente tenga demasiadas responsabilidades.

Se divide en dos tipos:

- Componente Contenedor (_Container_).
- Componente Presentacional (_Presentational_).

### 2.1. Componente Contenedor

Es el encargado de gestionar la lógica de la aplicación y obtener los datos necesarios.

Responsabilidades:

- Comunicarse con servicios.
- Obtener información de APIs o fuentes externas.
- Gestionar estados y datos.
- Ejecutar operaciones de negocio.
- Pasar información a los componentes presentacionales.

También se conoce como componente inteligente (_Smart Component_).

### 2.2. Componente Presentacional

Es el encargado de mostrar información y gestionar la interfaz visual.

Responsabilidades:

- Recibir datos mediante `@Input` o `input()`.
- Mostrar información en pantalla.
- Emitir eventos mediante `@Output` o `output()`.
- Gestionar aspectos visuales de la interfaz.

También se conoce como componente tonto (_Dumb Component_) o componente de presentación.

### Diferencias

| Contenedor                        | Presentacional                           |
| --------------------------------- | ---------------------------------------- |
| Gestiona la lógica de aplicación. | Gestiona la presentación visual.         |
| Puede inyectar servicios.         | Generalmente no necesita servicios.      |
| Obtiene y procesa datos.          | Recibe y muestra datos.                  |
| Coordina otros componentes.       | Emite eventos hacia el componente padre. |

### 2.3. Ejemplo práctico

Imaginemos una aplicación que muestra el perfil de un usuario.

El componente contenedor obtiene el nombre mediante un servicio y se lo envía al componente presentacional.

**Componente contenedor:**

```typescript
@Component({
  selector: 'app-user-container',
  standalone: true,
  imports: [UserProfileComponent],
  template: ` <app-user-profile [username]="username()" /> `,
})
export class UserContainerComponent {
  private userService = inject(UserService);

  username = this.userService.userNameSignal;
}
```

**Componente presentacional:**

```typescript
@Component({
  selector: 'app-user-profile',
  standalone: true,
  template: ` <div>{{ username() }}</div> `,
})
export class UserProfileComponent {
  username = input.required<string>();
}
```

En este ejemplo:

1. `UserContainerComponent` obtiene los datos del servicio.
2. Pasa el nombre mediante el binding `[username]`.
3. `UserProfileComponent` recibe el dato mediante `input()`.
4. El componente presentacional muestra el nombre.

**Importante:** el nombre de un componente no determina su responsabilidad. Lo que importa es lo que realmente hace.

Además, aplicar estilos, colores o clases CSS sigue siendo parte de la presentación, aunque la decisión visual se base en una regla de negocio.

---

## 3. Directivas en Angular

Las directivas permiten modificar el comportamiento, la estructura o la apariencia de los elementos de una plantilla.

Se identifican mediante el decorador `@Directive`.

Existen tres tipos principales:

### 3.1. Directivas de componente

Los componentes también son directivas, pero incluyen una plantilla HTML propia.

Se identifican mediante `@Component`.

### 3.2. Directivas de atributo

Modifican el comportamiento o la apariencia de un elemento existente sin cambiar su estructura.

Ejemplos:

- `ngClass`: aplica clases CSS dinámicamente.
- `ngStyle`: aplica estilos dinámicamente.
- Directivas personalizadas.

### 3.3. Directivas estructurales

Modifican la estructura del DOM agregando, eliminando o manipulando elementos.

Ejemplos tradicionales:

- `*ngIf`
- `*ngFor`
- `*ngSwitch`

En Angular moderno también existen bloques de control como `@if`, `@for` y `@switch`, que ofrecen una sintaxis integrada en las plantillas.

### 3.4. Crear una directiva personalizada

Podemos crear una directiva que resalte visualmente un elemento.

Ejemplo:

```typescript
import { Directive, ElementRef } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true,
})
export class HighlightDirective {
  constructor(private el: ElementRef) {
    this.el.nativeElement.style.backgroundColor = 'yellow';
  }
}
```

Utilización:

```html
<p appHighlight>Este texto está resaltado.</p>
```

### ¿Qué es ElementRef?

`ElementRef` es una clase de Angular que proporciona acceso al elemento del DOM asociado a una directiva o componente.

Por ejemplo:

```typescript
this.el.nativeElement;
```

Permite acceder al elemento HTML anfitrión.

**Importante:** manipular directamente el DOM mediante `nativeElement` debe hacerse con cuidado. Cuando sea posible, es preferible utilizar herramientas como `Renderer2` o bindings de Angular.

---

## 4. Servicios en Angular

Los servicios son clases que permiten encapsular lógica y funcionalidades reutilizables dentro de una aplicación.

Se utilizan habitualmente para:

- Comunicarse con APIs.
- Compartir información entre componentes.
- Gestionar datos.
- Encapsular lógica de negocio.
- Centralizar funcionalidades comunes.

Se identifican normalmente mediante el decorador `@Injectable`.

Ejemplo:

```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class UserService {
  getUserName(): string {
    return 'Alondra';
  }
}
```

### ¿Qué significa @Injectable?

`@Injectable` indica que una clase puede participar en el sistema de inyección de dependencias de Angular.

También permite configurar dónde se proporciona el servicio.

**Importante:** un servicio no tiene que contener exclusivamente peticiones HTTP. Puede gestionar estado, lógica de negocio, cálculos y otras funcionalidades reutilizables.

---

## 5. Dependency Injection (DI)

La inyección de dependencias (_Dependency Injection_) es un patrón de diseño que permite que una clase reciba las dependencias que necesita sin tener que crearlas manualmente.

Angular utiliza este mecanismo para proporcionar servicios y otras dependencias.

### ¿Por qué utilizar DI?

Imaginemos que un componente necesita utilizar `UserService`.

Sin inyección de dependencias, tendríamos que crear manualmente la instancia:

```typescript
const userService = new UserService();
```

Esto genera un acoplamiento entre las clases y dificulta sustituir o compartir dependencias.

Con DI, Angular se encarga de proporcionar la instancia:

```typescript
private userService = inject(UserService);
```

**Ventajas:**

- Reduce el acoplamiento.
- Facilita la reutilización.
- Permite sustituir implementaciones.
- Facilita las pruebas unitarias.
- Centraliza la creación y administración de dependencias.

### 5.1. Injector

El Injector es el mecanismo de Angular encargado de resolver y proporcionar las dependencias solicitadas.

Cuando una clase solicita un servicio, Angular busca su proveedor correspondiente.

Si encuentra uno, entrega la instancia configurada.

Si no encuentra un proveedor adecuado, puede producirse un error como:

```text
NullInjectorError
```

### 5.2. Providers

Los providers indican a Angular cómo debe proporcionar una dependencia.

Por ejemplo:

```typescript
providers: [UserService];
```

Esta configuración registra `UserService` como proveedor.

Angular utiliza sus inyectores para determinar qué instancia entregar y qué alcance tendrá.

**Idea clave:** DI es el mecanismo, Injector es quien resuelve las dependencias y Provider indica cómo obtenerlas.

---

## 6. Alcance de los servicios (Service Scope)

El lugar donde registramos un servicio determina su ámbito y cómo se comparten sus instancias.

### 6.1. providedIn: 'root'

```typescript
@Injectable({
  providedIn: 'root',
})
export class UserService {}
```

Registra el servicio en el inyector raíz de la aplicación.

Características:

- La instancia se comparte entre los componentes que resuelven el servicio desde ese inyector.
- Normalmente funciona como singleton dentro de la aplicación.
- Permite que Angular optimice servicios que no se utilizan.

Es la opción habitual para servicios compartidos globalmente.

### 6.2. providedIn: 'any'

En versiones anteriores se podía utilizar:

```typescript
@Injectable({
  providedIn: 'any',
})
export class UserService {}
```

Su comportamiento permitía obtener instancias diferentes según determinados inyectores, especialmente en contextos de módulos lazy-loaded.

**Importante:** `providedIn: 'any'` está obsoleto en Angular moderno y no se recomienda para proyectos nuevos.

### 6.3. providers en @Component

También podemos registrar un servicio directamente en un componente.

```typescript
@Component({
  selector: 'app-local',
  standalone: true,
  providers: [LocalService],
  template: ` <p>Componente local</p> `,
})
export class LocalComponent {
  localService = inject(LocalService);
}
```

Características:

- Crea una instancia asociada al inyector del componente.
- Sus componentes descendientes pueden compartir esa instancia.
- Otros componentes fuera de ese ámbito no utilizan automáticamente la misma instancia.
- Permite aislar estados y dependencias.

**¿Cuándo utilizarlo?**

Cuando un servicio debe mantener un estado independiente para una sección concreta de la aplicación.

### Comparación

| Configuración                | Alcance                                      |
| ---------------------------- | -------------------------------------------- |
| `providedIn: 'root'`         | Inyector raíz de la aplicación.              |
| `providers` en un componente | Inyector del componente y sus descendientes. |
| `providedIn: 'any'`          | Mecanismo antiguo, actualmente obsoleto.     |

**Importante:** un servicio no es automáticamente singleton por utilizar `@Injectable`. Su comportamiento depende de dónde y cómo se registre.

---

## 7. inject() frente a constructor

Angular permite obtener dependencias de diferentes maneras.

Tradicionalmente se utilizaba el constructor.

### 7.1. Inyección mediante constructor

```typescript
@Component({
  selector: 'app-user',
  template: '',
})
export class UserComponent {
  constructor(private userService: UserService) {}
}
```

Angular proporciona `UserService` cuando crea el componente.

### 7.2. Inyección mediante inject()

Angular también proporciona la función `inject()`.

```typescript
import { inject } from '@angular/core';

@Component({
  selector: 'app-user',
  template: '',
})
export class UserComponent {
  private userService = inject(UserService);
}
```

Permite obtener una dependencia directamente en una propiedad de la clase.

### Diferencias

| Constructor                                             | inject()                                        |
| ------------------------------------------------------- | ----------------------------------------------- |
| Se utiliza en el constructor de la clase.               | Se utiliza en un contexto de inyección válido.  |
| Es el mecanismo tradicional.                            | Es una alternativa moderna y flexible.          |
| Puede inyectar varias dependencias mediante parámetros. | Permite declarar dependencias como propiedades. |

**Importante:**

- Ambos mecanismos utilizan el sistema de DI de Angular.
- `inject()` no es necesariamente más rápido que el constructor.
- No se puede llamar libremente desde cualquier función o método.
- Debe utilizarse dentro de un contexto de inyección válido, como inicializadores de propiedades, constructores o funciones ejecutadas mediante `runInInjectionContext()`.

---

## 8. Estrategias avanzadas de Providers

Angular permite configurar diferentes maneras de proporcionar una dependencia.

Las cuatro estrategias principales son:

- `useClass`
- `useValue`
- `useFactory`
- `useExisting`

### 8.1. useClass

Permite indicar qué clase debe utilizar Angular cuando se solicita una dependencia.

Ejemplo:

```typescript
@Component({
  selector: 'app-root',
  standalone: true,
  providers: [
    {
      provide: MockDataService,
      useClass: RealDataService,
    },
  ],
  template: '',
})
export class AppComponent {
  dataService = inject(MockDataService);
}
```

En este caso:

- El componente solicita `MockDataService`.
- Angular busca el provider.
- El provider indica que debe entregar una instancia de `RealDataService`.

**¿Para qué sirve?**

- Sustituir servicios reales por simulados.
- Cambiar implementaciones.
- Facilitar pruebas.
- Utilizar diferentes implementaciones según el contexto.

### 8.2. useValue

Permite proporcionar directamente un valor.

Ejemplo:

```typescript
export const API_URL = new InjectionToken<string>('API_URL');
```

Configuración:

```typescript
providers: [
  {
    provide: API_URL,
    useValue: 'https://api.example.com',
  },
];
```

Inyección:

```typescript
export class UserService {
  private apiUrl = inject(API_URL);
}
```

**¿Para qué sirve?**

- Configuraciones.
- URLs.
- Valores constantes.
- Objetos de configuración.
- Datos simulados.

### 8.3. useFactory

Permite proporcionar una dependencia mediante una función que genera el valor o la instancia.

Ejemplo:

```typescript
export function apiUrlFactory(): string {
  return location.hostname === 'localhost' ? 'http://localhost:3000' : 'https://api.example.com';
}
```

Configuración:

```typescript
providers: [
  {
    provide: API_URL,
    useFactory: apiUrlFactory,
  },
];
```

**¿Para qué sirve?**

- Crear dependencias dinámicamente.
- Elegir implementaciones según determinadas condiciones.
- Generar configuraciones.
- Construir valores que necesitan lógica previa.

La función fábrica se ejecuta cuando Angular necesita resolver y crear el valor correspondiente en ese inyector.

### 8.4. useExisting

Permite utilizar una instancia que ya existe, asociándola a otro token de inyección.

Ejemplo:

```typescript
providers: [
  BaseService,
  {
    provide: DerivedService,
    useExisting: BaseService,
  },
];
```

Si se inyectan ambos tokens en el mismo ámbito del inyector, se obtiene la misma instancia.

**¿Para qué sirve?**

- Compartir una instancia entre diferentes tokens.
- Crear alias de servicios.
- Evitar instancias duplicadas.

### Diferencias entre los cuatro providers

| Provider      | Función                                            |
| ------------- | -------------------------------------------------- |
| `useClass`    | Proporciona una instancia de otra clase.           |
| `useValue`    | Proporciona directamente un valor.                 |
| `useFactory`  | Ejecuta una función para generar el valor.         |
| `useExisting` | Reutiliza una instancia registrada con otro token. |

---

## 9. Conceptos adicionales del ecosistema Angular

### 9.1. Karma

- Test runner utilizado tradicionalmente para ejecutar pruebas en un navegador real.
- Se integra habitualmente con Jasmine.
- Ejecuta las pruebas y muestra sus resultados.

### 9.2. Jasmine

- Framework para escribir pruebas.
- Proporciona funciones como `describe()`, `it()` y `expect()`.
- Permite organizar pruebas y comprobar resultados.

Ejemplo:

```typescript
describe('UserService', () => {
  it('should return a username', () => {
    expect('Alondra').toBe('Alondra');
  });
});
```

### 9.3. Jest

- Framework de testing para JavaScript y TypeScript.
- Incluye ejecución de pruebas, assertions y mocks.
- Permite medir la cobertura de pruebas (_coverage_).
- No necesita un navegador real para muchas pruebas.

### Diferencias entre Karma, Jasmine y Jest

| Herramienta | Función                                                      |
| ----------- | ------------------------------------------------------------ |
| Karma       | Ejecuta pruebas en un navegador.                             |
| Jasmine     | Permite escribir pruebas.                                    |
| Jest        | Framework de testing que integra diferentes funcionalidades. |

### 9.4. Dependency Injection (DI)

- Patrón de diseño utilizado para proporcionar dependencias a una clase.
- Evita crear manualmente las instancias.
- Angular utiliza Injectors para resolverlas.
- Necesita providers que indiquen cómo obtener las dependencias.

### 9.5. Providers

- Registran cómo Angular debe obtener una dependencia.
- Pueden configurarse mediante `providedIn` o `providers`.
- El inyector determina qué instancia corresponde entregar.
- Su ubicación define el alcance de la dependencia.

---

## 10. Conceptos relacionados con la compilación y carga de aplicaciones

Estos conceptos forman parte del proceso de construcción y optimización de aplicaciones Angular.

### 10.1. Bundle

Es un paquete de código y recursos generado durante el proceso de compilación.

Puede contener JavaScript, CSS y otros recursos procesados.

Una aplicación puede generar varios bundles.

### 10.2. Chunk

Es un fragmento de código generado al dividir una aplicación.

Permite separar funcionalidades en archivos diferentes para cargarlas cuando sean necesarias.

### 10.3. Code Splitting

Es una técnica que divide el código de una aplicación en varios chunks.

Su objetivo es evitar que todo el código tenga que descargarse desde el inicio.

### 10.4. Lazy Loading

Es una técnica que permite cargar determinadas funcionalidades únicamente cuando se necesitan.

Por ejemplo, podemos cargar una sección de administración cuando el usuario navega hacia ella, en lugar de incluir todo su código en la carga inicial.

En Angular moderno se puede utilizar con rutas standalone:

```typescript
export const routes: Routes = [
  {
    path: 'users',
    loadComponent: () => import('./users/users.component').then((m) => m.UsersComponent),
  },
];
```

**Ventajas:**

- Reduce el tamaño de la carga inicial.
- Evita descargar código que todavía no se necesita.
- Mejora la organización de aplicaciones grandes.

### Relación entre los conceptos

| Concepto       | Función                                 |
| -------------- | --------------------------------------- |
| Bundle         | Paquete de código generado.             |
| Chunk          | Fragmento de código.                    |
| Code Splitting | Técnica que divide el código en chunks. |
| Lazy Loading   | Carga funcionalidades bajo demanda.     |

---

## 11. Herramientas de desarrollo

### 11.1. Bun

Bun es una herramienta para JavaScript y TypeScript que integra:

- Runtime.
- Package manager.
- Bundler.
- Transpiler.

Puede utilizarse como alternativa a Node.js y npm en determinados flujos de trabajo.

**Equivalencias:**

| npm                     | Bun                  |
| ----------------------- | -------------------- |
| `npm install`           | `bun install`        |
| `npm install paquete`   | `bun add paquete`    |
| `npm uninstall paquete` | `bun remove paquete` |
| `npm run script`        | `bun run script`     |

**Importante:** evitar mezclar gestores de paquetes sin necesidad, porque pueden generar diferentes archivos de bloqueo de versiones.

### 11.2. Neovim

- Editor de texto y código basado principalmente en la terminal.
- Alternativa a editores como VS Code.
- Permite editar archivos, navegar por proyectos y utilizar atajos y comandos.
- Puede ampliarse mediante plugins.

### 11.3. Webpack

Webpack es un _module bundler_.

Su función es analizar las dependencias de los módulos y generar bundles optimizados.

Puede procesar:

- JavaScript.
- CSS.
- Imágenes.
- Fuentes.
- Otros recursos.

También permite realizar Code Splitting y generar diferentes chunks.

**Relación con Angular:**

- `ng build` ejecuta el proceso de compilación de Angular.
- Angular CLI coordina el proceso.
- El builder determina las herramientas utilizadas.
- Webpack se utilizaba en el builder tradicional de Angular.
- Los builders modernos de Angular utilizan otras herramientas, como esbuild y Vite para el servidor de desarrollo.

Por tanto, no todos los proyectos Angular utilizan Webpack actualmente.

---

## 12. Resumen de conceptos que debo recordar

| Concepto              | Qué debo recordar                                                 |
| --------------------- | ----------------------------------------------------------------- |
| NgModule              | Sistema tradicional para agrupar elementos de Angular.            |
| Standalone Components | Componentes independientes de NgModule.                           |
| Container             | Componente encargado de obtener y gestionar datos.                |
| Presentational        | Componente encargado de mostrar datos y gestionar la UI.          |
| Directiva             | Modifica el comportamiento, apariencia o estructura de elementos. |
| Servicio              | Clase que encapsula lógica reutilizable.                          |
| Injectable            | Decorador que permite participar en la inyección de dependencias. |
| DI                    | Mecanismo para proporcionar dependencias.                         |
| Injector              | Resuelve y proporciona las dependencias.                          |
| Provider              | Configura cómo Angular obtiene una dependencia.                   |
| `providedIn: 'root'`  | Registra un servicio en el inyector raíz.                         |
| `providers`           | Registra dependencias en un ámbito específico.                    |
| `inject()`            | Obtiene una dependencia desde un contexto de inyección válido.    |
| `useClass`            | Sustituye una implementación por otra.                            |
| `useValue`            | Proporciona un valor directamente.                                |
| `useFactory`          | Genera un valor mediante una función.                             |
| `useExisting`         | Reutiliza una instancia existente.                                |
| Karma                 | Ejecuta pruebas en un navegador.                                  |
| Jasmine               | Permite escribir pruebas.                                         |
| Jest                  | Framework de testing.                                             |
| Bundle                | Paquete de código generado.                                       |
| Chunk                 | Fragmento de código.                                              |
| Code Splitting        | Divide el código en fragmentos.                                   |
| Lazy Loading          | Carga funcionalidades cuando se necesitan.                        |
| Webpack               | Module bundler que analiza dependencias y genera bundles.         |
| Bun                   | Runtime y herramientas para JavaScript y TypeScript.              |
| Neovim                | Editor de código basado principalmente en la terminal.            |

---

## 13. Resumen del bloque

En este bloque se estudia la evolución de la arquitectura de Angular desde los módulos tradicionales `NgModule` hasta los Standalone Components, que simplifican la organización de las aplicaciones.

También se introduce el patrón Contenedor / Presentacional para separar la lógica de aplicación de la presentación visual, además de las directivas personalizadas mediante `@Directive`.

Posteriormente, se profundiza en los servicios y el sistema de inyección de dependencias (_Dependency Injection_), comprendiendo el papel de los Injectors, Providers, los diferentes ámbitos de los servicios y las estrategias `useClass`, `useValue`, `useFactory` y `useExisting`.

Finalmente, se repasan conceptos del ecosistema de desarrollo como testing, Bundles, Chunks, Code Splitting, Lazy Loading, Webpack y Bun.

**Lo más importante:** Angular permite construir aplicaciones organizadas mediante componentes independientes, separar responsabilidades y reutilizar funcionalidades gracias a los servicios y la inyección de dependencias.
