Este es el segundo paso del [how-to](https://github.com/computadorescol/open_social_living_style_guide#how-to) del readme.md

esta en cuaderno 21 , pagina 20181 a 2085 ..solved..!!




Clone this repo 


`git clone git@github.com:left23/open_social_living_style_guide.git demo `


into your **/custom /theme** folder 


(*Note: the theme name **Demo**). 

Set as **default** theme .


    _sinopsis_ (breve resumen)

ante el error de  no existe repo , la solución fué crear la autehtication de ssh en github en mi cuenta 

de computadorescol y luego hacer el comando git clone.



Para realizar este paso que parecía fácil ya que es un clone de un file , me llevó a investigar lo que 

a  continuación escribo. y me tomó 2 dias.

cuando hice el git clone  me dió un error : 

" repository doesn't exists "..fui a github.com/left23 y ya no está el repo.

entonces pensé hasta aqui llegaron las buenas intenciones..

pensé :

el repo desde donde se va a clonar es de hace 2 años puede que hayan ocurrido algunas cosas asi :

a- se incluyó el style_guide en socialbase en la ultima update.

b- cambiaron la ruta a goalgorilla/opensocial_living_style_guide  porque alli veo que estan todos los

files, incluyendo el gulpfile.js

Entonces buscando en duckduck  hallo el post www.code.i-harness.com/es/q/14455oe

donde examina varias alternativas del error que esta vez es.."..fatal: no se pudo crear arbol de 

trabajo. Permiso denegado "



dice : 

     Enfrenté el mismo problema con GitHub . Es fácil de resolver.

    Genere una clave SSH en su computadora como se describe aquí: Generando claves SSH .
    Inicie sesión en su cuenta GitHub : GitHub Login .
    En su cuenta, agregue la clave SSH recién generada: las claves SSH de mi cuenta .
    Intenta nuevamente git clone el proyecto. 

guiandome por este post hice asi :

en    https://help.github.com/././authenticating with github

los pasos son :

verificar si tengo ssh keys ..

en terminal escribir :  

    `$ ls -al ~/.ssh`

**Lists the files in your .ssh directory**, if they exist

Check the directory listing to see if you already have a public SSH key. By default, the filenames of 

the public keys are one of the following:

    id_rsa.pub

    id_ecdsa.pub

    id_ed25519.pub

luego de esto : 

### ****Generating a new SSH key****

    en Open Terminal.

    Paste the text below, substituting in your GitHub email address.

    `$ ssh-keygen -t rsa -b 4096 -C "computadorescol@gmail.com"`

    This creates a new ssh key, using the provided email as a label.

     **Generating public/private rsa key pair**.

    When you're prompted to "Enter a file in which to save the key," press Enter.

        This accepts the **default** file location.

     Enter a file in which to save the key (/home/you/.ssh/id_rsa): [Press enter]

    At the prompt, type a secure passphrase. For more information, see "Working with SSH key passphrases".

    > Enter passphrase (empty for no passphrase): [Type a passphrase]

    > Enter same passphrase again: [Type passphrase again]
  
aqui yo no puse niguna passphrase solo enter , es decir, quedó vacio , sin clave.


      Adding your SSH key to the ssh-agent

Before adding a new SSH key to the ssh-agent to manage your keys, you should have checked for existing 

SSH keys and generated a new SSH key.

    Start the ssh-agent in the background.

    $ `eval "$(ssh-agent -s)"`
       output
    > Agent pid 59566

    Add your SSH private key to the ssh-agent. If you created your key with a different name, or if you are adding an existing key that has a different name, replace id_rsa in the command with the name of your private key file.

    $ ssh-add ~/.ssh/id_rsa

 Adding a new SSH key to your GitHub account

  Copy the SSH key to your clipboard.

If your SSH key file has a different name than the example code, modify the filename to match your 
current setup. When copying your key, don't add any newlines or whitespace.

      `$ sudo apt-get install xclip`

    **Downloads and installs xclip.**

$ ``xclip -sel clip < ~/.ssh/id_rsa.pub``

 **Copies the contents of the id_rsa.pub file to your clipboard**

In the upper-right corner of any page, click your profile photo, then click **Settings**. 

In the user settings sidebar, click **SSH and GPG keys**

                           Click New SSH key



In the "Title" field, add a **descriptive** label for the new key. 

For example, if you're using a personal Mac, you might call this key "Personal MacBook Air".

**Paste** your key into the "Key" field. 

Click Add SSH key. button. green.

el output es :+1: 
              disco 40 - opensocial
              6c:4c:3c......fe:83
              added 6 may 2020  12 :20 pm


luego de esto, verificar o probar test la conection 

en terminal escribo 

         `ssh -T git@github.com`

output :+1:  

hi computadorescol . you've succesfully authenticated.

luego de estar registrado ya la authenticacion 

**cierro el terminal y vuelvo a abrirlo.  este paso es clave.**

en terminal intento de nuevo git clone

voy al folder custom en la ruta

         consultas/web/themes/custom

y escribo 


`git clone git@github.com:left23/open_social_living_style_guide.git demo`

e inicia la descarga .  ok

listo. clonó el repo ..

apunte :   

para mañana ingresar de nuevo y clonar ...es necesario verificar el authentication y cerrar el terminal 

y abrirlo de nuevo.  si no se hace dá error de permissionkey.

**Error: Permission denied (publickey**)

You should verify your connection by typing:

            `$ ssh -T git@github.com`

> Hi username! You've successfully authenticated..

Verify that you have a private key generated and loaded into SSH. If you're using OpenSSH 6.7 or older:

# start the ssh-agent in the background

    `$ eval "$(ssh-agent -s)"`

> Agent pid 59566

    `$ ssh-add -l`

   output :

> 2048 a0:dd:42:3c:5a:9d:e4:2a:21:52:4e:78:07:6e:c8:4d /Users/you/.ssh/id_rsa (RSA

cerrar el terminal y  abrirlo de nuevo.















