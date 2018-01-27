Underlying Framework: Microsoft .NET 4.5  
Interface Framework: Microsoft Presentation Foundation + Prism 5  
Interface Toolkit: Telerik UI for WPF Q1 2018  
Dependency Injection: Unity  
Data Persistence: SQLite  

## Assembly Dependencies ##

There are three applications in the suite and they share many assemblies, on top of the WPF + Prism + Telerik stack:

![Application Dependencies](http://robdixoniii.github.io/Bloom/diagrams/assemblies/application.png)

The shared assemblies have a more complicated dependency chain (note: not every assembly will reference every assembly under it, but it _could_):

![Shared Assembly Dependencies](http://robdixoniii.github.io/Bloom/diagrams/assemblies/shared.png)

## Assembly List ##

A complete list of the VS projects / assemblies, with a short description of their purpose.

### Shared Projects ###

These projects are shared by all three Bloom applications.

* **Bloom.Common** - General operations that any other Bloom assembly can use. Examples include string manipulation and global type definitions.
* **Bloom.Domain** - The definition of the domain entities, like song, album, and artist.
* **Bloom.Data** - Data persistence of the domain entities to a SQLite database.
* **Bloom.State.Domain** - The definition of domain entities devoted to maintaining the state of the suite.
* **Bloom.State.Data** - Data persistence of the state domain entities to a SQLite database, separate from the one which saves the main domain entities.
* **Bloom.Resources** - Globally shared XAML resources, like styles and skin definitions.
* **Bloom.Controls** - UI control components that can be shared by all applications.  This includes user controls, but also models and helper classes.
* **Bloom.PubSubEvents** - The definition of any PubSub events global to all applications, like a user changed event.
* **Bloom.Services** - Shared global services covering operations like file system interfacing or changing the skin of the suite.
* **Bloom.Modules.LibraryModule** - Shared Prism module with global library services, windows, and views.
* **Bloom.Modules.TaxonomiesModule** - Shared Prism module with global taxonomy services, windows, and views.
* **Bloom.Modules.UserModule** - Shared Prism module with global user services, windows, and views.

### Player Application Projects ###

* **Bloom.Player.State** - State services shared by all player projects.
* **Bloom.Player.Modules.MenuModule** - Module for the main menu.
* **Bloom.Player.Modules.PlayingModule** - Module for the currently playing song.
* **Bloom.Player.Modules.RecentModule** - Module for the recently played songs.
* **Bloom.Player.Modules.UpcomingModule** - Module for the upcoming songs to be played.
* **Bloom.Player.Modules.VisualsModule** - Module for displaying visuals for a song.
* **Bloom.Player.Modules.VolumeModule** - Module for volume control.
* **Bloom.Player** - Player application shell.
