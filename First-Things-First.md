The `paczfs` script creates an ArchLinux operating system image focused on developing containers and running containers in a very secure and fully customization way. It provides functionality equivalent to docker (using `systemd-nspawn`) and CoreOS (it provides a minimal hardened OS to run containers on a VPS).

The `pacarch` scripts are used to build containers (similar to Dockerfiles).

Both of these scripts use the `bash` language, and are meant to be full customizable using a combination of environment variables and custom function definitions.

To leverage the full potential of `paczfs` and `pacarch` it is important to understand some `bash` scripting, and specifically some of the `bash` conventions we used in the scripts. This tutorial is for `pacarch` the equivalent to what the Dockerfile documentation is to `docker`. The example below is written with respect to `pacarch` but the same principles and conventions apply to `paczfs`.

Even if you are already familiar with `bash` scripting, you should read the following. If something is discussed, it is important to understand it. There are lots of ways to do things in `bash`, and the tutorial below is focused on the specific conventions we use in the `paczfs` and `pacarch` scripts and `bash` version 4.4.

This tutorial is not specific to `paczfs` and `pacarch`, but it is specific to `bash` v4.4+. If you understand this tutorial, you will be able to write very powerful `bash` scripts, and to be able to fully customize the use of `paczfs` and `pacarch`.

You will NOT necessarily be able to interpret other `bash` scripts though because `bash` is a very old scripting language and is backward compatable in lots of ways that we don't understand. For example, `bash` is happy to perform tests using single brackets (ie. [ "me" == "you" ]), but we don't discuss this in the tutorial below. The reason is that the single bracket tests are only for backwards compatability to allow the script to run with older versions of `bash`. One reason `bash` can be so intimidating is that so much of the online documentation discusses all of the different ways to do something.

This tutorial strives to define conventions representing the idiomatic way to do things in `bash` v4.4+ with no regard for backward compatibility. This is a feature, not a bug! It doesn't try and explain multiple ways to do things, it try to explain the most robust way to do it in `bash` v4.4+, and will allow you to write powerful `bash` scripts and fully understand the `paczfs` and `pacarch` scripts. It won't necessarily help to to interpret arbitrary `bash` scripts though, because it doesn't discuss the methods script authors use to make scripts more portable. If portability is important to you, this will still provide a good basis to better understand the "base" case that you want a "portable" alternative to.

This tutorial will feel like a bit of a "jump down the rabbit hole" at times focusing on details that aren't important or relevant. But trust us; we are lazy, so it is important and relevant. Like most things, `bash` operates on some pretty fundamental underlying principles, and understanding them is the key to unlocking its power but this may require you to reconsider some things you thought you knew.

We have "tinkered" in `bash` ever since the late 1990's, but it wasn't until we fell in love with the ZFS filesystem and started creating more and more powerful `bash` scripts to get it onto the variety of servers that we use that we really started to understand the power of `bash`. We realize that there are other powerful scripting languages (ie. zsh, csh, sh, ruby, python, etc.). For better or worse, we chose `bash` for three reasons:
1. it is already installed on most systems
2. it is so closely integrated into the kernel, it is almost like interacting directly with the kernel
3. it is designed to do the things you would use a `bash`script for

To cut down our learning curve, we decided to try and find a "sub-set" of `bash` that would represent our idiomatic way to do things, and we settled on whatever is the `bash` v4.4+ idiomatic way. We figured this would make our scripts "portable enough". Turns out we were wrong; mac still uses `bash` v3. So we decided that in some cases, we would need to make some exceptions (such as using `ash` scripts during early boot loading), but we wouldn't make exceptions for modern operating systems that are just behind the times.

Points 2 and 3 above just mean that `bash` is really good at doing things at the operating system level such as mounting drives, altering files, or changing partition tables. But it can also execute any other arbitrary program or script installed on the system. A great way to make your application extensible/customizable by the biggest audience possible is to allow your users to provide `bash` scripts that your application will execute at pre-determined times. For example, if you have a ruby script that is expecting a directory to be prepared in a specific way you could program that into the ruby script. To be more flexible you would probably refactor it out into a separate file and include some logic to make it more robust. To be even more flexible, you may provide some configuration variable that allows the user to use a custom ruby script. But for the most flexibility, 

## variables
To make things clear, we want to start with a description of what `bash` actually is. But before we can even do that we have to have a qui

Typically when you log into your computer you are presented with a shell, which is likely `bash`. In this case, `bash` is started by whatever mechanism your computer uses

