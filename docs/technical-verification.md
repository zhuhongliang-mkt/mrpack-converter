# MRPack Converter technical verification

This document describes observable conversion rules and a reproducible way to
check the site's claims.

## MRPack to ZIP privacy boundary

When a user selects a local `.mrpack` file, the browser opens the archive, reads
`modrinth.index.json`, copies selected overrides, and creates the output ZIP on
the user's device. The selected archive is not uploaded to MRPack Converter.

Network access is optional and visible in the workflow:

- A project ID fetches public project and version metadata from Modrinth.
- A trusted direct URL fetches an `.mrpack` from `cdn.modrinth.com` into the browser.
- When referenced downloads are enabled, the browser requests the URLs listed by the MRPack.
- Failed or blocked downloads are recorded in a local report rather than hidden.

## ZIP to MRPack verification

The reverse converter accepts a CurseForge export ZIP with `manifest.json` at
the archive root. The ZIP, its overrides, and its filenames remain in the
browser. Only numeric CurseForge project and file IDs are sent to the site's
metadata endpoint.

For every manifest entry, the service follows this rule:

1. Request metadata for the exact file ID from the official CurseForge API.
2. Read the SHA-1 supplied for that CurseForge file.
3. Query Modrinth's version-files API using the SHA-1.
4. Add a file only when Modrinth returns a file with the identical SHA-1 and a
   `cdn.modrinth.com` download URL.

The converter does not select replacements by filename, project name,
popularity, Minecraft version, or apparent similarity. A file without an exact
match is excluded and written to the downloadable conversion report.

## Reproducible conversion check

1. Export a modpack from CurseForge and keep `manifest.json` at the ZIP root.
2. Convert it at [ZIP to MRPack Converter](https://mrpackconverter.com/tools/zip-to-mrpack).
3. Download both the generated `.mrpack` and the JSON conversion report.
4. Open `modrinth.index.json` inside the generated `.mrpack`.
5. Confirm that each matched report entry has the same SHA-1 as its generated index entry.
6. Confirm that unmatched entries are absent from the generated index.

The displayed Matched and Unmatched totals should equal the corresponding
report groups. Their sum should equal the file-reference count in the original
CurseForge manifest. If no file can be verified, the converter does not create
an output MRPack.

## Conversion outcomes

- **Complete MRPack:** every referenced file has an identical Modrinth hash match.
- **Partial MRPack:** at least one file matches; unverified entries are excluded and reported.
- **No output:** no listed file can be verified, so the converter stops.

## MRPack Reader and Inspector

The [MRPack Reader and Inspector](https://mrpackconverter.com/tools/mrpack-inspector)
opens a local `.mrpack` without uploading it. It displays the pack name, format,
Minecraft version, loader version, referenced and override counts, and a file
list containing paths, SHA-1 hashes, and client/server environment flags. No
Minecraft launcher is required.

Last reviewed: 2026-09-10.
