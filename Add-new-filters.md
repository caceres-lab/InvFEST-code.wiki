The search bar in the [_Search inversions_](http://invfestdb.uab.cat/search.php) section offers the option to refine your search with many filters. About which and how many filters can be available, the limit is your imagination. When incorporating new filters, we recommend you to find a filter that works similarly to the new ones and copy the structure that they follow. The steps to have a fully operative new filter are:

**Edit [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php)**

`$head_search` contains those functions that are key for adding and removing filters to the search. The code has to be modified as follows: 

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

1 // <option value=\"optionid\">Option Readable Name</option>
2		    var optionA='<select name=\"field_value[]\" id=\"optionid';
3		    var optionB='\" ><option value=\"\" selected disabled=\"disabled\">-Select-</option> $optionlist </select>&nbsp;<img src=\"img/alert.png\" class=\"masterTooltip\" title=\"Description\" width=\"18\"/>&nbsp;';

# Finally, there is a function with an if that needs an else for each filter, so a structure like the following is necesssary around line 135:

  else if (field.value== 'optionid') {
     $('#'+pos).html(field_value2_hiddenA+pos+field_value2_hiddenB+selectBooleanA+pos+selectBooleanC+optionA+pos+optionB);
 }

```

**Edit [`php/select_index.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_index.php)**

In this file they are created the lists for the drop-down menus. The list of the options are stored in the variable `$optionlist` (see drop-down menu option in step 2 of  [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php) editing). The common structure for the list generation code is:

1. A mysql query.
2. A mysql call.
3. Access to the data through a while loop, where we concatenate the option with the correct format into your `$optionlist`. 

**Edit [`search_invdb2.php`](https://github.com/caceres-lab/InvFEST-code/wiki/search_invdb2.php.php)**

Start a variable for your mysql query around line 107.

In the code  between line 235 and 480 the filters are converted into MySQL conditions to make a query in the database. You should add a new condition in the loop that fills a specific array for the new filter and a code block after the loop to complete `$where` and  `$from` if the mentioned array is not empty.
