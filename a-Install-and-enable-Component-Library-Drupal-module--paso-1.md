este es el primer paso del How-to del Readme.md

esta en cuaderno 21 paginas 2072 a 2074.

Install and enable 

**Component Library Drupal module** 

*Required: https://www.drupal.org/project/components 

el proceso fue asi .

  `drush dl components`

lo descargó y colocó en /web/modules/contrib/components

ahora escribo 

drush en components

output  

nada.

reviso en dev-consultas.pantheonsite.io  y no. no esta.

porque? 

recordar que estoy usando Sublime text , y tengo una branch llamada edit-bootstrap1

yo lo descargue en LOCAL y no he realizado el git commit  aún.

voy a escribir un breve resumen del proceso y todo el texto esta en Editor de Texto > tutoriales carlos 

julio > subiendo_components_a_pantheon-git.

 y ademas los copiaré en este mismo documento al final.

porque utilizo la branch edit-bootstrap1 ?  

porque no tengo aun drush 8 instalado a full.  pag 2073.

entonces debo pasar o juntar lo de la branch edit-bootstrap1 a la branch master

como ?

haciendo un git merge

para eso hago 

`git branch` y me lista

 * edit-bootstrap1
   master

me cambio  a la branch master 

`git checkout master`

y hago el merge

`git merge edit-bootstrap1`

es decir, junto lo que tiene la branch edit-bootstrap1 con lo de la branch **master**.

y hago 

       `**git push origin master**`

ahora voy a Pantheon y en Commit logs   

ya  aparece el " commit" 

voy a extend > list > other

y ya  aparece el modulo

             components libraries

ahi mismo lo enable y

listo .


//////////////////////////////////////

                                original editor de texto..linea 410

lun 04 may 2020 15:06:23 -05 

using Git para subir Module Components a Pantheon

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$   git commit -m " subido el module Components 

desde branch edit_bootstrap1"

En la rama edit-bootstrap1

Cambios no rastreados para el commit:

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/admin-toolbar.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/ajax.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/badges.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/buttons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/cards.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ckeditor.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/comment.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/datepicker.css
	
modificado:   

  web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/dropdowns.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/fonts.css


	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/forms.css


	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/grid.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/hero.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/icons.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/input-groups.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/labels.css


	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/list-group.css


	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/media.css


	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/modals.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/navbar.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/off-canvas.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/pagination.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/preview.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/prism.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/scaffolding.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/stream.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/styleguide.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/tabs.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/type.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/utilities.css

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds

/css/waves.css


	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/contrib/bootstrap

/_variables.scss

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components

/init/_variables.scss

	modificado:     web/profiles/contrib/open_social/themes/socialbase/gulpfile.js

	modificado:     web/profiles/contrib/open_social/themes/socialbase/package.json

	borrado:        web/themes/custom/consultas/consultas.info.yml

	borrado:        web/themes/custom/consultas/consultas.theme

Archivos sin seguimiento:

	.ddev/


	master

	web/index.sublime-workspace

	web/modules/contrib/components/

	web/modules/contrib/devel/kint/kint/view/themes/aante-light.css

	web/modules/contrib/devel/kint/kint/view/themes/original.css

	web/modules/contrib/devel/kint/kint/view/themes/solarized-dark.css

	web/modules/contrib/devel/kint/kint/view/themes/solarized.css
	web/modules/contrib/snippets/

	web/modules/snippets/

	web/profiles/contrib/open_social/src/style.scss

	web/profiles/contrib/open_social/themes/socialbase/components/components/admin-toolbar/admin-

toolbar.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/ajax/ajax.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/alerts/alerts.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/badges/badges.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/book/book.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/breadcrumbs

/breadcrumbs.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/buttons/buttons.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/cards/cards.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/chips/chips.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/ckeditor/ckeditor.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/comment/comment.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker


/datepicker.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker

/timepicker.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/dropdowns

/dropdowns.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/file/file.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/forms/forms.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/grid/grid.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/hero/hero.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/icons/icons.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/input-groups/input-

groups.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/jumbotron

/jumbotron.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/labels/labels.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/list-group/list-

group.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/media/media.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/modals/modals.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/navbar/navbar.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/normalize

/normalize.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/off-canvas/off-

canvas.css

	web/profiles/contrib/open_social/themes/socialbase/components/components/pagination/pagination.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/popovers/popovers.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/preview/preview.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/print/print.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/scaffolding/scaffolding.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/stream/stream.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/table-of-contents/toc.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tables/tables.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tablesaw/tablesaw.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tabs/tabs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/type/type.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/utilities/utilities.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/waves/waves.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/wells/wells.css
	web/profiles/contrib/open_social/themes/socialbase/components/layout/layout.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/prism.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/styleguide.css
	web/profiles/contrib/open_social/themes/socialbase/components/theme/fonts.css
	web/profiles/contrib/open_social/themes/socialbase/index.html
	web/profiles/contrib/open_social/themes/socialbase/package-lock.json
	web/sites/all/
	web/sites/default/.gitignore
	web/themes/contrib/bootstrap/starterkits/less/css/component/
	web/themes/contrib/bootstrap/starterkits/less/css/variable-overrides.css
	web/themes/contrib/bootstrap/starterkits/sass/css/
	web/themes/custom/bootstrap_sass/

