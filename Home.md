# Welcome to the Pyspy wiki!

I am more than happy that you are actually looking through this page! I hope this set of code and its Wiki could help you in your research in galactic spirals or even more!

### What is Pyspy?
Pyspy is a set of Python code written for processing ascii data files obtained from [PHAMTON](https://phantomsph.bitbucket.io) through [SPLASH](http://users.monash.edu.au/~dprice/splash/). 

### What do Pyspy have and what can it do?
At this point, Pyspy contains the following Modules and things it can do...
* **[main](wiki/main)** the Controller of the code. Give commands and it returns what you want.
* **[phycon](wiki/main)** all the physical quantities involved in this code suite are in this file. One place changed, everywhere changed.
* **[roCurve](wiki/roCurve)**  read particle positions and velocities in the obtained ascii file and plot the rotation curve. Plot theoretical rotation curve of each galactic component.
* **[potentials](wiki/potentials)** contains spherical dark matter halo, Cox&GOmez density wave, bar and tidal component potentials. Be able to plot the potential contour plot and the its force plot.
* **[growth](wiki/growth)** all the switch-on functions used by galactic potentials. 
* **[grid](wiki/grid)** to grid the disc ascii file and return txt files of particle number and gas density in each grid. Can also plot heatmap of the disc surface density and radial surface density at any angle.  
* **[spiralFit](wiki/spiralFit)** perform fourier decomposition to find the dominated mode of spirals and also do the logarithmic fit so as to grab the pitch angle. 
* **[iniDensity](wiki/iniDensity)** setup the exponential surface particle distribution for disc at time initial time.

### What is Pyspy's future?
I will be working on this suite of code and make it more **user-friendly** until I am satisfied with it. So no worries if you have any doubt or question related to the code. 

In a near future, pattern speed, spiral strength and more **feature analysis of the galactic spirals** will be implemented as well as **velocity analysis.** 

But this suite of code could be slow when it deals with a particle number of more than 10^6, codes **will be rewritten in C++** partially when I'm ready.
