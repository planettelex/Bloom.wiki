The following services are available to all applications.  
Namespace: **Bloom.Services**

* **FileSystemService**
  * [string](#) **CopyMediaFile** (Library library, MediaFile sourceFile, Song song, Album album)
  * [string](#) **CopyMediaFile** (Library library, MediaFile sourceFile, Song song, Playlist playlist)
  * [string](#) **CopyProfileImage** (User user, string filePath)
  * [string](#) **CreateFolder** (Library library)
  * [string](#) **CreateFolder** (Library library, Artist artist)
  * [string](#) **CreateFolder** (Library library, Album album)
  * [string](#) **CreateFolder** (Library library, Person person)
  * [string](#) **CreateFolder** (Library library, Playlist playlist)
  * [List&lt;string&gt;](#) **ListMusicFiles** (string folderPath)
  * [MediaFile](#) **ReadMediaFile** (string filePath)
  * [void](#) **MoveAlbumArtwork** (Library library, Album album)
  * [string](#) **MoveMediaFile** (Library library, SongMedia songMedia, Album album)
  * [string](#) **SaveAlbumImage** (Library library, Image image, Album album)
* **MediaTagService**
  * [Image](#) **ReadMediaImage** (string filePath)
  * [MediaTag](#) **ReadMediaTag** (string filePath)
  * [void](#) **WriteMediaImage** (string filePath, Image mediaImage)
  * [void](#) **WriteMediaTag** (string filePath, MediaTag mediaTag)
* **ProcessService**
  * [void](#) **GoToAnalyticsProcess** ()
  * [void](#) **GoToBrowserProcess** ()
  * [void](#) **GoToPlayerProcess** ()
* **SkinningService**
  * [void](#) **SetSkin** (string skinName)

Namespace: **Bloom.Modules.LibraryModule.Services**

* **SharedLibraryService**
  * [void](#) **CheckLibraryConnections** ()
  * [void](#) **ConnectLibraries** (List&lt;LibraryConnection&gt; libraryConnections, User user, bool timestamp, bool setLibrary)
  * [bool](#) **ConnectLibrary** (LibraryConnection libraryConnection, User user, bool timestamp, bool setLibrary)
  * [LibraryConnection](#) **ConnectNewLibrary** (string filePath)
  * [List&lt;LibraryConnection&gt;](#) **ListLibraryConnections** ()
  * [void](#) **RemoveLibraryConnection** (LibraryConnection libraryConnection)
  * [void](#) **ShowConnectedLibrariesModal** ()
  * [void](#) **SyncLibraryOwnerAndUser** (LibraryConnection libraryConnection, User user)

Namespace: **Bloom.Modules.UserModule.Services**

* **SharedUserService**
  * [void](#) **AddUser** (User user)
  * [void](#) **CheckUser** ()
  * [User](#) **GetUser** (Guid personId)
  * [User](#) **InitializeUser** ()
  * [List&lt;User&gt;](#) **ListUsers** ()

## Browser Services ##
The following services are available to the browser application.

Namespace: **Bloom.Browser.Modules.AlbumModule.Services**

* **AlbumService**
  * [void](#) **DuplicateAlbumTab** (Guid tabId)
  * [void](#) **NewAlbumTab** (Buid albumBuid)
  * [void](#) **RestoreAlbumTab** (Tab tab)

Namespace: **Bloom.Browser.Modules.ArtistModule.Services**

* **ArtistService**
  * [void](#) **DuplicateArtistTab** (Guid tabId)
  * [void](#) **NewArtistTab** (Buid albumBuid)
  * [void](#) **RestoreArtistTab** (Tab tab)

Namespace: **Bloom.Browser.Modules.HomeModule.Services**

* **HomeService**
  * [void](#) **DuplicateSelectedTab** (Guid selectedTabId)
  * [void](#) **NewGettingStartedTab** ()
  * [void](#) **NewHomeTab** ()
  * [void](#) **RestoreGettingStartedTab** (Tab tab)
  * [void](#) **RestoreHomeTab** (Tab tab)

Namespace: **Bloom.Browser.Modules.LibraryModule.Services**

* **ImportService**
  * [void](#) **ImportFiles** (string folderPath, List&lt;Guid&gt; libraryIds, bool copyFiles, ImportPreferences importPreferences)
  * [bool](#) **IsRunning** ()
* **LibraryService**
  * [void](#) **ChangeTabView** (Guid tabId, ViewType viewType)
  * [void](#) **DuplicateAddMusicTab** (Guid tabId)
  * [void](#) **DuplicateLibraryTab** (Guid tabId)
  * [void](#) **NewAddMusicTab** (AddMusicEventModel eventModel)
  * [void](#) **NewLibraryTab** (Guid libraryId)
  * [void](#) **RestoreAddMusicTab** (Tab tab)
  * [void](#) **RestoreLibraryTab** (Tab tab)
  * [void](#) **ShowAddMusicModal** ()
  * [void](#) **ShowCreateNewLibraryModal** ()

Namespace: **Bloom.Browser.Modules.PersonModule.Services**

* **PersonService**
  * [void](#) **DuplicatePersonTab** (Guid tabId)
  * [void](#) **NewPersonTab** (Buid personBuid)
  * [void](#) **RestorePersonTab** (Tab tab)

Namespace: **Bloom.Browser.Modules.PlaylistModule.Services**

* **PlaylistService**
  * [void](#) **DuplicatePlaylistTab** (Guid tabId)
  * [void](#) **NewPlaylistTab** (Buid playlistBuid)
  * [void](#) **RestorePlaylistTab** (Tab tab)

Namespace: **Bloom.Browser.Modules.SongModule.Services**

* **SongService**
  * [void](#) **DuplicateSongTab** (Guid tabId)
  * [void](#) **NewSongTab** (Buid songBuid)
  * [void](#) **RestoreSongTab** (Tab tab)

## Analytics Services ##
The following services are available to the analytics application.

Namespace: **Bloom.Analytics.Modules.AlbumModule.Services**

* **AlbumService**
  * [void](#) **DuplicateAlbumTab** (Guid tabId)
  * [void](#) **NewAlbumTab** (Buid albumBuid)
  * [void](#) **RestoreAlbumTab** (Tab tab)

Namespace: **Bloom.Analytics.Modules.ArtistModule.Services**

* **ArtistService**
  * [void](#) **DuplicateArtistTab** (Guid tabId)
  * [void](#) **NewArtistTab** (Buid albumBuid)
  * [void](#) **RestoreArtistTab** (Tab tab)

Namespace: **Bloom.Analytics.Modules.HomeModule.Services**

* **HomeService**
  * [void](#) **DuplicateSelectedTab** (Guid selectedTabId)
  * [void](#) **NewGettingStartedTab** ()
  * [void](#) **NewHomeTab** ()
  * [void](#) **RestoreGettingStartedTab** (Tab tab)
  * [void](#) **RestoreHomeTab** (Tab tab)

Namespace: **Bloom.Analytics.Modules.LibraryModule.Services**

* **LibraryService**
  * [void](#) **ChangeTabView** (Guid tabId, ViewType viewType)
  * [void](#) **DuplicateLibraryTab** (Guid tabId)
  * [void](#) **NewLibraryTab** (Guid libraryId)
  * [void](#) **RestoreLibraryTab** (Tab tab)

Namespace: **Bloom.Analytics.Modules.PersonModule.Services**

* **PersonService**
  * [void](#) **DuplicatePersonTab** (Guid tabId)
  * [void](#) **NewPersonTab** (Buid personBuid)
  * [void](#) **RestorePersonTab** (Tab tab)

Namespace: **Bloom.Analytics.Modules.PlaylistModule.Services**

* **PlaylistService**
  * [void](#) **DuplicatePlaylistTab** (Guid tabId)
  * [void](#) **NewPlaylistTab** (Buid playlistBuid)
  * [void](#) **RestorePlaylistTab** (Tab tab)

Namespace: **Bloom.Analytics.Modules.SongModule.Services**

* **SongService**
  * [void](#) **DuplicateSongTab** (Guid tabId)
  * [void](#) **NewSongTab** (Buid songBuid)
  * [void](#) **RestoreSongTab** (Tab tab)
