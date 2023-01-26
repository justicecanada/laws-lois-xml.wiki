These are metadata attributes which require some explanation.

lims:id is a unique reference to a particular version of a “fragment” ie. a section or paragraph. It identifies a specific version (point-in-time) for that fragment.

lims:fid is shared by various versions of a single fragment over time. The lims:fid attribute is not unique, it is shared by the various point-in-time versions of itself.

For example, if section 45 of the Criminal Code gets replaced, the new version of section 45 will still have a lims:fid value of 115885, but it will have a new lims:id. If a fragment has not been amended since the start of our tracking, then the fid and id will be the same.

The ids are unique within all Acts/Regulations within a particular language.  The EN and FR are stored separately and therefore the ids, may overlap.
