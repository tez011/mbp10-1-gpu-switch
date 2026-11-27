# mbp10-1-gpu-switch

Some utilities for GPU switching on a MacBookPro10,1 running linux.

`gpu-switch` is a script that can be used to enable a particular chip or to check the current status.

`gmux-dgpu-poweroff.service` is to be installed at the system level. When it starts, if the nvidia kernel module is not loaded, instruct the gmux to power off the dedicated GPU. This can be verified with `gpu-switch` and by observing power consumption.

If you are using `nouveau` instead of `nvidia` you can use the switcheroo which is slightly different and easier to work with.