no se agregaron cambios al commit
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git status
En la rama edit-bootstrap1
Cambios no rastreados para el commit:
  (usa "git add/rm <archivo>..." para actualizar a lo que se le va a hacer commit)
  (usa "git checkout -- <archivo>..." para descartar los cambios en el directorio de trabajo)

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/admin-toolbar.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ajax.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/badges.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/buttons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/cards.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ckeditor.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/comment.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/datepicker.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/dropdowns.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/fonts.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/forms.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/grid.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/hero.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/icons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/input-groups.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/labels.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/list-group.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/media.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/modals.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/navbar.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/off-canvas.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/pagination.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/preview.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/prism.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/scaffolding.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/stream.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/styleguide.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/tabs.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/type.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/utilities.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/waves.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/contrib/bootstrap/_variables.scss
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/init/_variables.scss
	modificado:     web/profiles/contrib/open_social/themes/socialbase/gulpfile.js
	modificado:     web/profiles/contrib/open_social/themes/socialbase/package.json
	borrado:        web/themes/custom/consultas/consultas.info.yml
	borrado:        web/themes/custom/consultas/consultas.theme

Archivos sin seguimiento:
  (usa "git add <archivo>..." para incluirlo a lo que se será confirmado)

	.ddev/
	master
	web/index.sublime-workspace
	web/modules/contrib/components/
	web/modules/contrib/devel/kint/kint/view/themes/aante-light.css
	web/modules/contrib/devel/kint/kint/view/themes/original.css
	web/modules/contrib/devel/kint/kint/view/themes/solarized-dark.css
	web/modules/contrib/devel/kint/kint/view/themes/solarized.css
	web/modules/contrib/snippets/
	web/modules/snippets/
	web/profiles/contrib/open_social/src/style.scss
	web/profiles/contrib/open_social/themes/socialbase/components/components/admin-toolbar/admin-toolbar.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/ajax/ajax.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/alerts/alerts.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/badges/badges.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/book/book.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/breadcrumbs/breadcrumbs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/buttons/buttons.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/cards/cards.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/chips/chips.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/ckeditor/ckeditor.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/comment/comment.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker/datepicker.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker/timepicker.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/dropdowns/dropdowns.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/file/file.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/forms/forms.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/grid/grid.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/hero/hero.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/icons/icons.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/input-groups/input-groups.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/jumbotron/jumbotron.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/labels/labels.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/list-group/list-group.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/media/media.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/modals/modals.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/navbar/navbar.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/normalize/normalize.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/off-canvas/off-canvas.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/pagination/pagination.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/popovers/popovers.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/preview/preview.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/print/print.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/scaffolding/scaffolding.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/stream/stream.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/table-of-contents/toc.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tables/tables.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tablesaw/tablesaw.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tabs/tabs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/type/type.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/utilities/utilities.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/waves/waves.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/wells/wells.css
	web/profiles/contrib/open_social/themes/socialbase/components/layout/layout.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/prism.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/styleguide.css
	web/profiles/contrib/open_social/themes/socialbase/components/theme/fonts.css
	web/profiles/contrib/open_social/themes/socialbase/index.html
	web/profiles/contrib/open_social/themes/socialbase/package-lock.json
	web/sites/all/
	web/sites/default/.gitignore
	web/themes/contrib/bootstrap/starterkits/less/css/component/
	web/themes/contrib/bootstrap/starterkits/less/css/variable-overrides.css
	web/themes/contrib/bootstrap/starterkits/sass/css/
	web/themes/custom/bootstrap_sass/

sin cambios agregados al commit (usa "git add" y/o "git commit -a")




    yo agrego la ruta del module components....


ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git add web/modules/contrib/components/
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git commit -m " subido el module Components desde branch edit_bootstrap1"
[edit-bootstrap1 4714c283a]  subido el module Components desde branch edit_bootstrap1
 12 files changed, 741 insertions(+)
 create mode 100644 web/modules/contrib/components/.gitignore
 create mode 100644 web/modules/contrib/components/LICENSE.txt
 create mode 100644 web/modules/contrib/components/components.info.yml
 create mode 100644 web/modules/contrib/components/components.routing.yml
 create mode 100644 web/modules/contrib/components/components.services.yml
 create mode 100644 web/modules/contrib/components/config/install/components.settings.yml
 create mode 100644 web/modules/contrib/components/config/schema/components.schema.yml
 create mode 100644 web/modules/contrib/components/src/Form/ComponentsSettingsForm.php
 create mode 100644 web/modules/contrib/components/src/Template/Loader/ComponentLibraryLoader.php
 create mode 100644 web/modules/contrib/components/src/Template/TwigExtension.php
 create mode 100644 web/modules/contrib/components/src/Template/TwigNodeTheme.php
 create mode 100644 web/modules/contrib/components/src/Template/TwigThemeTokenParser.php


    escribo de nuevo el ADD a ver que devuelve...y parece que ya agregó todo...

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git add web/modules/contrib/components/


ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git commit -am " subido el module Components desde branch edit_bootstrap1"
[edit-bootstrap1 91a5f8b90]  subido el module Components desde branch edit_bootstrap1
 37 files changed, 128 insertions(+), 487 deletions(-)
 delete mode 100644 web/themes/custom/consultas/consultas.info.yml
 delete mode 100644 web/themes/custom/consultas/consultas.theme

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git status
En la rama edit-bootstrap1
Cambios no rastreados para el commit:
  (usa "git add/rm <archivo>..." para actualizar a lo que se le va a hacer commit)
  (usa "git checkout -- <archivo>..." para descartar los cambios en el directorio de trabajo)

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/admin-toolbar.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ajax.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/badges.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/buttons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/cards.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ckeditor.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/comment.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/datepicker.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/dropdowns.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/fonts.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/forms.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/grid.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/hero.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/icons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/input-groups.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/labels.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/list-group.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/media.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/modals.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/navbar.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/off-canvas.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/pagination.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/preview.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/prism.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/scaffolding.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/stream.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/styleguide.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/tabs.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/type.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/utilities.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/waves.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/contrib/bootstrap/_variables.scss
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/init/_variables.scss
	modificado:     web/profiles/contrib/open_social/themes/socialbase/gulpfile.js
	modificado:     web/profiles/contrib/open_social/themes/socialbase/package.json
	borrado:        web/themes/custom/consultas/consultas.info.yml
	borrado:        web/themes/custom/consultas/consultas.theme

