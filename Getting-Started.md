# How to install

Before analysing your own data, you must follow the steps here to make sure that everything is installed and working properly. Installation is pretty simple. The main steps are:

1. Install [JAGS (Just Another Gibbs Sampler)](http://mcmc-jags.sourceforge.net) and/or [STAN](http://mc-stan.org). STAN setup requires more attention, see below.
2. Install [git](https://git-scm.com) if you do not already have it installed.
3. Download the `delay-discounting-analysis` Matlab toolbox code.
4. Run the demo. Set the Matlab path to the `demo` subfolder of wherever you installed `delay-discounting-analysis`, and run `run_me()` in the command window.


# Run the demo code
1. Load Matlab, and set the current directory to `delay-discounting-analysis/demo`. This is your home project folder. 
2. Run the demo by typing `run_me()` in the command window.

Note that the demo code is set to run with a relatively low number of MCMC samples. Setting this number higher (100000 or higher) is recommended for more trustworthy results.

**Known bug:** Sometimes a series of warnings will be displayed (relating to git and the attempted install of other repositories required by this one). We have found that simply running the `run_me()` command again will work. 