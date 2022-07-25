An example package looks like this:
```json
{
  "title": "Example Package",
  "description": "Example Rice Package",
  "fileLocation:": "/exampleUser/examplePackage",
  "versionInfo": {
    "string": "1.0.0.0",
    "extra": "",
    "breaking": 1
  },
  "requiredPackages": [
    "ricing/example2", ["system/eww", "system/eww-git"]
  ],
  "exampleImage": "/images/example.png"
}
```
> title

The title of your project! Can be basically whatever you want, though should probably be under 50 characters.

> description

A small description of what your rice/software does. Preferably, keep under 200 characters, though can be any size you want.

> fileLocation

Where the files are stored in the repo. This won't automatically install it for them, though!

> versionInfo

Information about the version of your rice/software.

>> string

Can be in any format you want, though it's recommended to do "x[.x]-info". You can have infinitely many subversions.

>> extra

Any info you want that shouldn't be in the main version string itself.

>> breaking

Should be incremented if this breaks a user workflow. i.e. moving a button isn't breaking, but removing it or remaking the entire interface is.

> requiredPackages

An array of packages that you need to use this. "ricing/" refers to another package within here, "system/" refers to something on the end user's system. Arrays within this should be treated as "You need at least one of these packages."

> exampleImage

An example image for your item. It can be a link [http(s)://...] or to a location in the repo [/...]. If this is not there, or blank, do not try and find an image.