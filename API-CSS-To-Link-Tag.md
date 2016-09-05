## Description
Returns one HTML <link> tag that links to the minify servlet that will combine and minify the CSS files in "filesOrGroups". The URL used for the href attribute is constructed using the toUrl(String, String, Host) method. Also see that method for how the "domain" and "host" parameters are used.

If in debug mode: a set of link tags (one for each referenced CSS file in "fileOrGroups") that directly links to the given CSS file. In this case nothing will be minified or combined. We are in debug mode if the URL that was used to do this request has a parameter with the name "debug". It's value does not matter.

If "extraAttributes" is provided its value will be included inside the <link> tags. This can be handy in the case of additional information such as "media=print".

Important to know is that all relative references inside of the files (such as references to images inside a CSS file) will be relative from the location of the first file in "filesOrGroups". So do not mix files that are located in different folders.

This method comes has a few alternative signatures as you can see below. They all do the same thing, but the shorter ones use defaults for some of the attributes for convience.

## Methods
`$cssMinifyTool.toLinkTag(filesOrGroups)`<br>
`$cssMinifyTool.toLinkTag(filesOrGroups, host)`<br>
`$cssMinifyTool.toLinkTag(filesOrGroups, domain)`<br>
`$cssMinifyTool.toLinkTag(filesOrGroups, domain, host, extraAttributes)`

## Parameters
<table>
<tr>
<th>Field</th>
<th>Type</th> 
<th>Description</th>
</tr>
<tr>
<td valign="top"><b>filesOrGroups</b><br><i>required</i></td>
<td>String</td>
<td>A comma separated list of file paths, or groups.</td>
</tr>
<tr>
<td valign="top"><b>domain</b><br><i>optional</i></td>
<td>String</td>
<td>The domain that should be used as the domain for the minifier URL. If no domain is provided the URL will be made relative. Setting this does not mean that the files in filesOrGroups will be retrieved from that server and minified, it just means that the domain of the generated Minify URL will point to that server. (For security reasons the Minifier does not load and minify files that are not located on one of the hosts of this dotCMS instance.). Setting this parameter is useful for things like using CDNs to host your content. Use null or "" to skip this parameter.</td>
</tr>
<tr>
<td valign="top"><b>host</b><br><i>optional</i></td>
<td>com.dotmarketing.beans.Host</td>
<td>The host where the given files can be found. Use null to skip this parameter.</td>
</tr>
<tr>
<tr>
<td valign="top"><b>extraAttributes</b><br><i>optional</i></td>
<td>String</td>
<td>A string containing additional attributes that need to be added to the <link> tags, such as "media=print". Use null or "" to skip this parameter.</td>
</tr>
<tr>
</table>

## Response
Returns one HTML <link> tag that links to the minify servlet that will combine and minify the CSS files in "filesOrGroups".