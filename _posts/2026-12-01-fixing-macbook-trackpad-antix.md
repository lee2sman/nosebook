---
layout: post
title: Fix Macbook Trackpad driver error on antiX Linux 
categories: [open source, Linux, programming, permacomputing]
---

This is the third in a series of posts I've written about setting up antiX Linux on various old computers as a particularly permacomputing-friendly operating system, especially because it's lightweight and brings new life to old computers that would struggle to run modern software otherwise.

In my previous post [Some experience with 'minimal' distros (Void, antiX, alpine Linux)](https://leetusman.com/nosebook/antix) I compared antiX to other open source software distributions. In [L5 Cyber Cafe at Processing Community Day NYC 2026](https://leetusman.com/nosebook/l5-cyber-cafe-pcd2026) I wrote about creating a pop-up cyber cafe to run creative coding projects made with the [L5](https://l5lua.org) creative coding library, running on *vintage* machines.

![antiX Linux with an interactive artwork in L5 on a macbook]({{"/images/macbook-antix.jpg" | absolute_url}} "L5 cyber cafe macbook running a L5 project on antiX Linux")  

I've installed antiX Linux on a Dell laptop, Dell/Alienware desktop, 3 older intel Macbooks from 2011 - 2015 and 2 mid-2000s PC laptops. On most of these it worked mostly out of the box but on two of the Macbooks the trackpad didn't register correctly and the mouse was mostly unusuable. Here's the fix:

In this post I explain specific instructions on how to fix the trackpad if you try installing antiX (and maybe MX Linux?, its sister operating system) on an older intel macbook if the trackpad doesn't work correctly.

This has been tested on two MacBook Pro 2013–2015 (e.g. MacBookPro11,1) where the trackpad cursor is stuck, clicks don't work, or the trackpad floods phantom scroll events.

Cause: the basic *usbmouse* driver grabs the trackpad before the proper *bcm5974* driver can.

**If you have no idea how to use the terminal, and just need the simplest solution, just plug in any USB mouse and you should be good to go with that instead.** What follows are instructions on actually fixing the trackpad.

1. Open a terminal. Plug in a USB mouse, or press *Ctrl+Esc* to open the menu with the keyboard.
2. Block usbmouse:
```sh
echo "blacklist usbmouse" | sudo tee /etc/modprobe.d/blacklist-usbmouse.conf
sudo update-initramfs -u
```
3. Turn on tap-to-click at login:
```sh
echo 'xinput set-prop "bcm5974" "libinput Tapping Enabled" 1' >> ~/.desktop-session/startup
```
**IMPORTANT**: Use two *>>*. A single *>* would overwrite the file.
4. Restart:
```sh
sudo reboot
```

*FYI: if you needed to undo this you would run `sudo rm /etc/modprobe.d/blacklist-usbmouse.conf` and `sudo update-initramfs -u`.*
