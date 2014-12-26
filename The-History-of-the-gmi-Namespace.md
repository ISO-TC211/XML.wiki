# Introduction
The gmi namespace was created shortly after ISO 19115-2 (the conceptual model) was published in order to provide an XML implementation for the concepts included in ISO 19115-2. There are a number of schema implementations available for this namespace. These versions were created by users that needed them to use 19115-2. This page tries to recreate the history of the namespace as if we were using git to track versions.

The directory structure for the repository reflects the structure we are trying to encourage for the ISO TC211 Schema Repository:
namespace/version/date (yyyy-mm-dd)/*.xsd

The date directories were created using the dates of the actual schema edits. The root directory is where changes are merged into the current best schema.

# Document/Schema Timeline
Three critical documents were created as ISO 19115-2 neared final status:

1) The Final Committee Draft (Doc. # 2171) - 2007-03-08

2) The Draft International Standard (Doc. # 2287) - 2007-09-19

    * The Initial Schema - 2008-04-04

3) The International Standard (Doc. # 2492) - 2008-07-21

    * The NGDC Schema - 2009-04-30

# Initial Schemas
The first schemas were created on April 4, 2008 at IGN, several months after the Draft International Standard was published. They include an initial comment that says "edited with XMLSpy v2005 rel. 3 U (http://www.altova.com) by STEPHANE BIDAULT (I.G.N/SAF/RECEPTIONS)" and documentation that says "This file was generated from ISO TC/211 UML class diagrams == 04-04-2008 17:12:48 ======".

The details of how these schema were created are not clear. As far as I know, no automated mechanism for schema generation existed during 2008. There are also several inconsistencies between Figures A.8 and A.9 in ISO/DIS 19115-2. In any case, there were a number of errors and omissions in the schemas. For example, the MI_EnvironmentalRecord class was omitted, MD_Identifiers were missing from several classes, and cardinalities were incorrect in many cases.

#The NGDC Schemas (2009-05-01)
The metadata group at NOAA's National Geophysical Data Center (NGDC) was working to encourage the adoption of ISO 19115-2 in NOAA. A schema that matched the International Standard was critical in this adoption process. Ted Habermann and Anna Milan, in consultation with Nicholas Lesage and others at IGN, made a series of edits that brought the schema closer to compliance with the published standard. Missing elements were added and cardinalities were corrected as noted in comments in these schema documents. The fact that the MI_EnvironmentalRecord class was missing was not noticed at NGDC, so it was not added to the schema.

These corrections were added to the git repository in the branch NGDC-Fixes-to-19115-2.




