Available widget:
* **input**: simple input html element; default widget; can be used for numeric or text element;
* **textarea**: textarea html element; can be used for long text fields
* **select**: select html element, in the fields 'voc_val' elements will be defined the key and the value of the select element; it can be used for numeric or text fields
* **checkbox**: a checkbox for true/false fields; it can be sued for int fields storing 1 as true and 0 ad false
* **date**: manage date field
* **file**: file uploader

We are planning to implement the following widget:
* **datetime** and **time**
* **html**: wyswyg html editor
* **select_multi**: selector allowing user to have multiple selections (storing the ressults in an int[] or varchar[] field) 
* **geo_point**, **geo_line**, **geo_polygon**: adding a geometry field using leaflets