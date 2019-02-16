# Graphical User Interface

To initialize the _GUI_ users should use the command: ```python3 monkeytest.py --mode GUI```

If the use chooses to pass other [CLI Arguments](https://github.com/jimbob88/MonkeyTest/wiki/Monkey-Test-CLI-Usage), the GUI will use these as the default values on launch.

For example, the command ```python3 monkeytest.py --mode GUI --size 1024 --write-block-size 256``` would return the following GUI:

![Figure 1.1](https://user-images.githubusercontent.com/9913366/52898565-5d9fe380-31d7-11e9-9dc2-124a67afa8d5.png)
 
The option to not show progress is available due to a theoretical more accurate time, due to less function calls (tk.update)

***

# Understanding MonkeyTest Graphs
![Figure 1.2 (Read Graph)](https://user-images.githubusercontent.com/9913366/52899621-ede42580-31e3-11e9-8297-84eba9beb5c5.png)

This read graph is built with the y-axis being percentage complete and the x-axis being a cumulative sum of the time taken. Within MonkeyTest time is recorded to an array for time taken per block written/read. 

The graph can be saved using the _Floppy Disk Button_ in the bottom right.

Pressing both Read and Write Graphs results in:

![Figure 1.3 (Read/Write Graph)](https://user-images.githubusercontent.com/9913366/52899639-2257e180-31e4-11e9-9dd5-fb152efb52e0.png)
