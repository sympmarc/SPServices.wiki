
                
<h2>Function</h2>
<div class="wikidoc"><strong>$().SPServices.SPCascadeDropdowns</strong></div>
<h2>Certification</h2>
<div class="wikidoc"><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" alt="Certified for SharePoint 2007" style="border-style:none"></a>
<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" alt="Certified for SharePoint 2010" style="border-style:none"></a></div>
<h2>Functionality</h2>
<div class="wikidoc">The SPCascadeDropdowns function lets you set up cascading dropdowns on SharePoint forms. What this means is that you can enforce hierarchical relationships between column values. The function uses the GetListItems operation of the Lists
 Web Service to refresh the allowable values based on relationships which are maintained in reference lists. By implementing this function, there are no coding requirements to manage the hierarchical relationships (once it is in place) and you can let your
 users manage the content in the reference lists. <br>
<br>
This function works with any number of options in the dropdowns as well as multi-select parent and child columns, as shown in the following table. This is significant because each of the three column types are rendered significantly differently by SharePoint.</div>
<div class="wikidoc">
<table>
<tbody>
<tr>
<th>&nbsp;</th>
<th>&nbsp;</th>
<th>parentColumn</th>
</tr>
<tr>
<th>&nbsp;</th>
<th>&nbsp;</th>
<th>&lt;20 options</th>
<th>20+ options</th>
<th>multi-select</th>
</tr>
<tr>
<th>childColumn</th>
<th>&lt;20 options</th>
<th><img src="http://mdasblog.files.wordpress.com/2009/09/chkmrk.gif" alt=""></th>
<th><img src="http://mdasblog.files.wordpress.com/2009/09/chkmrk.gif" alt=""></th>
<th><img src="http://mdasblog.files.wordpress.com/2009/09/chkmrk.gif" alt=""></th>
</tr>
<tr>
<th>&nbsp;</th>
<th>20+ options</th>
<th><img src="http://mdasblog.files.wordpress.com/2009/09/chkmrk.gif" alt=""></th>
<th><img src="http://mdasblog.files.wordpress.com/2009/09/chkmrk.gif" alt=""></th>
<th><img src="http://mdasblog.files.wordpress.com/2009/09/chkmrk.gif" alt=""></th>
</tr>
<tr>
<th>&nbsp;</th>
<th>multi-select</th>
<th><img src="http://mdasblog.files.wordpress.com/2009/09/chkmrk.gif" alt=""></th>
<th><img src="http://mdasblog.files.wordpress.com/2009/09/chkmrk.gif" alt=""></th>
<th><img src="http://mdasblog.files.wordpress.com/2009/09/chkmrk.gif" alt=""></th>
</tr>
</tbody>
</table>
</div>
<div class="wikidoc"><br>
When the relationshipList contains lookup columns for both the relationshipListParentColumn and relationshipListChildColumn columns, the function uses the relationshipListParentColumn's ID rather than the relationshipList item's ID. This means that "secondary
 lists" are also supported. <br>
<br>
<img src="http://mdasblog.files.wordpress.com/2009/11/image4.png" alt="" style="padding-right:0.5em; float:left">Note that "multiple cascades" are supported, such as Country -&gt; Region -&gt; State. In this example, we have two "cascades"
 in place: Country -&gt; Region, and Region -&gt; State. There's not a lot to show here, but the available options in the dropdowns will change based on the relationships defined in the lists shown below. So, if you choose
