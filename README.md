# IOC List

A collection of Indicators of Compromise (IOCs) shared for anyone to use.

## Contents

This repository contains a list of IOCs, such as:

- IP addresses
- Domain names
- URLs
- File hashes (MD5, SHA1, SHA256)

The data is provided as plain text so it can be easily imported into security tools, scripts, or spreadsheets.
Lists will be seperated by type.

## Usage

Clone the repository or download the files directly:

```bash
git clone https://github.com/<your-username>/<repo-name>.git
```

Each file is a simple one-indicator-per-line list, which works with most blocklist and SIEM import workflows.

## Disclaimer

**Use these indicators at your own risk.**

- The IOCs are provided as-is, with no warranty of any kind, express or implied.
- They may be outdated, incomplete, inaccurate, or cause false positives.
- Blocking, alerting on, or otherwise acting on any indicator, particularly IP addresses and domains shared by legitimate services, may disrupt normal operations. Validate each indicator in your own environment before deploying it.
- The author(s) are not responsible for any damage, data loss, downtime, or other consequences resulting from the use of this data.

## Contributing

Corrections, new indicators, and removals of stale entries are welcome. Please open an issue or submit a pull request with the relevant context, such as the source and date observed.

## License

This data is provided for community use.
This repository is licensed under the [MIT License](LICENSE).