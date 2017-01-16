After applying Willy Tarreau's DTS patches, you can enable a **boost mode** (aka. turbo-mode) like this:

    echo 1 > /sys/devices/system/cpu/cpufreq/boost

Here's a snippet that you can add to your **rc.local** to get performances on RK3288 MiQi systems :

    echo powersave > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
    echo 1 > /sys/devices/system/cpu/cpufreq/boost
    echo 1800000 > /sys/devices/system/cpu/cpufreq/policy0/scaling_max_freq
    echo ondemand > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor

    # disable fan and blink led on load
    echo none > /sys/class/leds/miqi:green:fan/trigger
    echo heartbeat > /sys/class/leds/miqi:green:user/trigger

Note that **without a real 5.0V 2.0+A power supply, you won't be able to get the best performances out of this board**.