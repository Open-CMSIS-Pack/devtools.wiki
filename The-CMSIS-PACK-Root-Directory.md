# The CMSIS-Pack Root Directory
Conventions:
* Pack filenames follow the pattern `<vendor>.<name>.<version>.pack`.
* The pack's directory structure contains only a single Package Description File (*.pdsc).
* The Package Description File must be located either:
  * in the root directory of the archive
  * in an immediate sub-directory of the root directory of the archive. This also requires that the archive only has a single immediate sub-directory
* The Package Description File uses the exact same `<vendor>` and `<name>` as the pack: `<vendor>.<name>.pdsc`
* The `<vendor>.<name>.pdsc` contains the exactly matching strings in the corresponding XML elements `<vendor>`, `<name>`, `<version>`. 
* The `<version>` is matching the semantic version specified by the `version` attribute of the first `<release>` tag in the `<releases>` section of the `<vendor>.<name>.pdsc`.

## Mandatory Directory Structure
Installed Packs are located in `$CMSIS_PACK_ROOT` in a sub-directory structure with 3 levels:
1. <vendor>
2. <name>
3. <version>

All files and directories shall be 'read-only' in order to prevent users from editing the pack's content

## Mandatory 'Local Repository Packs'
As an alternative to installed packs, references to Package Description Files on the local filesystem can be added to the local repository index file stored in:
- `$CMSIS_PACK_ROOT local_repository.pidx`
- This file needs to comply with the 
* Packs store outside of the `$CMSIS_PACK_ROOT` are expected to be `writable`. All tools always must read the version from <vendor>.<name>.pdsc as this might get edited at any time.

## Optional Index of public packs

## Optional File timestamp for last update
Whenever the set of installed packs got changed or the local_repository.pidx file got edited, the empty file `pack.idx` is touched (the timestamp of the file gets updated). This file may be watched by tools to reread the installed packs, as pack versions may have been added or removed.