Archivos sin seguimiento:
  (usa "git add <archivo>..." para incluirlo a lo que se será confirmado)

	.ddev/
	master
	web/index.sublime-workspace
	web/modules/contrib/devel/kint/kint/view/themes/aante-light.css
	web/modules/contrib/devel/kint/kint/view/themes/original.css
	web/modules/contrib/devel/kint/kint/view/themes/solarized-dark.css
	web/modules/contrib/devel/kint/kint/view/themes/solarized.css
	web/modules/contrib/snippets/
	web/modules/snippets/
	web/profiles/contrib/open_social/src/style.scss
	web/profiles/contrib/open_social/themes/socialbase/components/components/admin-toolbar/admin-toolbar.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/ajax/ajax.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/alerts/alerts.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/badges/badges.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/book/book.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/breadcrumbs/breadcrumbs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/buttons/buttons.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/cards/cards.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/chips/chips.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/ckeditor/ckeditor.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/comment/comment.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker/datepicker.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker/timepicker.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/dropdowns/dropdowns.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/file/file.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/forms/forms.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/grid/grid.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/hero/hero.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/icons/icons.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/input-groups/input-groups.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/jumbotron/jumbotron.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/labels/labels.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/list-group/list-group.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/media/media.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/modals/modals.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/navbar/navbar.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/normalize/normalize.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/off-canvas/off-canvas.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/pagination/pagination.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/popovers/popovers.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/preview/preview.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/print/print.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/scaffolding/scaffolding.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/stream/stream.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/table-of-contents/toc.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tables/tables.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tablesaw/tablesaw.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tabs/tabs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/type/type.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/utilities/utilities.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/waves/waves.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/wells/wells.css
	web/profiles/contrib/open_social/themes/socialbase/components/layout/layout.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/prism.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/styleguide.css
	web/profiles/contrib/open_social/themes/socialbase/components/theme/fonts.css
	web/profiles/contrib/open_social/themes/socialbase/index.html
	web/profiles/contrib/open_social/themes/socialbase/package-lock.json
	web/sites/all/
	web/sites/default/.gitignore
	web/themes/contrib/bootstrap/starterkits/less/css/component/
	web/themes/contrib/bootstrap/starterkits/less/css/variable-overrides.css
	web/themes/contrib/bootstrap/starterkits/sass/css/
	web/themes/custom/bootstrap_sass/

sin cambios agregados al commit (usa "git add" y/o "git commit -a")
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git add web/modules/contrib/components/
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ 


voy al dashborad de PANTHEON  a ver si aparece el Git commit.....pero no aparece...

re-load el dashboard y no aparece..y esta en modo git.

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git commit -am " subido el module Components desde branch edit_bootstrap1"
[edit-bootstrap1 91a5f8b90]  subido el module Components desde branch edit_bootstrap1
 37 files changed, 128 insertions(+), 487 deletions(-)
 delete mode 100644 web/themes/custom/consultas/consultas.info.yml
 delete mode 100644 web/themes/custom/consultas/consultas.theme

pero faltaba , el git push.....lo hago y 


ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git push origin master
codeserver.dev.3c7a59bc-6093-4@codeserver.dev.3c7a59bc-6093-4153-a967-9858500a2c10.drush.in's password: 
Everything up-to-date


no se ve nada en dashboard..aun...




ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git push origin master
codeserver.dev.3c7a59bc-6093-4@codeserver.dev.3c7a59bc-6093-4153-a967-9858500a2c10.drush.in's password: 
Everything up-to-date


    ### pero , que pasa ?...que en Sublime  Text estoy en otra rama ..en edit-bootstrap1...ahi es donde estoy haciendo los cambios..

  debo entonces hacer una merge desde edit-bootstrap1 a la rama MASTER que es la que yo cloné desde PANTHEON y 

    luego entonces si  hacer el GIT PUSH ORIGIN MASTER	.....

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git branch

