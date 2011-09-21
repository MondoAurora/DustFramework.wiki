## Basics

The user interface is a critical part of any application, and the requirements are high here. I started to call this "GUI", but it is very important that it is **not "Graphical"**. The CHI is responsible for guiding a meaningful conversation between a human and a computer system, from the computer side. Therefore CHI wraps the entities inside the dust world into a communicative environment, organize the data and structures into groups, provides a way for them to inform the user about their states, to help creating valid information, warn properly about side effects.

Part of this process is organizing the components in a logical fashion, and this organization can be displayed in a graphical environment. These are the "panels", child panels, layouts, etc., but these components should be setup properly with information that enables understanding and using them without any graphics, with reasonable ease in a limited environment or by a disabled person. For example, a group has a tabloid layout of "top", "center", and "bottom" subgroups. Each group must have an id, a short description and a shortcut key. This serve as a "table of contents" for the group, can be read up or displayed on a console, so users can select the id they are interested in and enter that group. Later on, they can use the path of shortcut ids to access the required control from the root at once. 

This all should be available without any specific programming, for all user interfaces in all supported runtimes, in any language. Yes, this means adhering certain rules and may lack some very fancy design options - but any service that is better than others only because it has a tricky GUI, and accepts the price to be usable only in certain environments by certain people, well, that service has no place in dust world.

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

The layer also contains several "style" definitions that can be used in the codes and configurations. There styles must have resolutions in the rendering environment (like "error" means bold red fonts). The styles can be character and paragraph style as known from word processors, and are also used in the same way when creating formatted flow texts in either interactive interfaces or documents. Applications and end documents may extend the style set, with the side effect of maybe other environments will not properly handle them.

### Renderer

The renderer is a module containing business logic codes for the abstract CHI components in a certain programming language and a certain GUI (or other interface) environment (like CHI rendering in Java using Swing - or in C, using OpenGL). This layer is responsible for 

* "translating" the abstract components to actual controls, panels, layout managers, and actually build the user interface using them;
* fill (and update) them with the data arriving to the renderer;
* capture the events generated by the controls (in a high level GUI environment, or relay the input events from the keyboard and mouse to them first in a "low level" environment), and translate them to the abstract CHI messages;
* implement the complex client-side operational tools like the "frame", "desktop", "error list", "modal messages" and handle their events. These components are in fact "placeholders" in the abstract CHI declaration level, but here they split to a complex structure of several objects here.
* resolve the styles to actual settings meaningful in the current environment.

It is important to know that there are information that should be added to the CHI declaration but have meaning only on the renderer (and sometimes only for some renderer types) - like if you want to do the value selection using a combo box or a set of radio buttons; or if you have a 3D renderer environment, you want to display the Earth as a rotatable sphere to select the timezone (partly joking). These are the "hints": aspects that can be added to the entities in the CHI declaration, and transparently travel through the business logic layer.

### Business logic

The business logic types (contrary to the renderer level) are common, and extend the original abstract CHI types. The extension contains the actual connection information to the entities, fields, etc. In order to have a correct, operational interface declaration (means: always), you have to declare the CHI using these, business logic level types.

The business logic controls are responsible for converting the abstract messages (selection or value change, action) to changing entity fields and sending commands to them, according to their data link settings. Those entities might respond to them with status changes, which are translated to proper CHI messages. It is important that all these messages arrive to the business logic root and it dispatches them to the internal controls, because the same entity, value and command can be displayed at multiple locations (like in a menu and toolbar button), and all the instances must reflect to the status or data change.

There are other extensions: types that do not exist in the abstract level. They are those that require background information through the data link, like:

* automatic editor controls - where the CHI declaration contains the field name only, and the business logic is responsible for creating the proper editor control according to the data type;
* automatic property pages - the declaration contains the entity reference, the business logic is responsible for search the actual aspects of that entity, and based on their type declarations, generate aspect pages filled with the automatic controls for each field;
* automatic command panels - given a type, the component finds all its commands, and creates a "toolbar" for them with the proper controls (simple action buttons, combo box selectors or buttons that opens the command property page).

## Operation

Each type definition can contain a reference to a CHI declaration, and there can be other CHI declarations without direct type connections. The CHI operation starts with a request to edit an entity in an "unknown" or a specified CHI environment. For "unknown", a default entity editor is created containing property pages for all its aspects, and a top control set for adding and removing aspects. The CHI definitions are always on business logic level, the current runtime environment creates a new [[context]] with them. Remember:

* the resulted entity hierarchy can be more detailed than the CHI definition because of the automatic components that are able to automatically generate several abstract level controls inside;
* the entities may contain "hints" that are not used on the business logic level.

This context is connected to another independent context: that of the renderer with which the user will interact. This second context may be on the same or another machine via a stream connection, and is a child of the business logic context. This connection is important because the child context "gets" its copies of the entities in the first context (thus gets the "detailed translation" of the CHI declaration), the entities will be linked to their counterparts automatically, "locking" (like a user selected an edit control and started updating its content) is communicated through the context mechanisms automatically. 

This is very important when considering shared working on the same user interface by different users. Again: the actual entity instances reside on the Island running the business logic context (and perhaps some of the managed persistent entities are only clones even there, and their master instance live somewhere near its final persistent storage). The renderer may be on the same or on a remote machine, each renderer has an independent context, but also a set of desktops where several managers, selectors, commands reside at the same time. The same island may run multiple renderers at the same time, either with the same or different CHI renderer modules (Java Swing and C OpenGL); they are almost totally independent from each other (except for the entities that reside on the island level, but none of them are CHI components). All renderer contexts connect directly to their parent context being the business logic context. Now: there is nothing that would stop multiple renderer contexts connect to the same business logic context, either from the same machine, same user - or different user, different machine. The context tree manages locking, value updating, and the response state and value changes, which are also dispatched to all child contexts, so they appear in all connected renderers. 

It is also possible that the Location sources (the mouse movements) reside on the business logic layer; in this case the users can see each other's mouse or focus information, almost fully sharing the same screen. These are optional behaviors of the CHI environment: how detailed renderer messages should be sent to the parent. This setting might as well be modified runtime: if a connected user wants to see one, some or all other users actions in details (and they allow it), their renderer sends all events to the parent which dispatches them to all listening children - if a child is not listened by anyone, it gets informed about it and should stop sending details.

The listening is done by opening channels. This is used between 

* the CHI logic and the entities: when an internal component modifies another entity, it should not waste time on sending detailed error and warning messages, the caller should know what it is doing, and it is a runtime error if the final check before commit fails. The same entity should inform the user about any problem it finds, the valid options for a value set, etc. when edited behind CHI. This is simple to do: the CHI context opens a channel to each entity it manages - if the entity has this channel open, it should do a detailed check on each update and send any CHI-related messages through it, which the handler CHI root should dispatch properly.
* the logic and the renderer CHI context: when a renderer opens a detail channel to the CHI logic (saying which children it wants to listen to), the logic requests that channel to the specified children (which in turn can refuse the request). If the detail channel is created, it is linked to the event sources of the renderer and they send their events through it.

*Sounds weird? Hey, we have MMO fantasy and multiplayer FPS games - and this is nothing else but generalizing what they do, and applying it to sensible tasks...*