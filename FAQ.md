## Icons are displayed as squares , how to resolve it ? 
![preview](https://user-images.githubusercontent.com/15609339/80173476-91b83500-8622-11ea-8044-40bc6accb143.png)

This is because font file load failed. You should check whether the request was successful.At default we load font from [https://cdn.jsdelivr.net/npm/rsuite/dist/styles/fonts](//cdn.jsdelivr.net/npm/rsuite/dist/styles/fonts).Sometimes it will load failed, if you visited in China.

If you use electron , you should change the `@icon-font-path` to `https://cdn.jsdelivr.net/npm/rsuite/dist/styles/fonts`。Or use `rsuite@^4.4.0`.
Of cause , you can change icon resource to local resource.

eg: #967 



## How to configure font files locally? 

eg: #198 

The icon font files used in Rsuite are deployed in [jsDelivr CDN](http://cdn.jsdelivr.net/npm/rsuite-icon-font@3.0.0/fonts/),
If you want to deploy locally, you need to modify the path to the icon font:

```less
@icon-font-path: './fonts';
```

In addition, you will also need to configure `url-loader` in webpack to load icon font files, webpack 4 configuration example:

```js
{
  test: /\.(woff|woff2|eot|ttf|svg)($|\?)/,
  use: [
    {
      loader: 'url-loader',
      options: {
        limit: 1,
        size: 16,
        hash: 'sha512',
        digest: 'hex',
        name: '[hash].[ext]',
        publicPath: '/'
      }
    }
  ]
}
```