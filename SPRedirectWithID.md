<div class="WikiContent" id="WikiContent">
                
<div class="wikidoc">
<h3>Function</h3>
<p><strong>$().SPServices.SPRedirectWithID</strong></p>
<h3>Certification</h3>
<p><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border-bottom-style:none; border-right-style:none; border-top-style:none; border-left-style:none" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" alt="Certified for SharePoint 2007" title="Certified for SharePoint 2007"></a>
<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border-bottom-style:none; border-right-style:none; border-top-style:none; border-left-style:none" src="http://www.sympraxisconsulting.com/SPServices/sp2010-notest.jpg" alt="Not Tested with SharePoint 2010" title="Not Tested with SharePoint 2010"></a></p>
<h3>Functionality</h3>
<p>This function allows you to redirect to a another page from a new item form with the new item's ID. This allows chaining of forms from item creation onward.
</p>
<p><strong>Important Notes: This function will not work in anonymous mode. See <a target="_blank" href="http://sympmarc.com/2011/01/28/spservices-spredirectwithid-in-anonymous-mode-nope-wont-work/">
this blog post</a> for details on why. Also, there must be a redirect in place, as
<a href="http://www.codeplex.com/site/users/view/rdoyle78">rdoyle78</a> points out in the comments below.</strong></p>
<p><strong>Tip</strong>: If you are using this function in conjunction with others in the library, call SPRedirectWithID first, as it will speed up the redirection.</p>
<h3>How Does It Work?</h3>
<p>Assuming your NewForm is called <span class="codeInline">NewFormCustom.aspx</span> and the redirectUrl is set to
<span class="codeInline">EditForm.aspx</span>:</p>
<ul>
<li>On the initial load of <span class="codeInline">NewFormCustom.aspx</span>, the form action is changed to point back to the same page, with
<span class="codeInline">?Source=NewFormCust.aspx?ID=[the last ID created by the current user]%26RealSource=[the actual Source for the page]</span>. The
<span class="codeInline">[the last ID created by the current user]</span> is determined by calling the
<a href="http://spservices.codeplex.com/wikipage?title=$().SPServices.SPGetLastItemId">
$().SPServices.SPGetLastItemId</a> function. </li><li>When the form reloads, because the ID is present on the Query String, the jQuery function then waits until
<span class="codeInline">[the last ID created by the current user]</span> is not equal to the value on the Query String. This ensures that the commit has completed. The
<span class="codeInline">[the last ID created by the current user]</span> is again determined by calling the
<a href="http://spservices.codeplex.com/wikipage?title=$().SPServices.SPGetLastItemId">
$().SPServices.SPGetLastItemId</a> function. </li><li>The user should then be redirected to <span class="codeInline">EditForm.aspx?ID=[the last ID created by the current user]</span>
</li></ul>
<h3>Syntax</h3>
<div style="background-color:white; color:black">
<pre>$().SPServices.SPRedirectWithID({	
	redirectUrl: <span style="color:#a31515">""</span>,
	qsParamName: "ID"
});</pre>
</div>
<p><strong><em>redirectUrl</em></strong> <br>
The page for the redirect. Upon save of the form, the page will refresh briefly and then be redirected to redirectUrl with the new item's ID on the Query String.
<br>
<br>
<em>qsParamName</em> <br>
In some cases, you may want to pass the newly created item's ID with a different parameter name than ID. Specify that name here, if needed. The default is ID.</p>
<h3>Example</h3>
<p>By placing the code below into any NewForm.aspx (or your customized version of it), the user will be redirected to EditForm.aspx with the ID for the newly created item as the value for OrderID. Thus, if the code is placed into the page:
<br>
<strong><span class="codeInline">http://servername/sitepath/Lists/listname/NewForm.aspx</span></strong>
<br>
the user will be redirected to <br>
<strong><span class="codeInline"><a href="http://servername/sitepath/Lists/listname/EditForm.aspx?OrderID=nnn">http://servername/sitepath/Lists/listname/EditForm.aspx?OrderID=nnn</a></span></strong>
<br>
after creating the item. <br>
<br>
</p>
<div style="background-color:white; color:black">
<pre>&lt;script language=<span style="color:#a31515">"javascript"</span> type=<span style="color:#a31515">"text/javascript"</span>&gt;
	$(document).ready(<span style="color:blue">function</span>() {
		$().SPServices.SPRedirectWithID({	
			redirectUrl: <span style="color:#a31515">"EditForm.aspx",</span>
			qsParamName: <span style="color:#a31515">"OrderID"</span>
		});
	});
&lt;/script&gt;</pre>
</div>
<p>The Source Query String parameter is preserved across the redirects, so: <br>
<strong><span class="codeInline">http://servername/sitepath/Lists/listname/NewForm.aspx?Source=/sitepath/default.aspx</span></strong>
<br>
will redirect to: <br>
<strong><span class="codeInline"><a href="http://servername/sitepath/Lists/listname/EditForm.aspx?OrderID=nnn&amp;Source=/sitepath/default.aspx">http://servername/sitepath/Lists/listname/EditForm.aspx?OrderID=nnn&amp;Source=/sitepath/default.aspx</a></span></strong>
<br>
<br>
It is possible to override the redirectUrl specified in the options by calling the page with a Query String parameter called RedirectURL. This allows for occasional overrides, if needed.
<br>
<strong><span class="codeInline">http://servername/sitepath/Lists/listname/NewForm.aspx?Source=/sitepath/default.aspx&amp;RedirectURL=/sitepath/Lists/listname/EditForm2.aspx</span></strong>
<br>
will redirect to: <br>
<strong><span class="codeInline">http://servername/sitepath/Lists/listname/EditForm2.aspx?OrderID=nnn&amp;Source=/sitepath/default.aspx</span></strong>
<br>
regardless of the value specified for redirectUrl in the options.</p>
</div>
<div></div>

            </div>