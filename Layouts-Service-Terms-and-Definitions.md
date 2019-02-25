## Abstract
This page contains the current terms associated with the layouts service and their definitions. These terms are important as they provide a definitive nomenclature by which the group and others should communicate about layouts technology.

### Workspace
Represents the current state of the desktop environment. The data representing a workspace can be saved, stored, and used to rehydrate workspaces after they have been saved.

### Desktop Service
A singleton process shared across any number of applications that provides some common functionality to the OpenFin environment.  Desktop Services typically provide an API over the OpenFin bus to consuming applications.  The lifecycle of Desktop Services is managed by the RVM.  

### Snapping
The behavior when the alignment between two windows is automatically completed at the end of a window drag operation.  This includes both moving the windows to be aligned on edges and well as potentially resizing to create edge alignment.

### Docking
The behavior of sticking and locking windows together as a group.  

### Undocking
Unsticking grouped windows.  Implicit behavior today is to also move windows away from the group when they are undocked - i.e. an “unsnapping” behavior.

### Tabbing
Grouping windows as separate tab panels - where only one window is shown at a time. Tabbing behavior can have different:
* Triggers (in Layouts currently, this is dropping  a window into a specific zone applied to all participating windows
* Restrictions on which windows can tab with other windows 
* Treatment of tabbed window Chrome,  sizing, and other behavior

Internal UI
UI elements and behavior that are applied from within a participating application, using APIs provided by a desktop service.

External UI 
UI elements and behavior applied directly and automatically by a desktop service. (tab strip, preview windows, etc).

