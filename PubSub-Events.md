PubSub events provided by the Prism libraries form the basis for communication between modules and other runtime elements. While this is an invaluable tool, as events increase in the system, sometimes triggering one another, the system complexity also increases.

To help manage this complexity, we will endeavor to document these events in this section.

## Dynamic Tab Events ##

To use Prism modules with dynamic tabs (RadPane controls) and not break the dependency injection (i.e. the application shell must not directly instantiate module controls), we must use events.  First the shell publishes an event that a subscribing module will handle. For example, the shell publishes the NewLibraryTabEvent, which the library module is subscribing to.

The library module instantiates the necessary controls, and then publishes the AddTabEvent. That event passes the UserControl and header text back inside a Tab object. These values are used to create a new tab.  In this way, the shell does not need to reference LibraryView, or any injected module controls. The controls are passed to the shell as simple UserControl objects so the dependency chain is preserved.

![Dynamic Tabs Events Diagram](http://robdixoniii.github.io/Bloom/diagrams/events/dynamic-tabs.png)

## Global Events ##

`public class AddTabEvent : PubSubEvent<TabControl> { }`

`public class ApplicationLoadedEvent : PubSubEvent<object> { }`

`public class ChangeUserEvent : PubSubEvent<User> { }`

`public class CloseAllTabsEvent : PubSubEvent<object> { }`

`public class CloseOtherTabsEvent : PubSubEvent<object> { }`

`public class CloseTabEvent : PubSubEvent<Guid> { }`

`public class ConnectionAddedEvent : PubSubEvent<LibraryConnection> { }`

`public class ConnectionRemovedEvent : PubSubEvent<Guid> { }`

`public class DuplicateTabEvent : PubSubEvent<Guid> { }`

`public class HideSidebarEvent : PubSubEvent<object> { }`

`public class NewGettingStartedTabEvent : PubSubEvent<object> { }`

`public class NewAddMusicTabEvent : PubSubEvent<AddMusicEventModel> { }`

`public class NewAlbumTabEvent : PubSubEvent<Buid> { }`

`public class NewArtistTabEvent : PubSubEvent<Buid> { }`

`public class NewHomeTabEvent : PubSubEvent<object> { }`

`public class NewLibraryTabEvent : PubSubEvent<Guid> { }`

`public class NewPersonTabEvent : PubSubEvent<Buid> { }`

`public class NewPlaylistTabEvent : PubSubEvent<Buid> { }`

`public class NewSongTabEvent : PubSubEvent<Buid> { }`

`public class RestoreAddMusicTabEvent : PubSubEvent<Tab> { }`

`public class RestoreAlbumTabEvent : PubSubEvent<Tab> { }`

`public class RestoreArtistTabEvent : PubSubEvent<Tab> { }`

`public class RestoreGettingStartedTabEvent : PubSubEvent<Tab> { }`

`public class RestoreHomeTabEvent : PubSubEvent<Tab> { }`

`public class RestoreLibraryTabEvent : PubSubEvent<Tab> { }`

`public class RestorePersonTabEvent : PubSubEvent<Tab> { }`

`public class RestorePlaylistTabEvent : PubSubEvent<Tab> { }`

`public class RestoreSongTabEvent : PubSubEvent<Tab> { }`


`public class ShowSidebarEvent : PubSubEvent<object> { }`

`public class SidebarToggledEvent : PubSubEvent<bool> { }`

`public class SelectedTabChangedEvent : PubSubEvent<Guid> { }`



`public class TabAddedEvent : PubSubEvent<Guid> { }`

`public class TabClosedEvent : PubSubEvent<Guid> { }`

`public class TabsClosedEvent : PubSubEvent<object> { }`

`public class UserChangedEvent : PubSubEvent<object> { }`

