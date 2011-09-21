## Basics

The user interface is a critical part of any application, and the requirements are high here. I started to call this "GUI", but it is very important that it is **not "Graphical"**. The CHI is responsible for guiding a meaningful conversation between a human and a computer system, from the computer side. Therefore CHI wraps the entities inside the dust world into a communicative environment, organize the data and structures into groups, provides a way for them to inform the user about their states, to help creating valid information, warn properly about side effects.

Part of this process is organizing the components in a logical fashion, and this organization can be displayed in a graphical environment. These are the "panels", child panels, layouts, etc., but these components should be setup properly with information that enables understanding and using them without any graphics, with reasonable ease in a limited environment or by a disabled person. For example, a group has a tabloid layout of "top", "center", and "bottom" subgroups. Each group must have an id, a short description and a shortcut key. This serve as a "table of contents" for the group, can be read up or displayed on a console, so users can select the id they are interested in and enter that group. Later on, they can use the path of shortcut ids to access the required control from the root at once. 

This all should be available without any specific programming, for all user interfaces in all supported runtimes, in any language. Yes, this means adhering certain rules and may lack some very fancy design options - but any service that is better than others only because it has a tricky GUI, and accepts the price to be usable in certain environments by certain people, well, that service has no place in dust world.

### Declaration-based

Currently most of the applications use common programming languages to create a user interface from native codes like Java Swing, SWT, GWT to HTML+CSS+JS madness, sometimes generated on the server side through PHP, JSP, etc. This method is far from being optimal, especially because at the end there is a hierarchy of objects (panels, controls, layout managers, etc.) that can communicate with the user through the events generated in the runtime, on low level mouse and keyboard, on high level "change", "select", "activate" commands. This clearly indicates that declaring the user interface directly as the hierarchy of GUI components is a much better approach.

### Separated business logic

Direct programming of the user interface has a side effect: the programmer tends to write business logic into the GUI code (into control event listeners), because the clear separation would mean extra coding. This is fine until the same function should work without a GUI, say reading the content from a text file; or when have to be ported to another environment (from the desktop to a web server environment).

To avoid all this, the GUI layer must be totally separated from any coding, it must be displayed and the events must be managed within a separated environment, and only the high level messages should be sent to the business logic - which answer by sending state messages and value updates.

### Formatted texts

In official data management systems it was obvious that in the case of forms and notification letters, it is the best to have the similar declaration for both printing or displaying a user form, and for entering the data into the system on a GUI environment. The same lesson can be learnt from HTML, where the input forms use the same declaration language, in fact are displayed within the formatted HTML content. Turning it backwards: the grouping, layout, formatting toolkit used for CHI and its graphical environment should be reused in creating and displaying formatted text. Writing a formatted document in dust can be done with the same tools and has the same results as creating an interactive user interface (and vice versa); and a CHI interface in passive mode is a generic formatted output, using a different (passive) control set in the client runtime environment.

### Internationalization

The GUI should contain no constant text to be displayed directly to the user, it must be read from a separate, localizable resource. If I add that formatted, and template based texts also belong to this field, this means that any text can be sent to a human through the CHI - template - resource subsystem, which all get the actual constant texts from a resource. Therefore it is actually *harder to write a language-specific application than letting dust do the job and keep the whole component localizable by default...*

### Consequences

This approach allows more complex utilization of the GUI declaration. First of all, if a renderer is written to a specific environment (like a 3D OpenGL renderer, a plain text renderer, a limited capability renderer for direct hardware controls of some buttons and a one-line liquid crystal display), any previous GUIs can be used in the new environment (except for the natural limitations). Furthermore, you can use a simple console shell to navigate in the same GUI structure and fill the fields; and if this shell is done, a text<->speach converter can be used to actually talk to any GUI transparently, without any specific programming.

## Modal panel path

A problematic issue in any user interface is the path of modal subframes: you open an editor panel, press a button, another modal frame dialog pops up where you do something, press a button, another modal frame pops up, and so on. This can be handled in an environment where the depth is limited by cautious planning of the whole application, but when there is "no application", the whole system is built up from various components in the actual runtime, extended and modified several times and uses a declaration-based user interface structure, this local caution is impossible - the problem should be solved in a different way.

Subframes are good when they are dependent on their parents and you suppose that the users does not want to do anything else on the parent panel until they finish their task on the child panel. However, it is not surely so, and in some cases the environment does not allow the users even to see what is on the parent panel. On the other hand, the child uses the data available on the parent panel, perhaps an updated content of an object that is not committed yet; and the content, settings on the child panel may be dependent on the current content of the parent panel, which would be hard to communicate if the users could change while the child is active.

