Custom siren support was officially added in Version 71. All other methods done prior will not have desired results.

== Why was it changed? ==
Photon previously relied on a large public table with numeric keys to store and access all sirens. Adding a custom siren previously involved copying the table and recreating within an addon, then adding the desired keys within. However, the copied table would frequently overwrite the Photon table when Photon updated, causing some users to lack updated sirens.

== Adding a Custom Siren ==
