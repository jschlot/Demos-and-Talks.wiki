# How the Mail Box Pattern Solves data tables

## Single Page Applications

All the rage these days, due to the popularity of this design pattern (iPhones, 'droids, Facebook, Google), the demand for creation of Single Page Applications is rising. The front-end developer community is also buzzed for a new flavor of web app, where the front end is responsive, robust, and clean; but most importantly, puts the control of the application into our hands like never before.

### Instant UI switching & refreshing

When information is requested, or whenever the state of the data has changed, the UI instantly is updated without a page load. SPAs are so fast because they do not require another browser refresh to backend servers. This is usually accomplished by having Javascript manage the DOM. Whenever a different UI element (screen, page, etc) is requested, the current HTML DOM is updated by Javascript; removing a portion of a node, and then replacing it, creating, looping, updating DOM elements.

### Data Binding and Dependency Tracking

In order to refresh our UIs, fill them with data, and change the web page state efficiently, these new frameworks are using javascript to bind the underlaying data layer to DOM nodes using HTML 5's ability to add in custom attributes to any given node. In this case, we use the standard `data-bind` attribute, then fill this value with JSON which javascript uses to decide what to do with the given node.

When we have potentially many different data-points associated within our DOM, it can get messy real fast when updating. The frameworks out there handle this elegantly, by tracking the data-binding's dependencies automatically. This is done in MVVm with an Observable Object; an object which is subscribed to, which, when changed, causes a javascript event to fire off, which bubbles up and is sent to for a refresh on anything that is connected by the `data-bind` attribute.

### Micro-Templating

UIs can be created with pure DOM manipulation, firing off individual JS calls, but this is expensive. A new technique exists to use hidden nodes, toggling on/off CSS display attributes. This approach isn't that great when you are trying to manage multi-screened applications, however, as these usually are done much cleaner by clearing a node, then replacing it; when used this way, showing and hiding fails once you replace the preloaded divs.

Micro-templating uses script tags in a clever way -- by setting the type attribute to a value the browser refuses to render, then selecting this content with innerHTML and setting the new DOM with this content.

````
<script type="text/html" id="your-template">
    <strong>Hello World</strong>
</script>
````

This code represents what you will be displaying to the browser, known also as the **View**.

Browsers do not grok the `type="text/html"` so they will not display this content in the browser.
This allows you to create even sophisticated markup which is independent of the rendered DOM.

Then, when the time comes to "load" this into the UI, you get the element by it's ID, and then get it's `innerHTML` attribute and set your containing node with this content. Some templating engines actually allow you to put custom code inside these blocks, which Javascript fills with data.

<code>
<strong>Hello World</strong>
</code>

## How to merge the data layer with the UI

On page load, data can be retrieved, cached, and server-refreshed in the background. You can send data to the back-end on browser events. You can use local JSON data if the information isn't bound to the server. In either case, the Javascript frameworks will merge this data's view into your micro-templates, marrying the content to the display programmatically.

````
var users = [
    {
        'id': '1234abc',
        'first-name': 'jack'
    },
... more rows ...
];
````

This data is represented in JSON, using standard formatting. This data is your **Model**.

This could be merged with an HTML table to render

<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>First Name</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1234abc</td>
            <td>Jack</td>
        </tr>
    </tbody>
</table>

The Micro-template from before would now look like this:

````
<script type="text/html" id="your-template">
    <table>
        <thead>
            <tr>
                <th>ID</th>
                <th>First Name</th>
            </tr>
        </thead>
        <tbody data-bind="foreach: users">
            <tr>
                <td data-bind="text: id></td>
                <td data-bind="text: first-name"></td>
            </tr>
        </tbody>
    </table>
</script>
````

When you use data-bind in this fashion, you are "declaratively binding" data from the **ViewModel** to elements in the **View**. Note the use of `foreach` as a binding key, to indicate to loop through the users array, and then inside this loop, we are binding the output through the `text` binding.

### MVVM ( Model + View + ViewModel )

With the MVVM design pattern, we have cleanly created connections between the Model and the View using the ViewModel, as shown above. These bindings provide instant UI refreshing, are able to be nested contexts, you can loop through data, you can effect the attributes of the DOM itself programmatically. 

**The Model**

Your data is represented as JSON objects. These objects follow the key/value string/array/hash pattern.....

**The View**


**The ViewModel**
