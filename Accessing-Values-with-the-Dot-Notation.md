Suppose you have an HTML razor snippet with this code:

`<h2>GetValue</h2>`

`<p>Value obtained with request @@data.name: @data.name</p>`
`<p>Value obtained with request @@data.value: @data.value</p>`

While the @@ are skipped (since I want a single @ in the output) the single ones will trigger processing.
Notice also that both symbols (the object name and the value name) should be valid Delphi identifiers, cannot include spaces and cannot start with numbers. Underscores and number in the names are fine. The same is true also the symbols used for translations (@lang).

## Event Handler

You can provide the data using a component with this event handler (the OnValue event):

`procedure TWebModule13.RlxRazorValueFromEventValue(Sender: TObject;`
  `const ObjectName, FieldName: string; var ReplaceText: string);`
`begin`
  `if SameText (ObjectName, 'data') then`
    `ReplaceText := 'You requested ' + FieldName;`
`end;`

This is part of the RazorWebBroker example and the component settings are:

`object RlxRazorValueFromEvent: TRlxRazorProcessor`
  `InputFilename = '..\..\html\getvalue.html'`
  `OnValue = RlxRazorValueFromEventValue`
`end`

The component is tied to an action with the valuefromevent path:

`Actions = <`
  `item`
    `Name = 'WebActionItem4'`
    `PathInfo = '/valuefromevent'`
    `Producer = RlxRazorValueFromEvent`
  `end`

On the right you see the result in the browser.

## Object in Dictionary

The alternative approach is to provide the values using an object. This is a sample class:

`type`
  `TSimpleObject = class`
  `private`
    `...`
  `public`
    `constructor Create (aName: string; aValue: Integer);`
    `property Name: string read FName write SetName;`
    `property Value: Integer read FValue write SetValue;`
  `end;`

This time we cannot hook the producer to the action, since we need to create the support object before returning the value. The OnAction event handler of the web action will look like:

`procedure TWebModule13.WebModule13WebActionItem5Action(`
  `Sender: TObject; Request: TWebRequest;`
  `Response: TWebResponse; var Handled: Boolean);`
`begin`
  `if not RlxRazorValueFromObject.InDictionary ('data') then`
    `RlxRazorValueFromObject.AddToDictionary('data',`
      `TSimpleObject.Create ('joe', 55));`
  `Response.Content := RlxRazorValueFromObject.Content;`
`end;`

The call to the InDictionary function is used to avoid adding the same object again the second time the action is invoked. Notice that the object is registered with the name 'data', which will later be used in the razor script.
The output is here on the right.

## Using a DataSet

The alternative option is to use the current record of a dataset, rather than an object. In this case (given a ClientDataSet) your code might look like:

`procedure TWebModule13.WebModule13waCompanyAction(Sender: TObject;`
  `Request: TWebRequest; Response: TWebResponse;`
  `var Handled: Boolean);`
`begin`
  `ClientDataSet1.Open;`
  `if not RlxRazorValueFromObject.InDictionary ('dataset') then`
    `RlxRazorValueFromTable.AddToDictionary(`
      `'dataset', ClientDataSet1, False); // do not destroy`
  `Response.Content := RlxRazorValueFromTable.Content;`
  `ClientDataSet1.Close;`
`end;`

The HTML will have references to some of the fields of the record:

`<h2>Company: @dataset.company</h2>`

`<p>Company Name is @dataset.company</p>`
`<p>Address: @dataset.addr1, @dataset.city</p>`
`<p>In: @dataset.state, @dataset.country</p>`

## Special Tags for the Dot Notation

There are some special tags are used inside the dot notation:

@loop: used to access the current element of a foreach loop, as covered later

@query is used to read HTTP query parameters (this mechanism might be extended to give access to further elements an an HTTP request, so it is likely subject to changes)

@lang is used for translation support, which triggers the separate OnLang event, rather than the OnValue event. Details in the section on translation.