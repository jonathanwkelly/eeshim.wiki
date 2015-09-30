### Core
Eeshim   
_EE module file, which facilitates calling EEShim from template tags._

eeshim_model   
_EE model that is used by the module, but can also be loaded in by PHP code calling_ `ee()->load->model('eeshim_model');`

eeshim_parent  
_Parent class for all shims to provide standardization._ 

### Example Shims
cropImage.php   
_Take a source image and crop it down to a particular segment, based on a scale percentage._

jsonResponse.php   
_Output a response as a JSON document_