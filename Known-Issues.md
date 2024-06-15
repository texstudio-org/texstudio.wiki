# TeXstudio 4.8.1

## OSX

* The dock widget can't scroll when too many docks are present
    * see [issue](https://github.com/texstudio-org/texstudio/issues/3637)
    * work-around: change option/general/style to fusion
    * docks can be hidden (menu view/show/...)

## win

* menu may show black text on black background when win darkmode is active and txs ignores system colors (non-default)
    * see [issue](https://github.com/texstudio-org/texstudio/issues/3694)
    * this is a qt6.7.1 issue
    * workaround: set options/general/style -> windows or fusion
    * solution: hopefully fixed in next qt version
* prefer previous visual style
    * see [issue](https://github.com/texstudio-org/texstudio/issues/3643)
    * set options/general/style -> windows or fusion