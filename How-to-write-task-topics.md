The following guidance applies specifically to task topics for the Open Liberty docs. For general guidance on writing task topics, see [Developing Quality Technical Information, Ch. 3 Task Orientation](https://learning.oreilly.com/library/view/developing-quality-technical/9780133119046/ch03.html).

## Make sure your topic is focused on a user goal, rather than just a functional task.
The topic title and orientation should emphasize the goal a user wants to achieve, not the tools or functions necessary to achieve the goal. For example: _Connecting to a remote datasource_  rather than _Using the JDBC feature_. 
## Write tasks that are useful to the majority of users. 
Whether it's the majority of users overall or at the majority of users of a particular technology, focus on the 80% rather than the 20%. Don't document alternatives or edge cases.
## Keep the user's perspective at the forefront.
Demonstrate that you understand the target audience's context and pain points. Address the user with documentation that talks directly to them. Use active voice.
## Avoid documenting third party products and processes.
Instead, provide a link to the 3rd party documentation. Make sure to link as directly as possible to the section or topic of the documentation that is relevant to your task topic.
## Know when to use numbered steps.
Use numbered steps only if the information in your topic consists of tasks that must be completed in a particular order, with each step being a direct result of the previous step. If the information in your topic consists of a series of related examples that don't follow directly one from the other, use a bulleted list or subsections with descriptive headings instead of numbered steps. Numbered step-by-step instructions are not that relevant to a lot of the info we need to provide. 
## Chunk the information by using explanatory subheadings.
Subheadings should identify the low level tasks a user must complete in order to achieve their goal. The user should be able to take in the overall procedure and the tasks that comprise it at a glance, so that as they work through the topic, they'll have an idea of how smaller tasks fit in with the overall goal. Instead of generic template-style headings (_Prerequisities, Procedure, Results_), write contextual headings that reflect the smaller tasks that make up the high-level task. 

In some cases, generic headings such as _Before you begin_ and _What to do next_ are helpful, but not all tasks need these sections. 
### Before you begin   
This heading can identify tasks associated with other components or third party software that is documented elsewhere. However, the content should focus on things that the user who is completing the task would do, not things that someone else at their org would have done for them. Present greater infrastructure and configuration contexts as assumptions (_For this task, we assume you have cluster logging configured..._) rather than something you would expect the user to do themselves before they begin.
### What to do next  
This heading should be reserved for follow-on tasks that are a logical next step to the task being documented, and for which there is documentation that you can direct the user to.

## Summarize the results
At the end of each sub-task and the conclusion of the topic, provide a concise statement of the results a user has achieved and how these relate to the overall goal the topic is documenting. Providing this feedback helps orient the user so they understand where they are in a task, what's left to do, and what they will achieve.



