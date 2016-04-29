
                
<h3>Function</h3>
<div class="wikidoc"><strong>$().SPServices.SPFindMMSPicker</strong></div>
<h3>Certification</h3>
<div class="wikidoc">&nbsp;<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" alt="Certified for SharePoint 2010" style="border-style:none"></a></div>
<h3>Functionality</h3>
<p>The SPFindMMSPicker function helps you find a Managed Metadata Service (MMS) Picker's values.</p>
<h3>Syntax</h3>
<div style="background-color:white; color:black">
<pre>$().SPServices.SPFindMMSPicker({<br>  MMSDisplayName: ""<br>});</pre>
</div>
<p><strong><em>MMSDisplayName</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;&amp;ANCHOR#DisplayName">DisplayName</a> of the People Picker in the form.</p>
<h3>Returns</h3>
<p>The function returns an array of terms, with both the guid and the value for each term.</p>
<h3>Example</h3>
<p>Assume there is a MMS Picker in the form for a column named <strong>Office</strong> which allows multiple values and that it is set like so:<strong>&nbsp;</strong></p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=SPServices&amp;DownloadId=677978"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=SPServices&amp;DownloadId=677979" alt="image" style="margin:0px; padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px" height="27" border="0" width="599"></a></p>
<p>After the call:</p>
<div style="background-color:white; color:black"><span style="color:blue"></span><span style="color:blue">
<div style="background-color:white; color:black">
<pre><div style="color:black; background-color:white"><pre><span style="color:blue">var</span> office = $().SPServices.SPFindMMSPicker({
  MMSDisplayName: <span style="color:#a31515">"Office"</span>
}); 
</pre>
</div>
</pre>
</div>
</span></div>
<p>office will be an object like this:</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=SPServices&amp;DownloadId=677980"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=SPServices&amp;DownloadId=677981" alt="image" style="margin:0px; padding-left:0px; padding-right:0px; display:inline; padding-top:0px; border:0px" height="234" border="0" width="1019"></a></p>
<p>Note that invalid values will have the guid set to "00000000-0000-0000-0000-000000000000".</p>

            