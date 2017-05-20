# !In Progress!

# Create the ITab_X

ITabs are the framework where UI elements are placed. RimWorld calls the things on the ITab Cards. So, you need an ITab_X (where X is FireHose if you are making a tab to show when fire hoses are selected) and on that you'll place a Card.

# Create the XCardUtility




# Instantiate the ITab in ThingDef

````xml
        <inspectorTabs>
            <li>MyNamespace.ITab_X</li>
        </inspectorTabs>
````