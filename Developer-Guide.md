The Addon Helper Class makes it a breeze to extend LocateAnything. Let's review  its methods :

## Locate_Anything_Addon_Helper::add_overlays($addon_name, $overlays)  
**Description** : Add overlays to the overlay list shown in General settings tab  

[string] $addon_name : Addon name, no space or special char  
[array] $overlays [array of overlay objects]

Overlay Object example :  
`$overlays[ ]=(object) array("name"=> 'Esri World Street Map',"url"=>'http://mymapURL.Com/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}',"attribution"=> 'Tiles © Esri — Source: My map attribution, 2012',"maxZoom"=>20,"minZoom"=>2,"zoom"=>10);`

Locate_Anything_Addon_Helper::add_marker_icons($addon_name, $markers)

Description :

Add marker icons to the  list shown in the Marker tab

Args :

[string] $addon_name : Addon name, no space or special char
[array] $markers [array of marker icons objects]

Marker Object example :

$markers[ ]=(object) array(

"url"=>plugin_dir_url(__FILE__).'/markers/marker-img.png',

"width"=>'48',

"height"=>'48',

"shadowUrl"=>plugin_dir_url(__FILE__).'/markers/marker-shadow.png',

"shadowWidth"=> '48',

"shadowHeight"=>'48'

);

Locate_Anything_Addon_Helper::add_map_layouts($addon_name, $layouts)

Description :

Add layouts to the  list shown in the Map Layouts tab

Args :

[string] $addon_name : Addon name, no space or special char

[array] $layouts [array of map layouts objects]

Map Layout Object example :

$layouts[ ]=(object) array(

"url"=>dirname(__FILE__).'/layout/layout.php',

"name"=>'Best Layout Ever'

);

Locate_Anything_Addon_Helper::add_option_pane($fn,$addon_name)

[string] $addon_name : Addon name, no space or special char
[string] $fn : the name of the static method used to generate the option pane HTML code

Description :
Adds an option pane to the Option page.
Note : the options' name must be of the following form : "locate-anything-option-"+your addon identifier+"-"+option name.
Ex : locate-anything-option-buddypress-xcpfield12

 