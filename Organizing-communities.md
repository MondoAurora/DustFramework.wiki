Why does a programming framework has to deal with such a generic aim: "organizing communities"?

The short answer is quite straightforward: among the aims of dust framework there is the requirement of sharing your work with others. This sounds great, the devil lives in the details: where, how, who, when, ... Dust must provide correct solution on at least [[POC]] level with all the required components.

The real answer is a bit more complex, and requires a philosophical explanation.

From the current changes of the world I concluded that this era with all its fundamental concepts (money, politics, economy, ...) and the way we live on this planet following them is coming to an end. I have written a whole book on this, you can check it at [mondoaurora.org](http://mondoaurora.org), but it is easy to explain the most important factors related to this framework here.

* The fundamental fraud of our monetary system is that it requires constant exponential growth (this is the result of a yearly counted interest), that mathematically results in reaching the limits of any living environment, and either destroying it, break down in bankruptcy or conquer new territories. If you have time, it is worth watching [The Money Fix](http://dotsub.com/view/38d7177f-869c-4922-8424-9795986de2f2), a film about our interest-based monetary system.
* This constant growth is ultimately stopped now, because today we live under an almost global monetary control, there is no more land to grab - and the result is an inevitable and incurable monetary crisis, as the interests, the plus 3-5-10...% yearly increase is coded into the system. This is temporarily hidden by financial tricks, but today this is at its final frontier: state and personal debts and hopeless payback situation. Okay, a bank or a factory is closed on bankruptcy, but a human being should not die, a state should not stop operating just because the control system is broken...
* The monetary system fundamentally focuses on increasing the income and externalizing the costs, so it is only compatible with using up all the resources and creating problems, but not compatible with solving the needs for long time, with minimal impact. Not compatible with a finite, living organization like planet Earth or a human being. Thus we have made terrible mistakes along the way. Instead of organizing and minimizing public and goods transportation, we flood billions of cars and trucks on the roads and counting, container ships and air cargo burn billions of tons of oil, and today we are ultimately dependent on transportation. Our energy need is growing while the sources are slowly depleted, but have no interest in reducing the needs. We have [hopelessly broken atomic power industry and silently ongoing catastrophes](http://fairewinds.com/), waiting for the next ones, forgetting about [what is environment friendliness or "cheap"](http://dotsub.com/view/8e40ebda-5966-4212-9b96-6abbce3c6577). We have soil crisis, water crisis, climate change, population crisis, social crisis, ... We have our pants down and a storm is coming.
* Contrary to the common theories, I think this situation is a natural consequence of mixing natural human thinking and a global value abstraction: money. We have not understand yet that the ancient saying [Quod licet Iovi, non licet bovi](http://en.wikipedia.org/wiki/Quod_licet_Iovi,_non_licet_bovi) has a reverse: men with god-like power can't behave like an ox anymore. What we need is not another money-like abstraction with "better rules" because [the corruption lives within](http://www.youtube.com/watch?v=2ZU9IyDYzdg), the fraud of the monetary system is just a symptom. The only cure is a really transparent control system that makes all resources and needs visible, allowing us to properly prioritize, and put child hunger before a yacht, the next generation's need of oil before a nice holiday and Chinese T-shirts. I believe that we are not evil, only we don't know enough. There are truly great people [here](http://dotsub.com/view/15c7b610-e1ce-4450-ab28-e05bef76ef62) and [there](http://www.youtube.com/watch?v=ji5_MqicxSo) who help me keeping this faith.
* Consequentially we must create this transparent control system, start living in it, first in small scale, little communities, farms, mostly self supporting villages etc. - and when the natural growth of tension caused by the collapsing monetary-political systems reaches the limit that our civilization, our states can't stand, there will be another alternative to switch to.

I keep these ideas in mind when designing the organization module, and read it so. Motto: failing to plan is planning to fail.

## Basics

The most important task of any community is to organize its members: ensure proper communication, share information, manage resources, prioritize the requests to finally fulfill the needs to the best satisfaction of the members. This is what we do quite weakly with our financial-political approach - and this is what we should do right to solve the problems facing us.

Most of the components description should be obvious for anyone who has organized anything from a family breakfast to a software-aided three year construction process. I do this because I want to set up my solid rules to which I think the organization process must adhere - this should be considered as the requirement specification to the organizer module, and it will be hard-coded into the system.

Of course, this text can be considered as the task description of the organizer component, and should be reviewed when testing the [[POC]] implementation from the viewpoint of usability: is it granular enough, is the self and task administration worth the needed efforts, is the access right model proper, etc.

## Sources

* **[Sociocracy](http://www.sociocratie.nl/global/)**    
(or on [wikipedia](http://en.wikipedia.org/wiki/Sociocracy) ) which I picked up recently and borrow the term "circle" from. However, based on my quick survey on the topic, it seems a "slow" and "solid" hierarchical structure that is planned to be able to replace the current leadership in political sense or in a factory. My concept is fundamentally different: the community is organized around tasks, thus it is very flexible. Circles come and go all the time, some are temporal, some last for the lifetime; some belong to a single task, others may switch tasks as the time goes. Circles do not necessarily form a rigid hierarchy, have no "delegates", "reports" and a fixed tree of control.

* **Software development process**    
as a public activity that heavily requires proper organization, and I know a few things about. [Joel Spolsky has very good insights](http://www.joelonsoftware.com/) on the field, and some very important findings. Being a manager of a software company that creates a commonly accepted project management software, it is worth accepting what he says about [breaking processes down to very small pieces](http://www.joelonsoftware.com/items/2007/10/26.html).    
*Gosh, he had created a [perfect organizer tool](http://www.youtube.com/watch?v=aaDf1RqeLfo) from which I will likely steal ideas shamelessly...*

* **Time and priority management**    
Important videos from [Randy Pausch](http://www.youtube.com/watch?v=oTugjssqOT0) and [Guy Kawasaki](http://video.google.com/videoplay?docid=-3755718939216161559) (learned a lot from him although this is not about business).

## Task

Whatever you want to do, it is better to have a plan. Not because that plan must be carried out word by word (citizens of ex socialist countries have tons of jokes about this), but because making the plan requires thinking ahead, and each little thing that is not found out and organized in the last moment is a gain. At least, have a plan to at least have something to divert from - but here I am looking for a more useful solution: find the most efficient way to form the best plan before start (and let change them even later), create a task hierarchy, assign resources and responsible people to them, etc.

### The task tree

Of course, you can't describe all your tasks in a single "todo" item, most of the time they split to different subtasks that are interdependent in time and resources that you also have to manage - and most of the plain and simple tasks are parts of higher tasks to which they should fit. The first rule to make planning easier is this: a task can either be a "node" in the task hierarchy, or a "leaf". You can't work on node tasks, they are only the collectors of subtasks, their progress, resource needs, etc are calculated from their children.

So, you can only work on "leaf" tasks. A leaf task is special in other aspects as well:

* if it has a location, there should be only one. If a task has to be solved at different locations parallel, they should be subtasks of this one and administered so. The remote locations may fail to run together, and it is easier to make the plan able to handle such situations.
* if there are multiple actors assigned to the task, they should actually work together on the same thing. If it is not so, the task should be split to subtasks.
* the leaf task time must be measured in *hours* and can't last more than 16 hours. This is a rule of thumb by Joel, and as he has far more experience in this (and I have been a serious under-planner so far), I truly accept when he says:    
*"If you are sloppy, and pick big three-week tasks (e.g., “Implement Ajax photo editor”), then you haven’t thought about what you are going to do. In detail. Step by step. And when you haven’t thought about what you’re going to do, you can’t know how long it will take."*

### Description

A formatted text optionally with internal anchors and links, or dynamically loadable references to other texts. The latter lets you see several members' work in the same document while letting them work alone on their own segment. Each task has one actor responsible for managing the description, while others can suggest modifications to its sections. The changes are version controlled, you can see the history, compare or revert changes - using the History component.

The description, using the fact that it is just another CHI object, can contain input fields that has to be filled along the completion of the task. The easiest form of this is a check list to be ticked, but a school test or an application form seems to perfectly fit the concept: filling it is a task (a subtask of the application), sometimes has limited time, etc.

### Stages

The tasks go through the following stages:

* **Initial**    
In the initial stage, the task information is not consequent. There are some fields filled, description partly ready, circles and calendars forming, but no actions can be taken at this point. The most important process is running the conversation that helps forming the task, building the subtasks, finding the proper actors for the circles and tasks. The phase ends when the task description conversation has no more objection: the aims and the rough shape of the implementation are set and accepted by the community.

* **Planning**    
After this point the description can be modified only through a proposal - conversation - acknowledge - update way, while the exact task planning, resource and actor assignment, calendar building are in progress. I think the planning can only end when the whole task tree is properly set up. If you have a long task, and you want to start a part of it when the whole process is not planned, they should be administered as separate dependent tasks - this feels better than let start a partly planned task. Again: the task can be modified along the execution, but should not start executing with a sloppy plan.

* **Execution**    
During the execution, the members work on the subtasks, register their process, the system summarizes the parts and follows the process. Admins survey the progress, reallocates the resources on diversions, manage surprising changes, tries to keep the system on target, or initiate consultation on the adequate levels when the plans seem to fail. This is all done through conversations just like in planning stage. This goes on until the task is finished or cancelled.

* **Closing**    
The task management collects huge amount of information, which is very important source of lessons, especially on cancelled or heavily diverted tasks. Closing is a required section of the task, the aim is to create a detailed document collecting the lessons. This is started by the admins, and by default contains all the major issues, from problematic conversations to failed time estimations, serious task structure modifications, and in the case of cancelled tasks, the reasons why the initial planning has failed. The document goes through the ordinary conversation process.

### Task life cycle

The above stages belong to a specific "task instance" created and run - but some tasks have a different life cycle: they are planned once and used, perhaps modified many times later on, they are like templates that serve as starting point of an actual execution, which is cloned from them and then executed, perhaps modified independently (yet keep a connection to their source template, and that source may be modified after analyzing some of their actual executions).

So, the task from this viewpoint can either be

* **Runnable** - meaning that this task can actually be executed, but can't serve as a template for other tasks. Template can be created from it through duplication. The generated template looses 1: all its history and actual time information; 2: optionally looses all direct Actor and Circle connections; 3: keeps the task hierarchy, duration, role, resource connections.
* **Template** - if a task is flagged as template, it can't step into execution stage - but Runnable tasks can be generated from them, which means all information is duplicated into the new task, and the source template reference is kept backwards.

Runnable tasks can be

* **Single**, which means it has a limited life and after the last subtask it is finished and can be closed. This is like building a house that ends with a ready home.
* **Continuous**, that contrary to the single, does not stop. This is like monitoring the state of a system, being responsible for a resource, etc. The continuous task is assigned to a circle who is responsible for doing it until that task is cancelled or assigned to others.

The more complex continuous task operation is interesting: they mean that the task does not stop, but regularly generates new tasks using templates, so here the source reference is used runtime. The actual "continuous tasks instance" represents that task assigned to a certain group of actors, and regularly creates new tasks according to its settings. Thus it contains several Single task references, the real executing or executed subtasks: the history of this particular continuous task instance. The parent continuous template on the other hand, contains the declaration of the subtasks and their timing, and those subtasks are "stamped" into the running continuous child task. In this way, if you change a template, you change the ongoing operation of all the running instances from that point of time; but of course you can "rebase" all or some of them by cloning the current version and modifying the parent template references to the duplicate for those that you do not want to change.

### Automatic tasks

Important: tasks can also be automatic: a task without an Actor but having a process in the task. They are automatic checks, and they optionally start new tasks from templates which may have Actors again. This may be:

* deadline check for a manual task (and creating a higher level warning task on a missing result)
* content check on a finished task (and starting content-dependent response tasks in case of any problem found)
* automatic check of external events and measurements (and starting counteractions if needed)

These automatic tasks are algorithms that can be implemented using any of the tools described in the [[runtime environment]] section.

## Actor

The Actor term is assigned to an identifiable entity (an entity in the outer world that can be identified: a pet with an RFID chip, a person with an uid/password, retina scan, etc., who is active: you want to assign rights to access to certain data or operation), who can have a responsibility in certain tasks and can communicate independently through the system. I don't think this is the moment where we should decide if the dolphins or some monkeys are actors, but I am sure that locking this feature to human beings would not be adequate planning in the long term. For example the human being can die some day, but should remain in the system as an actor.

Each person has exactly one representing actor information record in dust, and your record is connected to the context via an identification process; from that moment that context works in your name, and represents your presence in the system.

## Circle

The circle represents a community of actors, and can be connected to one or more tasks. Basic terms:

* **Role**    
The circle declares roles that can be assigned to its members. The most basic roles are the admin (who can manage the circle), the member (the active actors). In most circles there is an "aspirant" role for those actors who want to belong to that circle and the admin should acknowledge this request.

* **Long term circle**   
Long term circles are like the family structure, the hierarchical circles based on residency or other abstract communities like a school class. These circles purely represent a long term relationship of the members by storing this information directly. These circles have no rules on member counts, they can generate, prioritize and organize multiple tasks (of which they are the originators), but they can't be the owners (executors) of any task - for that reason they have to form a targeted circle either from their members only or invoking external actors as well.

* **Targeted circle**   
Targeted circles belong to one or more tasks, so their members (and only they) can work on those tasks. These circles are edited on the lowest, leaf level: you can assign a targeted circle only to a leaf task, and a targeted circle can only have a very limited (say 16, for the clarity) members. The reason is the same as for leaf task time estimation: you can say that you "have" 100 miners, but you can't "plan" with so many people. You have 100 miners in 10 teams working on their own tasks by their own schedules, and that "gives" 100 miners in a higher abstract circle working on the task of mining x tons of coal a month.

*Another approach: relationship / working / targeted circles. Relationship circle represents the connection; working is a relationship circle that can execute a task; targeted circle is a generated circle for a task if that task has no assigned executor working circle, but a set of actors?*

## Resources

Resources are "external things" required to accomplish a specific task. There are two types of resources:

* **Raw resources**     
They are materials used up or created along completing the task, like 15 tons of coal, 2500 liters of gasoline, one hundred LED lamps, 600 meters of UTP cable. These resources must be made available for the task, which must be put in one or more subtasks and put into the schedule. The resource may come from another circle, and there this resource is the result of the operation, like creating the required clothes.

* **Fixed resources**     
They are like equipment, buildings, transport service, etc. that are not created, but exists and are used temporarily to accomplish the task. Their availability should be organized using resource booking calendars.

In this way, the resources create interdependence among different communities via common, shared calendars along the organization of the processes.

As long as we have a monetary system based environment, money must be handled in the same way, as raw resource that is required to accomplish certain tasks, created here, used there. There is one rule: you can't use any abstract value representation (including money) within the dust managed system: you can't "pay" for a task in any way.

## Messages, Conversation

An important feature of any actor that they can send messages to other actors. These messages can be short single (SMS-like) or interactive (Skype-like) messages, long (email-like) texts (the CHI formatting and other features are available as always); and also voice or video messages or conversations. The communication mode depends on the request of the caller and the accepted method of the called actor(s) acknowledgement and current technical environment. The actual transfer method is selected by dust (you don't have to know the other's telephone number, Skype id or email address, but if the called person gave those information and reachable that way, dust will use the preferred method for your requests). In this way, such information is registered, but never given out from the system; and dust controls and registers the call (no spam is allowed).

A message (or a talk) can be personal. In this case, you and the partners' environment may store the content of the talk, but it is not referred and stored elsewhere - these are private conversations. However, Conversations have a higher level, when their state is managed. When a task is started, a Conversation is also opened, where the members of the originator and the owner circles can discuss the details and form the plans. At this point, messages are sent to the Conversation and not to a specific person or circle; in this case the message must have a type flag like "request", "extension", "objection", "response", "acknowledge" (the list must be refined later); and further messages can refer to some previous messages, perhaps one message can contain multiple sections referring to different previous message sections. Ehh, too bad!

There is another level that I should call "note". The note is a logical unit, has the text content, type flag and references to other notes, and forms the logical structure of the conversation; while the "material" structure is different. When you write a long text, you may add multiple notes into it, connecting and flagging them as you like. A short text conversation between one or more parties run around one or more notes, and one of the members of the conversation should create a short note on the results. The conversation contains and connects this note into the flow, and the actual talk can be reached through opening this note. The same applies to voice, video and personal discussions: one member has to create the note and connect into the conversation flow. This can even be used to *plan* such discussions by selecting the notes to talk about beforehand, and write response notes to them along the talk. 

In this way Conversation is a [DAG](http://en.wikipedia.org/wiki/Directed_acyclic_graph) across time, with several long messages and talks on multiple note paths. A path is started by a "request" or "objection", followed by "extensions" and "responses". The paths may be joined when a response or extension connects them, or split into subpaths. The owner admins can accept, reject or delay them, which the supporting actors should acknowledge in order to let the process go on. The number, abstract, state and activity of the Note paths should easily be surveyed to speed up the Conversation management while planning, and analyzed after completion.

Important: [[quality of communication]] the actors can qualify the notes on the path where they talk, which is registered for both the maker and the qualifier of the note. This is very important for building good communication (and qualification) habits, build a kind of moderation codex both for the circles and the actors. For example, "rude language" can be filtered out by default - so if you don't watch your tongue, it makes your words unseen for some of the people. When the first qualification is made, the circle must select a moderator, who can oversee the qualifications, accept or reject them - which is also registered for them. So if you use qualification too much and without proper reasons, it might not be considered later.

## Calendar

The heart of the organization process is to create a cumulative calendar, based on the given information on the tasks: resources, known times, duration of the tasks. Using these information, the tasks can be laid out in time, allocating the times in the calendars of the actors and resources. Some of these allocations have to be acknowledged (for example: an external invoked expert has to acknowledge the consultation occasions; an external circle has to create its own task to create the required raw materials and perhaps book some storage until they are used), some are pre-allocated: the originator community has the building and the local actors are available full time, just have to be allocated to their actual tasks.

The funny part of the allocation is that it should be delegated to the Location domain, as this is just another kind of tabular layout algorithm, but in time. It can also be extended with warnings of over-allocations and bottlenecks, or search for safety solutions like adding a extra actors as backup for the processes, etc. These algorithms can be developed further 
along the way.

## Operation

Okay, how should this whole stuff work in practice?

### Starting an organization

Some people decides to create a local, partially self-sustaining community. They have heard about dust framework community support, so they give it a try. First of all, they enter the dust main portal, where they find an option to start a local community. This instructs them to give a short description of their aims, location, and as they are not known Actors yet, register themselves. This creates identified entities in the system for each member, provides a self registration interface where they can fill in their personal data (although they are not yet Persons); and also creates a task in dust, assigned to a community support circle. They assign the task to an admin, who then calls the contact person of the new circle for managing the details. 

A personal meeting soon afterwards is taken place, where the identities are verified, and the new dust Actors are created for the members (this is the only time when direct contact is mandatory, the verifying admin is personally responsible for the validity and uniqueness of the Actors).

The new actors (maybe right after registration) are already entitled to create the new circle (by a single action of transforming the previous circle request to a real one). This automatically creates the first complex task to the circle, which contains instructions and optional subtasks that guides the community through the fist steps of forming the circle, create the main goals and roles, offers several starting tasks that they can take, provides access to tons of other community tasks that other communities have created and used. This is like using a very complex wizard.

This community wants to be self sustaining. This affects water, food, sewage, energy, basic services like clothing, cooking, tools repairing, furniture, etc. For each area there are task templates: what skills are needed, what experiences are collected by other communities in different Locations. When they select food, the tasks pop up where they can survey the resources: amount and quality of the land usable for agriculture, its current state, etc. They can browse other communities with similar abilities: how they started their operation, how they use their land and organize farming. They take the examples, perhaps clone the first tasks of land preparation and plant selection for experimental farming. They also organize the compost collection from the first moment, including compost toilets (that also severely reduce the water needs of the community); water supply (collection of the rain). And so on and on, plenty of things can be done...

Of course there are areas where the external help is required: agricultural experts, doctors, heavy machinery. These are resources that the community may not have, and it would not be reasonable to own, because it would not be efficiently used. However, other communities may have these resources, and this community also have some experts and machinery that they can't efficiently use. The Actors of all the circles publish their talents, and super-circles are formed from these special Actors and Resources, and are shared among the communities - and if the locality is important and a group of circles need, and as a super-circle would efficiently use them, they together organize it: "buy" a machine or ask the Actor to come.

### Evolving to a solution

Of course, at start there are no living examples, only some Actors, no experience, etc., so the start will not be easy, there will be conflicts and failures. From these problems we should improve the organization components to be more effective in resolving the conflicts and extract the truly valuable patterns that can be reused later. This environment should evolve an almost perfect tool set for extracting experience and reusing knowledge, so I suppose there will be no more efficient way for organization, and this soon will be visible for all participants, shorting the learning and accommodation circles and make using this system a true help in forming communities without the monetary, political and legal control. 

The first aim is to create partially self sustaining communities. This means that the members will try to save time for working on their common needs and aims, and less for money to pay for external services. These are naturally essential, but we seriously overuse them. If the community has the motivation to be more independent, it also has the motivation to reduce the consumption of external services like electricity, fuel, water, food - or replace them with local sources. This saves time of the members to work for the community instead of working for money to pay for the consumption.

* almost 100% independence on food; 
* serious decrease in transportation needs; 
* radical decrease is unemployment and aid-dependency as the basic survival needs becomes  mostly available for the members of the community;
* as the energy becomes a visible common dependency, the gas/electricity bill is not a personal but a common problem, and solutions will be derived (more proper insulation, efficient heating systems, or even public shelters for the winter for those whose houses can't be efficiently modified to low energy profile)
* the same happens with agriculture. Instead of external machinery and heavy chemicals we will have "cheap workforce" again. Remember: this makes Chinese sunflower seeds so cheap that they can travel thousands of kilometers and still be sold cheaper than the local product! We will respect the soil again, and use the results of real advancements on that field, work for our food again on our land.

The list goes on long even for a "partial self sustaining community", and will hopefully prove that in order to organize our society it is not inevitable to use the fundamentally corrupt monetary control system, and all those countermeasures that tries to keep it in a hypothetical balance. This will help going on: having super-circles with enough spare resources for keeping up the higher results of our civilization: education, medicine, technology, culture, religions, etc. (but of course, reducing and re-targeting them to the *real* needs instead of the financial profit).

*I would like this to come true.*

### A living book of instructions

A continuous task of managing a heating system requires a regular survey of the machinery. 

This is a single subtask generated every morning, having a checklist. An automated supervisor task controls this task, and if the checklist is not ready until a deadline, a higher level administrator gets a task that (s)he should check why the survey is not finished. When the survey is ready, an automatic task checks it, and if there is any problem, the assigned subtasks are started, and the team should handle the situation reported on the survey. Furthermore, the top managing task also contains regular automatic check of the different meters in the building, and on any problematic result it also starts the proper subtasks.

In this way, the creators of any complex systems can also design and implement the maintenance processes not only via a book of instructions, safety measures and crisis intervention, but with a fully detailed, tested task hierarchy that can even be refined later on centrally and updated, tested, trained in all user environments.