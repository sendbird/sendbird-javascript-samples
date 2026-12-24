# SendBird JavaScript Web Basic Sample
This is full screen chat sample like Slack using the [Sendbird SDK](https://github.com/sendbird/SendBird-SDK-JavaScript) for desktop browsers.

1. [Demo](#demo)
1. [Run the sample](#run-the-sample)
1. [Customizing the sample](#customizing-the-sample)

## [Demo](https://sample.sendbird.com/basic)
You can try out a live demo from the link [here](https://sample.sendbird.com/basic).

> If you want to legacy basic sample used jQuery, you can find the [Legacy tag](https://github.com/sendbird/SendBird-JavaScript/tree/Legacy(WebBasic)). 


This sample uses SDK v3 and may not work with a new Sendbird application. For a new project, [use the v4 samples](../../README.md#use-the-v4-samples-for-new-projects).

## Run the sample
1. Install packages

> Require that you have Node v8.x+ installed.

> `node-sass` package requires XCode developer tools (MacOS only) and Node.js version matching. If you have any trouble in the installation, see https://www.npmjs.com/package/node-sass.

```bash
npm install
```

2. Run

```bash
npm start
```

## Customizing the sample
If you want to put some changes into the sample, you should build it using `webpack`.  

1. Install packages

> Require that you have Node v8.x+ installed. 

> `node-sass` package requires XCode developer tools (MacOS only) and Node.js version matching. If you have any trouble in the installation, see https://www.npmjs.com/package/node-sass.

```bash
npm install
``` 

2. Modify files
If you want to change `APP_ID`, change `APP_ID` in `./src/js/const.js` to the other `APP_ID` you want.  
You can test the sample with local server by running the following command.  

```bash
npm run start:dev
``` 

3. Build the sample
When the modification is complete, you'll need to bundle the file using `webpack`. The bundled files are created in the `dist` folder.  
Please check `webpack.config.js` for settings.    

```bash
npm run build
```

> The `npm start` command contains `npm run build`. Check the scripts part of the package.json file.
