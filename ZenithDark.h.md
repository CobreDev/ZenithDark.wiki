This file is important to how this tweak functions. One could literally just put all the functions in the Tweak.xm file, but it's good practice to separate certain things into another file.

This file contains things like private interfaces needed to be modified by the tweak, statically call the preferences PLIST so the tweak knows where to save the users settings, statically calling things like the BOOL values of the tweak. It also defines 'kDarkModeColor' and 'kLightModeColor', which are then used in Tweak.xm.

The rest is self-explanatory.