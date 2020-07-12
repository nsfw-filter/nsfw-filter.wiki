<img alt="GitHub release (latest by date including pre-releases)" src="https://img.shields.io/github/v/release/navendu-pottekkat/nsfw-filter?include_prereleases&style=flat-square">
<img alt="GitHub All Releases" src="https://img.shields.io/github/downloads/navendu-pottekkat/nsfw-filter/total?style=flat-square">

Currently NSFW Filter is in beta. So it is not yet released publicly in the store. Please follow the steps below to test the beta.

Clone this repository and navigate inside the project folder and install the dependencies by running:

```
npm i

```

After installing the dependencies, build the project by executing:

```
npm run-script build
```

### Adding to Chrome

After you have finished the Installation, open Google Chrome and open the Extension Management page by navigating to ```chrome://extensions``` or by opening Settings and clicking Extensions from the bottom left.

Enable Developer Mode by clicking the toggle switch next to Developer mode.

Click the LOAD UNPACKED button and select the extension directory(```.../dist```).

<img src="https://github.com/navendu-pottekkat/nsfw-filter/blob/master/demo/images/install_instructions.png" alt="Install Instructions">

Voila! The extension is now installed and ready to be used!

### Adding to Firefox

After finishing Installation, open Firefox and open the Debug Add-ons page by navigating to ```about:debugging#/runtime/this-firefox``` or by selecting it from Settings dropdown in the add-ons page.

Click Load Temporary Add-on and select the ```manifest.json``` file from the ```.../dist``` directory.

<img src="https://github.com/navendu-pottekkat/nsfw-filter/blob/master/demo/images/install_instructions_firefox.png" alt="Install Instructions">

That's it! The extension is now ready to be used in Firefox!