# Learning and information systems

We create information systems (IS) to represent a state of an other, target system (TS) so that we can investigate or control it. This requires regular "polling" of that TS or even change it to keep them in sync, that dynamism is part of our design. 

However, there is another dynamism in this scenario between the IS and the TS. The TS itself, or our understanding of it may change over time, just like the tools and platforms that we used to implement our IS. If this kind of dynamism is generally not part of our design, following such changes will jeopardize the structure and reliability of the IS. But if we handle those changes properly, it is like we learn the TS by creating the IS and improve our understanding while maintaining it. The goal of information systems set by the pioneers was to support cooperative thinking of experts when dealing with unseen problems, see [Vannevar Bush: As We May Think](https://www.theatlantic.com/magazine/archive/1945/07/as-we-may-think/303881/) article, or the book [Tools For Thought by Howard Rheingold](https://www.rheingold.com/texts/tft/).

# The Fish Model

The following "Fish Model" is an attempt to identify the fundamental conceptual steps needed to embrace learning in active information systems. The upper, "D" row represents "Data Structures", the bottom "A" is for "Algorithms", together they together form information systems (aka Programs, according to Niklaus Wirth). The explanation of the middle A, B, C letters comes from Douglas Engelbart: A is an information system that supports an external system as is; B is all activities that examine A and allow optimization of both A and the target system; C is all activities that optimize B, which is, by nature, not related to any particular A and therefore can be used in any environment. The numbers 1-6 represent abstract concepts needed for their respective cells: 1 is the data structure needed for Engelbart A activities, 5 is how algorithms should appear for Engelbart B level, etc., the others have special roles.


    D         1 - 2 - 3 
       -1   /           \ 
     -3   0   A   B   C   7
       -2   \           /
    A         4 - 5 - 6

_Disclaimer. 1: The following statements are my own, not related to any organization I belong to or work for. 2: This is not a scientific publication to start a discussion. I write flexible information systems, some of them open source. These concepts are behind the architecture and code I create, necessary to understand but could be hard to "reverse engineer" from them. 3: I only touch related areas like the relationship of knowledge, language and text, or between learning and natural human motivations, without detailed explanations. This is a deliberately oversimplified, "in a nutshell" summary of some abstract goals behind the codes._

# Level 0 - Standard information systems

In "programming as we know it", we have a programming language that allows us to put text labels on memory segments (both code and data) and refer to them from text files that control the access to them. Text, by nature, is a persistent snapshot of knowledge at any given time, coders generally ask for proper specifications that they translate to data structures and algorithms - there is no "learning" involved at this point. When our understanding or the external systems change, the text becomes obsolete and must be updated, recompiled, tested etc. 

Change is inevitable in any live environment, and the standard tools we use to create the information system limit our ability to follow the target system. This is the opposite of learning, the older the system, the more obsolete it is, the more people want to start it from scratch again. That is level 0.

# Improving Data Structures

To follow changes in the structure of the data, the first realization is that using the natural source code representation is harmful. Of course, the class and function definition must be updated, but the real problem is that in order to access the data values, all calling codes use the existing constructs. Refactoring is painful even in a monolithic system, but if the updated module is public and used by unknown parties... well, they will have a problem. A fundamentally different approach is needed.

## Level 1 - “Outsourcing” Metadata

The first hint is that when you design the data structures and functions of your information system, you don’t need a programming language. You can completely describe those structures on a whiteboard, a specification, or in any existing system design tool like an UML editor. 
Then, you must translate those structures to command in often multiple environments (backend and frontend programming languages, database and web API declarations, swagger files, etc.)

Or… keep all that information in a configuration environment because it is a quite simple graph: tokens, data types, relations, multiplicity. You can create a runtime that behaves according to a UML description, without translating it to another text format. Of course, you will need to use the tokens in a source code, but you can change the data structure or store it externally (like in a JSON file), not in source code (write, compile, deploy).

The bonus of this approach is that you can do your “housekeeping”: persistence, serialization, validation, etc. based on that configuration, above the level of the current target language(s) and platform(s). This is what you get from an environment with runtime type information, reflection, or a dynamically typed language.

## Level 2 - Learning Metadata Runtime

With level 1, the data structure and function definitions (actually, a function parameter list can be considered a type, the function is called with a configured instance of that type) are in configuration.

The next step is if your system builds this configuration on the fly, from the data it handles. There are various existing metadata description sources, like you can query them from a database, read an XSD schema definition, a swagger file, etc. In other cases, the information is bundled together with the data, like in an XML file: namespaces, tags, attributes. In a JSON file you have the attributes but no explicit metadata (but there are extensions like JSON:API), you can have CSV files where you may have column names and can guess the data types, etc.

The point is: your running system can learn the meta information of the data it handles. Of course, this further decreases the significance of coded algorithms because you don’t know even the data structures when you write and compile your code. However, the housekeeping can still be strong, tools like a database manager, spreadsheet editor or diagram generator works the same way: they don’t know the data structures at compile time. With an embedded script executor, you can create a complete data management system on this level.

## Level 3 - Self-contained Metadata

Until this point, the system consists of a runtime environment that allows explicit loading, or on-the-fly learning of metadata and handle object instances and attributes according to the metadata. It allows creating housekeeping components that work purely based on the on-the-fly knowledge, probably using additional custom configurations.

However, the runtime itself is a kind of housekeeping, with its own metadata: the types and attributes that describe types, attributes, etc. This meta-meta information can be handled the same way as any other, saved and loaded from external configuration. The only problem is that the code of the runtime is necessary to boot the system, therefore, a direct connection must be created between the meta configuration and the token objects that the runtime source refers to. This code must be generated from the current configuration and compiled with the runtime algorithm.

For this price, the runtime is self-contained, a sufficient meta-meta solution is completely portable between languages and platforms. Any system that can be described by these meta-meta object set can be loaded and executed on any platform that has the runtime implemented. Similarly, the data and function structure of those systems can be changed without compilation and deployment; the side effects may be covered in the configuration of the housekeeping components.

_This last limitation leads to the next section..._

# Improving Algorithms

## Level 4 - Process Graph

## Level 5 - Flat Execution

## Level 6 - Self-contained Runtime

# Level 7 - You name it

# The (long...) tail

## Level -1 - Algorithmic code generation

## Level -2 - Adaptive behavior

## Level -3 - Code generated by language models

# What's the point in all this?
