Here's the fun part the actual code of the tweak, and the part that actually modifies Zenith's tab.

On line 1, I import the header file I need (ZenithDark.h). This basically tells Theos that ZenithDark works together with Tweak.xm, and they should be together.

On lines 2-4, I'm importing Cephei. For now, I'm just going to ignore Cephei.

On line 17, I'm creating a block of code called Tweak13. We'll talk more about that in a second.

Line 19 is where I hook into ZNGrabberAccessoryView, to begin changing it.


The rest of this wiki is a WIP!