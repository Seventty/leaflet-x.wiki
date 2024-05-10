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
4. Use it in your component as well as common custom component. Note: You need height space in your component to render the map.
   ```html
   <div class='map-frame' style='height:100vh;'>
      <leaflet-x></leaflet-x>
   </div>
   ```

   Or 
   ```html
     <div class='map-frame' style='height:100vh;'>
      <leaflet-x-legacy></leaflet-x-legacy>
     </div>
   ```
   if you are using the legacy version.

   5. You will see something like this: [map crashed image](https://i.imgur.com/ilsAbNV.png)
      To solve this, you have to open your **angular.json** file and add the leaflet.css in styles:
      ```json
  // ...
  "projects": {
    "angular-leaflet-example": {
      // ...
      "architect": {
        "build": {
          // ...
          "options": {
            // ...
            "styles": [
               // This leaflet.css file
              "./node_modules/leaflet/dist/leaflet.css",
              "src/styles.css"
            ],
            // ..
          },
          // ...
        },
        // ...
      }
    }},
  "defaultProject": "angular-leaflet-example"
      ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>