The ev3dev team has a tool that allows cross-compilation and debugging from an Ubuntu system. 

https://github.com/ev3dev/ev3dev/wiki/Using-brickstrap-to-cross-compile-and-debug

    sudo apt-key adv --keyserver pgp.mit.edu --recv-keys 2B210565
    sudo apt-add-repository http://ev3dev.org/debian
    sudo apt-get update
    sudo apt-get install brickstrap
    sudo update-guestfs-appliance
    sudo usermod -a -G kvm lego
    sudo chmod +r /boot/vmlinuz*
    mkdir work
    cd work
    brickstrap -b ev3dev-jessie -d ev3dev-work all   # Wait 20 minutes

At this point, you can run a shell in the arm environment, install packages, and build code for the EV3 brick:

    brickstrap -b ev3dev-jessie -d ev3dev-work shell
   