_**This is not up to date as I changed the beheviou**_

@if object.value { ... }: executes the following block among braces only if value is "true" (yes, a string, which is the data returned for a Boolean value).

The RazorWebBroker demo has an example of an if test. The HTML with razor code is the following (the file is if.html):

`<h3>Obj1</h3>`

`@if obj1.ValueBelowTen {`
  `<p>@obj1.name <span> has a value of </span> @obj1.value</p>`
`}  `

`<h3>Obj2</h3>`

`@if obj2.ValueBelowTen {`
  `<p>@obj2.name <span> has a value of </span> @obj2.value</p>`
`}  `

I'm using the <snap> tags because there is currently a “space eating” bug!

I've added a ValueBelowTen Boolean read-only property to the sample class, which returns true if the value is... below 10. With these two objects registered in the OnAction event handler:

`RlxRazorIf.AddToDictionary('obj1',`
  `TSimpleObject.Create ('joe', 55));`
`RlxRazorIf.AddToDictionary('obj2',`
  `TSimpleObject.Create ('marc', 9));`

the HTML output will be:

`<h3>Obj1</h3>`
`<h3>Obj2</h3>`
`<p> marc<span> has a value of </span> 9</p>`