In CHI, there is no need for such multilevel modal user interface. You can use a frame for the following reasons:

* Selector: you have a control that lets you edit a reference (a single, array or set of links) to another entity. If you want to change the value, you need a selector that lets you choose one or multiple items from the available set of entities, you need a "palette" of proper entities. This is not necessarily modal to the parent control: you can have an independent palette from which you can drag new entities (that the control perhaps does not accept). However, the palette can be temporarily connected to the target control, thus a simple command, like hitting the Enter on an item will put that item into the target control. When connected, the list can be filtered by the content of the target, disable or hide those elements that are already in the target list, and the list can also be filtered automatically to those elements that are acceptable by the target control. However, this connection is not a permanent attribute of the panels, but temporal, and the same palette can later be connected to another target control.
* Manager: you use it to edit an entity. It is an open question if there is a higher level manager where you can edit multiple entities, or some fields of them together, without having a super entity that they belong to, except for the top "desktop" of the GUI. This manager can "pop up" from another manager or selector when you decide to edit the current reference or selected item. However, just like for the palette, the manager is not needed to be connected to its parent, because they are connected via the entity they both refer to, and that is managed on a higher level: the [[context]]. It would not be good to be able to display multiple managers for the same entity for editing, it should rather be activated if it is already open on the desktop.
* Command: you want to send a command to another entity, but it has parameters to be set up, so the command button brings up a frame where you can set up the parameters. This can either be generally modal like the Print dialog, or parallel like the Find/Replace dialog generally in a word processor. However, the Print could as well be parallel, and both may connect to multiple "printable object" or "searchable text", keeping the same settings, or their content could either be saved for later use... This should be the natural behavior in dust CHI.

So, instead of having stacks of modal panels upon each other, CHI uses a "flat desktop" model. You start up your interface renderer environment, you get a desktop (of course you can have multiple desktops, save and activate them). You open up and close selectors and managers, put shortcuts to them on the desktop for quick access; use drag'n'drop among them if you have a Location event source (aka: mouse), or use the temporal connections and local commands from the keyboard (or mouse click, or other action event source).

Above all the desktops, there is a super-layer in the renderer, this is the message area. If any component has an urgent, top priority message (this is what we put into a modal dialog, Yes/No/Cancel option boxes, etc.), it gets into this component. It is a constantly growing list, can be displayed as a modal dialog over all components, or as a single instance neighbor panel somewhere. Of course, when you try to activate a component that had such a modal message, it comes up in disable state, and its modal message gets activated, waiting for your answer. When you are done, and the message is acknowledged or answered, the process can continue. (As you have realized, the component can add a command to the message, this is how it can have any number of parameters filled in a modal inquiry.)

## Theoretical structure

The CHI layer resides between the business logic and the user, it has to present the data, states and messages from the business logic to the user, and the events generated by the user to messages and commands. There is yet another event layer inside the CHI: the abstract controls and their messages, which can be separated from the actual events generated by the runtime environment that displays the interface and accepts user actions. Using this third layer as a communication media, the actual "renderer" and "business logic connector" can be separated properly.

### Abstract CHI

The abstract layer contains the CHI components on declaration level, which are very similar to the common GUI component set: 

* constant components like labels, 
* different types of controls that can display and update a certain field value or group of values, 
* and containers having multiple child components and a layout manager that organizes them.

The type definitions contain the events and messages also that can be sent to these components, like disable, set style, set value set; value updated, value selected, etc. It is very important that this component and message set focuses only on the human interface level states and events, generic and declaration-based, like you don't "set the bold font and red color", but set the "error" style to which the renderer responds that way if the "error style" is declared as bold and red. This abstraction also enables skinning different components in the same way, and ensure that the changes made for one application will not make another unreadable.

The abstract layer is extended with operational tools, like

* the error collector: the business logic can send state information about its current content (mandatory fields, consistency check failures, etc.). This collector is sent to the renderer, and it is responsible for managing the relevant changes (display the fields in error with different style), follow the selection in the error list, set the focus to the affected fields, ...;
* progress indicator: any action on the interface may start a longer process on the business logic level; the renderer must follow this situation by disabling the initiating controls until the process finishes, display the progress, update the data content.

### Renderer

### Business logic

## Operation