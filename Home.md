## juicenet-cli

Uploading stuff to usenet is tedious so I tried to make it easier.

* Searches subdirectories for defined file extensions in `juicenet.yaml` or as passed in `--exts`
* Alternatively, searches for glob patterns passed in `--pattern`
* Provides basic BDMV support
* Creates par2 files
* Directly passes files and corresponding .par2 files to Nyuu
* Offers the option to organize files into separate folders for manual upload
* Automatically checks for and reposts raw articles on each run
* Can **NOT** continue from where it stopped if it gets interrupted for any reason
* Probably has alot of cases where it breaks. I've tried to keep it OS independent but I've mostly tested this on Windows

## Pages

- [juicenet-cli](https://github.com/Ravencentric/juicenet-cli/wiki/juicenet%E2%80%90cli) - Explains all the CLI options
- [Nyuu config](https://github.com/Ravencentric/juicenet-cli/wiki/Nyuu-config) - Example Nyuu configs to get started with
- [Troubleshoot](https://github.com/Ravencentric/juicenet-cli/wiki/Troubleshoot) - Contains some of the errors that the script might throw at you and how to solve them