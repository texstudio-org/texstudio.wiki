# TeXstudio 4.8.0

## OSX

* The dock widget can't scroll when too many docks are present
    * see [issue](https://github.com/texstudio-org/texstudio/issues/3637)
    * work-around: change option/general/style to fusion
    * coming solution: docks can be hidden, by default the number of preset visible docks will be reduced

## win

* tooltip may show black text on black background
    * see [issue](https://github.com/texstudio-org/texstudio/issues/3636)
    * this is a qt6.7 issue
    * workaround: set options/general/style -> windows or fusion
    * solution: hopefully fixed in next qt version
* prefer previous visual style
    * see [issue](https://github.com/texstudio-org/texstudio/issues/3643)
    * set options/general/style -> windows or fusion