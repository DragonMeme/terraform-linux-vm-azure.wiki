Preparation: You will have to have terraform setup as an environment variable before following this step.
Otherwise the easy way is to move the `terraform.exe` file to the same directory as your project.

Note: If doing the easy way, your command prefix will be `./terraform` instead of `terraform`.

1.) Enter command `terraform init` in your terminal.

OPTIONAL: `terraform plan` to double check setup.

2.) Then enter command `terraform apply` if doing the easy way). You will have to wait for around 3 minutes for the process to be done. When done there should be an output of the command. The output should be of the form `ssh adminUser@20.192.192.192`.

OPTIONAL: Use `terraform output Password` if you have forgotten the password or want it printed on console.

3.) Copy and paste the command to the terminal. 

4.) Follow terminal instructions and enter your password. Default password is `Password!234`

5.) Congratulations, you have access to your linux virtual machine. To return to terminal from SSH press `Ctrl` + `D` or type in command `logout`.

6.) You now only have access to the linux terminal for now, to have a desktop, you will have to install remote desktop software support.

7.) Type the following commands on to the linux terminal in order to be able to have a linux desktop: 

  a.) Type in the following commands:
  ```bash
  # Copy and paste each command line by line
  sudo apt-get update
  sudo apt-get upgrade

  # Installs support for RDP so that desktop can be used.
  sudo apt-get -y install xrdp
  ```

  b.) You have a choice of a few desktop setups. Do this if you want lubuntu setup, otherwise skip this step. Type in the following commands:
  ```bash
  # Obtain the necessary packages for lubuntu
  sudo apt-get install lubuntu-desktop

  # Tell xrdp to use lubuntu session
  sudo echo "lxsession -s Lubuntu -e LXDE" > ~/.xsession
  ```
  c.) Do this if you want xubuntu setup, otherwise skip this step. Type in the following commands:
  ```bash
  # Obtain the necessary packages for xubuntu
  sudo apt-get install xfce4 -y 

  # Allow command usage as root
  sudo su

  # Tell xrdp to use xubuntu package
  echo xfce4-session >/root/.xsession 

  # Allow other users to use the virtual machine instead of only console.
  sed -i '/\/etc\/X11\/Xsession/i xfce4-session' /etc/xrdp/startwm.sh
  ```

  d.) Restart xrdp by typing in the command line `sudo /etc/init.d/xrdp restart`

8.) Run `Remote Desktop Connections` and type the IP address (from the output command, should be of the form `20.214.2.214` after the `@` on the ssh command.) and then press connect.

OPTIONAL: Input username and password on the remote desktop connection so you do not need to login everytime a connection is launched.

9.) Now you have a desktop interface to operate with.