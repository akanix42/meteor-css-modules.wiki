[React Toolbox example / instructions](https://github.com/nathantreid/meteor-react-toolbox-example)

To enable Sass compilation, first install the package using the following command:
```
meteor npm install --save-dev node-sass
```

**If you are using React Toolbox, [you may need to install node-sass@3.4.2](/react-toolbox/react-toolbox#468).**

Finally, update the `extensions` option to include sass files:
```json
"extensions": ["scss"]
```

If you are using a different file extension, set it in both the `extensions` property and `enableSassCompilation` properties. 

See [[Package Options|Package-Options]] for more details.
