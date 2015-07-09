The easiest way to analyse your own data is to use the example provided in the `demo` folder and modify for your own purposes. Below is an overview of how to organise a project to analyse your own data.

* Create a project folder for example `myProjectFolder`
* ensure that it has the following subdirectories: `data`, `output`, `figs.`

The `myProjectFolder/output` and `myProjectFolder/figs` start empty and results from the analysis are saved in these folders.

# Data
The folder `myProjectFolder/data` should contain all your participant data files. This should be a tab-delimited .txt file and each contains the trial data for an individual participant. The format of these participant data files needs to contain 5 columns, with headers `A`, `DA`, `B`, `DB`, `R`. Each row corresponds to one experimental trial.

    A	DA	B	DB	R
    80	0	85	157	0
    34	0	50	30	1
    25	0	60	14	1
    11	0	30	7	1
    49	0	60	89	0
    etc

Note that the the coding of responses are:
* participant chooses delayed reward, ie option B, then `R = 1`
* participant chooses sooner reward, ie option A, then `R = 0`

# create a script file

Create a matlab script or function which will coordinate your analyses. [See the example script provided.](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/demo/SCRIPT.m). 

## Update paths
You will need to update the paths to both the toolbox, such as

    toolboxPath = '/Users/myusername/Desktop/delay-discounting-analysis/ddToolbox';

and your project folder

    projectPath = '/Users/myusername/Desktop/delay-discounting-analysis/myProjectFolder';

## Define which data files to use
It is important to update the cell array to contain the list of filenames you wish to analyse. So you need to update this code to reflect your files:

    fnames={'AC-kirby27-DAYS.txt',...
    'CS-kirby27-DAYS.txt',...
    ...
    'NA-kirby27-DAYS.txt'};

** TODO: automatically import all participant files in the folder data folder. **

## Create a data object
We will create a data object using the following lines, again adapted for your purposes

    myData = dataClass('myData.txt');
    myData.loadDataFiles(fnames);

## Create a data analysis object, and run it

First we create a data analysis object

    myModel = modelHierarchical(toolboxPath);

Then we may wish to update some parameters

    myModel.setMCMCtotalSamples(5000);

Then we will want to conduct the inference and plot the results. 

     myModel.conductInference(myData);
     myModel.plot(myData)