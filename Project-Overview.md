### Basic workflow

![Workflow](https://github.com/navendu-pottekkat/files/blob/master/nsfw-filter/nsfw-filter.png)

When the user loads a website, the extension picks up all the image elements(if any) in the page loaded and passes them to the model.

The model ([**nsfwjs**](https://github.com/infinitered/nsfwjs)) accepts the images which have been preprocessed and makes predicitons on it.

If the images are found to be normal, they are left untouched. But if the images are NSFW (Porn, Hentai, Sexy), then they are replaced by a random image from Unsplash.

The model is loaded when the browser is opened and cached. All processing is done within the browser. 

The data does **NOT** leave the users' device.