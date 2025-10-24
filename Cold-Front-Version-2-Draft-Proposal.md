This is a working list of the elements of a version 2.0 branch of cold front.

Continue notion that **CORE** is Projects, allocations and resources but enhanced with 
* 	?Tagging? (exists pending merge) Make it look like netbox
* 	?Maybe custom fields? Make it look like netbox
* 	?define a true API (python and REST) for the automation / worker queue?

Potentially add or significantly improve core functionality for:
* 	?Messaging and notifications (functionality to make it easier to optionally trigger on events and improvements to opt-in/out for users)
* 	?More robust options for access controls / permissions. Extend Django groups, etc?
* 	?Login framework that may make it easier to plugin whatever auth system a site uses (not committing to supporting specific auth systems -- may be more documentation / examples than architecture) -- it was suggested to review how Open OnDemand handles this as a potential reference point.

2.0 should not have anything that needs to be undone / removed from the code?

2.0 should have a clear, documented, and scripted migration path from a TBD version of 1.x. Documentation to support migration decisions at sites with deployments that have diverged from 1.x.


Library changes
* Move from django v4 to v5 (target date: before EOL of Django 4.2 -- Apr 2026)
* Move to bootstrap version 5
* Review status of all dependencies (Can they be updated with minimal changes, are they still supported, are they actually used, etc)



Possibly include
* Fresh UI design (including possible shift from header menu, to sidebar menu format)