* edit-bootstrap1

  master

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git branch master

fatal: Una rama llamada 'master' ya existe.

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git checkout master

Cambiado a rama 'master'

Tu rama está actualizada con 'origin/master'.

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git branch

  edit-bootstrap1

* master

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git merge edit-bootstrap1

Actualizando eb1d0fd34..91a5f8b90

Fast-forward

 web/modules/contrib/components/.gitignore          |   1 +

 web/modules/contrib/components/LICENSE.txt         | 339 +++++++++++++++++++++

 web/modules/contrib/components/components.info.yml |  10 +

 .../contrib/components/components.routing.yml      |   7 +

 .../contrib/components/components.services.yml     |  12 +

 .../config/install/components.settings.yml         |   1 +

 .../components/config/schema/components.schema.yml |   7 +

 .../components/src/Form/ComponentsSettingsForm.php |  66 ++++

 .../src/Template/Loader/ComponentLibraryLoader.php | 114 +++++++

 .../components/src/Template/TwigExtension.php      |  95 ++++++

 .../components/src/Template/TwigNodeTheme.php      |  36 +++

 .../src/Template/TwigThemeTokenParser.php          |  53 ++++

 .../components/asset-builds/css/admin-toolbar.css  |   8 +-

 .../components/asset-builds/css/ajax.css           |  20 +-

 .../components/asset-builds/css/badges.css         |  13 +-

 .../components/asset-builds/css/buttons.css        |  19 +-

 .../components/asset-builds/css/cards.css          |  31 +-

 .../components/asset-builds/css/ckeditor.css       |  18 +-

 .../components/asset-builds/css/comment.css        |   6 +-

 .../components/asset-builds/css/datepicker.css     |   2 +-

 .../components/asset-builds/css/dropdowns.css      |   6 +-

 .../components/asset-builds/css/fonts.css          |  12 +-

 .../components/asset-builds/css/forms.css          |  32 +-

 .../components/asset-builds/css/grid.css           | 154 +++-------

 .../components/asset-builds/css/hero.css           |  19 +-

 .../components/asset-builds/css/icons.css          |   2 +-

 .../components/asset-builds/css/input-groups.css   |   1 -

 .../components/asset-builds/css/labels.css         |   4 +-

 .../components/asset-builds/css/list-group.css     |   2 +-

 .../components/asset-builds/css/media.css          |  21 +-

 .../components/asset-builds/css/modals.css         |   5 -

 .../components/asset-builds/css/navbar.css         |  14 +-

 .../components/asset-builds/css/off-canvas.css     |  13 +-

 .../components/asset-builds/css/pagination.css     |   1 -

 .../components/asset-builds/css/preview.css        |   3 +-

 .../components/asset-builds/css/prism.css          |   1 -

 .../components/asset-builds/css/scaffolding.css    |   4 +-

 .../components/asset-builds/css/stream.css         |   1 -

 .../components/asset-builds/css/styleguide.css     |   2 -

 .../components/asset-builds/css/tabs.css           |  12 +-

 .../components/asset-builds/css/type.css           |   9 +-

 .../components/asset-builds/css/utilities.css      |   4 -

 .../components/asset-builds/css/waves.css          |  13 +-

 .../components/contrib/bootstrap/_variables.scss   |   2 +-

 .../socialbase/components/init/_variables.scss     |   2 +-

 .../open_social/themes/socialbase/gulpfile.js      |   2 +-

 .../open_social/themes/socialbase/package.json     |   2 +-

 web/themes/custom/consultas/consultas.info.yml     |  10 -

 web/themes/custom/consultas/consultas.theme        | 145 ---------

 49 files changed, 869 insertions(+), 487 deletions(-)

 create mode 100644 web/modules/contrib/components/.gitignore

 create mode 100644 web/modules/contrib/components/LICENSE.txt

 create mode 100644 web/modules/contrib/components/components.info.yml

 create mode 100644 web/modules/contrib/components/components.routing.yml

 create mode 100644 web/modules/contrib/components/components.services.yml

 create mode 100644 web/modules/contrib/components/config/install/components.settings.yml

 create mode 100644 web/modules/contrib/components/config/schema/components.schema.yml

 create mode 100644 web/modules/contrib/components/src/Form/ComponentsSettingsForm.php

 create mode 100644 web/modules/contrib/components/src/Template/Loader/ComponentLibraryLoader.php

 create mode 100644 web/modules/contrib/components/src/Template/TwigExtension.php

 create mode 100644 web/modules/contrib/components/src/Template/TwigNodeTheme.php

 create mode 100644 web/modules/contrib/components/src/Template/TwigThemeTokenParser.php

 delete mode 100644 web/themes/custom/consultas/consultas.info.yml

 delete mode 100644 web/themes/custom/consultas/consultas.theme

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git push origin master

codeserver.dev.3c7a59bc-6093-4@codeserver.dev.3c7a59bc-6093-4153-a967-9858500a2c10.drush.in's password: 

Contando objetos: 74, listo.

Delta compression using up to 8 threads.

Comprimiendo objetos: 100% (67/67), listo.

Escribiendo objetos: 100% (74/74), 14.86 KiB | 2.97 MiB/s, listo.

