# Getting started with the TCM

To begin with your TCM, you will need to upload the latest firmware and run the configuration app.

For now, everything has to be manually compiled (For beta tester program). Eventually, daily firmware builds and config app executables will be available.

NOTE: If you purchased a self assembly, you will need to upload the firmware manually via [method 1](#method-1---compiling-and-uploading-via-platformio) once, and then after you can use the easier upload method via the configuration app.

## Building the configuration app

The configuration app is designed to run on both Linux and Windows operating systems. **Mac OSX will be supported in future releases**.

1. [Install rust](https://www.rust-lang.org/tools/install). Note that Windows users will also need to install visual studio SDK in order to compile the application.

2. Linux users - Install the following dependencies
`
libgtk-3-dev libxcb-shape0-dev libxcb-fixes0-dev
`. Note that these are the Ubunutu / Debian package names, on other OS's such as Fedora/Arch you will need to find the correct package names.
3. Windows users - Install the 32bit msvc target. This can be done by entering the following into a powershell/cmd window once you have Rust installed:
```
> rustup install stable-i686-pc-windows-msvc
```

4. From the Ultiamte-Nag52 repository `config_app` folder, run the following command:
```
LINUX: cargo run
WINDOWS: cargo run --target=i686-pc-windows-msvc
```
If all goes well, you should now have the configuration application running.


## Firmware updating and uploading

### Method 1 - Compiling and uploading via platformio

1. Install [visual studio code](https://code.visualstudio.com/)

2. Install the PlatformIO IDE extension within vscode

    ![PIO extension](images/pio.png)

3. Once Platformio has configured itself, open the [ultimate-nag52-fw](http://github.com/rnd-ash/ultimate-nag52-fw) repository folder within visual studio code.

4. Plug in your TCM module to your PC

5. In platformIO.ini, modify the following line to match the COM port of the TCM in your PC. For windows, this is usually called `COMx`, and on Linux it is typically `/dev/ttyUSBx`.
  
  ```ini
  upload_port = <YOUR COM PORT>
  ```

6. In visual studio code, press CTRL+ALT+U, and PlatformIO will now compile and upload the firmware to the TCM. This will take a few minutes!

### Method 2 - Uploading the firmware (Via the config app)

Flashing via the configuration application is preferred for novice users as it is more intuitive, and will also mean that the TCM is unbrickable! If flashing fails, the TCM will auto roll back to the previous firmware it was running on reboot.

1. Within the configuration app, select the Firmware update page:

  ![Main menu](images/menu.png)

2. As prompted in the page, select the `firmware.bin` file. ~~~This will be provided via github releases for both EGS52 or EGS53 versions of the TCM~~~.

3. **Ensure that your vehicle is off, or just in ignition position. If the engine is running, the TCM will reject flashing**

4. **Also note that your car will NOT be able to start when the flashing process is taking place. The TCM will purposely tell the engine it is NOT allowed to start until the flash process is completed**

5. Sit back and wait for the flash process to run its course:

  ![Main menu](images/flash.png)

6. After a minute or so, the configuration app will verify the TCM flashed the firmware, and that the firmware is not corrupt. If all goes well, you will see this in the configuration app, and the TCM will auto-reboot to the newly installed firmware!

   ![Main menu](images/flash_done.png)