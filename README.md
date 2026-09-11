# MRPack Converter

MRPack Converter is a free browser-based utility for working with Minecraft
modpacks distributed in Modrinth's `.mrpack` format.

Use the tools online:

- [Convert MRPack to ZIP](https://mrpackconverter.com/)
- [Convert a CurseForge ZIP to MRPack](https://mrpackconverter.com/tools/zip-to-mrpack)
- [Inspect an MRPack file](https://mrpackconverter.com/tools/mrpack-inspector)
- [Read the conversion guide](https://mrpackconverter.com/guides/how-to-convert-mrpack-to-zip)

## Screenshots

### MRPack to ZIP Converter

![MRPack to ZIP Converter interface](screenshots/converter.png)

### MRPack Inspector

![MRPack Inspector interface](screenshots/inspector.png)

## What it does

The converter reads `modrinth.index.json`, copies bundled override files, and
downloads referenced mod files from trusted sources when the browser permits
the request. It then creates a standard ZIP archive and records any files that
could not be downloaded.

The standalone inspector opens an MRPack without converting it and reports:

- Pack name and format version
- Required Minecraft version
- Fabric, Forge, Quilt, or NeoForge loader details
- Referenced file paths, SHA-1 hashes, and override counts
- Client and server environment flags

The reverse converter accepts a CurseForge export ZIP and adds a file to the
generated MRPack only when its CurseForge SHA-1 has an identical Modrinth match.
Unverified files are excluded and listed in a downloadable report.

## Privacy

Local `.mrpack` files are processed in the browser and are not uploaded to the
website. During conversion, referenced mod files are requested directly from
their trusted source.

See [Privacy and security](docs/privacy-and-security.md) for the complete
processing model and safety limits.

## Why conversion can be incomplete

An MRPack is not just a renamed ZIP. Its manifest can reference files hosted
outside the archive. A browser may be unable to retrieve a file because:

- The source blocks cross-origin browser requests
- A file version was removed or its URL expired
- The connection was interrupted
- The URL is outside the converter's trusted host list

When this happens, the converter creates a failure report so the missing files
can be reviewed and added manually.

See [Troubleshooting](docs/troubleshooting.md) for practical next steps.

## Documentation

- [How the converter works](docs/how-it-works.md)
- [Technical verification](docs/technical-verification.md)
- [Privacy and security](docs/privacy-and-security.md)
- [Troubleshooting failed conversions](docs/troubleshooting.md)
- [Contributing and reporting issues](CONTRIBUTING.md)

## Feedback

Bug reports and reproducible MRPack compatibility problems are welcome through
[GitHub Issues](https://github.com/zhuhongliang-mkt/mrpack-converter/issues).
Do not attach modpacks that you do not have permission to redistribute.

## Project status

This repository contains public documentation and issue tracking for
[MRPack Converter](https://mrpackconverter.com/). The production application
source code is maintained separately.

MRPack Converter is an independent Minecraft utility and is not affiliated
with Modrinth, Mojang, or Microsoft.
