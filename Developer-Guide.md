## Get started

By default the code runs in production mode. This can be disabled during development by commenting out ```tf.enableProdMode ()``` in the ```/src/background.js``` file. This is enabled by default to improve the performance. 

### Dependencies

```
"@tensorflow/tfjs": "^2.0.1",
"nsfwjs": "^2.2.0"
```

**devDependencies**

```
"parcel-bundler": "^1.12.4"
```

Run ```npm i``` to install the dependencies.

### Watch

Watch task makes it easier while you are developing the extension. If it detects changes in your source code, it automatically recompiles and reloads the extension.

Run this command after Installation:

```
npm run-script watch
```

### Project tree

```
├── _config.yml
├── demo
│   └── images
│       ├── banner.png
│       ├── demo.gif
│       ├── download.png
│       ├── icon32.png
│       ├── install_instructions.png
│       └── logo.png
├── dist
│   ├── images
│   │   ├── icon128.png
│   │   ├── icon16.png
│   │   ├── icon32.png
│   │   ├── icon48.png
│   │   └── icon.png
│   ├── manifest.json
│   └── models
│       ├── group1-shard1of1
│       └── model.json
├── LICENSE
├── package.json
├── package-lock.json
├── README.md
└── src
    ├── background.js
    └── content.js
```

### Guidelines

Edit the ```background.js``` and ```content.js``` files in the ```/src``` folder in the root directory and **NOT** the one in ```/dist/src```.

The contents of ```/dist/src``` folder is automatically created when you run ```npm run-script build``` and should **NOT** be tampered.

The model use for this project [nsfwjs](https://github.com/infinitered/nsfwjs) is stored in ```dist/models```. This can be changed to use your own models built using TensorFlow JS. You can read the [docs](https://www.tensorflow.org/js) from TensorFlow to learn more.

While making changes or adding new files, make sure to add it in the ```/dist``` folder and add it to ```/dist/manifest.json``` file.

### Adding new features or fixing bugs

Submit a **pull request**, wait for **review**. I will check(usually) every-other-day.

Please follow the [**Code of Conduct**](https://github.com/navendu-pottekkat/nsfw-filter/blob/master/CODE_OF_CONDUCT.md).

If you need any clarifications, mail me at: navendupottekkat@gmail.com or ping me in [LinkedIn](https://www.linkedin.com/in/navendup/). I would be happy to sort things out!