### The problem
Starting from JDK7 ```alt+...``` keyboard shortcuts don't work properly on **OSX**.
In particular, default shortcuts to run ```alt+C, alt+E``` and test ```alt+C, alt+E`` LivePlugins don't work in editor.
You can find more detailed description in this issue [IDEA-111466](https://youtrack.jetbrains.com/issue/IDEA-111466).


### Ideal solution
This should be fixed in JDK.
Although after several years of wait it seems that JetBrains is more likely to fix it rather than Oracle, 
so please vote for this issue [IDEA-111466](https://youtrack.jetbrains.com/issue/IDEA-111466).


### Practical solution
You'll need to modify your keyboard layout in OSX.
One of the best ways is to use [Ukelele (Mac OS X Keyboard Layout Editor)](http://scripts.sil.org/cms/scripts/page.php?site_id=nrsi&id=ukelele).
The idea is to remove reassign ```alt+...``` keys to some normal non-dead character (e.g. to 'a'). 

If you use US layout, you can download attached layout from this youtrack comment
https://youtrack.jetbrains.com/issue/IDEA-111466#comment=27-1118568.
