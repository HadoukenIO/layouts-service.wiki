This roadmap is meant to provide a high-level view into the prioritization and planning of work for the Layouts Service project.  Use this list as a starting point for alignment of participation in the development community.  If you have requirements, suggestions, or questions you don't see addressed here, please refer to the Issues section of this project.  If you don't see a corresponding issue there, please create one.

# Roadmap

##  Snap and Dock Enhancements
* Z-order Management of grouped windows
   * All windows in a group share same z-ordering
      * When one window in a group is brought to front, all are
      * Doesn’t apply to minimizing/maximizing a window (this window is still ungrouped)
* Resizing windows within an existing snapped group
   * Fixing edge cases
* Snapping behavior
   * Support snap regions on all sides
      * make snap regions configurable
* New APIs
   * Unlocking a snapped group
      * All windows in a group are undocked
   * Snap and unsnap windows
      * Get available/snap-able sides of given window (for a given window context)
   * Get current state of a given window and/or snapped group.

## Workspace Management
* Extraction of a layout manifest JSON from a layout
   * Window positioning and grouping
   * Application state
      * APIs will support re-creation of a layout from a manifest, as well as extracting its state, and closing the layout. 
      * Configuration will specify the details of the data store for the layouts
* APIs will support the ability to delete, duplicate, and create new layouts.
   * Layouts can be named
   * Layout manifests & workspace data can be stored locally or via a web service
* Window tabbing
   * Windows can be grouped using a tabbing UI
   * Dragging/dropping a window onto another window creates a tab set
   * Windows can be dragged out of a tab set and become independent windows