Total 74 (delta 45), reused 0 (delta 0)

To ssh://codeserver.dev.3c7a59bc-6093-4153-a967-9858500a2c10.drush.in:2222/~/repository.git

   eb1d0fd34..91a5f8b90  master -> master

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ 


ahora si voy al browser , a l  dashboard y en el "commit log   " en  consultas ya aparece el commit  

con el mensaje "

   "subido el module componentes desde edit-bootstrap1   "  ..bien...

        y ahora voy a mirar en el site consultas en browser  en menu EXTEND  , list ,  y aparece en : 

other 

     Other

     Installed
	Name                  	Description
	
    Component Libraries       Registers “component libraries” defined in modules and themes with the Twig system


  eso es !  ahi está....listo..!

   fin


con drupal console tambien se puede instalar un module 
  

°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°




lun 04 may 2020 15:06:23 -05 

using Git para subir Module Components a Pantheon

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git commit -m " subido el module Components desde branch edit_bootstrap1"
En la rama edit-bootstrap1
Cambios no rastreados para el commit:
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/admin-toolbar.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ajax.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/badges.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/buttons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/cards.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ckeditor.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/comment.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/datepicker.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/dropdowns.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/fonts.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/forms.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/grid.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/hero.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/icons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/input-groups.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/labels.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/list-group.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/media.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/modals.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/navbar.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/off-canvas.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/pagination.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/preview.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/prism.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/scaffolding.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/stream.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/styleguide.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/tabs.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/type.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/utilities.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/waves.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/contrib/bootstrap/_variables.scss
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/init/_variables.scss
	modificado:     web/profiles/contrib/open_social/themes/socialbase/gulpfile.js
	modificado:     web/profiles/contrib/open_social/themes/socialbase/package.json
	borrado:        web/themes/custom/consultas/consultas.info.yml
	borrado:        web/themes/custom/consultas/consultas.theme

Archivos sin seguimiento:
	.ddev/
	master
	web/index.sublime-workspace
	web/modules/contrib/components/
	web/modules/contrib/devel/kint/kint/view/themes/aante-light.css
	web/modules/contrib/devel/kint/kint/view/themes/original.css
	web/modules/contrib/devel/kint/kint/view/themes/solarized-dark.css
	web/modules/contrib/devel/kint/kint/view/themes/solarized.css
	web/modules/contrib/snippets/
	web/modules/snippets/
	web/profiles/contrib/open_social/src/style.scss
	web/profiles/contrib/open_social/themes/socialbase/components/components/admin-toolbar/admin-toolbar.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/ajax/ajax.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/alerts/alerts.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/badges/badges.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/book/book.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/breadcrumbs/breadcrumbs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/buttons/buttons.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/cards/cards.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/chips/chips.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/ckeditor/ckeditor.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/comment/comment.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker/datepicker.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker/timepicker.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/dropdowns/dropdowns.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/file/file.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/forms/forms.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/grid/grid.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/hero/hero.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/icons/icons.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/input-groups/input-groups.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/jumbotron/jumbotron.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/labels/labels.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/list-group/list-group.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/media/media.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/modals/modals.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/navbar/navbar.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/normalize/normalize.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/off-canvas/off-canvas.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/pagination/pagination.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/popovers/popovers.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/preview/preview.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/print/print.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/scaffolding/scaffolding.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/stream/stream.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/table-of-contents/toc.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tables/tables.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tablesaw/tablesaw.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tabs/tabs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/type/type.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/utilities/utilities.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/waves/waves.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/wells/wells.css
	web/profiles/contrib/open_social/themes/socialbase/components/layout/layout.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/prism.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/styleguide.css
	web/profiles/contrib/open_social/themes/socialbase/components/theme/fonts.css
	web/profiles/contrib/open_social/themes/socialbase/index.html
	web/profiles/contrib/open_social/themes/socialbase/package-lock.json
	web/sites/all/
	web/sites/default/.gitignore
	web/themes/contrib/bootstrap/starterkits/less/css/component/
	web/themes/contrib/bootstrap/starterkits/less/css/variable-overrides.css
	web/themes/contrib/bootstrap/starterkits/sass/css/
	web/themes/custom/bootstrap_sass/

no se agregaron cambios al commit
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git status
En la rama edit-bootstrap1
Cambios no rastreados para el commit:
  (usa "git add/rm <archivo>..." para actualizar a lo que se le va a hacer commit)
  (usa "git checkout -- <archivo>..." para descartar los cambios en el directorio de trabajo)

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/admin-toolbar.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ajax.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/badges.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/buttons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/cards.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ckeditor.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/comment.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/datepicker.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/dropdowns.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/fonts.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/forms.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/grid.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/hero.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/icons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/input-groups.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/labels.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/list-group.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/media.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/modals.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/navbar.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/off-canvas.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/pagination.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/preview.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/prism.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/scaffolding.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/stream.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/styleguide.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/tabs.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/type.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/utilities.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/waves.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/contrib/bootstrap/_variables.scss
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/init/_variables.scss
	modificado:     web/profiles/contrib/open_social/themes/socialbase/gulpfile.js
	modificado:     web/profiles/contrib/open_social/themes/socialbase/package.json
	borrado:        web/themes/custom/consultas/consultas.info.yml
	borrado:        web/themes/custom/consultas/consultas.theme

