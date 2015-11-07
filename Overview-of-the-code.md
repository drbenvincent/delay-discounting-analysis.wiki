# Files

The code is arranged in two main folders.
* `/ddToolbox` contains all the analysis code and dependencies.
* `/demo` is an example project folder. This particular demo contains participant data, and uses the `ddToolbox` code in order to conduct some analysis and plot some results.

All the analysis code lives in `/ddToolbox` and generally will not be changed or updated unless you are an advanced user. You may have multiple research projects with different datasets and so these will be your 'project folders'. These all draw upon the core analysis code in `/ddToolbox`.

## ddToolbox
If you are just using the analysis code to export best-fit parameters in order to analyse in some other software (JAPS, SPSS, etc) then there is no real need to know about this. However if you wish to make modifications or extensions to the code then the key information is:
* the JAGS models are contained in the `jagsModels` folder
* the classes folder contains a number of classes.

## demo
The `demo` folder provides a template for how to structure a project folder. If you are analysing your own data then you can create a project folder, and just make sure it has the following contents:
* a subfolder called `data` which contains tab-delimited data files for all of your participants
* a Matlab script or function which implements various analyses that you want to conduct. The example provided is imaginatively called `SCRIPT.m`
* the other folders `/figs` and `/output` are created automatically if you do not create them.

# Classes
See the very useful [UML class diagram](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/ddToolbox/pics/UMLclassdiagram.pdf) to get an overview of the code.

![](https://github.com/drbenvincent/delay-discounting-analysis/blob/master/ddToolbox/pics/UMLclassdiagram.pdf)

I've implemented the key analysis code using Object Oriented Programming. Classes live in the folder `/ddToolbox/classes` and there are two main types.

## analysis classes
I've created a number of classes which implement variations upon the core them
* `modelSimple` is the base class
* `modelHierarchical` is the main analysis class used in the paper.
* other classes can be ignored for the moment, these are for my experimentation to deal with different analysis situations.

## dataClass
The [dataClass](https://github.com/drbenvincent/delay-discounting-analysis/wiki/dataClass) class handles our data. It stores the data and provides a number of useful functions (methods).