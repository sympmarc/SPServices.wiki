
                
<div class="wikidoc">
<h3>Function</h3>
<p><strong>$().SPServices.SPComplexToSimpleDropdown</strong></p>
<h3>Certification</h3>
<p><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" alt="Certified for SharePoint 2007" style="border-style:none"></a>&nbsp;<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" alt="Certified for SharePoint 2010" style="border-style:none"></a><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"></a></p>
<h3>Functionality</h3>
<p>The SPComplexToSimpleDropdown function lets you convert a "complex" dropdown rendered by SharePoint in a form to a "simple" dropdown. It can work in conjunction with SPCascadeDropdowns; call SPComplexToSimpleDropdown
<strong>first</strong>.</p>
<p>While this function doesn't use the SharePoint Web Services directly, it can be used with other SPServices functions which do.</p>
<p>SharePoint renders dropdowns differently in Internet Explorer depending on whether they have fewer than 20 options or 20+ options. (In Firefox, Chrome, and other browsers, SharePoint doesn't give us this "benefit".) You can read more about
 these differences in my blog post <a href="http://sympmarc.com/2010/05/19/two-types-of-sharepoint-forms-dropdowns/">
Two Types of SharePoint Forms Dropdowns</a>.</p>
<p>In the example below, Region is a "simple" dropdown. because it has fewer than 20 options. State is a "complex" dropdown because it has 20+ options.</p>
<h3><a href="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=237438"><img title="image" src="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=237439" alt="image" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px" height="154" border="0" width="619"></a></h3>
<p>&nbsp;</p>
<h3>How Does It Work?</h3>
<p>The SPComplexToSimpleDropdown function works like this:</p>
<ul>
<li>When the function is first called, it finds the dropdown control for the specified column name. If the control cannot be found and debug mode is enabled, an error is shown.
</li><li>If the dropdown for the specified column is not a complex dropdown, we do nothing. This might be the case if the number of available options has decreased to fewer than 20, for instance.
</li><li>The input element for the complex dropdown contains an attribute called <code>
choices</code> which contains all of the available values and their IDs in one long vertical bar ("|") separated string, e.g., "<code>(None)|0|Alabama|18|Alaska|114|Alberta|16|Arizona|8|Arkansas|98|...</code>"
</li><li>The function takes that string of values and builds up a simple select (the kind you are most likely familiar with) and prepends it to the table detail cell (TD) which contains the complex dropdown. The new simple select will have its id&nbsp; set to
<code>"SPComplexToSimpleDropdown_" + opt.columnName</code> for easy selection later, if needed.
</li><li>Next we hide the original dropdown. </li><li>Finally, we attach to the change event for the simple select we have created. When a change occurs, we set the value of the complex dropdown to match the selected option and trigger a click event on the small dropdown image image, thus initiating some of
 SharePoint's native script to handle the change.&nbsp; By maintaining the complex dropdown "as is", we can ensure that the proper value is stored in the list when the changes are committed.
</li></ul>
<p>Note that if the function fails for whatever reason, you should still be left with a working form.</p>
<h3>Prerequisites</h3>
<p>There are no prerequisites for this function.</p>
<h3>Syntax</h3>
<div style="background-color:white; color:black">
<pre>$().SPServices.SPComplexToSimpleDropdown({	
	columnName: <span style="color:#a31515">""</span>,
	completefunc: <span style="color:blue">null</span>,
	debug: <span style="color:blue">true</span>
});</pre>
</div>
<p><strong><em>columnName</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPDisplayRelatedInfo&amp;ANCHOR#DisplayName">
DisplayName</a> of the column in the form <br>
<br>
<em>completefunc</em> <br>
If specified, the completefunc will be called each time there is a change to columnName. Potential uses for the completefunc: consistent default formatting overrides, additional lookup customizations, image manipulations, etc. You can pass your completefunc
 in either of these two ways:</p>
<div style="background-color:white; color:black">
<pre>completefunc: <span style="color:blue">function</span>() {
  ...<span style="color:blue">do</span> something...
},</pre>
</div>
<p>or</p>
<div style="background-color:white; color:black">
<pre>completefunc: doSomething,                  <span style="color:green">// Where doSomething is the name of your function</span></pre>
</div>
<p><em>debug</em> <br>
Setting <span class="codeInline">debug: true</span> indicates that you would like to receive messages if anything obvious is wrong with the function call, like using a column name which doesn't exist. I call this
<a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPDisplayRelatedInfo&amp;ANCHOR#DebugMode">
debug mode</a>.</p>
<h3>Examples</h3>
<p>This is the simplest example for using SPComplexToSimpleDropdown. You simply provide the columnName:</p>
<pre>$().SPServices.SPComplexToSimpleDropdown({
	columnName: <span style="color:#a31515">"State"</span>
});</pre>
<p>and the complex dropdown (as shown in the image above) is converted to a simple dropdown:</p>
<p><a href="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=237453"><img title="image" src="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=237454" alt="image" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px" height="121" border="0" width="619"></a></p>
<p>&nbsp;</p>
<p>If you'd like to convert all of the complex dropdowns in a form to simple dropdowns, you can use this trick from
<a href="https://www.codeplex.com/site/users/view/DanKline">DanKline</a>, which he posted in&nbsp;this discussion thread&nbsp;<a href="https://spservices.codeplex.com/discussions/443485">https://spservices.codeplex.com/discussions/443485</a></p>
<p>&nbsp; $('.ms-lookuptypeintextbox').each(function() {<br>
&nbsp;&nbsp;&nbsp; $().SPServices.SPComplexToSimpleDropdown({<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; columnName: $(this).attr('title') <br>
&nbsp;&nbsp;&nbsp; }); <br>
&nbsp; });</p>
</div>
<div></div>

            