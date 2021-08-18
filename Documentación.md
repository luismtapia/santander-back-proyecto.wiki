# Instrucciones
Para clonar este repositorio se debe abrir la consola y ejecutar los siguientes comandos:

```git
git clone https://github.com/14030598/santander-back-proyecto
```

Abrir el folder en el editor de su preferencia y en la terminal ejecutar los siguientes comandos:
_(Nota: debe tener instalado node con npm incluído)_

```npm
npm install
npm run start
```

`npm install` instala todas las dependencias incluidos en package.json

`npm run start` es el script para ejecutar el servidor de webpack y carga el bundle de webpack

# Webpack

* [webpack](https://webpack.js.org/): Esta es la librería principal.
* [webpack-cli](https://webpack.js.org/api/cli/): Nos permite ejecutar webpack desde la línea de comandos.
* [html-webpack-plugin](https://webpack.js.org/plugins/html-webpack-plugin/): Simplifica la creación de archivos HTML que ejecuten bundles de webpack.
* html-loader
* style-loader
* css-loader
* sass-loader

## Babel
* @babel/core: Esta es la librería principal.
* @babel/preset-env: Preset con las características más recientes de JavaScript.
* babel-loader: Loader de webpack.

***

Para instalar los componentes a utilizar:

`npm install --save-dev dependencias dependencias`

ó también se puede utilizar

`npm i -D dependencias dependencias`
Donde -D: Development, i: install

**Instalación de dependencias**
```javascript
npm i -D webpack webpack-cli html-webpack-plugin webpack-dev-server sass

//loaders
npm i -D css-loader style-loader sass-loader html-loader @babel/core @babel/preset-env babel-loader
```

**Scripts**
```javascript
"start": "webpack serve --mode development --open",
"build": "webpack --mode production",
```

