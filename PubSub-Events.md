PubSub events provided by the Prism libraries form the basis for communication between modules and other runtime elements. While this is an invaluable tool, as events increase in the system, sometimes triggering one another, the system complexity also increases.

To help manage this complexity, we will endeavor to document these events in this section.

## Dynamic Tab Events ##

To use Prism modules with dynamic tabs (RadPane controls) and not break the dependency injection (i.e. the application shell must not directly instantiate module controls), we must use events.  First the shell publishes an event that a subscribing module will handle. For example, the shell publishes the NewLibraryTabEvent, which the library module is subscribing to.

The library module instantiates the necessary controls, and then publishes the AddTabEvent. That event passes the UserControl and header text back inside a Tab object. These values are used to create a new tab.  In this way, the shell does not need to reference LibraryView, or any injected module controls. The controls are passed to the shell as simple UserControl objects so the dependency chain is preserved.

![Dynamic Tabs Events Diagram](http://robdixoniii.github.io/Bloom/diagrams/events/dynamic-tabs.png)

## Global Events ##

These are events available to all applications. The Browser and Analytics applications both use the same tab events.

* AddTabEvent <[TabControl](#)>
* ApplicationLoadedEvent 
* ChangeUserEvent <[User](#)>
* CloseAllTabsEvent
* CloseOtherTabsEvent
* CloseTabEvent <[Guid](#)>
* ConnectionAddedEvent <[LibraryConnection](#)>
* ConnectionRemovedEvent <[Guid](#)>
* CreateNewLibraryEvent
* DuplicateTabEvent <[Guid](#)>
* HideSidebarEvent <[Library](#)>
* NewGettingStartedTabEvent 
* NewAddMusicTabEvent <[AddMusicEventModel](#)>
* NewAlbumTabEvent <[Buid](#)>
* NewArtistTabEvent <[Buid](#)>
* NewHomeTabEvent
* NewLibraryTabEvent <[Buid](#)>
* NewPersonTabEvent <[Buid](#)>
* NewPlaylistTabEvent <[Buid](#)>
* NewSongTabEvent <[Buid](#)>
* RestoreAddMusicTabEvent <[Tab](#)>
* RestoreAlbumTabEvent <[Tab](#)>
* RestoreArtistTabEvent <[Tab](#)>
* RestoreGettingStartedTabEvent <[Tab](#)>
* RestoreHomeTabEvent <[Tab](#)>
* RestoreLibraryTabEvent <[Tab](#)>
* RestorePersonTabEvent <[Tab](#)>
* RestorePlaylistTabEvent <[Tab](#)>
* RestoreSongTabEvent <[Tab](#)>
* SaveStateEvent <[ApplicationState](#)>
* SelectedTabChangedEvent <[Guid](#)>
* ShowChangeUserModalEvent
* ShowConnectedLibrariesModalEvent
* ShowLibraryPropertiesModalEvent
* ShowSidebarEvent
* ShowUserProfileModalEvent
* SidebarToggledEvent <[bool](#)>
* TabAddedEvent <[Guid](#)>
* TabClosedEvent <[Guid](#)>
* TabsClosedEvent
* UserChangedEvent
* UserUpdatedEvent

## Analytics Events ##

* ChangeTabViewEvent <[Tuple<Guid, ViewType>](#)>

## Browser Events ##

* ChangeTabViewEvent <[Tuple<Guid, ViewType>](#)>
* ShowAddMusicModalEvent
* ShowCreateNewLibraryModalEvent