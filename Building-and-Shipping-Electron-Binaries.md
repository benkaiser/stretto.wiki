## Requirements

[electron-packager](https://www.npmjs.com/package/electron-packager)

The windows ffmpeg static binaries from [Zeranoe](http://ffmpeg.zeranoe.com/builds/)

## Building

```
npm prune --production
electron-packager ./ "Stretto" --all --out=/tmp --version=0.36.1 --overwrite --ignore="dbs|bower_components|electronres" --icon electronres/icon
```

You'll then need to place the `ffmpeg.exe` and `ffprobe.exe` binaries within the `resources/app/` folders of the windows build folders.
These binaries are platform specific, so you'll want to place the 32bit `ffmpeg.exe`/`ffprobe.exe` binaries within the `ia32` build, and likewise the 64bit binaries within the `x64`

This step isn't needed for the Mac and Linux binaries as ffmpeg ships by default on these systems. 

You can then use this bash command to zip all the Stretto* folders into zips with the same name.
```
for d in Stretto-*/; do target=${d%/}; print "Zipping $target"; zip -ry9 "$target.zip"  $d; done;
```

#### Small note on zip

I found that fileroller on Linux seems to generate the smallest zip files, however the closest I have come to with the zip command is as follows:

```
# recurse into subdirectories, keep symlinks (don't copy full files), highest compression level
 zip -ry9 Dest.zip  InputFolder
```

## Release

Zip the generated folders and ship them :+1: 