<strong>Country</strong> = <span class="codeInline">United States</span>, the options for
<strong>Region</strong> will be limited to <span class="codeInline">Northeast, Southeast, Midwest, Mountain, Southwest, Northwest</span>. If you choose
<strong>Country</strong> = <span class="codeInline">Canada</span>, the options for
<strong>Region</strong> would be <span class="codeInline">Eastern Provinces, Western Provinces</span>.</div>
<h2>Demo Page</h2>
<div class="wikidoc">Take a look at our <a href="http://www.sympraxisconsulting.com/Demos/Demo Pages/CascadingDropdowns.aspx">
demo page&nbsp;</a>.</div>
<h2>Prerequisites</h2>
<div class="wikidoc">
<ul>
<li>Relationship list contains at least two columns: relationshipListParentColumn and relationshipListChildColumn
</li><li>The dropdown for childColumn is a lookup into relationshipList's relationshipListChildColumn column OR a list column which is a lookup into another list column ("secondary list").
</li></ul>
</div>
<h2>Syntax</h2>
<div style="background-color:white; color:black">
<pre>$().SPServices.SPCascadeDropdowns({
  relationshipWebURL: <span style="color:#a31515">""</span>,
  relationshipList: <span style="color:#a31515">""</span>,
  relationshipListParentColumn: <span style="color:#a31515">""</span>,
  relationshipListChildColumn: <span style="color:#a31515">""</span>,
  relationshipListSortColumn: <span style="color:#a31515">""</span>,
  parentColumn: <span style="color:#a31515">""</span>,
  childColumn: <span style="color:#a31515">""</span>,
  CAMLQuery: <span style="color:#a31515">""</span>,
&nbsp;&nbsp;CAMLQueryOptions: "&lt;QueryOptions&gt;&lt;IncludeMandatoryColumns&gt;FALSE&lt;/IncludeMandatoryColumns&gt;&lt;/QueryOptions&gt;", // Added in 2013.01<br>  listName: $().SPServices.SPListNameFromUrl(), 
  promptText: <span style="color:#a31515">""</span>,
  simpleChild: false,			// Added in v0.6.2
  selectSingleOption: false,		// Added in v0.6.2
&nbsp;&nbsp;matchOnId: false,			// Added in v0.7.1<br>  completefunc: <span style="color:blue">null</span>,
  debug: <span style="color:blue">false</span>
});</pre>
</div>
<p><br>
<em>relationshipWebURL</em> <br>
The URL of the Web (site) which contains the relationshipList. If not specified, the current site is used. Examples would be: "/", "/Accounting", "/Departments/HR", etc. Note: It's always best to use relative URLs.
<br>
<br>
<strong><em>relationshipList</em></strong> <br>
The name or GUID of the list which contains the parent/child relationships. If you choose to use the GUID, it should look like: "{E73FEA09-CF8F-4B30-88C7-6FA996EE1706}". Note also that if you use the GUID, you do not need to specify the
<em>relatedWebURL</em> if the list is in another site.<br>
<br>
<br>
<strong><em>relationshipListParentColumn</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPCascadeDropdowns&amp;ANCHOR#StaticName">
StaticName</a> of the parent column in the <em><span style="text-decoration:underline">relationshipList</span></em>
<br>
<br>
<strong><em>relationshipListChildColumn</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPCascadeDropdowns&amp;ANCHOR#StaticName">
StaticName</a> of the child column in the <em><span style="text-decoration:underline">relationshipList</span></em>
<br>
<br>
</p>
<p><em><em>CAMLQuery</em> <br>
</em>The CAMLQuery option allows you to specify an additional filter on the relationshipList. The additional filter will be &lt;And&gt;ed with the existing CAML which is checking for matching items based on the parentColumn selection. Because it is combined
 with the CAML required to make the function work, CAMLQuery should contain a CAML
