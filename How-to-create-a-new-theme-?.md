# How to create new theme ?

To create a new theme, you must have the following architecture :
+ :file_folder: ***theme-name***: name this folder with your theme's name (folder root)
  + :file_folder: **components**: contains theme components
    + :page_facing_up: [**description.html.twig**](#description.html.twig)
    + :page_facing_up: [**legend.html.twig**](#legend.html.twig)
  + :file_folder: **images**: contains theme images
    + :fireworks: [**logo.svg**](#logo.svg)
    + ...
  + :page_facing_up: [**index.js**](#index.js)

## Files descriptions & examples

#### description.html.twig
> Folder : components<br />Required: :heavy_check_mark:

#### legend.html.twig
> Folder : components<br />Required: :heavy_check_mark:

#### logo.svg
> Folder : images<br />Required: :heavy_check_mark:

#### index.js
> Folder : *folder root*<br />Required: :heavy_check_mark:

This file is the entry-point of your theme, it is whose will configure some of the elements of your themes.

It is composed of **2 functions** and *1 constant*:
+ **init()**
+ **label(ec)**
+ *legendData*

***
<p align="center">
  <a href="https://github.com/ezpaarse-project/bibliomap-viewer/wiki/What-is-a-theme-%3F">:arrow_left: What is a theme ?</a> |
  <a href="https://github.com/ezpaarse-project/bibliomap-viewer/wiki/How-to-install-new-theme-%3F">How to install new theme ? :arrow_right:</a>
</p>