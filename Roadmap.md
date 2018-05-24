This roadmap is meant to provide a high-level view into the prioritization and planning of work for the Layouts Service project.  Use this list as a starting point for alignment of participation in the development community.  If you have requirements, suggestions, or questions you don't see addressed here, please refer to the Issues section of this project.  If you don't see a corresponding issue there, please create one.

# Roadmap

##  Snap and Dock Enhancements
<ul>
<li> Z-order Management of grouped windows
<ul><li> All windows in a group share same z-ordering
<ul><li> When one window in a group is brought to front, all are</li>
<li> Doesn’t apply to minimizing/maximizing a window (this window is still ungrouped)</li>
</ul></ul>
<li> Resizing windows within an existing snapped group
<ul>
<li>Fixing edge cases</li>
</ul>
</li>
<ul>
<li> Snapping behavior
<ul>
<li> Support snap regions on all sides
<ul>
<li> make snap regions configurable</li>
</ul>
</li></ul>
</li></ul>

<ul>
<li> New APIs
<ul>
<li>Unlocking a snapped group
<ul>
<li>All windows in a group are undocked</li>
</ul>
<li> Snap and unsnap windows
<ul>
<li>Get available/snap-able sides of given window (for a given window context)</li>
</li>
<li> Get current state of a given window and/or snapped group.</li></ul>
</li></ul>

## Workspace Management
<ul>
<li>Extraction of a layout manifest json from a layout
<ul>
<li>Window positioning and grouping</li>
<li>Application state</li>
</ul>
</li>
<ul>
<li>
APIs will support re-creation of a layout from a manifest, as well as extracting its state, and closing the layout. 
<ul>
<li>Configuration will specify the details of the data store for the layouts</li>
</ul>
</li>
</ul>
<ul>
<li>APIs will support the ability to delete, duplicate, and create new layouts.
<ul>
<li>Layouts can be named</li>
<li>Layout manifests & workspace data can be stored locally or via a web service</li>
</ul>
</li>
</ul>
<ul>
<li>Window tabbing
<ul>
<li>Windows can be grouped using a tabbing UI</li>
<li>Dragging/dropping a window onto another window creates a tab set</li>
<li>Windows can be dragged out of a tab set and become independent windows</li>
</ul>
</li>
</ul>



