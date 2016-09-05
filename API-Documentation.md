## Info
This page provides how-to information to help you make use of the dotCMS Minifier plugin.

## Methods
### Minify
* [[$jsMinifyTool.toScriptTag()|API-JavaScript-To-Script-Tag]] - Get the minified HTML *script* tag of the minified JavaScript files.
* [[$cssMinifyTool.toLinkTag()|API-CSS-To-Link-Tag]] - Get the HTML *link* tag of the minified CSS files.
* [[*.toUrl()|API-To-URL]] - Get a minified and combined version of the content of the files.

### Files
* [[*.addFiles()|API-Add-Files]] - Add the given uris to the given group.
* [[*.getFiles()|API-Get-Files]] - Get the files that were added to any of the given groups.
* [[*.getFileGroups()|API-Get-File-Groups]] - Get all created groups.

### Inline
* [[*.addInlines()|API-Add-Inlines]] - Add inline code to the given group.
* [[*.getInlines()|API-Get-Inlines]] - Get the inline codes that were added to the given group.
* [[*.getInlineGroups()|API-Get-Inline-Groups]] - Get all created groups for storing inline code.
* [[*.reset()|API-Reset]] - Remove all files and inline code.

### Host
* [[*.getHost()|API-Get-Host]] - Get the host or the alias by its hostName or Alias.

* todo = method supported by both minify tools: **$jsMinifyTool & $cssMinifyTool**
