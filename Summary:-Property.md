The following table provides wording guidelines and boilerplate text for Summary sections in property pages.

> An indexer is the C# term for an indexed property. An indexer takes a parameter that indexes the value of the property. In C#, an indexer is defined with the **this** keyword. For example: `public string this[int index]`. In Visual Basic, an indexer is equivalent to a default indexed property named Item.

| Item | Wording | Examples |
|------|---------|----------|
| Read/write property or indexer | *Boolean:*<br />Gets or sets a value that indicates whether *\<condition>*.<br /><br />*Other:*<br />Gets or sets *\<summary without specifying the type>*.  | ***Control.AllowDrop*** *property summary:*<br />Gets or sets a value that indicates whether the control can accept data that the user drags onto it.<br /><br />***Control.BackColor*** *property summary:*<br />Gets or sets the background color for the control. |
| Read-only property or indexer | *Boolean:*<br />Gets a value that indicates whether *\<condition>*.<br /><br />Other:<br />Gets *\<summary without specifying the type>*.<br /><br />**Note:**<br />It isn't necessary to say "This property is read-only." | **Type.IsByRef** property summary:<br />Gets a value that indicates whether the **Type** is passed by reference.<br /><br />***Type.DefaultBinder*** *property summary:*<br />Gets the default binder used by the system. |
| Explicit interface property implementation | \<Copy from the interface member if appropriate> | |