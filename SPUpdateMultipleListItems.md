
                
<h3>Function</h3>
<p><strong>$().SPServices.SPUpdateMultipleListItems</strong></p>
<h3>Certification</h3>
<p><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" alt="Certified for SharePoint 2007" style="border-style:none"></a>&nbsp;<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" alt="Certified for SharePoint 2010" style="border-style:none"></a></p>
<h3>Functionality</h3>
<p>SPUpdateMultipleListItems allows you to update multiple items in a list based upon some common characteristic or metadata criteria.</p>
<p><strong>IMPORTANT NOTE:</strong> The first iterations of this function only worked with lists, not Document Libraries. As of
<a href="http://spservices.codeplex.com/releases/view/62021">v0.6.1</a>, it works with Document libraries as well.</p>
<h3>How Does It Work?</h3>
<p>The SPUpdateMultipleListItems function works like this:</p>
<ul>
<li>It first calls GetListItems with the provided CAMLQuery to find all off the items which meet the criteria
</li><li>Then the function calls UpdateListItems and updates all of the items found with the values provided
</li></ul>
<h3>Prerequisites</h3>
<p>None</p>
<h3>Syntax</h3>
<div style="color:black; background-color:white">
<pre>$().SPServices.SPUpdateMultipleListItems({<br>  webURL: <span style="color:#a31515">""</span>,<br>  listName: <span style="color:#a31515">""</span>,<br>  CAMLQuery: <span style="color:#a31515">""</span>,<br>  batchCmd: <span style="color:#a31515">"Update"</span>,<br>  valuepairs: [],<br>  debug: <span style="color:blue">false</span>,
  completefunc: <span style="color:blue">null<br></span>});
</pre>
</div>
<p><em>webURL</em> <br>
The URL of the Web (site) which contains the list. If not specified, the current site is used. Examples would be: "/", "/Accounting", "/Departments/HR", etc. Note: It's always best to use relative URLs.
<br>
<br>
<strong><em>listName</em></strong> <br>
The name or GUID of the list. If you choose to use the GUID, it should look like: "{E73FEA09-CF8F-4B30-88C7-6FA996EE1706}". Note also that if you use the GUID, you do not need to specify the w<em>ebURL</em> if the list is in another site.
<br>
<br>
<em><strong>CAMLQuery</strong></em> <br>
The CAMLQuery option allows you to specify the filter on the list. CAMLQuery here should contain valid CAML such as:</p>
<div style="background-color:white; color:black">
<pre>CAMLQuery: <span style="color:#a31515">"&lt;Query&gt;&lt;Where&gt;&lt;Eq&gt;&lt;FieldRef Name='Status'/&gt;&lt;Value Type='Text'&gt;Active&lt;/Value&gt;&lt;/Eq&gt;&lt;/Where&gt;&lt;/Query&gt;"</span>
</pre>
</div>
<p><em>batchCmd</em> <br>
The batchCmd option specifies what the action should be. The choices are Update or Delete. Update is the default.</p>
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
<pre>completefunc: doSomething,                  <span style="color:green">// Where doSomething is the name of your function</span></pre>
</div>
<p>&nbsp;</p>
<p><em>debug</em> <br>
Setting <span class="codeInline">debug: true</span> indicates that you would like to receive messages if anything obvious is wrong with the function call, like using a column name which doesn't exist. I call this
<a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPDisplayRelatedInfo&amp;ANCHOR#DebugMode">
debug mode</a>. <br>
<strong>NOTE</strong>: Debug mode is not implemented in the initial release of SPUpdateMultipleListItems in v0.5.8.</p>
<h3>Examples</h3>
<div style="background-color:white; color:black">
<pre>$().SPServices.SPUpdateMultipleListItems({
  listName: <span style="color:#a31515">"States"</span>,
  CAMLQuery: <span style="color:#a31515"><span style="color:#a31515">"&lt;Query&gt;&lt;Where&gt;&lt;Eq&gt;&lt;FieldRef Name='Status'/&gt;&lt;Value Type='Text'&gt;Active&lt;/Value&gt;&lt;/Eq&gt;&lt;/Where&gt;&lt;/Query&gt;"</span></span>,
  valuepairs: <span style="color:#a31515">[["Status", "Inactive"]]</span>
}); </pre>
</div>
<p>This call to SPUpdateMultipleListItems will update all of the items in the States list which have their Status = "Active", setting their Status = "Inactive".</p>
<div style="background-color:white; color:black">
<pre>$().SPServices.SPUpdateMultipleListItems({
  listName: <span style="color:#a31515">"States"</span>,
  CAMLQuery: <span style="color:#a31515"><span style="color:#a31515">"&lt;Query&gt;&lt;Where&gt;&lt;Eq&gt;&lt;FieldRef Name='Status'/&gt;&lt;Value Type='Text'&gt;Inactive&lt;/Value&gt;&lt;/Eq&gt;&lt;/Where&gt;&lt;/Query&gt;"</span></span>,
  batchCmd: <span style="color:#a31515">"Delete"</span><br>}); </pre>
</div>
<p>This call to SPUpdateMultipleListItems will delete all of the items in the States list which have their Status = "Inactive".</p>

            