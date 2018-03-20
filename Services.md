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
  * [List &lt;string&gt;](#) **ListMusicFiles** (string folderPath)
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
  * [void](#) **ConnectLibraries** (List &lt;LibraryConnection&gt; libraryConnections, User user, bool timestamp, bool setLibrary)
  * [bool](#) **ConnectLibrary** (LibraryConnection libraryConnection, User user, bool timestamp, bool setLibrary)
  * [LibraryConnection](#) **ConnectNewLibrary** (string filePath)
  * [List &lt;LibraryConnection&gt;](#) **ListLibraryConnections** ()
  * [void](#) **RemoveLibraryConnection** (LibraryConnection libraryConnection)
  * [void](#) **ShowConnectedLibrariesModal** ()
  * [void](#) **SyncLibraryOwnerAndUser** (LibraryConnection libraryConnection, User user)

Namespace: **Bloom.Modules.UserModule.Services**

* **SharedUserService**
  * [void](#) **AddUser** (User user)
  * [void](#) **CheckUser** ()
  * [User](#) **GetUser** (Guid personId)
  * [User](#) **InitializeUser** ()
  * [List &lt;User&gt;](#) **ListUsers** ()