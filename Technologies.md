Underlying Framework: Microsoft .NET 4.5  
Interface Framework: Microsoft Presentation Foundation + Prism 5  
Interface Toolkit: Telerik UI for WPF Q1 2018  
Dependency Injection: Unity  
Data Persistence: SQLite  

### Assembly Dependencies ###

There are three applications in the suite and they share many assemblies, on top of the WPF + Prism + Telerik stack:

![Application Dependencies](http://robdixoniii.github.io/Bloom/diagrams/assemblies/application.png)

The shared assemblies have a more complicated dependency chain (note: not every assembly will reference every assembly under it, but it _could_):

![Shared Assembly Dependencies](http://robdixoniii.github.io/Bloom/diagrams/assemblies/shared.png)