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