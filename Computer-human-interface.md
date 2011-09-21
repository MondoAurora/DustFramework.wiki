## Basics

The user interface is a critical part of any application, and the requirements are high here. I started to call this "GUI", but it is very important that it is **not "Graphical"**. The CHI is responsible for guiding a meaningful conversation between a human and a computer system, from the computer side. This is why CHI wraps the entities inside the dust world into a communicative environment, organize the data and structures into groups, provides a way for them to inform the user about their states, to help creating valid information, warn properly about side effects.

Part of this process is organizing the components in a logical fashion, and this organization can be displayed in a graphical environment. These are the "panels", child panels, layouts, etc., but these components should be setup properly with information that enables understanding and using them without any graphics, with reasonable ease in a limited environment or by a disabled person. For example, a group has a tabloid layout of "top", "center", and "bottom" subgroups. Each group must have an id, a short description and a shortcut key. This serve as a "table of contents" for the group, can be read up or displayed on a console, so users can select the id they are interested in and enter that group. Later on, they can use the path of shortcut ids to access the required control from the root at once. 

This all should be available without any specific programming, for all user interfaces in all supported runtimes, in any language. Yes, this means adhering certain rules and may lack some very fancy design options - but any service that is better than others only because it has a tricky GUI, and accepts the price to be usable in certain environments by certain people, well, that service has no place in dust world.

### Declaration-based

Currently most of the applications use common programming languages to create a user interface from native codes like Java Swing, SWT, GWT to HTML+CSS+JS madness, sometimes generated on the server side through PHP, JSP, etc. This method is far from being optimal, especially because at the end there is a hierarchy of objects (panels, controls, layout managers, etc.) that can communicate with the user through the events generated in the runtime, on low level mouse and keyboard, on high level "change", "select", "activate" commands. This clearly indicates that declaring the user interface directly as the hierarchy of GUI components is a much better approach.

### Separated business logic

Direct programming of the user interface has a side effect: the programmer tends to write business logic into the GUI code (into control event listeners), because the clear separation would mean extra coding. This is fine until the same function should work without a GUI, say reading the content from a text file; or when have to be ported to another environment (from the desktop to a web server environment).

To avoid all this, the GUI layer must be totally separated from any coding, it must be displayed and the events must be managed within a separated environment, and only the high level messages should be sent to the business logic - which answer by sending state messages and value updates.

### Internationalization

The GUI should contain no constant text to be displayed directly to the user, it must be read from a separate, localizable resource.

### Consequences

This approach allows more complex utilization of the GUI declaration. First of all, if a renderer is written to a specific environment (like a 3D OpenGL renderer, a plain text renderer, a limited capability renderer for direct hardware controls of some buttons and a one-line liquid crystal display), any previous GUIs can be used in the new environment (except for the natural limitations). Furthermore, you can use a simple console shell to navigate in the same GUI structure and fill the fields; and if this shell is done, a text<->speach converter can be used to actually talk to any GUI transparently, without any specific programming.
