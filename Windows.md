All things related to Elixir on Windows.

> Note: There's an alternative approach here that will allow you to skip using cygwin/msys, etc. 
> in favor of executing Linux binaries directly - _no VM required at all_ - on your Windows 10 machine.
> Skip to the section on [WSL](#wsl) for more.

## Building

The recommended way to build Elixir on Windows is with tools provided by MinGW and MSYS.  Although MinGW is used for building Elixir, it is not necessary for running Elixir.  In addition to MinGW, you'll need Git and Erlang on your system.

### Installing MinGW

First, if you don't already have the MinGW Installation Manager on your system, download mingw-get-setup.exe [here](http://sourceforge.net/projects/mingw/files/) and run it.  This will provide a package manager interface from which you can install the necessary MinGW/MSYS components.  In the interface, mark the following packages for installation:

* msys-bash (bin)
* msys-grep (bin)
* msys-make (bin)

Then, in the Installation menu, select Apply Changes.

Finally, you'll need to add the directory containing these packages to your system's Path environment variable.  By default the path is `C:\MinGW\msys\1.0\bin`.  To do this:

1. Press `Win` + `R` to open the Run dialog
2. Type "SystemPropertiesAdvanced.exe" and press `Enter`.
3. Click "Environment Variables..."
4. Under "System variables", select "Path" and then click "Edit..."
5. Append the directory to the variable value, using a semicolon to separate the directory form the other entries.
6. Click "OK" in each of the open windows.

### Installing Git

If you don't already have Git installed, you can download it [here](http://git-scm.com/) and install it.  A directory containing `git.exe` needs to be in your Path environment variable (see above for how to add it).  By default, the installation puts `git.exe` in `C:\Program Files (x86)\Git\cmd`.

### Installing Erlang

If you don't already have Erlang installed, you can download it [here](http://www.erlang.org/download.html) and install it.  A directory containing `erl.exe` needs to be in your Path environment variable (see above for how to add it).  By default, the installation puts `erl.exe` in `C:\Program Files\erlX.Y\bin` or `C:\Program Files (x86)\erlX.Y\bin`.

### Compiling Elixir

Once you have the necessary tools, open up a Command Prompt in your favorite directory and follow these steps to compile Elixir:

1. Clone the Elixir repo to your system using `git clone https://github.com/elixir-lang/elixir.git`
2. Change into the repo directory using `cd elixir`
3. Run `make`.

It's that simple!

## Gotchas

Here are some snags you might run into while working with Elixir on Windows.

* Symlinks creation requires Administrator privileges by default; `File.ln_s/2` will return `{:error, :eperm}` if the associated `erl.exe` or `werl.exe` process is not running as an Administrator. You can allow creation of symlinks by normal users by following the steps on https://superuser.com/a/125981
* Paths with backslashes aren't supported because the backslash is used for escape characters.  For example, `C:\Users\Chris` doesn't work, but `C:/Users/Chris` or `C:\\Users\\Chris` do.
* There is problem with variable `MAKE` in `Makefile` - it causes this error during compilation:
  ```
  PS C:\projects\elixir> make clean test
  #cd lib/elixir && "/c/projects/elixir/rebar" clean
  #==> elixir (clean)
  #rm -rf ebin
  #rm -rf lib/*/ebin
  #/bin/sh: /c/projects/elixir/C:/MinGW/msys/1.0/bin/make.exe: No such file or directory
  #make.exe": *** [clean] Error 127
  ```
  The easiest workaround is to add line `MAKE = make` to the beginning of `Makefile`

## WSL

...stands for **[Windows Subsystem for Linux](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux)** 
and is an implementation of Linux kernel syscalls directly in the Windows 10 kernel itself. This means **fully compiled,
native 64-bit Linux binaries will run _directly_ on Windows _without any VM!_**
 
As of this writing it's still considered "beta" by Microsoft, but don't let that scare you off: the vast majority of
competent users have reported [great success](http://i.imgur.com/XJyemeI.jpg) in using this feature. Early releases
had not yet solved problems like binding to, say, `localhost:8080` from a process launched under WSL/bash and being
available from the browser running on the regular _Windows_ side of things, but that seems to have been worked out
for a while now. _Some users have even been able to run X11 applications natively on Windows 10!_ (And some of them
have been doing it _since WSL's very first early releases!_)

Quick walk-through:

1. Make sure you're logged in as a local user with full admin privileges.
1. Hit start, find the "Settings" app (not Control Panel, literally it's a Universal Windows Platform (UWP) app called
"Settings"; yeah, I agree it's somewhat ambiguous but meh, carry on...)
1. Click the big "Update and Security" grid square
1. Now on the left side toward the bottom of this text list you should see an entry entitled **"For Developers"**. Hit it.
1. Click the **"Developer Mode"** radio button. Close the window (there's no "Apply/OK" button in _this_ app)
1. Back to the desktop -> click Start and find **"Control Panel"** then open it.
1. Control Panel -> Add/Remove Programs -> Left side panel, look for "Windows Features" and click it
1. Scroll through the list and find "Windows Subsystem for Linux" and check it, hit OK
1. Let it install and reboot. You know how Windows just _looooves_ to be rebooted :)
1. After it's back up, log in to that same **admin-enabled** account again
1. Hit the `WIN+X` key combo (yes, X, that's not a typo) and find the option to 
**run Windows PowerShell as an Administrator**
1. Click the "yeah yeah nobody cares" button (User Access Control prompt) and then when your Powershell prompt is up, run this:
```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```

Let it finish its thing, then run this (also **as an admin user in PowerShell** - same shell session should be fine)
```
bash
```

Now you'll be prompted to agree to some crazy legal terms so just accept it blindly like everybody does and it'll
perform the full installation of WSL. When that's done you'll be asked to create a user and a password. _These are totally
SEPARATE from your _normal_ Windows user account/password._ As long as your dev box is secure (say, a full desktop in your
home which just happens to be an underground bunker or something), you can just make this "dev/dev" if you want.

But don't forget that password. **You'll need it to install packages** because you'll still have to `sudo apt ...` to
administer the Linux side of things.

Practically speaking, this is just like developing on your old 2013 Macbook Pro laptop that Apple didn't bother updating
for three years making you wonder if they realize non-mobile users still exist. Except...you know...actually worth your
money since you can upgrade your hardware any time you please without voiding a warranty on a $3500 (USD) laptop that
can't even get 30fps playing _pong_. But I digress...

Yeah so you done that? Great. Now if it says reboot, then reboot. However don't be surprised if you don't have to.

When that's done, just launch a **regular** terminal process (`WIN+R`, then type `cmd` and hit enter, _or_ `WIN+X` and
click the non-admin PowerShell option), then type `bash` and hit enter. In fact, you might...haha, "bash" that enter key,
if you know what I mean. 🙄 😆 

**Congratulations, you're now running Linux NATIVELY on the Windows 10 kernel!**

> For kicks, try installing [neofetch](https://github.com/dylanaraps/neofetch)!
>
> ```
> $ sudo add-apt-repository ppa:dawidd0811/neofetch && sudo apt update && sudo apt install neofetch -y
> $ neofetch
> ```
>
> You should see output similar to what the author of [neofetch](https://github.com/dylanaraps/neofetch) shows on
> the project's GitHub readme.
>
> ![](https://camo.githubusercontent.com/d560d7acb6ccc7b77ef1ab9e5ac9c804e93e7b64/68747470733a2f2f752e74656b6e696b2e696f2f4b6c4273442e706e67)
>

**Links + Info**

+ [WSL Release Notes](https://msdn.microsoft.com/en-us/commandline/wsl/release_notes)
+ [HyperTerm](https://hyper.is/) is a cross-platform desktop terminal emulator (electron-shell, Win/Mac/Linux)
+ [Microsoft/BashOnWindows](https://github.com/Microsoft/BashOnWindows) is the official bug-tracking repo for the project
+ [WSL Project Blog](https://blogs.msdn.microsoft.com/wsl/) has some headlines but not as many as...
+ ...the [Windows Command Line Blog](https://blogs.msdn.microsoft.com/commandline/), which also has pertinent info on WSL
+ [Official Documentation for WSL](https://msdn.microsoft.com/en-us/commandline/wsl/about) can be found on MSDN.
