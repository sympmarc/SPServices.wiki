<div class="WikiContent" id="WikiContent">
                
<div class="wikidoc">
<h3>Function</h3>
<b>$().SPServices.SPLookupAddNew</b><br>
<h3>Certification</h3>
<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border:none" title="Certified for SharePoint 2007" alt="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg"></a>
<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border:none" title="Works with Caveats with SharePoint 2010" alt="Works with Caveats with SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-works.jpg"></a><br>
While this function works with SharePoint 2010, because of the modal dialogs the user will get "lost". Alternatively, if you've turned off the modal dialogs, the function works just great.<br>
<h3>Functionality</h3>
The SPLookupAddNew function allows you to provide a link in forms for Lookup columns so that the user can add new values to the Lookup list easily. It is based on a blog post by Waldek Mastykarzv (see
<a href="http://spservices.codeplex.com/wikipage?title=Credits&amp;referringTitle=%24%28%29.SPServices.SPLookupAddNew">
Credits</a>).<br>
<h3>How Does It Work?</h3>
The function works like this:
<ol>
<li>Uses GetList for the current list to determine the details for lookupColumn </li><li>Uses GetList for the Lookup column's list to determine the list's URL
</li><li>Uses GetFormCollection to get the URL for the NewItem form for the Lookup column's list
</li><li>Appends the link to the Lookup columns's formbody table cell using the promptText provided
</li><li>The link is enclosed in a DIV for easier manipulation with completefunc. The DIV's id takes the form:
<span class="codeInline">"SPLookupAddNew_" + lookupColumnStaticName</span>, e.g., if the lookupColumn is 'a b c', then the
<span class="codeInline">id="SPLookupAddNew_a_x0020_b_x0020_c"</span>
</li></ol>
<h3>Prerequisites</h3>
<ul>
<li>The form displays a Lookup column.</li></ul>
<h3>Syntax</h3>
<div style="color:Black; background-color:White">
<pre>$().SPServices.SPLookupAddNew({	
	lookupColumn: <span style="color:#A31515">""</span>,
	promptText: <span style="color:#A31515">"Add new {0}"</span>,
	newWindow: <span style="color:Blue">false</span>,
	ContentTypeID: <span style="color:#A31515">""</span>,
	completefunc: <span style="color:Blue">null</span>,
	debug: <span style="color:Blue">true</span>
});
</pre>
</div>
<b><i>lookupColumn</i></b><br>
The <a href="http://spservices.codeplex.com/wikipage?title=Glossary&amp;referringTitle=%24%28%29.SPServices.SPLookupAddNew&amp;ANCHOR#DisplayName">
DisplayName</a> of the Lookup column in the form<br>
<br>
<i>promptText</i><br>
The text to display as a link to add a new value to the lookup list. If you include the {0} placeholder, it will be replaced with the value of
<i>looukupColumn</i>. The default value is "Add new {0}".<br>
<br>
<i>newWindow</i><br>
If true, the link will open in a new window <b>without</b> passing the Source. The default value is false.<br>
<br>
<i>ContentTypeID</i><br>
If ContentTypeID is specified, it will be passed on the Query String to the NewForm for the Lookup column's list. e.g., "/SiteName/NewForm.aspx?ContentTypeID=0x0100FD8C376B70E78A46974ECF1B10F8D7AD"<br>
<br>
<i>completefunc</i><br>
If specified, the completefunc will be called upon successful completion of the call to SPLookupAddNew. Potential uses for the completefunc: consistent default formatting overrides, additional lookup customizations, image manipulations, etc. You can pass your
 completefunc in either of these two ways:<br>
<div style="color:Black; background-color:White">
<pre>completefunc: <span style="color:Blue">function</span>() {
  ...<span style="color:Blue">do</span> something...
},
</pre>
</div>
or<br>
<div style="color:Black; background-color:White">
<pre>completefunc: doSomething,                  <span style="color:Green">// Where doSomething is the name of your function</span>
</pre>
</div>
<i>debug</i><br>
Setting <span class="codeInline">debug: true</span> indicates that you would like to receive messages if anything obvious is wrong with the function call, like using a column name which doesn't exist. I call this
<a href="http://spservices.codeplex.com/wikipage?title=Glossary&amp;referringTitle=%24%28%29.SPServices.SPLookupAddNew&amp;ANCHOR#DebugMode">
debug mode</a>.<br>
<h3>Example</h3>
<div style="color:Black; background-color:White">
<pre>$(document).ready(<span style="color:Blue">function</span>() {
	$().SPServices.SPLookupAddNew({	
		lookupColumn: <span style="color:#A31515">"Region Name"</span>,
		promptText: <span style="color:#A31515">"Add new {0} "</span>
	});
});
</pre>
</div>
<img src="http://mdasblog.files.wordpress.com/2009/10/splookupaddnew.jpg?w=450"><br>
The prompt in this example will be 'Add new Region Name'. Other prompt examples:
<ul>
<li>'Add {0}' --&gt; 'Add Region Name' </li><li>'Enter a new {0} if you want' --&gt; 'Enter a new Region Name if you want'
</li><li>'Add one' --&gt; 'Add one' (by not providing the {0} placeholder, the lookupColumn name is not displayed)</li></ul>
</div>
<div></div>

            </div>