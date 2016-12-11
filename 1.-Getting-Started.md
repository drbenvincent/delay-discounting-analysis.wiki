# How to install

Before analysing your own data, you must follow the steps here to make sure that everything is installed and working properly. Installation is pretty simple. The main steps are:

1. Install [JAGS (Just Another Gibbs Sampler)](http://mcmc-jags.sourceforge.net) and/or [STAN](http://mc-stan.org). STAN setup requires more attention, see below.
2. Install [git](https://git-scm.com) if you do not already have it installed.
3. Download the `delay-discounting-analysis` Matlab toolbox code.
4. Run the demo. Set the Matlab path to the `demo` subfolder of wherever you installed `delay-discounting-analysis`, and run `run_me()` in the command window.

# Detailed install instructions

## Install JAGS
You will need to install [JAGS (Just Another Gibbs Sampler)](http://mcmc-jags.sourceforge.net) which conducts the MCMC sampling. JAGS was written by [Martyn Plummer](http://martynplummer.wordpress.com). If you are installing on a Mac, then you may need to temporarily change your security preferences. Go to `System Preferences > Security & Privacy`. Then make sure the lock symbol is unlocked and change the setting to `Allow apps downloaded from: anywhere`. Once you have installed JAGS then you can return this setting to what you want.

**Possible PC-based error:** If you get an error along the lines of `jags not being a recognised command` then it might be worth following the advice below (provided by Sathya Narayana Sharma) before taking this up with the [JAGS forum](https://sourceforge.net/projects/mcmc-jags/)

> Go to Control Panel> System and Security> System. Select Advanced System Settings from the left panel. On the 'Advanced' tab, click Environment Variables. Under System Variables, select 'Path' and click Edit. Add the path to JAGS in the Variable Value (eg. C:\Program Files\JAGS\JAGS-4.2.0\x64\bin). Do this after putting a semicolon to separate this path from the last path existing in that section.

## Install STAN
In order to use [STAN](http://mc-stan.org) to conduct inference, it is necessary to do a bit of installation. 
- [MatlabStan](https://github.com/brian-lau/MatlabStan) - this is automatically installed by the toolbox.
- [MatlabProcessManager](https://github.com/brian-lau/MatlabProcessManager/) - this is automatically installed by the toolbox.
- [CmdStan](http://mc-stan.org/interfaces/cmdstan.html) - you will need to download AND build this. Don't forget the second step. It's detailed in the manual, but I missed it the first time.

**You will also need to locate the file `stan_home.m` (in the `matlabStan` package) and set the path in that file to the location that you placed CmdStan.**

## Install this `delay-discounting-analysis` toolbox


**Programmatically:** You can also install programmatically. I recommend doing this as it is then easier to update to new versions with one simple command. First navigate to the folder where you wish to install the toolbox, and in Matlab, type:

```matlab
system('git clone --depth=1 https://github.com/drbenvincent/delay-discounting-analysis.git')
```

And if you want to update as new commits are made (and version released), you can type this, again into Matlab

```matlab
system('git pull')
```

**Old school, manual way:** You can just download a `.zip` file from the [latest release page](https://github.com/drbenvincent/delay-discounting-analysis/releases) of the repository. Unzip and place the `ddToolbox` folder in some place that you like, perhaps where you keep other Matlab toolboxes.

## Install git
In order for this `delay-discounting-analysis` toolbox to install other github repositories it relies upon, then we need to have [git](https://git-scm.com) installed. Please follow the instructions on this site, but it is doable both by command line instructions or nice auto installer just like any other app.

## Run the demo code
1. Load Matlab, and set the current directory to `delay-discounting-analysis/demo`. This is your home project folder. 
2. Run the demo by typing `run_me()` in the command window.

Note that the demo code is set to run with a relatively low number of MCMC samples. Setting this number higher (100000 or higher) is recommended for more trustworthy results.

**Known bug:** Sometimes a series of warnings will be displayed (relating to git and the attempted install of other repositories required by this one). We have found that simply running the `run_me()` command again will work. 