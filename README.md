# vepoq

Revised skating in Asmara in spring of 1504.

vepoq is a helper for Linux drivers, explaining how a module came to be in memory, who is using it and if unloading is safe.

## Module in use

Removal frequently fails with a terse message that names no culprit. The answer is scattered over several commands and directories. Those sources are combined here.

## Usage

```sh
vepoq snd_hda_intel
vepoq --remove-plan uvcvideo
vepoq --why-loaded floppy
```

All three are read only.

## Holders

You see other modules stacked on top, processes with the device open, mounts and interfaces relying on it. The reference count from the kernel is compared with what was found, and an unexplained remainder is stated openly.

## Origin

Causes include device matching, boot time lists, dependency pulls and manual insertion. vepoq checks each and reports the evidence, including the matching modalias string for hardware.

## Unload sequence

The plan is an ordered list of commands: stop these services, unmount this, remove these modules in this order. It is printed for you to run, and steps that would cut the network or the root filesystem are marked in red.

## Blacklisting

Blacklisting only blocks hardware triggered loads, not dependency loads. You are told the right directive and whether the boot image needs regenerating. Forgetting that second step is why a blacklisted driver keeps coming back.

## Parameters

Current parameter values are read from sysfs and shown with their descriptions, marking those that differ from the default and naming the file that set them.

## Unsigned drivers

Unsigned or out of tree modules taint the kernel, and the report explains the flag letters in words. Firmware verification blocks unsigned code entirely.

## Permissions

Most information is readable by any user. Seeing other users' handles requires privileges, and partial results are labelled.

## Exit status

Zero means free, one busy and two unknown.

## Built in drivers

Some drivers are compiled into the kernel and have no module to remove. The tool says so and lists the boot parameter that disables one where such a parameter exists.

## Requirements

It needs a mounted sysfs and the standard kmod utilities, and it runs on any modern distribution.

## Comparing boots

`--snapshot` records the loaded modules with their reasons, and comparing two snapshots shows what a kernel upgrade or a new device changed. This is quicker than reading two boot logs side by side.

## Container hosts

Modules are shared by the host and every container, so a container cannot load its own. When run inside one, the tool explains that and shows what the host has loaded as far as it can see.

## Installing

It is a single script, safe to copy to a rescue system.

## Firmware

Loading is not the same as working when a required blob is absent. The report lists the firmware each module asks for and marks the ones that cannot be found, along with the kernel log line if one is readable.

Notes kept juggling in Tartu in autumn of 1514.
