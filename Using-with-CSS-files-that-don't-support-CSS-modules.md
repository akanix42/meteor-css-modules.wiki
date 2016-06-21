If you have CSS files in your project that aren't CSS modules (for example, bootstrap), you can make them work by adding them to the `passthroughPaths` option:

```json 
"passthroughPaths": [ "bootstrap.css" ]
```

The property takes a wildcard, so you can get as specific as you like:
```json 
"passthroughPaths": [ "^client/lib/bootstrap/bootstrap\\.css" ]
```

See [[Package Options|Package-Options]] for more details. 