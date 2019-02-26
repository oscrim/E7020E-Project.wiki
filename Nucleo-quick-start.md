# Table of content

## dependencies

There are a couple f things you need to download before you can compile and run your rust program on the devkit. What follow is an easy guide on how to fix everything up and the modifications you have to do to get things running.

Start with getting yay for easy installation of the dependencies 
`$ pacman yay`

1. [rustup](https://rustup.rs/) can be installed via the software center or by installing curl `$ yay curl` and then `$ curl curl https://sh.rustup.rs -sSf | sh`. When you install rustup you will get cargo as well.
2. [openocd](http://openocd.org/) `$ yay openocd` click 1 and then just enter.
3. arm-none-eabi or GDB. This should come preinstalled by default. Type gdb into your terminal to see if it is installed on your system
4. [vscode](https://code.visualstudio.com/) recommended IDE for this project. Can be installed via the software center.

## Hello world

Plug in your nucleo devkit.

when you've installed the requiered software start by creating a project folder and initiate git. Open terminal in folder and `$ git init`. Clone [this repo](https://gitlab.henriktjader.com/pln/e7020e_2019/) with `git clone https://gitlab.henriktjader.com/pln/e7020e_2019.git`. 

Open the project in vscode and open the cargo.toml file. Under the stm32f4xx-hal dependencies specification it will specify version 0.2.8 but if you like me have version 0.3.0 you have to modify this to say 0.3.0 instead.

Open the terminal and navigate to the project folder to which you've cloned to git project. Enter command `$ rustup target add thumbv7em-none-eabihf`. After this just follow the instructions in the readme file.