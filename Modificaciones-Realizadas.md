**Archivo:**  
wp-content/plugins/wyz-toolkit/templates-and-shortcodes/js/map-cluster.js  
**Objeto de la Modificacion:**  
Recibe los datos por ajax y los renderiza en el front-end  
**Funcion modificada:**  
* updateMap() linea 159 - Se elimina el size predeterminado de los iconos, para que tomen el tamaño del marker
* updateBusinnesList() linea 445 - Se agregan clases y div necesarios para estilo plantilla listable en clubs
 
**Archivo:**  
wp-content/plugins/wyz-toolkit/templates-and-shortcodes/js/single-business-map.js  
**Objeto de la Modificacion:**  
Prueba para cambiar el marker(no implementada)  
**Funcion modificada:**  
* wyz_load_map() linea 89

**Archivo:**  
wp-content/plugins/wyz-toolkit/businesses-and-offers/businesses/business-post.php  
**Objeto de la Modificacion:**  
Aca es donde se modifica el estilo de los div de los clubs en el listado  
**Funcion modificada**  
* wyz_get_business_header() linea 465
* wyz_get_business_content() linea 507
* wyz_get_business_footer() linea 543
* wyz_create_business() linea 562
* wyz_create_business_grid_look() linea 576
* custom_get_business_listable() linea 562 (funcion agregada, devuelve el el html para los div de clubes al estilo de la plantilla listable)

**Archivo:**  
wp-content/plugins/wyz-toolkit/businesses-and-offers/businesses/ajax-handlers.php  
**Objeto de la Modificacion:**  
Prepara los datos para enviarlos por ajax al map-cluster. Si es destacado y club de tiro, iconos diferentes  
**Funcion modificada**  
* wyz_get_business_js_data linea 1083

**Archivo:**  
wp-content/plugins/wyz-toolkit/businesses-and-offers/businesses/initialize-business.php  
**Objeto de la Modificacion:**  
Crea y configura los iconos (icon point) de categorias en el mapa

**Carpeta:** 
wp-content/plugins/wyz-toolkit/businesses-and-offers/businesses/map-icons  
**Objeto de la Modificacion:**  
Agregar los iconos bases: marker.png marker-2.png marker-3.png marker-4.png  

**Archivo:**  
wp-content/plugins/wyz-toolkit/businesses-and-offers/businesses/ajax-handlers.php  
**Objeto de la Modificacion:**  
Prepara los datos para enviarlos por ajax al map-cluster. Si es destacado y club de tiro, iconos diferentes  
**Funcion modificada**  
* wyz_get_business_js_data linea 1083

**Archivo:**  
wp-content/themes/wyzi-business-finder/templates/business-listing-page.php  
**Objeto de la Modificacion:**  
Este es el template para los clubes en el listado  

**Archivo:**  
wp-content/themes/wyzi-business-finder/templates/post.php  
**Objeto de la Modificacion:**  
Modificacion Desconocida  

**Archivo:**  
wp-content/plugins/wyz-toolkit/businesses-and-offers/businesses/single-business-1.php 
**Objeto de la Modificacion:**  
Insertar Banners Publicitarios en Pagina del Club  

**Archivo:**  
wp-content/themes/wyzi-business-finder/functions.php  
wp-content/themes/wyzi-business-finder/style.css  
**Objeto de la Modificacion:**  
Modificaciones Varias y estilos  

**Carpeta:**  
wp-content/themes/wyzi-business-finder/css  
**Objeto de la Modificacion:**  
incluir archivos listable-style.css y listable-rtl.css (para clubes en listado)
