<div class="WikiContent" id="WikiContent">
                
<div class="wikidoc">
<h3>Function</h3>
<p><strong>$().SPServices.SPDisplayRelatedInfo</strong></p>
<h3>Certification</h3>
<p><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border:none" alt="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" title="Certified for SharePoint 2007"></a>&nbsp;<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" title="Certified for SharePoint 2010"></a></p>
<h3>Functionality</h3>
<p>SPDisplayRelatedInfo is a function in the jQuery Library for SharePoint Web Services that lets you display information which is related to the selection in a dropdown. This can really bring your forms to life for users: rather than just selecting bland text
 values, you can show them images and links that are related to their choices.</p>
<h3>How Does It Work?</h3>
<p>The SPDisplayRelatedInfo function works like this:</p>
<ul>
<li>When the function is first called, it attaches an event handler to the dropdown control. The logic here varies a bit depending on what type of dropdown it is.
</li><li>When the selected option in the dropdown changes, SPDisplayRelatedInfo calls two Lists Web Service operations:
<ul>
<li>GetList on the relatedList to get information about its columns (fields) </li><li>GetListItems to get the items where the specified column’s value matches the current selection. Note that there can be multiple items returned; generally displayFormat: “table” makes more sense if you’ll want to display multiple
 items. </li></ul>
</li><li>For each column it’s asked to display, SPDisplayRelatedInfo calls a private function (showColumn) to render the column value based on its type. Most of the normal column types are covered, though locale conversions can’t be done from the client
 side (yet!). The related information is shown in a DIV which is inserted into the form. The DIV is named
<strong>"SPDisplayRelatedInfo_" + columnStaticName</strong> in case you need to do any post-processing.
</li></ul>
<p><br>
<strong>NOTE: </strong>This function is only meant to be used on the NewForm or EditForm; it works when a dropdown's value is changed. If you'd like to do something similar on a DispForm, I'd recommend using a Data View Web Part (DVWP) with an AggregateDataSource.</p>
<p><strong>Tip</strong>: If you don't want to see the column headers, pass in ms-hidden for headerCSSClass. (This is a CSS class in core.css which sets display: none.)</p>
<h3>Prerequisites</h3>
<ul>
<li>You'll need to have a list (relatedList) which contains the values in the dropdown in one column and the related values you'd like to display in additional columns. If you're already using SPCascadeDropdowns, then you'll already have a list (or lists) in
 place which you can use here. </li></ul>
