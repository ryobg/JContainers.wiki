This note-in-hurry is mostly to keep a track of various tasks related to the JC development.

## Changing JC version

1. Update `appveyor.yml`
2. Update `src\jcontainers\jcontainers.rc`
3. Update `src\jcontainers\src\jcontainers_constants.h`

## Upgrading to new SKSE

A cut-down version of [SKSE](http://skse.silverlock.org/) is located at `dep\skse64\skse64.7z`.

*Todo: match better the incoming folder structure i.e. just copy-paste-overwrite the archive file*

Unused files & folders like for previous version of Visual Studio or the SKSE stead loader are
ignored.

Good idea is to clear all files from `dep\skse64` and after updating the archive and restoring the
custom JC content, just to run `tools\merge_skse64.bat` again. This way all new changes coming from
SKSE will be visible right-away and ready to use.

Few files, like the Studio project files were adapted to fit into JC, but most important changes
which should carry over are two `dep\skse64\src\skse64\PapyrusNativeFunctionDef*.inl` files. They
provide support for carrying over state information for callbacks.

*Todo: Possible solution: provide separate map of callbacks to state?*

Next thing is to fix the `DEFINE_*` hooks in `src\jcontainers\src\skse\string.h`. The constants are
taken from `dep\skse64\src\skse64\GameTypes.h` and its `StringCache` definition.

Next is to fix all the version strings used from SKSE. The files to be changed are usually the ones
which include `skse_version.h` file. There is one in the `API_example` project and one inside the
main `JContainers` project. Look for `RUNTIME_VERSION_*` used macros.

