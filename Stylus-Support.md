To enable Stylus compilation, first install the package using the following command:
```
meteor npm install --save-dev stylus
```

Finally, update the `extensions` option to include Stylus files:
```json
"extensions": ["styl"]
```

If you are using a different file extension, set it in both the `extensions` and `enableStylusCompilation` properties. 

See [[Package Options|Package-Options]] for more details.
