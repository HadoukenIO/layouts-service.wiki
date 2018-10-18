This roadmap is meant to provide a high-level view into the prioritization and planning of work for the Layouts Service project.  Use this list as a starting point for alignment of participation in the development community.  If you have requirements, suggestions, or questions you don't see addressed here, please refer to the Issues section of this project.  If you don't see a corresponding issue there, please create one.

# Roadmap

## Configuration improvements
* Feature filtering
    * Using service or application manifest to configure the different feature sets in Layouts
    * Control desktop wide settings in DeskTopOwnerSettings
* Configuration API
    * Settings affecting a single application can be controlled programmatically

## Multi monitor support
* The current Layouts service support layouts distributed across multiple monitors, but has limited support for changing the display setup.
    * Support for controlled handling changing resolution
    * Support for controlled handling monitor setup

## Workspace Management
* Default layout management app for saving/restoring workspaces
    * Can be turned on/off in config for platforms providing their own layout management UI

##  Snap and Dock Enhancements
* Snap and dock API extensions
   * Snap and unsnap windows
      * Get available/snap-able sides of given window (for a given window context)
   * Get current state of a given window and/or snapped group.

## Native support
* Applications using OpenFin language adapters can take part in Layouts
    * .NET adapter applications targeted first

## Platform realm vs Desktop owner support
* Current Layouts support separating different platforms using security realms
    * Support for platforms realms working in conjunction with DesktoOwnerSettings

