Este es el tercer paso del [how-to](https://github.com/computadorescol

/open_social_living_style_guide#how-to) del readme.md

esta en cuaderno 21 , pagina 2087 a 2089 ..


 , 

       ## **getting started with your sub-theme**


           Drupal settings

**Before** you start theming there are a few things that might be convenient.

 In      html/sites/default          there is a services.yml file. Make sure to set

    twig.config -> debug: true           linea 58
    twig.config -> auto_reload: true      linea 67
    twig.config -> cache: false           linea  78

Also in sites default you will find an **example.settings.local.php** file. **Duplicate** this file 

and remove the example part. After you have configured these files you need to rebuild the caches. This

 will speed up you development process.

igual que arriba ..


en la ruta /html/sites/default

en file      default.services.yml

   linea 39   twig.config 

   linea  58   debug :true 

   linea 67   auto-reload : true

   linea 78  cache : false


y  en      file     example.settings.local.php 

  **duplicar**

este file y quitar "example"

queda asi :  settings.local.php   

en folder /sites/default quedó.

y **save** en sublime text....listo..

ahora,  

el cache rebuild , hallé https://drupal.org/node/2598914.."disable d8 caching during develop  "

ver pag 2035

     ##  Working with Gulp

    

primero ,   Install [yarn](https://yarnpkg.com/en/docs/install) at  https://yarnpkg.com/en/docs/install

  aqui voy a escribir mis notas de instalar YARN .

`    [yarn](https://classic.yarnpkg.com/en/docs)https://classic.yarnpkg.com/en/docs

you must install yarn to use it.

version stable   1.22.4

first, configure repository .

`curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -`
`echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list`

luego ,

            `sudo apt update`

           `sudo apt install yarn`

  ahora el PATH  ,


    Add this to your profile: export PATH="$PATH:/opt/yarn-[version]/bin"

    In the terminal, log in and log out for the changes to take effect

para verificar si yarn esta funcionando 

         `yarn --version`

Install the gulp-cli tool globally. Normally, installing a Node.js globally is not recommended,

 which is why both Gulp and Grunt have created wrapper commands that will allow you to run "gulp" or 

"grunt" from anywhere, while using the local version of gulp or grunt that is installed in your 

project. To install gulp's global wrapper, run:

    npm install -g gulp-cli

    The package.json file contains the versions of all the node packages you need. To install them run:

    yarn install

    Set the URL used to access the Drupal website under development. Edit your gulpfile.js file and change the options.drupalURL setting:

     options.drupalURL = 'http://localhost';

    There are different gulp tasks. What each gulp task does is described in the gulpfile with the task itself. To run a gulp task, type:

    gulp [taskname]

mi apunte ..  aqui es importante revisar mis notas de GULP , en cuaderno 19 pag. 1873 a  1888

donde  para llenar el folder node_modules hay que correr GULP INIT . pag 1887.  y 1877.

en pag. 1878  para corrrer GULP estar en el folder del proyecto , donde esta instalado GULP.

y es alli donde va  estar el punto siguiente de  twig filter drupal package