Archivos sin seguimiento:
  (usa "git add <archivo>..." para incluirlo a lo que se será confirmado)

	.ddev/
	master
	web/index.sublime-workspace
	web/modules/contrib/components/
	web/modules/contrib/devel/kint/kint/view/themes/aante-light.css
	web/modules/contrib/devel/kint/kint/view/themes/original.css
	web/modules/contrib/devel/kint/kint/view/themes/solarized-dark.css
	web/modules/contrib/devel/kint/kint/view/themes/solarized.css
	web/modules/contrib/snippets/
	web/modules/snippets/
	web/profiles/contrib/open_social/src/style.scss
	web/profiles/contrib/open_social/themes/socialbase/components/components/admin-toolbar/admin-toolbar.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/ajax/ajax.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/alerts/alerts.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/badges/badges.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/book/book.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/breadcrumbs/breadcrumbs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/buttons/buttons.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/cards/cards.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/chips/chips.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/ckeditor/ckeditor.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/comment/comment.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker/datepicker.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker/timepicker.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/dropdowns/dropdowns.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/file/file.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/forms/forms.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/grid/grid.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/hero/hero.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/icons/icons.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/input-groups/input-groups.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/jumbotron/jumbotron.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/labels/labels.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/list-group/list-group.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/media/media.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/modals/modals.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/navbar/navbar.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/normalize/normalize.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/off-canvas/off-canvas.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/pagination/pagination.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/popovers/popovers.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/preview/preview.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/print/print.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/scaffolding/scaffolding.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/stream/stream.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/table-of-contents/toc.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tables/tables.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tablesaw/tablesaw.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tabs/tabs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/type/type.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/utilities/utilities.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/waves/waves.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/wells/wells.css
	web/profiles/contrib/open_social/themes/socialbase/components/layout/layout.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/prism.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/styleguide.css
	web/profiles/contrib/open_social/themes/socialbase/components/theme/fonts.css
	web/profiles/contrib/open_social/themes/socialbase/index.html
	web/profiles/contrib/open_social/themes/socialbase/package-lock.json
	web/sites/all/
	web/sites/default/.gitignore
	web/themes/contrib/bootstrap/starterkits/less/css/component/
	web/themes/contrib/bootstrap/starterkits/less/css/variable-overrides.css
	web/themes/contrib/bootstrap/starterkits/sass/css/
	web/themes/custom/bootstrap_sass/

sin cambios agregados al commit (usa "git add" y/o "git commit -a")




    yo agrego la ruta del module components....


ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git add web/modules/contrib/components/
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git commit -m " subido el module Components desde branch edit_bootstrap1"
[edit-bootstrap1 4714c283a]  subido el module Components desde branch edit_bootstrap1
 12 files changed, 741 insertions(+)
 create mode 100644 web/modules/contrib/components/.gitignore
 create mode 100644 web/modules/contrib/components/LICENSE.txt
 create mode 100644 web/modules/contrib/components/components.info.yml
 create mode 100644 web/modules/contrib/components/components.routing.yml
 create mode 100644 web/modules/contrib/components/components.services.yml
 create mode 100644 web/modules/contrib/components/config/install/components.settings.yml
 create mode 100644 web/modules/contrib/components/config/schema/components.schema.yml
 create mode 100644 web/modules/contrib/components/src/Form/ComponentsSettingsForm.php
 create mode 100644 web/modules/contrib/components/src/Template/Loader/ComponentLibraryLoader.php
 create mode 100644 web/modules/contrib/components/src/Template/TwigExtension.php
 create mode 100644 web/modules/contrib/components/src/Template/TwigNodeTheme.php
 create mode 100644 web/modules/contrib/components/src/Template/TwigThemeTokenParser.php


    escribo de nuevo el ADD a ver que devuelve...y parece que ya agregó todo...

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git add web/modules/contrib/components/


ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git commit -am " subido el module Components desde branch edit_bootstrap1"
[edit-bootstrap1 91a5f8b90]  subido el module Components desde branch edit_bootstrap1
 37 files changed, 128 insertions(+), 487 deletions(-)
 delete mode 100644 web/themes/custom/consultas/consultas.info.yml
 delete mode 100644 web/themes/custom/consultas/consultas.theme

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git status
En la rama edit-bootstrap1
Cambios no rastreados para el commit:
  (usa "git add/rm <archivo>..." para actualizar a lo que se le va a hacer commit)
  (usa "git checkout -- <archivo>..." para descartar los cambios en el directorio de trabajo)

	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/admin-toolbar.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ajax.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/badges.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/buttons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/cards.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/ckeditor.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/comment.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/datepicker.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/dropdowns.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/fonts.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/forms.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/grid.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/hero.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/icons.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/input-groups.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/labels.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/list-group.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/media.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/modals.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/navbar.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/off-canvas.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/pagination.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/preview.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/prism.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/scaffolding.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/stream.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/styleguide.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/tabs.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/type.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/utilities.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/asset-builds/css/waves.css
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/contrib/bootstrap/_variables.scss
	modificado:     web/profiles/contrib/open_social/themes/socialbase/components/init/_variables.scss
	modificado:     web/profiles/contrib/open_social/themes/socialbase/gulpfile.js
	modificado:     web/profiles/contrib/open_social/themes/socialbase/package.json
	borrado:        web/themes/custom/consultas/consultas.info.yml
	borrado:        web/themes/custom/consultas/consultas.theme

