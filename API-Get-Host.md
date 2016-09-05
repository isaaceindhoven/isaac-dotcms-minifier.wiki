## Description
Get the host or the alias that has the given string as its hostName or Alias. 

## Methods
This method is supported by both minify tools: **`$jsMinifyTool.getHost() & $cssMinifyTool.getHost()`** and is a convenience method to be used for all methods that take a Host object as their parameter.

`.getHost(hostNameOrAlias)`

## Parameters
<table>
<tr>
<th>Field</th>
<th>Type</th> 
<th>Description</th>
</tr>
<tr>
<td valign="top"><b>hostNameOrAlias</b><br><i>required</i></td>
<td>String</td>
<td>The name or the alias of one of the hosts on this dotCMS server.</td>
</tr>
</table>

## Response
The host or the alias that has the given string as its hostName or Alias.