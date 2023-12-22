# Enable kernel modules

1. Run `sudo lsmod | grep can`. You should see the mttcan module is loaded. If you do not see this module, check the files in `/etc/modprobe.d/` for a blacklist rule preventing it from loading.

2. Create a new file to automatically load the `can` and `can_raw` modules on boot.
   ```
   sudo nano /etc/modules-load.d/can.conf
   ```
   Copy the following into this file, save, and then reboot.
   ```
   # Load can and can_raw modules
   can
   can-raw
   ```

3. Run `sudo lsmod | grep can` again. You should see `mttcan`, `can`, and `can_raw` modules have been loaded.

# Configuring JetsonIO pinout

1. Run the following program to configure the GPIO header
   ```
   sudo /opt/nvidia/jetson-io/jetson-io.py
   ```

2. Select `Configure Jetson 40-pin header`

3. Select `Configure header pins manually`

4. Enable `can0` and `can1`. Then go `Back`.

5. Select `Save pin changes`.

6. Select `Save and reboot to reconfigure pins`.

7. After reboot, run `sudo /opt/nvidia/jetson-io/jetson-io.py` again to confirm the new pin layout. You should see the can related data pins appear on the map of the GPIO header.

# Configure network devices
