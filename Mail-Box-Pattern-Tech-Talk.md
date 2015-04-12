All the rage these days, due to the popularity of this design pattern (iPhones, 'droids, Facebook, Google), the demand for creation of Single Page Applications is rising. The front-end developer community is also buzzed for a new flavor of web app, where the front end is responsive, robust, and clean; but most importantly, puts the control of the application into our hands like never before.

I am going to walk you through the Mail Box pattern, which is useful for navigating nested data sets, while only loading the details as they are demanded. 

Here's an example of this design UX pattern, using KnockoutJS:

[http://learn.knockoutjs.com/WebmailExampleStandalone.html](http://learn.knockoutjs.com/WebmailExampleStandalone.html)

This is the JSON from the folder "Inbox":

[http://learn.knockoutjs.com/mail?folder=Inbox](http://learn.knockoutjs.com/mail?folder=Inbox)

This is the JSON from the mail ID = 1:

[http://learn.knockoutjs.com/mail?mailID=1](http://learn.knockoutjs.com/mail?mailID=1)

**Note:** The code samples below are pseudo-code, so they depict generic MVVM approaches. They follow the examples above closely, but I've taken steps to try to make this tech talk a bit more generic.

# Single page apps have these characteristics:

## Instant UI switching & refreshing

When information is requested, or whenever the state of the data has changed, the UI instantly is updated without a page load. SPAs are so fast because they do not require another browser refresh to backend servers. This is usually accomplished by having Javascript manage the DOM. Whenever a different UI element (screen, page, etc) is requested, the current HTML DOM is updated by Javascript; removing a portion of a node, and then replacing it, creating, looping, updating DOM elements.

## Data Binding and Dependency Tracking

In order to refresh our UIs, fill them with data, and change the web page state efficiently, these new frameworks are using javascript to bind the underlaying data layer to DOM nodes using HTML 5's ability to add in custom attributes to any given node. In this case, we use the standard `data-bind` attribute, then fill this value with JSON which javascript uses to decide what to do with the given node.

When we have potentially many different data-points associated within our DOM, it can get messy real fast when updating. The frameworks out there handle this elegantly, by tracking the data-binding's dependencies automatically. This is done in MVVM with an Observable Object; an object which is subscribed to, which, when changed, causes a javascript event to fire off, which bubbles up and is sent to for a refresh on anything that is connected by the `data-bind` attribute.

## Bonus: Micro-Templating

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

# How to merge the data layer with the UI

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

# MVVM ( Model + View + ViewModel )

With the MVVM design pattern, we have cleanly created connections between the Model and the View using the ViewModel, as shown above. These bindings provide instant UI refreshing, are able to be nested contexts, you can loop through data, you can effect the attributes of the DOM itself programmatically. 

## The Model

Your data is represented as JSON objects. These objects follow the key/value string/array/hash pattern. Also note, keys are quoted as well as string values, but number values are not.

````
var model = {
	"key": "value",
	"array": [0,1,2,3],
	"hash": {
		"number": 123
		"string": "hello world",
		"date": "2012/10/27",
		"date-time": "2012/10/27 23:01:24"
		"array": [
			"a", "b", "c", "d"
		],
		"hash": {
			"etc": "and so on"
		},
		"array-of-hashes": [
			{
				"etc": "and so on"
			},
			{
				"etc": "and so on"
			}
		]
	}
};
````

### In a given node (level), do not mix types:

````
var model = {
	3,
	"array": [0,1,2,3],
	"noodle"
};
````
In the above example, we have a number type, an array type, and a string type inside of a hash type. This mixing is technically valid JSON, but it's garbage to parse.


### Do not leave trailing commas inside of a node:

````
var model = {
	"first-name": "jack",
	"last-name": "schlotthauer",
};
````

In this example, after the value of "last-name", there is a trailing comma; this blows up in Internet Explorer, as well as throws errors when parsing through JS-Lint.

**Note:** I've seen a lot of code authors leave key values unquoted, and this works fine in browsers and in javascript libraries, but JSON `string` types should be quoted as a rule of style.

## The View

The View is our HTML5 structure, aka the Document Object Model (DOM). The markup structure contains our data, and semantically holds our structure. It should be formatted using the least amount of garbage HTML; clean and lean. HTML5 allows us to use the HTML attribute `data-bind`, which is how the ViewModel able to merge the data from the View and the Model. Whenever this happens, it is said that the data-binding was declarative - that is, you declare it's binding from the HTML node, and if it matches what you've outlined in the ViewModel, it will be fetched and automatically refresh, all dependencies tracked and cascading.

The View can be nested in micro-templates, for ease of use and clean templating.

## The View Model

The View Model contains the conceptual understanding of the data used, and how it's displayed. Here's an example of a ViewModel:

````
var viewModel = some.observable({
    name: model.first-name + " " + model.last-name
});
````

... which will be implemented as:

````
<div id="view">
    Welcome <span data-bind="text: name"></span>
</div>
````

... which turns into this in the DOM:

````
<div id="view">
    Welcome <span data-bind="text: name">Jack Schlotthauer</span>
</div>
````

.. which looks something like this to the user:

`Welcome Jack Schlotthauer`

Now that we've got that out of the way, let's discuss how the Mail Box Pattern is achieved using MVVM.

# The Mail Box Pattern

The Mail Box Pattern is based on the model of modern email readers. The UI pattern is as follows:

* Email Folders
    * Email Subject List
        * Actual Email Message

For many client-side reporting screens, the data represented can be characterized easily in this pattern:

* Category
    * Summary
        * Detail View

For project management app screens, you can easily adapt this model:

* Project
    * Job
        * Subtask

... and so on

# How to make the Mail Box Pattern work

Using MVVM, we create the views as standard HTML. These views are:

* The Folder List
* The Summary List
* the Detail View

We then use AJAX to request and receive data from the server, on successful retrieval, the data is sent to the ViewModel where the update triggers a UI refresh. 

### The Folder List

The API call returns something like this:

````
[
    { 
        "folderID": "inbox",
        "folderLabel": "My Inbox"
    },
    { 
        "folderID": "sent",
        "folderLabel": "Sent Messages"
    },
    { 
        "folderID": "trash",
        "folderLabel": "Trash"
    }
]
````

The ViewModel sends this data to the View, which displays it as a UL:

````
var viewModel = some.observable({
    folders: getFoldersFromAjax(),
    getSubjectList: function(
        this.set("subjects", getSubjectsFromAjax(this.folder));
    )
});
````

`getSubjectList` is a method of the viewModel, which sets the subject observable.

The View is set up like this:

````
<ul data-bind="foreach: folders">
    <li data-bind="text: folderLabel, click="getSubjectList"></li>
</ul>
````

It's rendered to Source like this:

````
<ul>
    <li>My Inbox</li>
    <li>Sent Messages</li>
    <li>Trash</li>
</ul>
````

And, un-styled, it looks like this:

<ul>
    <li>My Inbox</li>
    <li>Sent Messages</li>
    <li>Trash</li>
</ul>

Which can be styled into a CSS vertical or horizontal menu.

### The Summary List

The API call returns something like this:

````
[
    { 
        "folderID": "trash",
        "subject": "Hello from Fresno",
        "from": {
            "name": "Jack Schlotthauer",
            "address": "jack.schlotthauer@someaddress.com"
        },
        "sent-date": "2012/10/02 12:14:00",
    },
    ... more rows
]
````

We can now update our ViewModel thus:

````
var viewModel = some.observable({
    folders: some.observable(getFoldersFromAjax()),
    subjects: some.observable(),
    getSubjectList: function(
        this.set("subjects", getSubjectsFromAjax(this.folder));
    )
});
````

The View is set up like this:

````
<table data-bind="with: subjects">
    <thead>
        <tr>
            <th>Subject</th>
            <th>Full Name</th>
            <th>Sent Date</th>
        </tr>
    </tbody>
    <tbody data-bind="foreach: subject">
        <tr data-bind="click: getEmail">
            <td data-bind="text: subject"></td>
            <td><a data-bind="href: { mailto: from.address }"><span data-bind="text: from.name"></span></a></td>
            <td data-bind="text: sent-date"></td>
        </tr>
    </tbody>
</table>
````

Oooh, what's that `href` binding? Any HTML attribute can be bound; this means class names, styles, etc. You can even extend the base features of these libraries to create your own custom bindings like this.

Another neat feature: the `with` binding turns on and off the given node depending on if there is data in that observable.

It's rendered to Source like this:

````
<table>
    <thead>
        <tr>
            <th>Subject</th>
            <th>Full Name</th>
            <th>Sent Date</th>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td>Hello from Fresno</td>
            <td><a href="mailto:jack.schlotthauer@someaddress.com"><span>Jack Schlotthauer</span></a></td>
            <td>2012/10/02</td>
        </tr>
    </tbody>
    ... more subjects
</table>
````

And, un-styled, it looks like this:

<table>
    <thead>
        <tr>
            <th>Subject</th>
            <th>Full Name</th>
            <th>Sent Date</th>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td>Hello from Fresno</td>
            <td><a href="mailto:jack.schlotthauer@someaddress.com"><span>Jack Schlotthauer</span></a></td>
            <td>2012/10/02</td>
        </tr>
    </tbody>
</table>

This can be styled into a datagrid with sorting, paging, etc as per your widget library.

### The Detail View

The detail view follows the similar patterns from above; We'll add in a call for the actual message to an API, and create a template which is used to go navigate the detail view, a back button, and any subsequent menu items with their own associated views. This can all be done with either micro-templates or just use the declarative `with` data-binding.

### Next Steps

From here, you could add in paging, hash-ref routing (to un-break the back button), and of course, CSS styling to make your pages look great.


## Suggested MVVM frameworks

There are a rise of packages that attempt to solve this problem - some use MVVM, some use MVP, or other flavors of MVC architecture. When you go to choose, pick something lightweight, powerful, and with great online help.

### AngularJS
This is my currently go-to framework, I love it's power and flexibility.

[AngularJS](https://angularjs.org/)

### KendoUI
I love this UI kit, it has widgets, ui sugar, and a solid data layer and MVVM manager. The documentation is great, and in addition to a great looking UI, it's clean, responsive, and easy to manage.

[KendoUI](www.kendoui.com)

### KnockoutJS
This great library is just a MVVM core. No frills, but super powerful.

[KnockoutJS](http://knockoutjs.com/)

### Sammy.js
This lightweight library handles the location hash routing (fixes the back button)

[http://sammyjs.org/](http://sammyjs.org/)