<strong>fragment</strong> such as:</p>
<div style="color:black; background-color:white">
<pre><span style="color:blue">&lt;</span><span style="color:#a31515">Eq</span><span style="color:blue">&gt;</span><span style="color:blue">&lt;</span><span style="color:#a31515">FieldRef</span> <span style="color:red">Name</span><span style="color:blue">=</span><span style="color:black">'</span><span style="color:blue">Country</span><span style="color:black">'</span><span style="color:blue">/&gt;</span><span style="color:blue">&lt;</span><span style="color:#a31515">Value</span> <span style="color:red">Type</span><span style="color:blue">=</span><span style="color:black">'</span><span style="color:blue">Text</span><span style="color:black">'</span><span style="color:blue">&gt;</span>United States<span style="color:blue">&lt;/</span><span style="color:#a31515">Value</span><span style="color:blue">&gt;</span><span style="color:blue">&lt;/</span><span style="color:#a31515">Eq</span><span style="color:blue">&gt;</span></pre>
</div>
<p><em><em><em>CAMLQueryOptions</em> <br>
</em></em>This option can be used to specify additional options for retrieval from the sourceList. See the
<a href="http://msdn.microsoft.com/en-us/library/lists.lists.getlistitems.aspx" target="_blank">
MSDN documentation for GetListItems</a> for the syntax.</p>
<p><em>relationshipListSortColumn</em> <br>
If specified, sort the options in the dropdown by this column otherwise the options are sorted by
<em>relationshipListChildColumn</em> <br>
<br>
<strong><em>parentColumn</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPCascadeDropdowns&amp;ANCHOR#DisplayName">
DisplayName</a> of the parent column in the <span style="text-decoration:underline">
<em>form</em></span> <br>
<br>
<strong><em>childColumn</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPCascadeDropdowns&amp;ANCHOR#DisplayName">
DisplayName</a> of the child column in the <em><span style="text-decoration:underline">form</span></em></p>
<p><em>listName</em> <br>
By default, set to the list name for the current context based on the URL. If your form is outside the context of the list, then you can specify the listName yourself.</p>
<div class="wikidoc"><em>promptText</em> <br>
Text to use as prompt. If included, {0} will be replaced with the value of childColumn. The default value is "<span class="codeInline">"</span>.</div>
<div class="wikidoc">NOTE: I discourage the use of this option. Yes, I put it into the function, but if the user doesn't make a choice, they get an ugly error because SharePoint doesn't understand it as an option. I've left in in for backward compatibility.<br>
<span style="color:#ff0000">Deprecated in v0.7.1.</span></div>
<div class="wikidoc">&nbsp;</div>
<div class="wikidoc"><em>simpleChild <br>
</em>If set to true, the child dropdown will be converted to&nbsp;a "simple" dropdown - only if it is a "complex" dropdown on page load. See
<a href="http://spservices.codeplex.com/wikipage?title=%24%28%29.SPServices.SPComplexToSimpleDropdown">
$().SPServices.SPComplexToSimpleDropdown</a> for details on how this works.&nbsp; The default value is false.</div>
<p><em>selectSingleOption <br>
</em>If set to true and there is only a single child option, select it.&nbsp; The default value is false.</p>
<p><em>matchOnId<br>
</em>By default, we match on the lookup's text value. If matchOnId is true, we'll match on the lookup id instead. The default value is false.</p>
<p><em>completefunc</em> <br>
If specified, the completefunc will be called each time there is a change to parentColumn. Potential uses for the completefunc: consistent default formatting overrides, additional lookup customizations, image manipulations, etc. You can pass your completefunc
 in either of these two ways:</p>
