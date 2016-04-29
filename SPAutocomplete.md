
                
<div class="wikidoc">
<h3>Function</h3>
<p><strong>$().SPServices.SPAutocomplete</strong></p>
<h3>Certification</h3>
<p><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2007" alt="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" style="border-bottom-style:none; border-right-style:none; border-top-style:none; border-left-style:none"></a>&nbsp;<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2010" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" style="border-bottom-style:none; border-right-style:none; border-top-style:none; border-left-style:none"></a></p>
<h3>Functionality</h3>
<p>The SPAutocomplete lets you provide values for a <span class="codeInline">Single line of text column</span> from values in a SharePoint list. The function is highly configurable and can enhance the user experience with forms.</p>
<h3>Demo Page</h3>
<p>Take a look at the <a href="http://www.sympraxisconsulting.com/Demos/Demo Pages/SPAutocomplete.aspx">
demo page</a>.</p>
<h3>Prerequisites</h3>
<ul>
<li>Source list contains a column of available values </li></ul>
<h3>Syntax</h3>
<div style="background-color:white; color:black">
<pre>$().SPServices.SPAutocomplete({
	WebURL: <span style="color:#a31515">""</span>,
	sourceList: <span style="color:#a31515">""</span>,
	sourceColumn: <span style="color:#a31515">""</span>,
	columnName: <span style="color:#a31515">""</span>,
	CAMLQuery: <span style="color:#a31515">""</span>,
	CAMLQueryOptions: <span style="color:#a31515">"&lt;QueryOptions&gt;&lt;/QueryOptions&gt;"</span>,
	filterType: <span style="color:#a31515">"BeginsWith"</span>,
	numChars: <span style="color:#a31515">0</span>,
	ignoreCase: <span style="color:blue">false</span>,
	highlightClass: <span style="color:#a31515">""</span>,
	uniqueVals: <span style="color:blue">false</span>,
	slideDownSpeed: <span style="color:#a31515">"fast"</span>,
<font color="#a5a5a5">	processingIndicator: <span style="color:#a31515">"&lt;img src='_layouts/images/REFRESH.GIF'/&gt;"</span>, // NOTE: This option has been deprecated as of v0.6.0
</font>	debug: <span style="color:blue">false</span>
});</pre>
</div>
<p><em>WebURL</em> <br>
The URL of the Web (site) which contains the sourceList. If not specified, the current site is used. Examples would be: "/", "/Accounting", "/Departments/HR", etc. Note: It's always best to use relative URLs.
<br>
<br>
<strong><em>sourceList</em></strong> <br>
The name or GUID of the list which contains the available values. If you choose to use the GUID, it should look like: "{E73FEA09-CF8F-4B30-88C7-6FA996EE1706}". Note also that if you use the GUID, you do not need to specify the
<em>WebURL</em> if the list is in another site. <br>
<br>
<strong><em>sourceColumn</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPAutocomplete&amp;ANCHOR#StaticName">
StaticName</a> of the source column in sourceList <br>
<br>
<strong><em>columnName</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPAutocomplete&amp;ANCHOR#DisplayName">
DisplayName</a> of the column in the form <br>
<br>
</p>
<p><em>CAMLQuery</em> <br>
The CAMLQuery option allows you to specify an additional filter on the relationshipList. The additional filter will be &lt;And&gt;ed with the existing CAML which is checking for matching items based on the parentColumn selection. Bacause it is combined with
 the CAML required to make the function work, CAMLQuery here should contain a CAML
