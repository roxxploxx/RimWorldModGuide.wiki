## Gotchas - Or, Why is this happening?
* The Tick callback isn't working - Make sure your XML definition has a tickerType tag
* I added a new class inheriting from ThingDef (ex. XThingDef) but it isn't showing up in the developer tools when I go to place it. - In XML, don't define it as "&lt;XThingDef&gt;" but as "&lt;ThingDef Class='NAMESPACE.XThingDef'&gt;".
