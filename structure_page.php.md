Contains predefined structure HTML sections and PHP variables to build the _Search inversions_, _Add inversion prediction_, and _Add inversion validation_ sections of the [_Search inversions_](http://invfestdb.uab.cat/search.php) menu in the web page. 

### Included files

* `html/header.html`: imports the HTML header to be used in other PHP files. 


### Description 
The sections defined with this program are stored in the following variables:

* `$head`: this variable is used to build the HTML header of the page, it starts with `<head>` but does not include the `</head>` line. 
* `$head_search`: it contains those functions that are key for filtering the search, they must be edited when new filters have to be added. It also has the code to remove filters. See the code below to know which elements is necessary to edit to have a fully operative new filter. 

```
# In line 59 they are established the options in the drop-down menu

  var selectFieldB='\" onchange=\"displayFields(this)\"><option selected value=\"foo\" disabled=\"disabled\">-Select-</option><option value=\"size\">Size</option><option value=\"inv_status\">Inversion Status</option><option value=\"pred_name\">Prediction Name</option><option value=\"pred_study\">Prediction Study</option><option value=\"pred_method\">Prediction Method</option><option value=\"pred_ind\">Predicted Individuals</option><option value=\"val_study\">Validation Study</option><option value=\"val_method\">Validation Method</option><option value=\"val_status\">Validation Status</option><option value=\"val_fosmids\">Validation with Fosmids</option> <option value=\"val_ind\">Validated Individuals</option><option value=\"freq_pop\">Frequency in Populations</option><option value=\"seg_dup\">Segmental Duplications in Breakpoints</option><option value=\"aff_gene\">Affected Gene</option><option value=\"inv_sp\">Ancestral Orientation</option></select>';

# To add a new option, a structure similar to the following one has to be incorporated in the desired place in the list:

  <option value=\"optionid\">Option Readable Name</option>

# After that, starting in line 62, you can see that for each option the following structure is repeated. 

1 // <option value=\"optionid\">Option Readable Name</option>
2		    var optionA='<input text=\"text\" name=\"field_value[]\" id=\"optionid';
3		    var optionB='\" size=25>&nbsp;in Mb<img src=\"img/alert.png\" class=\"masterTooltip\" title=\"Description\" width=\"18\"/>&nbsp;';

# Note that line 2 can have either a free text input method or a drop-down menu. The previous example is the corresponding to a free text input, the drop down menu is generated with:

2                   var optionA='<select name=\"field_value[]\" id=\"optionid';

# Finally, there is a function with an if that needs an else for each filter, so a structure like the following is necesssary:

  else if (field.value== 'optionid') {
     $('#'+pos).html(field_value2_hiddenA+pos+field_value2_hiddenB+selectBooleanA+pos+selectBooleanC+optionA+pos+optionB);
 }

```
  
* `$search_inv`: contains the search bar, uses the functions in `$head_search` to allow the filtering, and has the form to use the _Batch Query_ tool. 


* `$add_pred`: contains the forms to add validations and predictions, either one by one or massively with a file.
