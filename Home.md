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
<td>$().SPServices
[GitHub](https://github.com/)</td>
<td>This is the core function of the library, which you can use to make Ajax calls to the SharePoint Web Services. Note: As of version 2013.01, all calls return a [ jQuery deferred object ](http://api.jquery.com/category/deferred-object/)  aka a promise.</td>
<td>0.2.3</td>
<td>See individual Web Services</td>
</tr><tr>
<td>$().SPServices.defaults</td>
<td>With this defaults function, you can set the defaults for the remainder of the page life. This can be useful if you'd like to make many calls into the library for a single list or site.</td>
<td>0.2.4</td>
<td>N/A</td>
</tr><tr>
<td>$().SPServices.Version</td>
<td>Returns the current version of SPServices as a string, e.g., "0.7.2"</td>
<td>0.7.2</td>
<td>N/A</td>
</tr>
</table>