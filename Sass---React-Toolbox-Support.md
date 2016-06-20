## Sass / React Toolbox support!

[React Toolbox example / instructions](https://github.com/nathantreid/meteor-react-toolbox-example)

Sass compilation is enabled by default for the .scss and .sass file extensions, but you will need to first install node-sass by running:
`meteor npm install --save-dev node-sass`

**If you are using React Toolbox, [you may need to install node-sass@3.4.2](/react-toolbox/react-toolbox#468).**

If you are using a different file extension, set it in the `extensions` property, and also set the `enableSassCompilation` property, which defaults to `['scss', 'sass']`. See [[Package Options|Package-Options]] for more details.
