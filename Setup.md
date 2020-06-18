This page outlines the details of how to get libappearancecell setup and ready for usage on your development device

***

1. Install ``me.conorthedev.libappearancecell`` on your device
  * You can find it on [Dynastic](https://get.dyn.dev/libappearancecell)
2. Get the required files:
  * Copy [libappearancecell.h](https://github.com/cbyrne/libappearancecell/blob/master/libappearancecell.h) to $THEOS/include/libappearancecell
  * Copy /usr/lib/libappearancecell.dylib (from your device) to $THEOS/lib
3. Link libappearancecell in your bundle
  * ```make
    MyBundle_LIBRARIES = appearancecell
    ```
4. Depend on libappearancecell
  * ```control
    Depends: mobilesubstrate, preferenceloader, me.conorthedev.libappearancecell
    ```