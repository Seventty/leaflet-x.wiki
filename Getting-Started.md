To integrate LeafletX we will not need many steps, follow the steps below to configure LeafletX in your project.

### Pre-requisites

> Angular version 15 or higher is required.

> NgBootstrap library is required if you don´t have it.

- npm
  ```sh
  npm install npm@latest -g
  npm install @angular/cli -g
  ng add @ng-bootstrap/ng-bootstrap
  ```

### Instalattion

1. Install the dependency [Leaflet-x](<[Leaflet-x](https://www.npmjs.com/package/@seventty/leaflet-x)>)
2. Use the command
   ```npm
   npm install @seventty/leaflet-x
   ```
3. Add the _LeafletXModule_ into your component module imports section.
   ```ts
   @NgModule({
   declarations: [
    AppComponent,
   ],
   imports: [
    LeafletXModule
   ],
   providers: [],
   })
   ```
4. Use it in your component as well as common custom component.
   ```html
   <leaflet-x></leaflet-x>
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>