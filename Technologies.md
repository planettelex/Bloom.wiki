Underlying Framework: Microsoft .NET 4.6.1  
Interface Framework: Microsoft Presentation Foundation + Prism 6  
Interface Toolkit: Telerik UI for WPF Q1 2018  
Dependency Injection: Unity  
Data Persistence: SQLite  
Media Tagging: TagLib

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
* **Bloom.Domain** - Definition of the domain entities, like song, album, and artist.
* **Bloom.Data** - Data persistence of the domain entities to a SQLite database.
* **Bloom.State.Domain** - Definition of domain entities devoted to maintaining the state of the suite.
* **Bloom.State.Data** - Data persistence of the state domain entities to a SQLite database, separate from the one which saves the main domain entities.
* **Bloom.Resources** - Globally shared XAML resources, like styles and skin definitions.
* **Bloom.Controls** - UI control components that can be shared by all applications.  This includes user controls, but also models and helper classes.
* **Bloom.Events** - Definition of any PubSub events global to all applications, like a user changed event.
* **Bloom.Services** - Shared global services covering operations like file system interfacing or changing the skin of the suite.
* **Bloom.Modules.LibraryModule** - Shared module with global library services, windows, and views.
* **Bloom.Modules.TaxonomiesModule** - Shared module with global taxonomy services, windows, and views.
* **Bloom.Modules.UserModule** - Shared module with global user services, windows, and views.

### Browser Application Projects ###

* **Bloom.Browser.State** - State services shared by all browser projects.
* **Bloom.Browser.Controls** - UI control components that can be shared by all browser modules.
* **Bloom.Browser.Events** - Definition of any PubSub events specific to the browser application.
* **Bloom.Browser.Modules.AlbumModule** - Module for browser album operations and display elements.
* **Bloom.Browser.Modules.ArtistModule** - Module for browser artist operations and display elements.
* **Bloom.Browser.Modules.HomeModule** - Module for browser home and getting started display elements.
* **Bloom.Browser.Modules.LibraryModule** - Module for browser library operations and display elements.
* **Bloom.Browser.Modules.MenuModule** - Module for the browser main menu.
* **Bloom.Browser.Modules.PersonModule** - Module for browser person operations and display elements.
* **Bloom.Browser.Modules.PlaylistModule** - Module for browser playlist operations and display elements.
* **Bloom.Browser.Modules.SongModule** - Module for browser song operations and display elements.
* **Bloom.Browser** - Browser application shell.

### Player Application Projects ###

* **Bloom.Player.State** - State services shared by all player projects.
* **Bloom.Player.Modules.MenuModule** - Module for the player main menu.
* **Bloom.Player.Modules.PlayingModule** - Module for the currently playing song.
* **Bloom.Player.Modules.RecentModule** - Module for the recently played songs.
* **Bloom.Player.Modules.UpcomingModule** - Module for the upcoming songs to be played.
* **Bloom.Player.Modules.VisualsModule** - Module for displaying visuals for a song.
* **Bloom.Player.Modules.VolumeModule** - Module for volume control.
* **Bloom.Player** - Player application shell.

### Analytics Application Projects ###

* **Bloom.Analytics.State** - State services shared by all analytics projects.
* **Bloom.Analytics.Controls** - UI control components that can be shared by all analytics modules.
* **Bloom.Analytics.Events** - Definition of any PubSub events specific to the analytics application.
* **Bloom.Analytics.Modules.AlbumModule** - Module for analytics album operations and display elements.
* **Bloom.Analytics.Modules.ArtistModule** - Module for analytics artist operations and display elements.
* **Bloom.Analytics.Modules.HomeModule** - Module for analytics home and getting started display elements.
* **Bloom.Analytics.Modules.LibraryModule** - Module for analytics library operations and display elements.
* **Bloom.Analytics.Modules.MenuModule** - Module for the analytics main menu.
* **Bloom.Analytics.Modules.PersonModule** - Module for analytics person operations and display elements.
* **Bloom.Analytics.Modules.PlaylistModule** - Module for analytics playlist operations and display elements.
* **Bloom.Analytics.Modules.SongModule** - Module for analytics song operations and display elements.
* **Bloom.Analytics** - Analytics application shell.
