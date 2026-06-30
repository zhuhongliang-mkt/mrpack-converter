# Privacy and security

MRPack Converter is designed to process local files without uploading them to
an application server.

## Local processing

When a local MRPack is selected:

- The browser reads the archive on the user's device.
- The website does not upload or store the selected archive.
- Inspection results remain in the current browser session.
- Generated ZIP files and failure reports use temporary browser download URLs.

## Network requests

Conversion can require network requests because an MRPack manifest often
contains links to remote mod files. Those files are requested directly from
their listed trusted source.

The standalone inspector does not need to download referenced mod files.

## Safety limits

The application rejects or limits:

- Local uploads larger than 50 MB
- Archives with more than 3,000 entries
- Manifests with more than 1,000 referenced files
- Archives with more than 1,500 override files
- Empty, overly long, absolute, drive-letter, or parent-traversal paths
- Direct downloads that do not use HTTPS
- Direct URLs outside the trusted host list

These limits reduce the risk of malformed archives exhausting browser memory or
writing unsafe paths into generated ZIP files.

## Third-party services

Remote file availability and browser access rules are controlled by the file
host. MRPack Converter cannot guarantee that every referenced file remains
available or permits cross-origin downloading.

## Responsible reporting

Security concerns can be reported through
[GitHub Issues](https://github.com/zhuhongliang-mkt/mrpack-converter/issues).
Do not publish private files, access tokens, or modpacks without redistribution
permission.
