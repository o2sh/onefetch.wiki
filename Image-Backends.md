Onefetch supports displaying images using [`kitty`](https://sw.kovidgoyal.net/kitty/graphics-protocol.html) and [`Sixel`](https://en.wikipedia.org/wiki/Sixel).

When running `onefetch --image ./My-picture.jpg`, the program looks for the first `Image Backend` supported by the terminal and use it to display the requested image instead of the Ascii logo.

If you decide to go manual, and want to force the use of a specific image backend --> `onefetch --image ./My-picture.jpg --image-backend sixel|kitty`

### Sixel

The Sixel protocol is handled by multiple terminal emulators such as [`xterm`](https://invisible-island.net/xterm/) (enabled via flag `-ti 340`) and [`mlterm`](https://wiki.ubuntu.com/Mlterm) which are are actively maintained.

![mlterm](https://i.imgur.com/zeCc6v6.png)

### Kitty

The kitty terminal graphics protocol used on the terminal of the same name allows the program running in the terminal, to render graphics to the screen of the terminal emulator.

![](https://i.imgur.com/YRSDxHJ.png)