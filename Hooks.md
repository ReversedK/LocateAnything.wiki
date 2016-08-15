# Hooks

##locate_anything_basic_markup
**Description** : makes the custom tags passed in argument available in the template editors(tooltip/Navlist). 
 
 **Arguments**  
 [array] $arr : LocateAnything Editor Tags list  
 [string] $type : Post type (or 'user') or 'all'. Determines the scope of the new tags  

 **Return** : $arr  

**Example**  
    `function add_locateanything_markup($arr,$type){   
      if($type=="user") array_push($arr,"user_name","user_firstname","user_lastname","user_email","user_login");    
      return $arr;  
    }  
    add_filter('locate_anything_basic_markup',add_locateanything_markup,10,2);`

##locate_anything_marker_vars  

**Description** : Feeds the values of the custom tags created with *locate_anything_basic_markup*  to a marker. 
This filter is called for each marker during the generation of the map's JSON object. 
 
 **Arguments**  
 [array] $arr : variables and respective values of the current marker 
 [int]	$map_id : Map ID  
 [int]	$marker_id : marker ID  
 [string] $type : Post type (or 'user') or 'all'. Determines the scope.  

 **Return** : $arr  

**Example**  
`function add_marker_vars($arr,$map_id,$marker_id,$type){  
	if($type=="user" || $type=="all") {
	/** custom shortcodes values */		
		$profilefields=array(12=>'Myaddon_field1',13=>'Myaddon_field2');
		foreach ($profilefields as $fid => $field) {
			$arr['Myaddon_'.sanitize_key($field)] = get_my_field_data($field,$marker_id);
		}
	}			
	return $arr;
}  
add_filter('locate_anything_marker_vars',add_marker_vars,10,4);`



##locate_anything_filter_related_vars

description not yet available  

##locate_anything_marker_params  

**Description** : Alters the "low level" params of the markers such as latitude, longitude, address, etc...before JSON generation. 
 
 **Arguments**  
 [array] $marker_params : variables and respective values of the current marker 
 [int]	$map_id : Map ID  
 [int]	$marker_id : marker ID  
 [string] $type : Post type (or 'user') or 'all'. Determines the scope.  

 **Return** : $marker_params  

**Example**  
`function alter_marker_params($marker_params,$marker_id,$map_id){  
	/* only for users */	
	if($post_params["post_type"]!=='user') return $post_params;	
	/* No latlon?*/
	if(empty($post_params["locate-anything-lat"]) || empty($post_params["locate-anything-lon"])) {		
	/* code  to get the lat/lon for marker... */
	}
	return $marker_params
}  
add_filter('locate_anything_marker_params',alter_marker_params,10,3);`


##locate_anything_add_custom_filters


**Description** : Adds custom filters alongs with their values to the front office using function Locate_Anything_Addon_Helper::create_filter 
*NOTE : $result must a list of all the unique values for this specific filter*  
*NOTE 2 : Usage of Locate_Anything_Addon_Helper::create_filter to generate the filter' HTML is strongly advised*
 
 **Arguments**  
[string] $filter_html    : filter block HTML  
[int] $map_id  Map ID  
[array] $filters : array of existing filters  

 **Return** : $filter_html  

**Example**  
`function add_custom_filters($filter_html,$map_id,$filters){      
	foreach ($filters as $filterField) {
			if($filterField==="Myaddon_field1")) {
                         $name = 'Filter on Animals';  
                         $animals = array('dog','cat','bird');
filter_html.=Locate_Anything_Addon_Helper::create_filter($filterField,$name,$map_id,$result);			
		}
	}
		return $filter_html;
}

add_filter('locate_anything_add_custom_filters','add_custom_filters',10,3);`



## locate_anything_find_markers_query_args
**Description** : Alter parameters of the find query. Those parameters will be used in a [query_posts](https://developer.wordpress.org/reference/functions/query_posts/) call by LocateAnything_Tools::findSomething()  

 **Arguments**  
 [array] $query_args : query parameters  
 [array] $settings : current map settings     

 **Return** : $query_args

**Example**  
`function locate_anything_alter_query($query_args,$settings){
	if($settings['locate-anything-source']=="recipe") {
		$query_args['post_status'] = 'draft';
	}
	return $query_args;
} 
add_filter('locate_anything_find_markers_query_args',locate_anything_alter_query,10,2);`

