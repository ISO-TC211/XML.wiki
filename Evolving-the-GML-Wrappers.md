# 19139 Schema
## gts
The gts schema is hosted at http://standards.iso.org/ittf/PubliclyAvailableStandards/ISO_19139_Schemas/gts. It imports gco and gml and defines two objects:
* TM_Primitive_PropertyType and
* TM_PeriodDuration

**These are now defined in the gmw namespace** (gmlWrapperTypes2014.xsd) so references to gts can be replaced with gmw.
Done in extent.xsd, maintenance.xsd, distribution.xsd, lineage.xsd and identification.xsd
Searching standards.iso.org for ISO_19139_Schemas/gts yields no results.

##gss
The gas schema is hosted at http://standards.iso.org/ittf/PubliclyAvailableStandards/ISO_19139_Schemas/gss. It imports gco and gml and defines two objects:
* GM_Point_PropertyType and
* GM_Object_PropertyType

**These are now defined in the gmw namespace** (gmlWrapperTypes2014.xsd) so references to gss can be replaced with gmw.
Done in acquisitionInformationImagery.xsd, spatialRepresentation.xsd, and spatialRepresentationImagery.xsd
Searching standards.iso.org for PubliclyAvailableStandards/ISO_19139_Schemas/gss/gss.xsd yields no results.

##gco
The gco schema is hosted at http://standards.iso.org/ittf/PubliclyAvailableStandards/ISO_19139_Schemas/gco It imports vml and xlink and defines many basic types.
These are now defined in standards.iso.org/19139/gco/1.0/baseTypes2014.xsd so references to gco can be replaced with references to the new gco. This means that schemaLocation="http://standards.iso.org/ittf/PubliclyAvailableStandards/ISO_19139_Schemas/gco/gco.xsd" becomes
../../../../../standards.iso.org/19139/gco/1.0/2014-12-25/gco.xsd in namespace directories with parts and
../../../../standards.iso.org/19139/gco/1.0/2014-12-25/gco.xsd in namespace directories without parts.

