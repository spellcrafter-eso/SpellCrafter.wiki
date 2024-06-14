## DB Scheme
![Copy of Untitled Diagram (2)](https://github.com/spellcrafter-eso/SpellCrafter/assets/38407912/edb0636b-1e6a-4a4e-81c0-16ba35ceace5)

`Table CommonAddon {`
  `Id int [pk, increment]`
  `Name varchar(150)`
  `Title varchar(150)`
  `Description varchar(500)`
`}`

`Table LocalAddon {`
  `Id int [pk, increment, not null]`
  `CommonAddonId int [ref: > CommonAddon.Id]`
  `Version varchar(20)`
  `DisplayedVersion varchar(20)`
  `State enum('NotInstalled', 'Outdated', 'LatestVersion', 'Installing', 'InstallationError')`
  `InstallationMethod enum('SpellCrafter', 'Dependency', 'Other')`
`}`

`Table OnlineAddon {`
  `Id int [pk, increment]`
  `CommonAddonId int [ref: > CommonAddon.Id]`
  `LatestVersion varchar(20)`
  `DisplayedLatestVersion varchar(20)`
  `UniqueId int [unique]`
`}`

`Table Author {`
  `Id int [pk, increment]`
  `Name varchar(50) [unique]`
`}`

`Table Category {`
  `Id int [pk, increment]`
  `Name varchar(50) [unique]`
`}`

`Table AddonAuthor {`
  `Id int [pk, increment]`
  `CommonAddonId int [ref: > CommonAddon.Id]`
  `AuthorId int [ref: > Author.Id]`
`}`

`Table AddonCategory {`
  `Id int [pk, increment]`
  `CommonAddonId int [ref: > CommonAddon.Id]`
  `CategoryId int [ref: > Category.Id]`
`}`

`Table LocalAddonDependency {`
  `Id int [pk, increment]`
  `LocalAddonId int [ref: > LocalAddon.Id]`
  `DependentCommonAddonId int [ref: > CommonAddon.Id]`
`}`

`Table OnlineAddonDependency {`
  `Id int [pk, increment]`
  `OnlineAddonId int [ref: > OnlineAddon.Id]`
  `DependentCommonAddonId int [ref: > CommonAddon.Id]`
`}`


## Description of entities
### CommonAddon
Serves as a base structure for all addons, containing general information applicable to both local and online (ESOUI) versions.
Attributes:
Id (int): Primary key, auto-incremented.
Name (varchar(150)): Name of the addon.
Title (varchar(150)): Title of the addon from manifest.
Description (varchar(500)): Description of the addon.
Relations: Connects to specific LocalAddon and OnlineAddon instances through one-to-one relationships and to Authors and Categories through many-to-many relationships using AddonAuthor and AddonCategory.

### LocalAddon
Represents a locally installed version of an addon, detailing its specific installation and versioning details.
Attributes:
Id (int): Primary key, auto-incremented, not null.
CommonAddonId (int): Foreign key to CommonAddon.
Version (varchar(20)): Version number of the addon.
DisplayedVersion (varchar(20)): User-friendly version string.
State (enum): Installation state of the addon.
InstallationMethod (enum): How the addon was installed.
Relations: Back-reference to CommonAddon and manages dependencies with other addons via LocalAddonDependency.

### OnlineAddon
Captures details specific to online (ESOUI) versions of addons, including the latest version available for update.
Attributes:
Id (int): Primary key, auto-incremented.
CommonAddonId (int): Foreign key to CommonAddon.
LatestVersion (varchar(20)): The latest available version.
DisplayedLatestVersion (varchar(20)): User-friendly latest version string.
UniqueId (int): Unique identifier.
Relations: Has a back-reference to CommonAddon and manages online-specific dependencies through OnlineAddonDependency.

### Author
Represents the creators or contributors of addons, allowing for a connection between personal contribution and the addon itself.
Attributes:
Id (int): Primary key, auto-incremented.
Name (varchar(50)): Unique name of the author.
Relations: Links to addons through the AddonAuthor join table.

### Category
Categorizes addons into different groups for organizational purposes, enhancing the findability and management of addons.
Attributes:
Id (int): Primary key, auto-incremented.
Name (varchar(50)): Unique name of the category.
Relations: Connected to addons via AddonCategory join table.

### AddonAuthor
Serves as a join table for the many-to-many relationship between CommonAddon and Author, indicating which author has contributed to which addon.
Attributes:
Id (int): Primary key, auto-incremented.
CommonAddonId (int): Foreign key to CommonAddon.
AuthorId (int): Foreign key to Author.
Relations: Facilitates the mapping of authors to their respective addons.

### AddonCategory
Acts as a join table for the many-to-many relationship between CommonAddon and Category, categorizing each addon under one or more categories.
Attributes:
Id (int): Primary key, auto-incremented.
CommonAddonId (int): Foreign key to CommonAddon.
CategoryId (int): Foreign key to Category.
Relations: Supports the classification of addons into categories.

### LocalAddonDependency
Manages dependency relationships between local addons.
Attributes:
Id (int): Primary key, auto-incremented.
LocalAddonId (int): Foreign key to LocalAddon.
DependentCommonAddonId (int): Foreign key to CommonAddon.
Relations: Links local addons to their required dependencies.

### OnlineAddonDependency
Tracks dependencies for online (ESOUI) addons.
Attributes:
Id (int): Primary key, auto-incremented.
OnlineAddonId (int): Foreign key to OnlineAddon.
DependentCommonAddonId (int): Foreign key to CommonAddon.
Relations: Connects online addons to their dependencies.