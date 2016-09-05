## Description
Adds the given uris to the given group using the given dotCMS host as the host the uris should be looked up.

## Methods
This method is supported by both minify tools: **`$jsMinifyTool.addFiles() & $cssMinifyTool.addFiles()`** and has a few alternative signatures as you can see below. They all do the same thing, but the shorter ones use defaults for some of the attributes for convenience.

`.addFiles(fileUris, group)`<br>
`.addFiles(fileUris, group, host)`

## Parameters
<table>
<tr>
<th>Field</th>
<th>Type</th> 
<th>Description</th>
</tr>
<tr>
<td valign="top"><b>fileUris</b><br><i>required</i></td>
<td>String</td>
<td>The fileUris to add, separated by a comma. For instance: "/path/to/file.js,/path/to/another/file.js".</td>
</tr>
<tr>
<td valign="top"><b>group</b><br><i>required</i></td>
<td>String</td>
<td>The group to add the file to.</td>
</tr>
<tr>
<td valign="top"><b>host</b><br><i>optional</i></td>
<td>com.dotmarketing.beans.Host</td>
<td>The dotCMS host that will be used to retrieve the filesUris. If no host is provided the current host is used. Use null to skip this parameter.</td>
</tr>
</table>