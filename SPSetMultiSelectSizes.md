
                
<div class="wikidoc">
<h3>Function</h3>
<p><strong>$().SPServices.SPSetMultiSelectSizes</strong></p>
<h3>Certification</h3>
<p><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" alt="Certified for SharePoint 2007" style="border:none"></a>&nbsp;<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" alt="Certified for SharePoint 2010" style="border-style:none"></a><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"></a></p>
<h3>Functionality</h3>
<p>The SPSetMultiSelectSizes function sets the sizes of the multi-select boxes for a column on a form automagically based on the values they contain. The function takes into account the fontSize, fontFamily, fontWeight, etc., in its algorithm.<br>
<br>
<strong>NOTE</strong>: If you are also calling SPCascadeDropdowns for a column, it's best to call SPSetMultiSelectSizes first. This way, SPSetMultiSelectSizes will take into account all of the potentially available values and adjust the multi-select boxes accordingly.
 SPSetMultiSelectSizes does not re-fire as the selection is changed.</p>
<h3>Syntax</h3>
<div style="color:black; background-color:white">
<pre>$().SPServices.SPSetMultiSelectSizes({
	multiSelectColumn: <span style="color:#a31515">""</span>,
	minWidth: 0,
	maxWidth: 0
}); 
</pre>
</div>
<p><br>
<strong><em>multiSelectColumn</em></strong><br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=%24%28%29.SPServices.SPSetMultiSelectSizes&amp;ANCHOR#DisplayName">
DisplayName</a> of the multi-select column in the form<br>
<br>
<em>minWidth</em><br>
If present, the width of the multi-select boxes will not be set narrower than this number of pixels. If
<strong>either</strong> <span class="codeInline">minWidth</span> or <span class="codeInline">
maxWidth</span> is greater than zero, then they provide the lower and upper bounds (in pixels) for the width of the multi-select boxes.<br>
<br>
<em>maxWidth</em><br>
If present, the width of the multi-select boxes will not be set wider than this number of pixels. If
<strong>either</strong> <span class="codeInline">minWidth</span> or <span class="codeInline">
maxWidth</span> is greater than zero, then they provide the lower and upper bounds (in pixels) for the width of the multi-select boxes.</p>
<h3>Examples</h3>
<p>In the example below, I'm calling the function for the <span class="codeInline">
Web Service Operations</span> multi-select column. As you can see in the image below, quite a few of the available options are too long for the multi-select picker as it is rendered out of the box. While you can scroll to the right to see the rest of the values,
 this can often lead to mistakes in data entry. As you can see, it would be very easy to choose the wrong value from among those which start with "<span class="codeInline">GetGroupCollection</span>" unless you scroll to the right.<br>
<img src="http://mdasblog.files.wordpress.com/2009/12/image_thumb1.png" alt=""><br>
<br>
</p>
<div style="color:black; background-color:white">
<pre>$(document).ready(<span style="color:blue">function</span>() {
  $().SPServices.SPSetMultiSelectSizes({
    multiSelectColumn: <span style="color:#a31515">"Web Service Operation"</span>
  });
  <span style="color:green">// You can include other script which you want to run at page load in this block as well</span>
});
</pre>
</div>
<p>After the function call, the multi-select picker is widened appropriately based on the contents of the picker, regardless of the font characteristics. (Note that there is an even longer option below for
<span class="codeInline">GetRolesAndPermissionsForCurrentUser</span>.) Because the function's algorithm works based on a jQuery clone() of the original select, it works fine with any font, whether it is proportionally or fix spaced.<br>
<img src="http://mdasblog.files.wordpress.com/2009/12/image_thumb3.png" alt=""></p>
</div>
<div></div>

            