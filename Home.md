# Welcome to the SPServices wiki!

You could see complete documentation on [CodePlex](http://spservices.codeplex.com/documentation)
## Core
<table>
<tr>
<th>Function Name</th>
<th>Short Description</th>
<th>Introduced</th>
<th>Certification</th>
</tr><tr>
<td><a href="http://spservices.codeplex.com/wikipage?title=$().SPServices&referringTitle=Documentation">$().SPServices</a></td>
<td>This is the core function of the library, which you can use to make Ajax calls to the SharePoint Web Services. Note: As of version 2013.01, all calls return a <a href="http://api.jquery.com/category/deferred-object/">jQuery deferred object</a> aka a promise.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=31744">0.2.3</a></td>
<td>See individual Web Services</td>
</tr><tr>
<td><a href="http://spservices.codeplex.com/wikipage?title=$().SPServices.defaults&referringTitle=Documentation">$().SPServices.defaults</a></td>
<td>With this defaults function, you can set the defaults for the remainder of the page life. This can be useful if you'd like to make many calls into the library for a single list or site.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=31793">0.2.4</a></td>
<td>N/A</td>
</tr><tr>
<td><a href="http://spservices.codeplex.com/wikipage?title=$().SPServices.Version&referringTitle=Documentation">$().SPServices.Version</a></td>
<td>Returns the current version of SPServices as a string, e.g., "0.7.2"</td>
<td><a href="http://spservices.codeplex.com/releases/view/81401">0.7.2</a></td>
<td>N/A</td>
</tr>
</table>

### Form Enhancements/Assistance
<table>
<tbody>
<tr>
<th>Function Name</th>
<th>Short Description</th>
<th>Introduced</th>
<th>SharePoint 2010</th>
</tr><tr>
<td><a href="https://github.com/sympmarc/SPServices/wiki/SPCascadeDropdowns">$().SPServices.SPCascadeDropdowns</a></td>
<td>This is the first function we implemented which allows you to take advantage of the Web Services calls in a meaningful way. It allows you to easily set up cascading dropdowns on a list form. (What we mean by cascading dropdowns is the situation where the
 available options for one column depend on the value you select in another column.)</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=31946">0.2.6</a></td>
<td><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></a></td>
</tr><tr>
<td><a href="/wikipage?title=$().SPServices.SPDisplayRelatedInfo&amp;referringTitle=Documentation">$().SPServices.SPDisplayRelatedInfo</a></td>
<td>This function lets you display related information on forms when an option in a dropdown is chosen.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=32341">0.2.9</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr><tr>
<td><a href="/wikipage?title=$().SPServices.SPLookupAddNew&amp;referringTitle=Documentation">$().SPServices.SPLookupAddNew</a></td>
<td>This function allows you to provide a link in forms for Lookup columns so that the user can add new values to the Lookup list easily. It is based on a blog post by Waldek Mastykarz. (see
<a href="/wikipage?title=Credits&amp;referringTitle=Documentation">Credits</a>)</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=33921">0.3.2</a></td>
<td><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border-style:none" alt="Works with Caveats with SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_works.jpg" title="Works with Caveats with SharePoint 2010"></a></td>
</tr><tr>
<td><a href="/wikipage?title=$().SPServices.SPRedirectWithID&amp;referringTitle=Documentation">$().SPServices.SPRedirectWithID</a></td>
<td>This function allows you to redirect to a another page from a new item form <strong>
with</strong> the new item's ID. This allows chaining of forms from item creation onward.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=34458">0.4.0</a></td>
<td><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border-style:none" alt="Not Tested with SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_notest.jpg" title="Not Tested with SharePoint 2010"></a></td>
</tr><tr>
<td><a href="/wikipage?title=$().SPServices.SPRequireUnique&amp;referringTitle=Documentation">$().SPServices.SPRequireUnique</a></td>
<td>Checks to see if the value for a column on the form is unique in the list.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=34458">0.4.0</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr><tr>
<td><a href="/wikipage?title=$().SPServices.SPSetMultiSelectSizes&amp;referringTitle=Documentation">$().SPServices.SPSetMultiSelectSizes</a></td>
<td>Sets the size of the boxes in a multi-select picker based on the values they contain.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=37505">0.4.8</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr><tr>
<td><a href="/wikipage?title=$().SPServices.SPArrangeChoices&amp;referringTitle=Documentation">$().SPServices.SPArrangeChoices</a></td>
<td>Rearranges radio buttons or checkboxes in a form from vertical to horizontal display to save page real estate.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=34865">0.5.0</a></td>
<td><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></a></td>
</tr><tr>
<td><a href="/wikipage?title=$().SPServices.SPAutocomplete&amp;referringTitle=Documentation">$().SPServices.SPAutocomplete</a></td>
<td>The SPAutocomplete lets you provide values for a <span class="codeInline">Single line of text column</span> from values in a SharePoint list. The function is highly configurable and can enhance the user experience with forms.</td>
<td><a href="http://spservices.codeplex.com/releases/view/42672">0.5.4</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr><tr>
<td><a href="http://spservices.codeplex.com/wikipage?title=%24%28%29.SPServices.SPUpdateMultipleListItems">$().SPServices.SPUpdateMultipleListItems</a></td>
<td>SPUpdateMultipleListItems allows you to update multiple items in a list based upon some common characteristic or metadata criteria.</td>
<td><a target="_self" href="http://spservices.codeplex.com/releases/view/53275">0.5.8</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr><tr>
<td><a href="http://spservices.codeplex.com/wikipage?title=%24%28%29.SPServices.SPFilterDropdown">$().SPServices.SPFilterDropdown</a></td>
<td>The SPFilterDropdown function allows you to filter the values available in a Lookup column using CAML against the Lookup column's source list.</td>
<td><a href="http://spservices.codeplex.com/releases/view/62021">0.6.1</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr><tr>
<td><a href="http://spservices.codeplex.com/wikipage?title=%24%28%29.SPServices.SPComplexToSimpleDropdown">$().SPServices.SPComplexToSimpleDropdown</a></td>
<td>Converts a "complex" dropdown (which SharePoint displays if there are 20+ options) to a "simple" dropdown (select).</td>
<td><a href="http://spservices.codeplex.com/releases/view/64390">0.6.2</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr><tr>
<td><a href="http://spservices.codeplex.com/wikipage?title=%24%28%29.SPServices.SPFindPeoplePicker">$().SPServices.SPFindPeoplePicker</a></td>
<td>The SPFindPeoplePicker function helps you find and set People Picker column values.</td>
<td><a href="http://spservices.codeplex.com/releases/view/81401">0.7.2</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr><tr>
<td><a href="/wikipage?title=%24%28%29.SPServices.SPFindMMSPicker">$().SPServices.SPFindMMSPicker</a></td>
<td>The SPFindMMSPicker function helps you find an MMS Picker's values.</td>
<td><a href="/releases/view/92552" title="2013.01">2013.01</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
</tbody>
</table>

### Utilities
<table>
<tbody>
<tr>
<th>Function Name</th>
<th>Short Description</th>
<th>Introduced</th>
<th>SharePoint 2010</th>
</tr>
<tr>
<td><strong><a href="/wikipage?title=$().SPServices.SPGetCurrentSite&amp;referringTitle=Documentation">$().SPServices.SPGetCurrentSite</a></strong></td>
<td>This utility function, which is also publicly available, simply returns the current site's URL. It mirrors the functionality of the WebUrlFromPageUrl operation.</td>
<td><a href="http://spservices.codeplex.com/releases/view/31793">0.2.4</a></td>
<td><a href="http://spservices.codeplex.com/wikipage?title=Glossary#Certification"><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></a></td>
</tr>
<tr>
<td><strong><a href="/wikipage?title=$().SPServices.SPDebugXMLHttpResult&amp;referringTitle=Documentation">$().SPServices.SPDebugXMLHttpResult</a></strong></td>
<td>This function displays the XMLHttpResult from an Ajax call formatted for easy debugging. You can call it manually as part of your completefunc.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=32949">0.2.10</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="/wikipage?title=$().SPServices.SPGetCurrentUser&amp;referringTitle=Documentation">$().SPServices.SPGetCurrentUser</a></strong></td>
<td>This function returns information about the current user. It is based on an insightful trick from Einar Otto Stangvik (see
<a href="/wikipage?title=Credits&amp;referringTitle=Documentation">Credits</a>).</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=33657">0.3.1</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="/wikipage?title=$().SPServices.SPGetLastItemId&amp;referringTitle=Documentation">$().SPServices.SPGetLastItemId</a></strong></td>
<td>Function to return the ID of the last item created on a list by a specific user. Useful for maintaining parent/child relationships.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=34458">0.4.0</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="/wikipage?title=$().SPServices.SPGetDisplayFromStatic&amp;referringTitle=Documentation">$().SPServices.SPGetDisplayFromStatic</a></strong></td>
<td>This function returns the <a href="/wikipage?title=Glossary&amp;referringTitle=Documentation&amp;ANCHOR#DisplayName">
DisplayName</a> for a column based on the <a href="/wikipage?title=Glossary&amp;referringTitle=Documentation&amp;ANCHOR#StaticName">
StaticName</a>.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=34458">0.4.0</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="/wikipage?title=$().SPServices.SPGetStaticFromDisplay&amp;referringTitle=Documentation">$().SPServices.SPGetStaticFromDisplay</a></strong></td>
<td>This function returns the <a href="/wikipage?title=Glossary&amp;referringTitle=Documentation&amp;ANCHOR#StaticName">
StaticName</a> for a column based on the <a href="/wikipage?title=Glossary&amp;referringTitle=Documentation&amp;ANCHOR#DisplayName">
DisplayName</a>.</td>
<td><a href="http://spservices.codeplex.com/releases/view/42672">0.5.4</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="/wikipage?title=$().SPServices.SPScriptAudit&amp;referringTitle=Documentation">$().SPServices.SPScriptAudit</a></strong></td>
<td>The SPScriptAudit function allows you to run an auditing report showing where scripting is in use in a site.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=37505">0.4.8</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="/wikipage?title=$().SPServices.SPGetQueryString&amp;referringTitle=Documentation">$().SPServices.SPGetQueryString</a></strong></td>
<td>The SPGetQueryString function returns an array containing the Query String parameters and their values.</td>
<td><a href="http://spservices.codeplex.com/Release/ProjectReleases.aspx?ReleaseId=40011">0.5.1</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="http://spservices.codeplex.com/wikipage?title=$().SPServices.SPListNameFromUrl">$().SPServices.SPListNameFromUrl</a></strong></td>
<td>Returns the current list's GUID *if* called in the context of a list, meaning that the URL is within the list, like /DocLib or /Lists/ListName.</td>
<td><a href="http://spservices.codeplex.com/releases/view/47136">0.5.7</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="http://spservices.codeplex.com/wikipage?title=$().SPFilterNode">$().SPFilterNode</a></strong></td>
<td>Can be used to find namespaced elements in returned XML, such as rs:data or z:row from GetListItems.</td>
<td><a href="http://spservices.codeplex.com/releases/view/68781">0.7.0</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="/wikipage?title=%24%28%29.SPXmlToJson" title="SPXmlToJson">$().SPXmlToJson</a></strong></td>
<td>SPXmlToJson is a function to convert XML data into JSON for client-side processing.</td>
<td><a href="http://spservices.codeplex.com/releases/view/77486" title="0.7.1">0.7.1</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="/wikipage?title=$().SPServices.SPConvertDateToISO">$().SPServices.SPConvertDateToISO</a></strong></td>
<td>Convert a JavaScript date to the ISO 8601 format required by SharePoint to update list items.</td>
<td><a href="/releases/view/92552" title="2013.01">2013.01</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="https://spservices.codeplex.com/wikipage?title=$().SPServices.SPGetListItemsJson">$().SPServices.SPGetListItemsJson</a></strong></td>
<td>SPGetListItemsJson combines several SPServices capabilities into one powerful function. By calling
<a target="_blank" href="http://msdn.microsoft.com/en-us/library/lists.lists.getlistitemchangessincetoken(v=office.12).aspx">
GetListItemChangesSinceToken</a>, parsing the list schema, and passing the resulting mapping and data to
<a target="_blank" href="https://spservices.codeplex.com/wikipage?title=%24%28%29.SPXmlToJson">
SPXmlToJson</a> automagically, we have a one-stop shop for retrieving SharePoint list data in JSON format. No manual mapping required!</td>
<td><a href="https://spservices.codeplex.com/releases/view/116626">2014.01</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
<tr>
<td><strong><a href="https://spservices.codeplex.com/wikipage?title=%24%28%29.SPServices.SPDropdownCtl">$().SPServices.SPDropdownCtl</a></strong></td>
<td>The function finds a dropdown in a form based on the name of the column (either the DisplayName or the StaticName) and returns an object you can use in your own functions.</td>
<td><a href="https://spservices.codeplex.com/releases/view/116626">2014.01</a></td>
<td><img style="border-style:none" alt="Certified for SharePoint 2010" src="http://www.sympraxisconsulting.com/SPServices/sm_certified.jpg" title="Certified for SharePoint 2010"></td>
</tr>
</tbody>
</table>