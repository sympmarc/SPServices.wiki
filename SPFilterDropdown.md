
                
<h3>Function</h3>
<div class="wikidoc"><strong>$().SPServices.SPFilterDropdown</strong></div>
<h3>Certification</h3>
<div class="wikidoc"><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" alt="Certified for SharePoint 2007" style="border-style:none"></a>
<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" alt="Certified for SharePoint 2010" style="border-style:none"></a></div>
<h3>Functionality</h3>
<div class="wikidoc">The SPFilterDropdown function allows you to filter the values available in a Lookup column using CAML against the Lookup column's source list.&nbsp; This function works with all three types of "dropdown": &lt;20 options (simple
 select), 20+ options (complex select), and multi-select.</div>
<div class="wikidoc">&nbsp;</div>
<div class="wikidoc">Thanks to Alex Lee (<a href="http://www.codeplex.com/site/users/view/alexlee797">alexlee797</a>) and Ryan (<a href="http://www.codeplex.com/site/users/view/rnshaw">rnshaw</a>) for contributing their versions of this function, which I
 used to build the one available here. You can see their versions in these two discussion threads:
<a href="http://spservices.codeplex.com/discussions/207947">Filter Dropdowns</a> and
<a href="http://spservices.codeplex.com/discussions/235579">SPCascadeDropDowns - CAML query on parent column?</a></div>
<h3>Prerequisites</h3>
<div class="wikidoc">
<ul>
<li>The relationship list contains the relationshipListColumn </li><li>The dropdown for columnName is a lookup into relationshipList's relationshipListColumn OR a list column which is a lookup into another list column ("secondary list").
</li></ul>
</div>
<h3>Syntax</h3>
<div style="color:black; background-color:white">
<pre>$().SPServices.SPFilterDropdown({<br>  relationshipWebURL: <span style="color:#a31515">""</span>,<br>  relationshipList: <span style="color:#a31515">""</span>,<br>  relationshipListColumn: <span style="color:#a31515">""</span>,<br>&nbsp;&nbsp;relationshipListSortAscending: <span style="color:blue">true</span>,  // Added in 2013.01<br>  relationshipListSortColumn: <span style="color:#a31515">""</span>,<br>  columnName: <span style="color:#a31515">""</span>,<br> &nbsp;listName: $().SPServices.SPListNameFromUrl(),<br> &nbsp;promptText: "",<br>  noneText: "(None)",<br>  CAMLQuery: <span style="color:#a31515">""</span>,<br> &nbsp;CAMLQueryOptions: <span style="color:#a31515">"&lt;QueryOptions&gt;&lt;/QueryOptions&gt;"</span>,<br>  completefunc: <span style="color:blue">null</span>,<br>  debug: <span style="color:blue">false<br></span>});</pre>
</div>
<p><em>relationshipWebURL</em> <br>
The URL of the Web (site) which contains the relationshipList. If not specified, the current site is used. Examples would be: "/", "/Accounting", "/Departments/HR", etc. Note: It's always best to use relative URLs.
<br>
<br>
<strong><em>relationshipList</em></strong> <br>
The name or GUID of the list which contains the parent/child relationships. If you choose to use the GUID, it should look like: "{E73FEA09-CF8F-4B30-88C7-6FA996EE1706}". Note also that if you use the GUID, you do not need to specify the
<em>relationshipWebURL</em> if the list is in another site. <br>
<br>
<strong><em>relationshipListColumn</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPCascadeDropdowns&amp;ANCHOR#StaticName">
StaticName</a> of the column in the <em><span style="text-decoration:underline">relationshipList</span></em> which is used for the lookup column
<br>
<br>
<em><em>relationshipListSortColumn</em> <br>
</em>If specified, sort the options in the dropdown by this column otherwise the options are sorted by relationshipListColumn
<br>
<br>
<em>relationshipListSortAscending <br>
</em>Allows sorting either ascending (true) or descending (false). The default is true (ascending).<em><br>
</em></p>
<p><strong><em>columnName</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPCascadeDropdowns&amp;ANCHOR#DisplayName">
DisplayName</a> of the column in the <em><span style="text-decoration:underline">form</span></em></p>
<p><em>listName</em> <br>
By default, set to the list name for the current context based on the URL. If your form is outside the context of the list, then you can specify the listName yourself.</p>
<div class="wikidoc"><em>promptText</em> <br>
Text to use as prompt. If included, {0} will be replaced with the value of childColumn. The default value is "<span class="codeInline">"</span>.</div>
<div class="wikidoc">NOTE: I discourage the use of this option. Yes, I put it into the function, but if the user doesn't make a choice, they get an ugly error because SharePoint doesn't understand it as an option. I've left in in for backward compatibility.<br>
<span style="color:#ff0000">Deprecated in v0.7.1.</span></div>
<p><em>noneText<br>
</em>Text to use for the (None) selection. Provided for non-English language support. The default value is&nbsp;"(None)".</p>
<p><em><strong>CAMLQuery</strong></em> <br>
The CAMLQuery option allows you to specify the filter on the relationshipList. The additional filter will be &lt;And&gt;ed with the existing CAML which is checking for matching items based on the parentColumn selection. The CAMLQuery should contain a CAML
<em><strong>fragment</strong></em> such as:</p>
<div style="background-color:white; color:black">
<pre>CAMLQuery: <span style="color:#a31515">"&lt;Eq&gt;&lt;FieldRef Name='Status'/&gt;&lt;Value Type='Text'&gt;Active&lt;/Value&gt;&lt;/Eq&gt;"</span></pre>
</div>
<p><em><em>CAMLQueryOptions</em> <br>
</em>This option can be used to specify additional options for retrieval from the sourceList. See the
<a href="http://msdn.microsoft.com/en-us/library/lists.lists.getlistitems.aspx" target="_blank">
MSDN documentation for GetListItems</a> for the syntax.</p>
<p><em>completefunc</em> <br>
If specified, the completefunc will be called upon completion of the filtering. Uses for the completefunc: consistent default formatting overrides, additional lookup customizations, image manipulations, etc. You can pass your completefunc in either of these
 two ways:</p>
<div style="background-color:white; color:black">
<pre>completefunc: <span style="color:blue">function</span>() {
  ...<span style="color:blue">do</span> something...
},</pre>
</div>
<div class="wikidoc">or</div>
<div style="background-color:white; color:black">
<pre>completefunc: doSomething,                  <span style="color:green">// Where doSomething is the name of your function</span></pre>
</div>
<div class="wikidoc"><em>debug</em> <br>
Setting <span class="codeInline">debug: true</span> indicates that you would like to receive messages if anything obvious is wrong with the function call, like using a column name which doesn't exist. I call this
<a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPCascadeDropdowns&amp;ANCHOR#DebugMode">
debug mode</a>.</div>
<h3>Example</h3>
<p>In this example, we'll filter the lookup column called "Country" so that we only include those Countries where the Active column is set to 'Yes'. In the screenshot below, you can see that Canada is not currently 'Active'.</p>
<p><a href="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=223742"><img title="image" src="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=223743" alt="image" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px" height="174" border="0" width="414"></a></p>
<p>In the Sales Opportunities list, we have a lookup column called Country, which gets its values from the Title column in the Countries list.</p>
<p><a href="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=223744"><img title="image" src="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=223745" alt="image" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px" height="79" border="0" width="475"></a></p>
<p>If we add the call to SPFilterDropdown below...</p>
<div style="color:black; background-color:white">
<pre>$().SPServices.SPFilterDropdown({
  relationshipList: <span style="color:#a31515">"Countries"</span>,
  relationshipListColumn: <span style="color:#a31515">"Title"</span>,
  columnName: <span style="color:#a31515">"Country"</span>,
  CAMLQuery: <span style="color:#a31515">"&lt;Eq&gt;&lt;FieldRef Name='Active' /&gt;&lt;Value Type='Boolean'&gt;1&lt;/Value&gt;&lt;/Eq&gt;"</span>,
  completefunc: <span style="color:blue">null</span>,
  debug: <span style="color:blue">false</span>
});
</pre>
</div>
<p>...then 'Canada' is filtered out of the available values because it is not 'Active'.</p>
<p><a href="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=223746"><img title="image" src="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=223747" alt="image" style="padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border-width:0px" height="69" border="0" width="473"></a></p>

            