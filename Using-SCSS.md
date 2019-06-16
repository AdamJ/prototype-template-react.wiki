# Using SCSS in the build

By default, the **patternfly-react-seed** template does not utilize any CSS compilers, instead relying on CSS variables from PatternFly Core.

As part of this prototype template, SCSS compilation has been added to the `webpack.common.js` file. This should only be used when CSS variables are not available.

## Configuration

Your `.scss` file should be located under `/src/styles/application/` and be named `index.scss`.

> If you want to change the file name, be sure to make the same change in the configuration references listed below.

1. Update the `entry` configuration to include the base `.scss` file.

    ```javascript
    entry: {
      app: ['./src/index.tsx', './src/styles/application/index.scss']
    }
    ```

2. Next, update the `module rules` to include the following:

    ```javascript
    {
      test: /\.scss$/,
      use: [
        {
          loader: 'file-loader',
          options: {
            name: '[name].css',
          }
        }, {
          loader: 'extract-loader'
        }, {
          loader: 'css-loader?-url'
        }, {
          loader: 'postcss-loader'
        }, {
          loader: 'sass-loader', // compiles Sass to CSS, using Node Sass by default
          options: {
            includePaths: ['styles/application/index.scss']
          }
        }
      ]
    },
    ```

3. After updating the `webpack.common.js` file, you will need to add a reference to the `index.html` file under `/src/index.html`.

    ```html
    <link rel="stylesheet" href="/index.css">
    ````

4. Additionally, you will also need to update the `tsconfig.json` file under `/src/`.

    ```json
    "paths": {
      "@sass/*": [
        "src/styles/application/*"
      ]
    },
    ```

***

## References

* https://github.com/patternfly/patternfly-react-seed
* https://webpack.js.org/loaders/sass-loader
* https://github.com/webpack-contrib/sass-loader