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

This file contains the HTML code contained in the popup when bibliomap is launched on the browser.

We use the framework materialize for the structure of the HTML code and for its CSS rules, in the following example we use the [grid system](https://materializecss.com/grid.html) that we recommend you use as well

Example :
```html
<div class="row">
  <div class="col s6">
    <a href="http://my-example.com/" target="_blank">
      <img alt="MyExample" src="/themes/{{ entity }}/images/logo.svg">
    </a>
  </div>
  <div class="col s6">
    <a href="http://my-example.com/" target="_blank">
      <img alt="MyExample" src="/themes/{{ entity }}/images/logo.svg" width="100%">
    </a>
  </div>
  <div class="col s12">
    <!-- French part -->
    {% if locale == "fr" %}
      <strong>BiblioMap</strong>
      reflète les consultations en direct des membres de l’ESR (Enseignement Supérieur et de la Recherche) des ressources numériques via la plateforme ISTEX. Cet outil numérique mis à leur disposition permet
      <strong>d’accéder au texte intégral</strong> de <strong>plusieurs millions d’articles</strong>
      de revues, livres, corpus de textes appartenant à des <strong>collections rétrospectives</strong>
      de la littérature scientifique dans toutes les disciplines.
    {% endif %}

    <!-- English part -->
    {% if locale == "en" %}
      <strong>BiblioMap</strong>
      reflects the direct consultations of members of the ESR (Higher Education and Research) of digital resources via the ISTEX platform. This digital tool made available to them allows them to
      <strong>to access the full text</strong> of <strong>several million articles</strong>
      journals, books, corpora of texts belonging to <strong>retrospective collections</strong>
      scientific literature in all disciplines.
    {% endif %}
  </div>
</div>
```

#### legend.html.twig
> Folder : components<br />Required: :heavy_check_mark:

This file display your description in legend menu (left pane), Twig is used to use conditions to display text according to the locale.

Example : 
```html
<!-- French content -->
{% if locale == "fr" %}
  <strong>
    Consultations en direct des articles de plusieurs milliers de revues scientifiques électroniques disponibles en texte intégral ainsi que des bases de données.
  </strong>
{% endif %}
<!-- French content -->

<!-- English content -->
{% if locale == "en" %}
  <strong>
    Online consultation of articles from several thousand electronic scientific journals available in full text as well as databases.
  </strong>
{% endif %}
<!-- English content -->
```

#### logo.svg
> Folder : images<br />Required: :heavy_check_mark:

#### index.js
> Folder : *folder root*<br />Required: :heavy_check_mark:

This file is the entry-point of your theme, it is whose will configure some of the elements of your themes.

File's content is the followings:
```js
const legendData = [];

function label(ec) {}

function init() {}
```

Example : 
```js
const legendData = [
  {
    name: 'Example', // Corresponds to the values returned by ezproxyName
    color: '#9c126d',
    link: 'http://my-example.com/',
    desc: {
      en: 'Example',
      fr: 'Exemple',
    },
  },
  // ...
];

function label(ec) {
  return ec.ezproxyName; // ec.ezproxyName by default 
}

function init() {
  displayTooltip = true; // Enable tooltips displaying
  filterParameter = true; // Enable filter by editor in parameters menu displaying

  // Initialize total counters
  initTotalCounter([
    {
      name: 'HTML',
      color: '#d35400',
    },
    {
      name: 'PDF',
      color: '#c0392b',
    },
    // ...
  ]);
  
  // Initizialize total counter in tooltips
  initCounter([
    {
      name: 'HTML',
      color: '#d35400',
    },
    {
      name: 'PDF',
      color: '#c0392b',
    },
    {
      name: 'MISC',
      color: '#f39c12',
    },
    // ...
  ]);
}
```


***
<p align="center">
  <a href="https://github.com/ezpaarse-project/bibliomap-viewer/wiki/What-is-a-theme-%3F">:arrow_left: What is a theme ?</a> |
  <a href="https://github.com/ezpaarse-project/bibliomap-viewer/wiki/How-to-install-new-theme-%3F">How to install new theme ? :arrow_right:</a>
</p>