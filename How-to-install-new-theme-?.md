# How to install new theme ?

To install a new theme, you must drop your theme folder in the bibliomap-viewer themes folder.

Then at the root of the bibliomap folder, you must create a file **theme.sh** which will be used to configure the theme but also the ezPAARSE embedded in Bibliomap

The content of the theme.sh file is as follows :
```shell
# BBV_INDEX : theme name, corresponding with your theme folder
export BBV_INDEX=

# NODE_APP_INSTANCE : theme name, to find it more easily in processes
export NODE_APP_INSTANCE=

# BBE_EZPAARSE_PREDEF : name of your predefined used in ezPAARSE
export BBE_EZPAARSE_PREDEF=
```

Example :
```shell
export BBV_INDEX=myTheme
export NODE_APP_INSTANCE=myTheme
export BBE_EZPAARSE_PREDEF=00-fr-myPreDef
```

<p align="center">
  <a href="https://github.com/ezpaarse-project/bibliomap-viewer/wiki/How-to-create-a-new-theme-%3F">:arrow_left: How to create a new theme ?</a>
</p>