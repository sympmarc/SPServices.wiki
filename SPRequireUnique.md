
                
<div class="wikidoc">
<h3>Function</h3>
<p><strong>$().SPServices.SPRequireUnique</strong></p>
<h3>Certification</h3>
<p><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2007" alt="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" style="border-bottom-style:none; border-right-style:none; border-top-style:none; border-left-style:none"></a>&nbsp;<img title="Certified for SharePoint 2010" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" style="border-bottom-style:none; border-right-style:none; border-top-style:none; border-left-style:none"></p>
<h3>Functionality</h3>
<p>Checks to see if the value for a column on the form is unique in the list. The idea for this function came from testing
<a href="/wikipage?title=%24%28%29.SPServices.SPCascadeDropdowns&amp;referringTitle=%24%28%29.SPServices.SPRequireUnique">
$().SPServices.SPCascadeDropdowns</a>. When using lists like relational tables, you want to be sure that at least one column contains unique values. Currently, the function works only with
<span class="codeInline">Single line of text</span> columns, and will generally be used with the Title column. There is considerable flexibility in the use of this function based on the combination of options and the ability to change the messages and their
 formatting. <br>
<br>
Note that this function will work on the NewForm and EditForm for a list, but not in the datasheet view. The intent is to put some rigor around the normal item creation process. Because this is a client-side function, it does not pervasively enforce the uniqueness
 rule.</p>
<h3>Prerequisites</h3>
<p><em>None</em></p>
<h3>Syntax</h3>
<div style="background-color:white; color:black">
<pre>$().SPServices.SPRequireUnique({	
  columnStaticName: <span style="color:#a31515">"Title"</span>,
  duplicateAction: 0,
  ignoreCase: <span style="color:#a31515">false</span>,
  initMsg: <span style="color:#a31515">"This value must be unique."</span>,
  initMsgCSSClass: <span style="color:#a31515">"ms-vb"</span>,
  errMsg: <span style="color:#a31515">"This value is not unique."</span>,
  errMsgCSSClass: <span style="color:#a31515">"ms-formvalidation"</span>,<br>  showDupes: <span style="color:#a31515">false</span>,<br>  completefunc: <span style="color:blue">null</span>
});</pre>
</div>
<p><em>columnStaticName</em> <br>
The <a href="/wikipage?title=Glossary&amp;referringTitle=%24%28%29.SPServices.SPRequireUnique&amp;ANCHOR#StaticName">
StaticName</a> of the column on the form. The default value is "Title".
<br>
<br>
<em>duplicateAction</em> <br>
This indicates what should happen if the user enters a value which already exists. The default is 0 (warn).</p>
<ul>
<li>0 = warn means that a warning message will be placed on the screen, but the user can save the item
</li><li>1 = prevent means that a warning message will be placed on the screen and the user will be prevented from saving the item (the OK button will be disabled until a unique value is entered)
</li></ul>
<p><em>ignoreCase</em> <br>
If set to true, the function ignores case, if false it looks for an exact match. The default is
<span class="codeInline">false</span>. <br>
<br>
<em>initMsg</em> <br>
The initial message to display after setup. The message is displayed below in input control, but above the column description, if any. The default value is "This value must be unique."
<br>
<br>
<em>initMsgCSSClass</em> <br>
The CSS class for the initial message specified in <em>initMsg</em>. The default value is "ms-vb".
<br>
<br>
<em>errMsg</em> <br>
The error message to display if the value is not unique. The message is displayed below in input control, but above the column description, if any. (This is the same location as the
<em>initMsg</em>.) The default value is "This value is not unique." <br>
<br>
<em>errMsgCSSClass</em> <br>
The CSS class for the error message specified in <em>errMsg</em>. The default value is "ms-formvalidation".</p>
<p><em>showDupes <br>
</em>If true, the function will show the other items in the list which are duplicates as links so that one can easily research what they are and potentially clean them up.
<br>
<em></em></p>
<p><em>completefunc</em> <br>
If specified, the completefunc will be called upon successful completion of the call to SPRequireUnique. Potential uses for the completefunc: consistent default formatting overrides, additional lookup customizations, image manipulations, etc. You can pass your
 completefunc in either of these two ways:</p>
<div style="background-color:white; color:black">
<pre>completefunc: <span style="color:blue">function</span>() {
  ...<span style="color:blue">do</span> something...
},</pre>
</div>
<p>or</p>
<div style="background-color:white; color:black">
<pre>completefunc: doSomething,                  <span style="color:green">// Where doSomething is the name of your function</span></pre>
</div>
<h3>Example</h3>
<p>The following example will require the Title column to be unique. <br>
<br>
</p>
<div style="background-color:white; color:black">
<pre>&lt;script language=<span style="color:#a31515">"javascript"</span> type=<span style="color:#a31515">"text/javascript"</span> src=<span style="color:#a31515">"../../jQuery%20Libraries/jquery-1.3.2.min.js"</span>&gt;&lt;/script&gt;
&lt;script language=<span style="color:#a31515">"javascript"</span> type=<span style="color:#a31515">"text/javascript"</span> src=<span style="color:#a31515">"../../jQuery%20Libraries/jquery.SPServices-0.4.6.min.js"</span>&gt;&lt;/script&gt;
&lt;script language=<span style="color:#a31515">"javascript"</span> type=<span style="color:#a31515">"text/javascript"</span>&gt;
	$(document).ready(<span style="color:blue">function</span>() {
		$().SPServices.SPRequireUnique({	
			columnStaticName: <span style="color:#a31515">"Title"</span>,
			duplicateAction: 0,
			ignoreCase: <span style="color:#a31515">"false"</span>,
			initMsg: <span style="color:#a31515">"This value must be unique."</span>,
			initMsgCSSClass: <span style="color:#a31515">"ms-vb"</span>,
			errMsg: <span style="color:#a31515">"This value is not unique."</span>,
			errMsgCSSClass: <span style="color:#a31515">"ms-formvalidation"</span>
		});
	});
&lt;/script&gt;</pre>
</div>
<p><br>
This screenshot shows how the initMsg is displayed below the State column (State is the DisplayName for the Title column in this list):
<br>
<img alt="" src="http://mdasblog.wordpress.com/files/2009/10/sprequireunique1.jpg">
<br>
<br>
This screenshot shows the errMsg being displayed because the value 'Alabama' already exists in the State column of an existing item. Note also that the OK buttons are disabled, preventing the user from saving the duplicate value.
<br>
<img alt="" src="http://mdasblog.wordpress.com/files/2009/10/sprequireunique2.jpg" style="border-bottom:0px; border-left:0px; padding-left:0px; padding-right:0px; border-top:0px; border-right:0px; padding-top:0px" border="0"></p>
<p>And with showDupes set to true:</p>
<p><a href="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=217519"><img title="SNAGHTMLe833657" alt="SNAGHTMLe833657" src="http://download.codeplex.com/download?ProjectName=SPServices&amp;DownloadId=217520" style="border-bottom:0px; border-left:0px; padding-left:0px; padding-right:0px; display:inline; border-top:0px; border-right:0px; padding-top:0px" height="209" border="0" width="640"></a></p>
</div>
<div></div>

            