<em><strong>fragment</strong></em> such as:</p>
<div style="background-color:white; color:black">
<pre>  CAMLQuery: <span style="color:#a31515">"&lt;Eq&gt;&lt;FieldRef Name='Status'/&gt;&lt;Value Type='Text'&gt;Active&lt;/Value&gt;&lt;/Eq&gt;"</span></pre>
<p><em>CAMLQueryOptions</em> <br>
This option can be used to specify additional options for retrieval from the sourceList. See the
<a href="http://msdn.microsoft.com/en-us/library/lists.lists.getlistitems.aspx" target="_blank">
MSDN documentation for GetListItems</a> for the syntax.</p>
</div>
<p><em>filterType</em> <br>
This option allows you to specify how values should be matched. The available values are [BeginsWith, Contains] and the default is "BeginsWith".</p>
<p><em>numChars</em> <br>
Wait until this number of characters has been typed before attempting any actions. The default is
<span class="codeInline">0</span>. </p>
<p><em>ignoreCase</em> <br>
If set to true, the function ignores case, if false it looks for an exact match. The default is
<span class="codeInline">false</span>.&nbsp; <br>
<br>
<em>highlightClass</em> <br>
When a matching value is shown, the matching characters are wrapped in a &lt;span&gt;. If highlightClass is specified, that class is applied to the span. An example might be:</p>
<pre>&nbsp; highlightClass: <span style="color:#a31515">"ms-bold",</span></pre>
<em>uniqueVals</em> <br>
If set to true, only unique values returned from sourceList will be shown. The default is
<span class="codeInline">false</span>. <br>
<p><em>slideDownSpeed</em> <br>
Speed at which the div should slide down when values match (milliseconds or <span class="codeInline">
["fast" | "slow"]</span>). The default is <span class="codeInline">
"fast"</span>. <br>
<br>
<font color="#666666"><em>processingIndicator</em>&nbsp;&nbsp; // NOTE: This option has been deprecated as of v0.6.0
<br>
If present, this markup will be shown while Web Service processing is occurring. The default is "&lt;img src='_layouts/images/REFRESH.GIF'/&gt;". Because this library requires no serverside deployment, I wanted to use one of the out of the box images.
 you can substitute whatever image or text you would like in HTML format. <br>
</font><br>
<em>debug</em> <br>
Setting <span class="codeInline">debug: true</span> indicates that you would like to receive messages if anything obvious is wrong with the function call, like using a column name which doesn't exist. I call this
<a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPAutocomplete&amp;ANCHOR#DebugMode">
debug mode</a>.</p>
<h3>Examples</h3>
<p>This is the sum total of what you'll need to add to your page to make the function work as it does in the
<a href="http://www.sympraxisconsulting.com/Demos/Demo Pages/SPAutocomplete.aspx">
demo page</a>. The first two lines simply pull the script files into the page, and the
<span class="codeInline">$(document).ready(function()</span> line is a jQuery function that says "Run this script when the page has been fully rendered". In the first call to the function, note that we're turning
<a href="/wikipage?title=Glossary&amp;referringTitle=$().SPServices.SPAutocomplete&amp;ANCHOR#DebugMode">
debug mode</a> on by setting <span class="codeInline">debug: true</span>. <br>
<br>
</p>
<div style="background-color:white; color:black">
<pre>&lt;script language=<span style="color:#a31515">"javascript"</span> type=<span style="color:#a31515">"text/javascript"</span> src=<span style="color:#a31515">"../../jQuery%20Libraries/jquery-1.4.2.js"</span>&gt;&lt;/script&gt;
&lt;script language=<span style="color:#a31515">"javascript"</span> type=<span style="color:#a31515">"text/javascript"</span> src=<span style="color:#a31515">"../../jQuery%20Libraries/jquery.SPServices-0.5.4.min.js"</span>&gt;&lt;/script&gt;
&lt;script language=<span style="color:#a31515">"javascript"</span> type=<span style="color:#a31515">"text/javascript"</span>&gt;
	$(document).ready(<span style="color:blue">function</span>() {
		$().SPServices.SPAutocomplete({	
			sourceList: <span style="color:#a31515">"Products"</span>,
			sourceColumn: <span style="color:#a31515">"Title"</span>,
			columnName: <span style="color:#a31515">"Title"</span>,
			ignoreCase: <span style="color:blue">true</span>,
			numChars: 3,
			slideDownSpeed: 1000,
			debug: <span style="color:blue">true</span>
		});
	});
&lt;/script&gt;</pre>
</div>
</div>
<div></div>

            