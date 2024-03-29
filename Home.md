# Welcome to the Ktool wiki

<!-- TOC -->
* [Welcome to the Ktool wiki](#welcome-to-the-ktool-wiki)
  * [Setup](#setup)
    * [*Possible not recommended way of using ktool !*](#possible-not-recommended-way-of-using-ktool--)
  * [Usage](#usage)
  * [Ksorter integration](#ksorter-integration)
  * [Bug reports and contributing](#bug-reports-and-contributing)
<!-- TOC -->

## Setup

To use the latest version:

- Clone the latest release from the [main](https://github.com/kociumba/ktool/tree/main) branch.

- Make sure you have the latest version of Go installed from the [Go website](https://golang.org/dl/).
    - Note that using historical builds with installers for Windows from releases is not recommended as they will most likely contain bugs that are fixed in the newest versions.

- After that, get all the dependencies with `go get -d ./...` and build the binary with `go build -ldflags "-s -w"`.

Ktool is a CLI tool, so you will need to add it to your PATH or invoke it with the path to the binary.

On Windows, the easiest way to do this is to use PowerShell running as admin and executing: `[Environment]::SetEnvironmentVariable("Path", $env:Path + ";path\to\ktool.exe", "Machine")`.

On Linux, you can use: `export PATH=$PATH:/path/to/ktool`.

### *Possible not recommended way of using ktool !* 

Since Go has an extremely fast compiler, you can use Ktool without building it by using the `go run` command every time you want to open Ktool.
## Usage

// TODO document what each function does


## Ksorter integration

[Ksorter](https://github.com/kociumba/ksorter) which is my powershell file sorting utility is integrated with Ktool.

The usage is the same as the standalone version the only difference is that Ktool downloads it for you and executes it in the current working directory.

Short overview of Ksorter:
- when executed it sorts all files in the current directory by extension
- then all the files get sorted into corresponding folders based on their extension
- additionally any `.jfif` files can be optionally renamed to `.jpeg` as those extensions are identical in functionality

Ksorter lives in a separate repository and gets downloaded automatically.

This means that Ktool always uses the newest version of Ksorter.

## Bug reports and contributing

If you find a bug, please report it in the [issue tracker](https://github.com/kociumba/ktool/issues) using the bug report template.

To contribute, check out the look in [issues](https://github.com/kociumba/ktool/issues) and look for ones marked as `good first issue` or `enhancement`.

Or alternatively, you can open a [pull request](https://github.com/kociumba/ktool/pulls) and mark it accordingly with tags.