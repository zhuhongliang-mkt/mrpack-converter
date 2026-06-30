# MRPack conversion troubleshooting

## The file is rejected

Confirm that:

- The filename ends in `.mrpack`.
- The upload is smaller than 50 MB.
- The archive contains `modrinth.index.json`.
- The archive is not damaged or password protected.

Use the [MRPack Inspector](https://mrpackconverter.com/tools/mrpack-inspector)
to check whether the manifest can be read before attempting conversion.

## Inspection failed

An inspection failure usually means the archive is malformed, exceeds a safety
limit, contains an unsafe path, or does not include a valid Modrinth manifest.

Download the pack again from its original project page and retry with the
unmodified file.

## The ZIP was created with missing files

Remote files can fail because their host blocks browser requests, the file was
removed, the URL expired, or the connection was interrupted.

Recommended steps:

1. Download the failure report.
2. Match every missing path to its listed URL, Minecraft version, and loader.
3. Obtain the exact permitted file from its official project page.
4. Place it in the matching folder in the converted archive or instance.
5. Retry only when many downloads failed because of a temporary connection issue.

Read the full
[missing mods guide](https://mrpackconverter.com/guides/fix-missing-mods)
before launching a partial pack.

## The converted pack does not launch

Check:

- The Minecraft version matches the manifest.
- The required Fabric, Forge, Quilt, or NeoForge version is installed.
- The required Java version is available.
- All failed downloads were resolved.
- Override files were copied into the correct instance.

Conversion changes the archive layout. It does not update mods or make an
incompatible pack work with another Minecraft version.

## Reporting a reproducible problem

Open a GitHub issue with:

- The pack name and public project URL
- Minecraft and loader versions
- Browser name and version
- The exact error message
- Whether inspection succeeds

Do not upload copyrighted or private modpack files.
