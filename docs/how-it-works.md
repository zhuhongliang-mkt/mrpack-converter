# How MRPack Converter works

## The MRPack format

An `.mrpack` file is a ZIP-based archive used by Modrinth modpacks. Its central
file is `modrinth.index.json`, which can contain:

- Pack name and format version
- Minecraft and mod loader dependencies
- Target paths for referenced files
- Download URLs and cryptographic hashes
- Client and server environment rules
- Optional override folders bundled in the archive

Because many mod JARs are referenced by URL instead of bundled inside the
archive, changing the file extension from `.mrpack` to `.zip` does not normally
produce a complete modpack.

## Conversion process

The online converter follows this process:

1. Read the selected MRPack locally in the browser.
2. Validate the archive size, entry count, manifest, and file paths.
3. Copy permitted files from the `overrides` folder.
4. Request referenced files from trusted download hosts.
5. Optionally verify SHA-512 hashes when they are provided.
6. Add the manifest to the output archive.
7. Generate a ZIP and a report for files that could not be retrieved.

The browser tab should remain open until ZIP generation is complete.

## Inspection process

The [MRPack Inspector](https://mrpackconverter.com/tools/mrpack-inspector)
performs only the local reading and validation steps. It does not download
referenced mod files or create a new archive.

This is useful when checking compatibility before installing, converting, or
uploading a pack to a server.

## Supported inputs

The converter accepts:

- A local `.mrpack` file
- A Modrinth project slug or ID
- A trusted direct Modrinth CDN URL ending in `.mrpack`

The inspector accepts a local `.mrpack` file.

## Next steps

Open the [MRPack to ZIP Converter](https://mrpackconverter.com/) or follow the
[step-by-step guide](https://mrpackconverter.com/guides/how-to-convert-mrpack-to-zip).
