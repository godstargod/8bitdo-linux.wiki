Welcome to the 8bitdo-linux wiki!

a little helper for Ubuntu Pi5 google unchromium users

By default, Linux locks down direct access to raw input hardware (/dev/hidraw*) for security reasons. Because the 8bitdokeymap web app uses the WebHID API, Chromium needs permission to read and write to the keyboard or its USB receiver.
There are two steps to fix this on your Ubuntu Raspberry Pi 5.

Step 1: Create a udev permission rule

You need to tell the Linux kernel to let users access raw HID devices.
1. Open your terminal on the Pi 5.
2. Create and open a new rules file by running:

sudo nano /etc/udev/rules.d/99-hidraw-permissions.rules

3. Paste the following line into the file

KERNEL=="hidraw*", SUBSYSTEM=="hidraw", MODE="0666", TAG+="uaccess", TAG+="udev-acl"

4. Save and exit (Press Ctrl+O, hit Enter, then press Ctrl+X).
5. Reload the rules to apply the change immediately:

sudo udevadm control --reload-rules && sudo udevadm trigger

6. Unplug your USB receiver (or keyboard) and plug it back in.

Step 2: Fix the Chromium Snap restriction (Crucial for Ubuntu)

If you are using the default Chromium installed on Ubuntu, it runs inside a restricted Snap container. Even with the rule above, the Snap container blockades raw hardware access.
To give the Chromium Snap permission to use your hardware, run this command in your terminal:

snap connect chromium:raw-usb

(If you are using regular Google Chrome or an un-snapped Chromium, you can skip this step).
Once you have applied the udev rule, re-plugged the device, and allowed Snap access, restart Chromium. The "Failed to open the device" error should disappear when you click connect.


cheers to the main developper of this project , programming every keys is a step up close to a prehkeytech keyboard (pos) type of programming.
quick assigning jumbo abxy button is then really easy from the keyboard to the new keyboard customisation , but i still really miss that its not included in this project yet (edit jumbo button in app).

-meanwhile its a pretty pro solid work to start with , with way more function than the original,  while i try to either add it or myself , i hope this suggesttion reach its original author. cheers bud awesome program that the world needed.

