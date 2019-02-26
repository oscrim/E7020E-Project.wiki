# Table of content

## dependencies

There are a couple f things you need to download before you can compile and run your rust program on the devkit. What follow is an easy guide on how to fix everything up and the modifications you have to do to get things running.

Start with getting yay for easy installation of the dependencies 
`$ pacman yay`

1. [rustup](https://rustup.rs/) can be installed via the software center or by installing curl `$ yay curl` and then `$ curl curl https://sh.rustup.rs -sSf | sh`
2. [openocd](http://openocd.org/) `$ yay openocd` click 1 and then just enter.
3. arm-none-eabi or GDB. This should come preinstalled by default. Type gdb into your terminal to see if it is installed on your system
4. [vscode](https://code.visualstudio.com/) recommended IDE for this project. Can be installed via the software center.

## Hello world

when you've installed the requiered software start by creating a project folder and initiate git. Open terminal in folder and `$ git init`. Clone [this repo](https://gitlab.henriktjader.com/pln/e7020e_2019/) with `git clone https://gitlab.henriktjader.com/pln/e7020e_2019.git`. 