<div style="background-color:white; color:black">
<pre>completefunc: <span style="color:blue">function</span>() {
  ...<span style="color:blue">do</span> something...
},</pre>
</div>
<div class="wikidoc">or</div>
<div style="background-color:white; color:black">
<pre>completefunc: doSomething,    <span style="color:green">// Where doSomething is the name of your function</span></pre>
</div>
<div class="wikidoc"><br>
<em>debug</em> <br>
Setting <span class="codeInline">debug: true</span> indicates that you would like to receive messages if anything obvious is wrong with the function call, like using a column name which doesn't exist. I call this
<a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPCascadeDropdowns&amp;ANCHOR#DebugMode">
debug mode</a>.</div>
<h2>Example</h2>
<p>To make the example shown at the top of the page for Country -&gt; Region -&gt; State work, here's what you need to do.</p>
<p>The end result will look like this:</p>
<div class="wikidoc">
<p><strong><img src="http://mdasblog.files.wordpress.com/2009/11/image4.png" alt="" style="padding-right:0.5em; float:left"></strong></p>
<p><strong>&nbsp;</strong></p>
<p><strong>&nbsp;</strong></p>
<p><strong>&nbsp;</strong></p>
<p>You'll need these three relationship lists:</p>
<p><strong>Countries List <br>
</strong>The Countries list simply contains all of the country names, stored in the list's Title column.
<br>
<img src="http://mdasblog.files.wordpress.com/2009/11/image2.png" alt=""></p>
<p><strong>Regions List <br>
</strong>The Regions list contains all of the Region names in the Title column. The Country column is a Lookup column into the Countries list's Title column.
<br>
<img src="http://mdasblog.files.wordpress.com/2009/11/image1.png" alt="">&nbsp;</p>
<p><strong>States List <br>
</strong>The States list contains all of the State names in the Title column. Note that I've changed the DisplayName of the Title column to State, but the StaticName is still Title. The Region Name column is a Lookup column into the Regions list's Title column.
 (The State Abbreviation column is only here to show that you can also store additional information about the States in this list. The same is true of the Countries and Regions lists, of course.)
<br>
<img src="http://mdasblog.files.wordpress.com/2009/11/image3.png" alt=""></p>
<p>This is the sum total of what you'll need to add to your page to make the function work for the example above. The first two lines simply pull the script files into the page, and the
<span class="codeInline">$(document).ready(function()</span> line is a jQuery function that says "Run this script when the page has been fully rendered". In the first call to the function, note that we're turning
<a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPCascadeDropdowns&amp;ANCHOR#DebugMode">
debug mode</a> on by setting <span class="codeInline">debug: true</span>.</p>
<div style="color:black; background-color:white">
<pre>&lt;script language=<span style="color:#a31515">"javascript"</span> type=<span style="color:#a31515">"text/javascript"</span> src=<span style="color:#a31515">"../../jQuery%20Libraries/jquery-1.8.2.js"</span>&gt;&lt;/script&gt;
&lt;script language=<span style="color:#a31515">"javascript"</span> type=<span style="color:#a31515">"text/javascript"</span> src=<span style="color:#a31515">"../../jQuery%20Libraries/jquery.SPServices-0.7.2.min.js"</span>&gt;&lt;/script&gt;
&lt;script language=<span style="color:#a31515">"javascript"</span> type=<span style="color:#a31515">"text/javascript"</span>&gt;
$(document).ready(<span style="color:blue">function</span>() {
  $().SPServices.SPCascadeDropdowns({
    relationshipList: <span style="color:#a31515">"Regions"</span>,
    relationshipListParentColumn: <span style="color:#a31515">"Country"</span>,
    relationshipListChildColumn: <span style="color:#a31515">"Title"</span>,
    CAMLQuery: <span style="color:#a31515">"&lt;Eq&gt;&lt;FieldRef Name='Status'/&gt;&lt;Value Type='Text'&gt;Active&lt;/Value&gt;&lt;/Eq&gt;"</span>,   parentColumn: <span style="color:#a31515">"Country"</span>,
    childColumn: <span style="color:#a31515">"Region"</span>,
    debug: <span style="color:blue">true</span>
  });
  $().SPServices.SPCascadeDropdowns({
    relationshipList: <span style="color:#a31515">"States"</span>,
    relationshipListParentColumn: <span style="color:#a31515">"Region_x0020_Name"</span>,
    relationshipListChildColumn: <span style="color:#a31515">"Title"</span>,
    relationshipListSortColumn: <span style="color:#a31515">"ID"</span>,
    parentColumn: <span style="color:#a31515">"Region"</span>,
    childColumn: <span style="color:#a31515">"State"</span>
  });
});
&lt;/script&gt;
</pre>
</div>
</div>

            