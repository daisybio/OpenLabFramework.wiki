OLF modules are more or less identical to grails plug-ins. The only difference is that developers implementing an OLF module are aware of the concepts for [[extending OLF's menu|Extending-The-Menu]], [[adding tabs or|Adding-Tabs]] [[adding operations|Adding-Operations]] to existing data objects, as well as for [[creating new add-ins|Creating-Addins]].

This being said, we want to go step by step through the creation of a new very simplistic OLF module for lab stock management.

[Creating a grails plug-in]]
The creation of a grails plug-in is very well described in the [grails user documentation] (http://grails.org/doc/latest/guide/plugins.html#creatingAndInstallingPlugins).

```groovy
grails create-plugin OpenLabStocks
```

A new folder OpenLabStocks will appear that contains all you need to get started except one thing: You need to manually create a folder for the content modules OLF will need later under grails-app/

![creating a folder for modules](screenshots/create-modules-folder.png)
