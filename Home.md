# Funny Prolog interpreter

Funny Prolog interpreter can be used an a new scriping language inside the Java VM. It was designed especially to use with the **javax.script** Java package functionality. To avoid duplication of the JavaDoc, this page contains only Funny Prolog Virtual Machine (**FProVM**) functionality description.

## FProVM components

FProVM consists of:

* String and term syntax trees
* Fact and rule repository (Prolog database)
* External plugins repository
* Global stack
* Parser of the Prolog sources and Printer to create Prolog targets
* Standard resolution plugin, that supports biult-in Prolog functionality

### String and term syntax trees

Both of the trees are based on [Pure Library](https://github.com/chav1961/purelib) class **chav1961.purelib.basic.AndOrTree** and used to convert any string and term mnemonics to it's internal form (long id). Using long ids instead of strings and terms is a common practice to speed up resolution parformance.

### Fact and rule repository (Prolog database)

This repository is in-memory database, that can be serialized to persistent store and deserialized from it. Repository contains chains of facts and support an usual set of operations with them (seek, prepend/append, remove)

### External plugins repository

This repository support list of **external** plugins for interpreter. External plugin is any class implements **chav1961.funnypro.core.interfaces.FProPluginList** interface. All the plugins connects to FProVM by standard [Java SPI](http://docs.oracle.com/javase/tutorial/sound/SPI-intro.html) protocol, file name for this protocol is **META-INF/services/chav1961.funnypro.core.interfaces.FProPluginList**.

Any external plugin needs support **chav1961.funnypro.core.interfaces.IResolvable** interface asccording to it's life cycle (see JavaDoc). FProVM correctly includes your plugin into resolution machine and allow you extend the standard Funny Prolog interpreter functionality by simple way.

### Global stack

GLobal stack is a standard implementation of most of all Prolog machines. It contains a set of methods to manipulate data in it and to use this stack in the unification and backtracking processes.

### Parser and Printer

A special class for quick parsing Prolog sentences to it's internal form and convert the internal form of the Prolog entites o it's mnemonic.

### Standard resolution plugin

Resolution machine is aslo an external plugin. This plugin implements most of basic functionality of the resolution machine and supports a set of built-in predicates and operatiors in the Prolog database.





