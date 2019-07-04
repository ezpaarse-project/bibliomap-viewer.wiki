# How to create new theme ?

To create a new theme, you must have the following architecture :
+ :file_folder: **components**: contains theme components
  + :page_facing_up: **counter.html.twig**
  + :page_facing_up: **desc_en.html.twig**
  + :page_facing_up: **desc_fr.html.twig**
  + :page_facing_up: **paramas.html.twig** (optional)
+ :file_folder: **images**: contains theme images
  + :fireworks: **logo.svg**
  + ...
+ :file_folder: **js**: contains JavaScript theme file
  + :page_facing_up: **filter.js**
  + :page_facing_up: **legend.js**
+ :file_folder: **locale**: contains json file to translate (fr/en)
  + :page_facing_up: **en.json**
  + :page_facing_up: **fr.json**