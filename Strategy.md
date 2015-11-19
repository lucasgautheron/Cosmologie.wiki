## Source data
The source files are XML files respecting the format specified in https://github.com/lucasgautheron/Cosmologie/wiki/Data

* data/events.xml
* data/contents.xml
* data/ressources.xml

## HTML Generation

The HTML code is generated according to a XSTL stylesheet 

* layout.xsl

The output files are stored into the following directories : 

* output/
* output/contents
* output/ressources

For now the update is manual and requires to execute the following command : 

    $ php compile.php

Target cache generation strategy :
* Manual (local)
* Git pull webhook triggered (server)

