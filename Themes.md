The directory `/public/images/themes` contain any themes you add.   
Note there are only icon themes supported.   
The folder structure is: `<theme-name>/<type>.<ext>`,
with `<ext>` after the prefix:

* `ar-` and archive extension
* `audio` audio files
* `bin` executable
* `file` default icon
* `folder` default folder
* `folder-page` folder with index
* `img-` and archive extension
* `txt-` code source extension
* `x-` extensions from an array or without preview

```js
ar-zip.svg   // ar for archive - zip
txt-css.svg // txt to preview CSS code
x-doc.svg  // x for array : *.doc", "*.docx", "*.odm", "*.odt", "*.ott"
```

## Select Theme

To select a theme use the option `view > theme` in file `/private/conf/options.json`.

## Theme Development

You can customize `types.json` to include icon themes e.g.:   

```json
    "txt-html":         { "glob": ["*.htm", "*.html", "*.shtml", "*.xhtml"] },
    "txt-hpp":          { "glob": ["*.hpp"] },
    "txt-java":         { "glob": ["*.java"] },
    "txt-scala":        { "glob": ["*.scala"] },
    "txt-js":           { "glob": ["*.js"] },
    "txt-json":         { "glob": ["*.json"] },
    "txt-less":         { "glob": ["*.less"] },
    "txt-log":          { "glob": ["*.log", "changelog*"] },
    "txt-md":           { "glob": ["*.markdown", "*.md", "*.mdx"] },
```

## Resources SVG Icons and Symbols

You can easily find SVG icons of file extensions to include in your themes.   
Here some GitHub repos:


* Eva Icons pack of more than 480 Open Source icons   
[https://akveo.github.io/eva-icons/](https://akveo.github.io/eva-icons/)
* Feather Icons    
[https://feathericons.com/](https://feathericons.com/)
* Figma 4,000 Free Icons - Open Source Icon set   
[Streamline](https://www.figma.com/community/file/1250041133606945841/4-000-free-icons-open-source-icon-set)
* Hero icons   
[https://heroicons.com/](https://heroicons.com/)
* Iconify   
[https://iconify.design/](https://iconify.design/)
* Exclusive collection of free icons for commercial projects without attribution   
[https://uxwing.com/](https://uxwing.com/)
* Material Icon Theme   
[https://github.com/PKief/vscode-material-icon-theme](https://github.com/PKief/vscode-material-icon-theme)
* vscode-icons   
[https://github.com/vscode-icons/vscode-icons](https://github.com/vscode-icons/vscode-icons)
* file-icons   
[https://github.com/file-icons/icons/tree/master/svg](https://github.com/file-icons/icons/tree/master/svg)
* Nomo Dark Icon Theme   
[https://github.com/be5invis/vscode-iconset](https://github.com/be5invis/vscode-iconset)
* tal7aouy/vscode-icons   
[https://github.com/tal7aouy/vscode-icons](https://github.com/tal7aouy/vscode-icons)
* Studio-icons   
[https://github.com/jtlowe/studio-icons/tree/master/src/svg](https://github.com/jtlowe/studio-icons/tree/master/src/svg)
* Bearded-icons   
[https://github.com/BeardedBear/bearded-icons/tree/master/icons](https://github.com/BeardedBear/bearded-icons/tree/master/icons)
* City-lights-icons   
[https://github.com/Yummygum/city-lights-icons-vsc/tree/master/icons/svg](https://github.com/Yummygum/city-lights-icons-vsc/tree/master/icons/svg)
