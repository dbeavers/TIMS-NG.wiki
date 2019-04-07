# Welcome to the TIMS-NG (Next Generation) wiki!
## High-Level Concept
The structure should be based on __all__ tracked equipment on a particular Disaster Response (DR) resides in the master DB with an associated location field.  It should not matter if the equipment is in headquarters or a remote district's site.  With this design, a subset of the master DB can be cloned for a district and any sites or any desired combination.  This facilitates the use of a smartphone to manage smaller cloned portions of the master DB.

### Requirements
1. Additional technology will be implemented by integrating both cell phone and handheld barcode scanners into TIMS-NG. 
1. Provision should also be made for arbitrary queries rather than trying to predict all needed queries.

### Scenarios
1. Location: Remote (non-headquarters) site; Equipment: cellphones, no laptops; TMS-NG: running on a cellphone; Objective: check out cellphones to clients; 