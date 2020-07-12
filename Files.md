### Folder Structure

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

The folder ```/dist``` contains the files for the extension. This is built automatically by running ```npm run-script build``` in the root directory of the project folder.

Edit the files ```background.js``` and ```content.js``` in the ```/src``` folder for making changes.

The file ```/dist/manifest.json``` holds the metadata for our extension and if new files are added, **make sure** to add it in the ```manifest.json``` file.

The folder ```/dist/images``` contains icons for the extension.

The folder ```/dist/models``` contains the pretrained ([**nsfwjs**](https://github.com/infinitered/nsfwjs)) model.