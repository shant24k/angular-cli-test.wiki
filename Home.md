Welcome to the angular-cli-test wiki!

1. First create new angular-cli project by installing angular-cli & ng new command to create project:
> npm install -g @angular/cli

To create new project & run it:

`ng new PROJECT-NAME`

`cd PROJECT-NAME`

`ng serve`


2. To install third party JS libraries (at root level where package.json exist):

`npm install jquery --save`

`npm install moment --save`


3. After this install type files of these libraries by executing commands: (This step is optional)

`npm install --save @types/jquery`

`npm install --save @types/moment`



4. Then include these library source files in angulat-cli.json in 'scripts' property array:
(File will look like as shown below)

`"scripts": [`

        `"../node_modules/moment/min/moment.min.js",`
	`"../node_modules/jquery/dist/jquery.min.js"`
`]`
     


5. After just import respective library in app.component.ts as follow:

`import * as moment from 'moment';`

`import * as $ from 'jquery';`