<p><br>
Here is an example of the form where you want to use SPDisplayRelatedInfo:<br>
<img alt="" src="http://mdasblog.files.wordpress.com/2009/11/clip_image002.jpg"><br>
In this example, I have a list called Systems, which has three columns:<br>
<img alt="" src="http://mdasblog.files.wordpress.com/2009/11/clip_image006.jpg"></p>
<h3>Syntax</h3>
<div style="color:black; background-color:white">
<pre>$().SPServices.SPDisplayRelatedInfo({<br>  columnName: <span style="color:#a31515">""</span>,<br>  relatedWebURL: <span style="color:#a31515">""</span>,<br>  relatedList: <span style="color:#a31515">""</span>,<br>  relatedListColumn: <span style="color:#a31515">""</span>,<br>  relatedColumns: [],<br>  displayFormat: <span style="color:#a31515">"table"</span>,<br>  headerCSSClass: <span style="color:#a31515">"ms-vh2"</span>,<br>  rowCSSClass: <span style="color:#a31515">"ms-vb"</span>,<br>  numChars: 0,<br>  matchType: <span style="color:#a31515">"Eq"</span>,<br>  CAMLQuery: <span style="color:#a31515">""</span>,<br>&nbsp; matchOnId: false,&nbsp;&nbsp;&nbsp;&nbsp; // Added in v0.7.1<br>  completefunc: <span style="color:blue">null</span>,<br>  debug: <span style="color:blue">true<br></span>});</pre>
</div>
<p><strong><em>columnName</em></strong><br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPDisplayRelatedInfo&amp;ANCHOR#DisplayName">
DisplayName</a> of the column in the form<br>
<br>
<em>relatedWebURL</em><br>
The URL of the Web (site) which contains the relatedList. If not specified, the current site is used. Examples would be: "/", "/Accounting", "/Departments/HR", etc. Note: It's always best to use relative URLs.<br>
<br>
<strong><em>relatedList</em></strong><br>
The name or GUID of the list which contains the related information. If you choose to use the GUID, it should look like: "{E73FEA09-CF8F-4B30-88C7-6FA996EE1706}". Note also that if you use the GUID, you do not need to specify the
<em>relatedWebURL</em> if the list is in another site.<br>
<br>
<strong><em>relatedListColumn</em></strong><br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPDisplayRelatedInfo&amp;ANCHOR#StaticName">
StaticName</a> of the column in the related list<br>
<br>
<strong><em>relatedColumns</em></strong><br>
An array of <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPDisplayRelatedInfo&amp;ANCHOR#StaticName">
StaticNames</a> of related columns to display<br>
<br>
<em>displayFormat</em><br>
The format to use in displaying the related information. The default is "table". The displayFormat takes one of two options:</p>
<ul>
<li>“table” displays the matching items much like a standard List View Web Part would, in a table with column headers
</li><li>“list” also uses a table, but displays the item(s) in a vertical orientation
</li></ul>
<p><br>
<em>headerCSSClass</em><br>
If specified, the CSS class for the table headers. The default is "ms-vh2".<br>
<br>
<em>rowCSSClass</em><br>
If specified, the CSS class for the table cells. The default is "ms-vb".<br>
<br>
<em>numChars</em><br>
If used on an input column (not a dropdown), no matching will occur until at least this number of characters has been entered. The default is 0.<br>
<br>
<em>matchType</em><br>
If used on an input column (not a dropdown), type of match. Can be any valid CAML comparison operator, most often "Eq" or "BeginsWith". The default is "Eq".<br>
<br>
</p>
<p><em>CAMLQuery</em> <br>
The CAMLQuery option allows you to specify an additional filter on the relationshipList. The additional filter will be &lt;And&gt;ed with the existing CAML which is checking for matching items based on the parentColumn selection. Bacause it is combined with
 the CAML required to make the function work, CAMLQuery here should contain a CAML
<em><strong>fragment</strong></em> such as:</p>
<div style="background-color:white; color:black">
<pre>CAMLQuery: <span style="color:#a31515">"&lt;Eq&gt;&lt;FieldRef Name='Status'/&gt;&lt;Value Type='Text'&gt;Active&lt;/Value&gt;&lt;/Eq&gt;"</span></pre>
</div>
<p><em>matchOnId<br>
</em>By default, we match on the lookup's text value. If matchOnId is true, we'll match on the lookup id instead. The default value is false.</p>
<p><em>completefunc</em><br>
If specified, the completefunc will be called each time there is a change to columnName. Potential uses for the completefunc: consistent default formatting overrides, additional lookup customizations, image manipulations, etc. You can pass your completefunc
 in either of these two ways:</p>
<div style="color:black; background-color:white">
<pre>completefunc: <span style="color:blue">function</span>() {
  ...<span style="color:blue">do</span> something...
},
</pre>
</div>
<p>or</p>
<div style="color:black; background-color:white">
<pre>completefunc: doSomething,                  <span style="color:green">// Where doSomething is the name of your function</span>
</pre>
</div>
<p><em>debug</em><br>
Setting <span class="codeInline">debug: true</span> indicates that you would like to receive messages if anything obvious is wrong with the function call, like using a column name which doesn't exist. I call this
<a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPDisplayRelatedInfo&amp;ANCHOR#DebugMode">
debug mode</a>.</p>
<h3>Examples</h3>
<div style="color:black; background-color:white">
<pre>$().SPServices.SPDisplayRelatedInfo({
	columnName: <span style="color:#a31515">"System"</span>,
	relatedList: <span style="color:#a31515">"Systems"</span>,
	relatedListColumn: <span style="color:#a31515">"Title"</span>,
	relatedColumns: [<span style="color:#a31515">"System_x0020_Image"</span>, <span style="color:#a31515">"Lead_x0020_Sales_x0020_Rep"</span>],
	displayFormat: <span style="color:#a31515">"list"</span>
});
</pre>
</div>
<p>So I’m asking SPDisplayRelatedInfo to show me the values in the <strong>
<span class="codeInline">System_x0020_Image</span></strong> and <strong><span class="codeInline">Lead_x0020_Sales_x0020_Rep</span></strong> columns (these are the
<a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPDisplayRelatedInfo&amp;ANCHOR#StaticName">
StaticNames</a> of the list columns as opposed to the <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPDisplayRelatedInfo&amp;ANCHOR#DisplayName">
DisplayNames</a>) in the <strong>Systems</strong> list under the <strong>System</strong> column in my form using the
<strong>list</strong> display format where the <strong>System</strong> value matches the
<strong>Title</strong> value in the <strong>Systems</strong> list. I’m just taking the default CSS classes for the example. As you can see, you can pass in any CSS class you’d like to make the SPDisplayRelatedInfo output match your site branding.<br>
<img alt="" src="http://mdasblog.files.wordpress.com/2009/11/clip_image004.jpg"><br>
<br>
<br>
In this example, I'm displaying some information about the Region. To make the output look better, I'm doing a little post-processing on the
<strong><span class="codeInline">Total_x0020_Sales</span></strong> column. You’ll see that I’m both prepending the value with “$” and right justifying it. In my case, the column is
<strong><span class="codeInline">Region</span></strong> and the <strong><span class="codeInline">Total_x0020_Sales</span></strong> column is the 4th one, so I’m using
<span class="codeInline">:nth-child(4)</span>.</p>
<div style="color:black; background-color:white">
<pre>$().SPServices.SPDisplayRelatedInfo({       
               columnName: <span style="color:#a31515">"Region"</span>, 
               relatedWebURL: <span style="color:#a31515">"/Intranet/JQueryLib"</span>,
               relatedList: <span style="color:#a31515">"Regions"</span>,
               relatedListColumn: <span style="color:#a31515">"Title"</span>,
               relatedColumns: [<span style="color:#a31515">"ID"</span>, <span style="color:#a31515">"Country"</span>, <span style="color:#a31515">"Title"</span>, <span style="color:#a31515">"Total_x0020_Sales"</span>],
               displayFormat: <span style="color:#a31515">"table"</span>, 
               completefunc: addDollarSigns,
               debug: <span style="color:blue">true</span>
});
</pre>
</div>
<p>&nbsp;</p>
<div style="color:black; background-color:white">
<pre><span style="color:blue">function</span> addDollarSigns() {
               $(<span style="color:#a31515">"#SPDisplayRelatedInfo_Region td:nth-child(4)"</span>).prepend(<span style="color:#a31515">"$"</span>).css(<span style="color:#a31515">"textAlign"</span>, <span style="color:#a31515">"right"</span>);
}
</pre>
</div>
<p><img alt="" src="http://mdasblog.files.wordpress.com/2010/03/image.png"></p>
</div>
<div></div>

            </div>