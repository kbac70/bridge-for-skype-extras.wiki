Summary Page describing the architecture of the project

#Introduction

The project comprises of several components:
  * Extras Bridge - XtrsBrdg.dll - written in C++
  * Extras Host - XtrsHost.exe - written in C#
  * Sample Plugin - InACall.dll - written in C#

All components are designed to execute within Microsoft Windows. 

The aim of the project is to help with hosting .NET extensions within Skype.
For more details refer to UseCases

# Implementation 
The Extras Bridge dynamically linked library is being registered with Skype as a Type-B plugin. To fully support runtime load/unload feature, it spawns a child process Extras Host. Together they will act as lightweight mediator between Skype and your plugin implementation. The host process inspects all the dll assemblies, from within its own directory, looking for first non-abstract public class implementing [IPluginFactory](https://github.com/kbac70/bridge-for-skype-extras/blob/master/SkypeExtensionUtils/IPluginFactory.cs). When found, it is going to use it to instantiate your [ISkypePluginB](https://github.com/kbac70/bridge-for-skype-extras/blob/master/SkypeExtensionUtils/ISkypePluginB.cs) implementation.

## UML Implementation Diagram
![](http://gadgets.kbac70.googlepages.com/skype.extras.implementation.jpg)

## Intermodule Links
  * [ICollectionManager interface](https://github.com/kbac70/bridge-for-skype-extras/blob/master/SkypeExtrasBridge/ICollectionManager.h)
  * [ISkypePluginB interface](https://github.com/kbac70/bridge-for-skype-extras/blob/master/SkypeExtrasBridge/ISkypePluginB.h)
  * [Custom Inter-Process Communication Protocol](https://github.com/kbac70/bridge-for-skype-extras/blob/master/SkypeExtrasBridge/Protocol.h)
  * [IPluginFactory interface](https://github.com/kbac70/bridge-for-skype-extras/blob/master/SkypeExtensionUtils/IPluginFactory.cs)

## More UML Diagrams 
### Static Views
  * ExtrasBridgeClassDiagram
  * ExtrasHostClassDiagram

### Dynamic views
  * EnsureDllLoadedSequence
  * OpenPluginSeqence
  * SyncWriteSequence
  * ShutdownSequence
  