# Command Line Interface
```
usage: monkeytest.py [-h] [-f FILE] [-s SIZE] [-w WRITE_BLOCK_SIZE]
                     [-r READ_BLOCK_SIZE] [-j JSON] [-m MODE] [-g GRAPH]
                     [-gf GRAPH_FILE]

Arguments

optional arguments:
  -h, --help            show this help message and exit
  -f FILE, --file FILE  The file to read/write to (default: /tmp/monkeytest)
  -s SIZE, --size SIZE  Total MB to write (default: 128)
  -w WRITE_BLOCK_SIZE, --write-block-size WRITE_BLOCK_SIZE
                        The block size for writing in bytes (default: 1024)
  -r READ_BLOCK_SIZE, --read-block-size READ_BLOCK_SIZE
                        The block size for reading in bytes (default: 512)
  -j JSON, --json JSON  Output to json file (default: None)
  -m MODE, --mode MODE  Choose either CLI or GUI (default: cli)
  -g GRAPH, --graph GRAPH
                        Save a GUI graph into a PNG, Options: Write, Read,
                        Write+Read, Read+Write, Write/Read (default: None)
  -gf GRAPH_FILE, --graph-file GRAPH_FILE
                        Set graph save location (default: /tmp/)
```
Note: parsing these commands when ```--mode GUI``` is selected will make the GUI use these values by default _(except JSON which is selected when program is finished)_

If SIZE, WRITE_BLOCK_SIZE, READ_BLOCK_SIZE is less than or equal to 0, MonkeyTest assumes default values.