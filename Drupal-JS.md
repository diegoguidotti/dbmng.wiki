To install the JS version on Drupal:
* add the jQuery update module

from withing drupal use

``` php
$html.= dbmng_crud_js( $id_table, array('inline'=>1, 'auto_edit'=>1) );
```