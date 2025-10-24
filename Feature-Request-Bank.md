# Overview
The general idea is having a "bank" of a particular resource which is depleted with its use.  This can take many forms, such as consuming credits after having bought into a system or depreciation of purchased resources over time.

This page is to note current and desired use cases so that a suitable API/data structure/etc can be developed to support this sort of feature in the future.


# Current Uses
## Iowa State University
We depreciate FairShare values and TRES limits, currently linearly (for simplicity and avoid arguments over how severe initial depreciation should be) and over a period of 5 years (matching hardware warranties).  We currently only depreciate FairShare and runtime limits (`GrpTRESRunMins`) but it's not hard to imagine that some folks would want to depreciate absolute limits (`GrpTRES`) as well (or any other parameter).

# Desired Uses


