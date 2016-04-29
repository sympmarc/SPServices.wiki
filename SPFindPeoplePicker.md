
                
<h3>Function</h3>
<div class="wikidoc"><strong>$().SPServices.SPFindPeoplePicker</strong></div>
<h3>Certification</h3>
<div class="wikidoc"><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2007" alt="Certified for SharePoint 2007" src="http://www.sympraxisconsulting.com/SPServices/sp2007-cert.jpg" style="border-bottom-style:none; border-left-style:none; border-top-style:none; border-right-style:none"></a>
<a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img title="Certified for SharePoint 2010" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sp2010-cert.jpg" style="border-bottom-style:none; border-left-style:none; border-top-style:none; border-right-style:none"></a></div>
<h3>Functionality</h3>
<p>The <a href="http://spservices.codeplex.com/wikipage?title=%24%28%29.SPServices.SPFindPeoplePicker">
SPFindPeoplePicker</a> function helps you find and set People Picker columns. These little buggers are problem enough as it is, and selecting them and manipulating them with jQuery is something that a lot of people want to do. Add to that the fact that the
 People Picker is rendered differently in IE than in other browsers, and you have a challenge not unlike simple vs. complex dropdowns.</p>
<div class="wikidoc">These are the columns which let us select known users in SharePoint, and they look something like this:</div>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=SPServices&amp;DownloadId=490406"><img title="image" alt="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=SPServices&amp;DownloadId=490407" style="border-right-width:0px; margin:0px; padding-left:0px; padding-right:0px; display:inline; border-top-width:0px; border-bottom-width:0px; border-left-width:0px; padding-top:0px" height="48" border="0" width="415"></a></p>
<p>SPFindPeoplePicker allows you to get or set the values for People Pickers. When you call it with the
<a href="/wikipage?title=Glossary&amp;&amp;ANCHOR#DisplayName">DisplayName</a> of a People Picker, the function returns an object which contains information about the People Picker’s structure and current value.</p>
<p><strong><em>IMPORTANT NOTE: </em></strong>In v0.7.2, this function was mistakenly named $().SPFindPeoplePicker. This was inconsistent with the other function namespacing. As of 2013.01, both $().SPServices.SPFindPeoplePicker and $().SPFindPeoplePicker will
 work.</p>
<h3>Syntax</h3>
<div style="background-color:white; color:black">
<pre>$().SPServices.SPFindPeoplePicker({<br>&nbsp; peoplePickerDisplayName: "",<br>&nbsp; valueToSet: "",<br>&nbsp; checkNames: true<br>});</pre>
</div>
<p><strong><em>peoplePickerDisplayName</em></strong> <br>
The <a href="/wikipage?title=Glossary&amp;&amp;ANCHOR#DisplayName">DisplayName</a> of the People Picker in the form.&nbsp;
<br>
<br>
<em>valueToSet</em>&nbsp; <br>
If you'd like to set the value of the People Picker, optionally provide it here.&nbsp;
<br>
<br>
<em>checkNames</em>&nbsp; <br>
If you'd like to "click" on the Check Names icon to resolve the name in the People Picker, set checkNames to
<em>true</em>. The default value is <em>true</em>.</p>
<h3>Returns</h3>
<p>The function returns an object containing information and values which tell you about the People Picker you have specified:</p>
<p><em>row</em></p>
<p>This is reference to the table row which contains the People Picker. This can be useful if you want to hide or show the row conditionally based on some user action.</p>
<p><em>contents</em></p>
<p>The full contents of the <code>div[name='upLevelDiv']</code> element.</p>
<p><em>currentValue</em></p>
<p>The current value set in the People Picker. If you pass a value into the function, it will be set and returned in this string. If there are multiple people specified, they are returned separated by semi-colons, as in the People Picker display.</p>
<p><em>checkNames</em></p>
<p>This is a reference to the checkNames img tag in the People Picker. It’s used by the function to initiate resolution of a Person or Group value by firing the click event on it. Once you have this reference, you can do the same.</p>
<p><em>dictionaryEntries</em></p>
<p>If the browser is Internet Explorer, then this object will contain the full dictionary entry values for each user or group in the People Picker value. If the browser is not IE, then the function calls
<a href="http://spservices.codeplex.com/wikipage?title=Users%20and%20Groups&amp;referringTitle=%24%28%29.SPServices">
GetUserInfo</a> to retrieve similar values to mirror the dictionary entry structure.</p>
<h3>Example</h3>
<p>Assuming there is a People Picker in the form for a column named <strong>Sales Rep</strong> that is set to contain the two people Eric Mullerbeck and Marc Anderson:</p>
<div style="background-color:white; color:black"><span style="color:blue">
<div style="background-color:white; color:black">
<pre><span style="color:blue">var</span> salesRep = $().SPFindPeoplePicker({<br>  peoplePickerDisplayName: <span style="color:#a31515">"Sales Rep"</span><br><br>}); </pre>
</div>
</span></div>
<p><em>salesRep</em> will be an object with the following attributes. There are considerable differences between how the People Picker works in different browsers; the example below is from Internet Explorer. In the function I try to "smooth over"
 those differences.</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=spservices&amp;DownloadId=697538"><img title="image" alt="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=spservices&amp;DownloadId=697539" style="border-bottom:0px; border-left:0px; display:inline; border-top:0px; border-right:0px" height="409" border="0" width="526"></a></p>

            