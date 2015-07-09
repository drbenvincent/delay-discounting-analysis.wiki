The class `dataClass` handles our data. It stores the data and provides a number of useful functions (methods).

## Public methods

### dataClass (class constructor)
Construct a data object by:

     myData = dataClass('combinedData.txt')

### loadDataFiles
Load participant data. `fnames` is a cell array of participant filenames.

    kirbyData.loadDataFiles(fnames);