Archivos sin seguimiento:
  (usa "git add <archivo>..." para incluirlo a lo que se será confirmado)

	.ddev/
	master
	web/index.sublime-workspace
	web/modules/contrib/devel/kint/kint/view/themes/aante-light.css
	web/modules/contrib/devel/kint/kint/view/themes/original.css
	web/modules/contrib/devel/kint/kint/view/themes/solarized-dark.css
	web/modules/contrib/devel/kint/kint/view/themes/solarized.css
	web/modules/contrib/snippets/
	web/modules/snippets/
	web/profiles/contrib/open_social/src/style.scss
	web/profiles/contrib/open_social/themes/socialbase/components/components/admin-toolbar/admin-toolbar.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/ajax/ajax.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/alerts/alerts.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/badges/badges.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/book/book.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/breadcrumbs/breadcrumbs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/buttons/buttons.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/cards/cards.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/chips/chips.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/ckeditor/ckeditor.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/comment/comment.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker/datepicker.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/datepicker/timepicker.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/dropdowns/dropdowns.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/file/file.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/forms/forms.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/grid/grid.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/hero/hero.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/icons/icons.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/input-groups/input-groups.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/jumbotron/jumbotron.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/labels/labels.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/list-group/list-group.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/media/media.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/modals/modals.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/navbar/navbar.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/normalize/normalize.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/off-canvas/off-canvas.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/pagination/pagination.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/popovers/popovers.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/preview/preview.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/print/print.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/scaffolding/scaffolding.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/stream/stream.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/table-of-contents/toc.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tables/tables.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tablesaw/tablesaw.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/tabs/tabs.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/type/type.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/utilities/utilities.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/waves/waves.css
	web/profiles/contrib/open_social/themes/socialbase/components/components/wells/wells.css
	web/profiles/contrib/open_social/themes/socialbase/components/layout/layout.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/prism.css
	web/profiles/contrib/open_social/themes/socialbase/components/styleguide/styleguide.css
	web/profiles/contrib/open_social/themes/socialbase/components/theme/fonts.css
	web/profiles/contrib/open_social/themes/socialbase/index.html
	web/profiles/contrib/open_social/themes/socialbase/package-lock.json
	web/sites/all/
	web/sites/default/.gitignore
	web/themes/contrib/bootstrap/starterkits/less/css/component/
	web/themes/contrib/bootstrap/starterkits/less/css/variable-overrides.css
	web/themes/contrib/bootstrap/starterkits/sass/css/
	web/themes/custom/bootstrap_sass/

sin cambios agregados al commit (usa "git add" y/o "git commit -a")
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git add web/modules/contrib/components/
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ 


voy al dashborad de PANTHEON  a ver si aparece el Git commit.....pero no aparece...

re-load el dashboard y no aparece..y esta en modo git.

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git commit -am " subido el module Components desde branch edit_bootstrap1"
[edit-bootstrap1 91a5f8b90]  subido el module Components desde branch edit_bootstrap1
 37 files changed, 128 insertions(+), 487 deletions(-)
 delete mode 100644 web/themes/custom/consultas/consultas.info.yml
 delete mode 100644 web/themes/custom/consultas/consultas.theme

pero faltaba , el git push.....lo hago y 


ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git push origin master
codeserver.dev.3c7a59bc-6093-4@codeserver.dev.3c7a59bc-6093-4153-a967-9858500a2c10.drush.in's password: 
Everything up-to-date


no se ve nada en dashboard..aun...




ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git push origin master
codeserver.dev.3c7a59bc-6093-4@codeserver.dev.3c7a59bc-6093-4153-a967-9858500a2c10.drush.in's password: 
Everything up-to-date


    pero , que pasa ?...que en Sublime  Text estoy en otra rama ..en edit-bootstrap1...ahi es donde estoy haciendo los cambios..

  debo entonces hacer una merge desde edit-bootstrap1 a la rama MASTER que es la que yo cloné desde PANTHEON y 

    luego entonces si  hacer el GIT PUSH ORIGIN MASTER	.....

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git branch
* edit-bootstrap1
  master
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git branch master
fatal: Una rama llamada 'master' ya existe.
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git checkout master
Cambiado a rama 'master'
Tu rama está actualizada con 'origin/master'.
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git branch
  edit-bootstrap1
