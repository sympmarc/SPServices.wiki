
                
<div class="wikidoc">
<h3>Function</h3>
<p><strong>$().SPServices.SPArrangeChoices</strong></p>
<h3>Certification</h3>
<p><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" alt="Certified for SharePoint 2007" style="border:none"></a>
<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" alt="Certified for SharePoint 2010" style="border:none"></a></p>
<h3>Functionality</h3>
<p>The SPArrangeChoices rearranges radio buttons or checkboxes in a form from vertical to horizontal display to save page real estate. If the column has "Allow 'Fill-in' choices:" set to 'Yes', the fill-in option will always remain at the bottom of
 the controls.<br>
<br>
<strong>Important notes:</strong></p>
<ul>
<li>In versions prior to v0.5.8, SPArrangeChoices did not work with Survey questions. If you want to use this function with Surveys, please upgrade to v0.5.8 or greater.
</li><li>If you are working with a customized form, you'll need to use a little trick to get this function to work. (Thanks to
<a href="http://www.codeplex.com/site/users/view/alexlee797">alexlee797</a> for pointing this out.) You'll need to add the following line:<br>
<span class="codeInline">&lt;xsl:comment&gt;FieldName="Display Name"&lt;/xsl:comment&gt;</span><br>
just above the <span class="codeInline">&lt;SharePoint:FormField&gt;</span> in the XSL of the custom form. You should replace 'Display Name' with the same value you supply for
<span class="codeInline">columnName</span> in the function call.<br>
This is a little kludgy, but SharePoint doesn't render anything else for us to "hook into" for the radio button or checkbox columns. In an uncustomized form, this comment is already in the page; when you customize the form you need to add it manually.
</li></ul>
<h3>Syntax</h3>
<div style="color:black; background-color:white">
<pre>$().SPServices.SPArrangeChoices({
	listName: <span style="color:#a31515">""</span>,
	columnName: <span style="color:#a31515">""</span>,
	perRow: 99,
	randomize: <span style="color:blue">false</span>
}); 
</pre>
</div>
<p><em>listName</em><br>
If specified, this list will be used to look up the column's attributes. By default, this is set at runtime to the list name for the current form's context based on the form's URL. You will not generally need to specify this value.<br>
<br>
<strong><em>columnName</em></strong><br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=%24%28%29.SPServices.SPArrangeChoices&amp;ANCHOR#DisplayName">
DisplayName</a> of the Choice column in the form. This function works with both radio buttons and checkboxes.<br>
<br>
<strong><em>perRow</em></strong><br>
The maximum number of choices to show per row.<br>
<br>
<em>randomize</em><br>
If true, randomize the order of the options.</p>
<h3>Examples</h3>
<p>The screen snips below show the before and after views of columns with checkboxes (Lead Source) and radio buttons (Radio Buttons) when the following calls to SPArrangeChoices are in place.</p>
<div style="color:black; background-color:white">
<pre>$().SPServices.SPArrangeChoices({
	columnName: <span style="color:#a31515">"Lead Source"</span>,
	perRow: 2
});
$().SPServices.SPArrangeChoices({
	columnName: <span style="color:#a31515">"Radio Buttons"</span>,
	perRow: 7
});
</pre>
</div>
<p>Lead Source before:<br>
<img src="http://mdasblog.files.wordpress.com/2010/01/image3.png" alt=""><br>
Lead Source after:<br>
<img src="http://mdasblog.files.wordpress.com/2010/01/image4.png" alt=""><br>
<br>
Radio Buttons before:<br>
<img src="http://mdasblog.files.wordpress.com/2010/01/image5.png" alt=""><br>
Radio Buttons after:<br>
<img src="http://mdasblog.files.wordpress.com/2010/01/image6.png" alt=""></p>
</div>
<div></div>

            