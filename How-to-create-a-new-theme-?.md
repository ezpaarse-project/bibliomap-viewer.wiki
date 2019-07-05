# How to create new theme ?

To create a new theme, you must have the following architecture :
+ :file_folder: ***theme-name***: name this folder with your theme's name
  + :file_folder: **components**: contains theme components
    + :page_facing_up: [**counter.html.twig**](#counter.html.twig)
    + :page_facing_up: [**desc_en.html.twig**](#desc_en.html.twig)
    + :page_facing_up: [**desc_fr.html.twig**](#desc_fr.html.twig)
    + :page_facing_up: [**params.html.twig**](#params.html.twig) (optional)
  + :file_folder: **images**: contains theme images
    + :fireworks: **logo.svg**
    + ...
  + :file_folder: **js**: contains JavaScript theme file
    + :page_facing_up: [**filter.js**](#filter.js)
    + :page_facing_up: [**legend.js**](#legend.js)
  + :file_folder: **locale**: contains json file to translate (fr/en)
    + :page_facing_up: [**en.json**](#en.json)
    + :page_facing_up: [**fr.json**](#fr.json)

## Files descriptions
#### counter.html.twig
> Folder : components<br />Required: :heavy_check_mark:

#### desc_en.html.twig
> Folder : components<br />Required: :heavy_check_mark:

#### desc_fr.html.twig
> Folder : components<br />Required: :heavy_check_mark:

#### params.html.twig
> Folder : components<br />Required: :heavy_multiplication_x: (optional content)

#### filter.js
> Folder : js<br />Required: :heavy_check_mark:

#### legend.js
> Folder : js<br />Required: :heavy_check_mark:

#### en.json
> Folder : locale<br />Required: :heavy_check_mark:

#### fr.json
> Folder : locale<br />Required: :heavy_check_mark:

<p align="center">
  <a href="https://github.com/ezpaarse-project/bibliomap-viewer/wiki/What-is-a-theme-%3F">:arrow_left: What is a theme ?</a> |
  <a href="https://github.com/ezpaarse-project/bibliomap-viewer/wiki/How-to-install-new-theme-%3F">How to install new theme ? :arrow_right:</a>
</p>