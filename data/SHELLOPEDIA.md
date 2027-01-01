# Shellopedia inventory

The Shellopedia index is independent of the mineral database and is served at /shellopedia/.
Populate src/_data/shellopedia.json with the author's approved complete inventory, one record per specimen page or entry. Do not infer taxa from common names or substitute a generic checklist.

Fields: name (required common or approved display name); scientificName (optional verified name); section (approved book section); aliases (optional array of alternate names). Keep unknown fields absent. Preserve official labels and distinctions; do not silently merge records. The initial import contains 118 Section I gastropod entries in 13 categories from the author's supplied CSV, including 55 artwork proof references in the source. Only names, categories, manuscript page numbers and provisional taxonomy status are retained in the site data; unpublished artwork review notes are not published. Sections II–VII are not yet imported. The manuscript names are not verified scientific identifications.

The page sorts names A–Z and filters common names, scientific names, aliases and book sections. The initial import was checked for 118 well-formed records and unique case-insensitive display names. Verify completeness, taxonomy, and build output before publishing.
