# Shellopedia inventory

The Shellopedia index is independent of the mineral database and is served at /shellopedia/.
Populate src/_data/shellopedia.json with the author's approved complete inventory, one record per specimen page or entry. Do not infer taxa from common names or substitute a generic checklist.

Fields: name (required common or approved display name); scientificName (optional verified name); section (approved book section); aliases (optional array of alternate names). Keep unknown fields absent. Preserve official labels and distinctions; do not silently merge records. The empty initial array is deliberate and is not a completed import.

The page sorts names A–Z and filters common names, scientific names, aliases and book sections. Verify the source count and check for duplicates before publishing.
