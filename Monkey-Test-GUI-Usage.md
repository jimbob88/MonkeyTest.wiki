# Graphical User Interface

To initialize the _GUI_ users should use the command: ```python3 monkeytest.py --mode GUI```

If the use chooses to pass other [CLI Arguments](https://github.com/jimbob88/MonkeyTest/wiki/Monkey-Test-CLI-Usage), the GUI will use these as the default values on launch.

For example, the command ```python3 monkeytest.py --mode GUI --size 1024 --write-block-size 256``` would return the following GUI:

![Figure 1.1](https://user-images.githubusercontent.com/9913366/52898565-5d9fe380-31d7-11e9-9dc2-124a67afa8d5.png)
 
The option to not show progress is available due to a theoretical more accurate time, due to less function calls (tk.update)

***

# Understanding MonkeyTest Graphs
![Figure 1.2 (Read Graph)](https://user-images.githubusercontent.com/9913366/52898664-2da51000-31d8-11e9-8f0e-7e409d47978f.png)

This read graph is built with the y-axis being percentage complete and the x-axis being a cumulative sum of the time taken. Within MonkeyTest time is recorded to an array for time taken per block written/read. 

The graph can be saved using the _Floppy Disk Button_ in the bottom right.
