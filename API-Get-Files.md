## Description
Return a set of FileAsset objects that were added to any of the given groups.

## Methods
This method is supported by both minifytools: **`$jsMinifyTool.getFiles() & $cssMinifyTool.getFiles()`**.

`.getFiles(groups)`

## Parameters
<table>
<tr>
<th>Field</th>
<th>Type</th> 
<th>Description</th>
</tr>
<tr>
<td valign="top"><b>groups</b><br><i>required</i></td>
<td>String</td>
<td>The groups to get the files from separated by commas.</td>
</tr>
</table>

## Response
A set of FileAsset objects that were added to any of the given groups.