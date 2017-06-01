

[Zhentar's tutorial on DefPatches](https://gist.github.com/Zhentar/4a1b71cea45b9337f70b30a21d868782) - Zhentar did a wonderful job on a tutorial. 


There are a few additional things to be said:

---

* **On else if** - need a link about this
* **Selecting both `Defs` and `ThingDefs`** - Sometimes, your xpaths will have to modify both of these root elements. You can create an xpath that checks both of these (need someone to validate this works):

```xml
*[self::Def or self::ThingDef]/foo/bar
```

* [On double vs single slashes](https://ludeon.com/forums/index.php?topic=32874.0) - Careful about your slash use as it greatly impacts performance
  * [XPath Syntax](https://www.w3schools.com/xml/xpath_syntax.asp) - for quick reference