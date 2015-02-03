Available widget (in php):

* **input**: simple input html element; default widget; can be used for numeric or text element;
* **password**: simple input html element with hidden content
* **textarea**: textarea html element; can be used for long text fields
* **checkbox**: a checkbox for true/false fields; it can be sued for int fields storing 1 as true and 0 ad false
* **date** **datetime** and **time**: manage date field (check datetime)
* **file**: file uploader
* **picture**: picture uploader (included resizing). some variables in aParam allows to define if the thumbnails will be generated
* **html**: wyswyg html editor
* **select**: select html element, in the fields 'voc_val' elements will be defined the key and the value of the select element; it can be used for numeric or text fields
* **select_nm**: select multiple values. in the fields 'voc_val' elements will be defined the key and the value of the select element; it can be used for numeric or text fields
* **multiselect**: hyerarchical select values:  in the fields 'voc_val' elements will be defined the key and the value of the select element; it can be used for numeric or text fields
* **geo**: Geographical point (saved by default as geojson text in the field). At the moment there are no custom parameters available.

Some fields require custom parameters to be added in the dbmng_field.param column in json format.

* **select_nm**: 
 * 'out_type': 'select' or 'checkbox' 
 * 'table_nm': name of the n_m table
 * 'field_nm': name of the foreign key in the n_m table


We are planning to implement the following widget:
* **geo_point**, **geo_line**, **geo_polygon**: adding a geometry field using leaflets