* master
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git merge edit-bootstrap1
Actualizando eb1d0fd34..91a5f8b90
Fast-forward
 web/modules/contrib/components/.gitignore          |   1 +
 web/modules/contrib/components/LICENSE.txt         | 339 +++++++++++++++++++++
 web/modules/contrib/components/components.info.yml |  10 +
 .../contrib/components/components.routing.yml      |   7 +
 .../contrib/components/components.services.yml     |  12 +
 .../config/install/components.settings.yml         |   1 +
 .../components/config/schema/components.schema.yml |   7 +
 .../components/src/Form/ComponentsSettingsForm.php |  66 ++++
 .../src/Template/Loader/ComponentLibraryLoader.php | 114 +++++++
 .../components/src/Template/TwigExtension.php      |  95 ++++++
 .../components/src/Template/TwigNodeTheme.php      |  36 +++
 .../src/Template/TwigThemeTokenParser.php          |  53 ++++
 .../components/asset-builds/css/admin-toolbar.css  |   8 +-
 .../components/asset-builds/css/ajax.css           |  20 +-
 .../components/asset-builds/css/badges.css         |  13 +-
 .../components/asset-builds/css/buttons.css        |  19 +-
 .../components/asset-builds/css/cards.css          |  31 +-
 .../components/asset-builds/css/ckeditor.css       |  18 +-
 .../components/asset-builds/css/comment.css        |   6 +-
 .../components/asset-builds/css/datepicker.css     |   2 +-
 .../components/asset-builds/css/dropdowns.css      |   6 +-
 .../components/asset-builds/css/fonts.css          |  12 +-
 .../components/asset-builds/css/forms.css          |  32 +-
 .../components/asset-builds/css/grid.css           | 154 +++-------
 .../components/asset-builds/css/hero.css           |  19 +-
 .../components/asset-builds/css/icons.css          |   2 +-
 .../components/asset-builds/css/input-groups.css   |   1 -
 .../components/asset-builds/css/labels.css         |   4 +-
 .../components/asset-builds/css/list-group.css     |   2 +-
 .../components/asset-builds/css/media.css          |  21 +-
 .../components/asset-builds/css/modals.css         |   5 -
 .../components/asset-builds/css/navbar.css         |  14 +-
 .../components/asset-builds/css/off-canvas.css     |  13 +-
 .../components/asset-builds/css/pagination.css     |   1 -
 .../components/asset-builds/css/preview.css        |   3 +-
 .../components/asset-builds/css/prism.css          |   1 -
 .../components/asset-builds/css/scaffolding.css    |   4 +-
 .../components/asset-builds/css/stream.css         |   1 -
 .../components/asset-builds/css/styleguide.css     |   2 -
 .../components/asset-builds/css/tabs.css           |  12 +-
 .../components/asset-builds/css/type.css           |   9 +-
 .../components/asset-builds/css/utilities.css      |   4 -
 .../components/asset-builds/css/waves.css          |  13 +-
 .../components/contrib/bootstrap/_variables.scss   |   2 +-
 .../socialbase/components/init/_variables.scss     |   2 +-
 .../open_social/themes/socialbase/gulpfile.js      |   2 +-
 .../open_social/themes/socialbase/package.json     |   2 +-
 web/themes/custom/consultas/consultas.info.yml     |  10 -
 web/themes/custom/consultas/consultas.theme        | 145 ---------
 49 files changed, 869 insertions(+), 487 deletions(-)
 create mode 100644 web/modules/contrib/components/.gitignore
 create mode 100644 web/modules/contrib/components/LICENSE.txt
 create mode 100644 web/modules/contrib/components/components.info.yml
 create mode 100644 web/modules/contrib/components/components.routing.yml
 create mode 100644 web/modules/contrib/components/components.services.yml
 create mode 100644 web/modules/contrib/components/config/install/components.settings.yml
 create mode 100644 web/modules/contrib/components/config/schema/components.schema.yml
 create mode 100644 web/modules/contrib/components/src/Form/ComponentsSettingsForm.php
 create mode 100644 web/modules/contrib/components/src/Template/Loader/ComponentLibraryLoader.php
 create mode 100644 web/modules/contrib/components/src/Template/TwigExtension.php
 create mode 100644 web/modules/contrib/components/src/Template/TwigNodeTheme.php
 create mode 100644 web/modules/contrib/components/src/Template/TwigThemeTokenParser.php
 delete mode 100644 web/themes/custom/consultas/consultas.info.yml
 delete mode 100644 web/themes/custom/consultas/consultas.theme
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ git push origin master
codeserver.dev.3c7a59bc-6093-4@codeserver.dev.3c7a59bc-6093-4153-a967-9858500a2c10.drush.in's password: 
Contando objetos: 74, listo.
Delta compression using up to 8 threads.
Comprimiendo objetos: 100% (67/67), listo.
Escribiendo objetos: 100% (74/74), 14.86 KiB | 2.97 MiB/s, listo.
Total 74 (delta 45), reused 0 (delta 0)
To ssh://codeserver.dev.3c7a59bc-6093-4153-a967-9858500a2c10.drush.in:2222/~/repository.git
   eb1d0fd34..91a5f8b90  master -> master
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ 


ahora si voy al browser , a l  dashboard y en el "commit log   " en  consultas ya aparece el commit  con el mensaje "

   "subido el module componentes desde edit-bootstrap1   "  ..bien...

        y ahora voy a mirar en el site consultas en browser  en menu EXTEND  , list ,  y aparece en : other 

     Other

     Installed
	Name                  	Description
	
    Component Libraries       Registers “component libraries” defined in modules and themes with the Twig system


  eso es !  ahi está....listo..!

   fin


con drupal copnsole tambien se puede instalar un module 
  















