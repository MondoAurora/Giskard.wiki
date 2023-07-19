# Learning and information systems

We create information systems (IS) to represent a state of an other, target system (TS) so that we can investigate or control it. This requires regular "polling" of that TS or even change it to keep them in sync, that dynamism is part of our design. 

However, there is another dynamism in this scenario between the IS and the TS. The TS itself, or our understanding of it may change over time, just like the tools and platforms that we used to implement our IS. If this kind of dynamism is generally not part of our design, following such changes will jeopardize the structure and reliability of the IS. But if we handle those changes properly, it is like we learn the TS by creating the IS and improve our understanding while maintaining it. The goal of information systems set by the pioneers was to support cooperative thinking of experts when dealing with unseen problems, see [Vannevar Bush: As We May Think](https://www.theatlantic.com/magazine/archive/1945/07/as-we-may-think/303881/) article, or the book [Tools For Thought by Howard Rheingold](https://www.rheingold.com/texts/tft/).

The following "Fish" model is an attempt to identify the fundamental conceptual steps needed to embrace learning in active information systems. The upper, "D" row represents "Data Structures", the bottom "A" is for "Algorithms", following Niklaus Wirth, they together form Programs (information systems). The explanation of the middle A, B, C letters come from Douglas Engelbart: A is an information system that supports an external system as is; B is all activities that examines A and allows optimization of both A and the target system; C is all activities that optimize B (which is, by nature, not related to any particular A and therefore can be used in any environment). The numbers 1-6 represent abstract concepts needed for their respective cells: 1 is the data structure needed for Engelbart A activities, 5 is how algorithms should appear for Engelbart B level, etc., the others have special roles.


    D         1 - 2 - 3 
       -1   /           \ 
     -3   0   A   B   C   7
       -2   \           /
    A         4 - 5 - 6