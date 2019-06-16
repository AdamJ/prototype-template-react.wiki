# Adding a favicon

To add a favicon to your template, you will need to update your `tsconfig.json` file, as well as your `index.html` file under `/src/`.

## Typescript configuration update

Update the `tsconfig.json` file as follows:

```javascript
"paths": {
  "@favicon/*": [
    "src/*"
  ]
},
````

## Index configuration update

Update the `index.tsx` file under `/src/app/index.tsx` by adding the following line to the top of the file:

```javascript
import '@favicon/favicon.ico';
```