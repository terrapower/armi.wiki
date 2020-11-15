# Strongly Suggested Preparation for ARMI Workshop 

We're excited for you to join us for the first-ever Virtual ARMI Workshop on Sunday, November 15 from 2pm-5pm ET at the [ANS National Meeting](https://www.ans.org/meetings/wm2020/). We are thrilled to have had a strong response and are expecting over 100 participants in the workshop. As such, it will be important for you to do a little bit of pre-work to make sure your computer is all ready to run ARMI and the visualization tools in advance. 

## Wait what is ARMI? 

You can read some introductory material about what ARMI is and who it's intended for at the [ARMI Manual](https://terrapower.github.io/armi/index.html)

## Verifying that you have Python 3.6 or later installed (we recommend 3.8)

ARMI can work on any computer with Python 3.6 to 3.8. You can check by opening a command line (in Windows, press Start, type "Command", and click the **Command Prompt** app) and running `python -VV` to print out the version (if it doesn't work, try `python3 -VV` instead):

```
C:\users\yourname> python -VV 
Python 3.8.5 (tags/v3.8.5:580fbb0, Jul 20 2020, 15:57:54) [MSC v.1924 64 bit (AMD64)]
```
If you do not have a Python interpreter installed or have a version less than 3.6, we recommend installing Python 3.8. Note that Python 3.9 was recently released, but various 3rd party libraries have not yet caught up with it. 

* On Windows, get and install Python 3.8.6 from the [downloads page](https://www.python.org/downloads/release/python-386/) (specifically, the [Windows x86-64 executable installer](https://www.python.org/ftp/python/3.8.6/python-3.8.6-amd64.exe)).
  **Important on Windows:** Ensure you get the 64-bit version because it will make the dependencies easier to install (specifically h5py). The Windows app store version of Python3 seems to be 32-bit, which will slightly complicate ARMI installation (see Troubleshooting below).

* On Debian-based Linux, you can run `sudo apt install python3`
* On MacOS, we recommend you follow [these instructions](https://docs.python-guide.org/starting/install3/osx/) to get the homebrew package manager and then use it to get python 3 with a command along the lines of `brew install python@3.8` 

The deliverable from this step is that you should know the proper Python 3 command on your machine. It will be along the lines of one of the following, and you will need to use it below in creating your virtual environment. 

* `python`
* `python3` 
* `C:\Users\ntouran\AppData\Local\Programs\Python\Python38\python.exe`
* `C:\Program Files\Python38\python.exe`
* something else?

Make sure you know which Python on your machine is a Python 3.6 -- 3.8 version, preferably 64-bit.

## Make a ARMI-specific Python 3 Virtual Environment

Once you have the proper version of Python installed, you'll want to make a ARMI-specific Virtual Environment. You may want to peruse the [Python Virtual Environment documentation](https://docs.python.org/3/tutorial/venv.html) if you haven't encountered them before. Here are the steps:

* **Choose** a folder where you want to make your virtual environment. On Windows, maybe something like `C:\users\yourusername\venvs\armi-venv` is a good choice (replace `yourusername` with your actual user name 😉).

* **Create** the virtual environment there by running a command like: `C:\> python -m venv C:\users\yourusername\venvs\armi-venv` 
  
  **Tip:** use the right version of Python on your machine as determined above. For a full path, try something like `C:\> C:\Users\yourusername\AppData\Local\Programs\Python\Python38\python.exe -m venv C:\users\yourusername\venvs\armi-venv`

* **Activate** the virtual environment by running the activate script: `C:\> C:\users\yourusername\venvs\armi-venv\Scripts\activate`
  
  **Note:** On Mac or Linux, the activation command will look more like:  `$ source /path/to/armi-venv/bin/activate`

At this point, your command prompt should have a `(armi-venv)` prefix. When the virtual environment is active, the `python` command will always work and will always point to the right version (determined above). You can double check your version:

```
(armi-venv) C:\Users\ntouran>python -V
Python 3.8.6
```

**Tip:** The official ARMI installation instructions are also available online here: https://terrapower.github.io/armi/installation.html

With that, you should be all set. We will install ARMI itself in the workshop.

## Installing ParaView for viewing output

It's fun to view the results of an ARMI run with a 3-D visualization tool like ParaView or VisIT. The workshop will include visualization of ARMI results with Paraview, so it is recommended that you install it prior to the workshop (the latest 5.9.0 version seems to fix a bug with opacity in our cases, so considering upgrading if you have an older version). Note that we will focus on Paraview in the workshop, but if you know and prefer VisIT, that will work as well.

* Paraview: https://www.paraview.org/download (also available in Ubuntu package manager)

## Additional tips

* If possible, we do recommend that you have two screens available so you can see our computer while also typing on yours.
* We have a "live" copy of these instructions on [a wiki page here](https://github.com/terrapower/armi/wiki/Pre-work-for-Nov-15th-Virtual-Workshop-at-the-Winter-ANS-Conference) that we will update with corrections or more tips as the workshop approaches. Check it for updates if you run into trouble, as we may have updated the instructions.
* If you run into trouble with these steps, feel free to email armi-devs@terrapower.com in advance and we'll try to help. 

Thank you for your interest. We hope the virtual workshop will be a fun and worthwhile event. 

## Troubleshooting in prep work

### SyntaxError making venv

If, during creation of your virtual environment, you get an error like `SyntaxError: unexpected character after line continuation character`, then you are running this command from within a Python interpreter (with a `>>>` prompt). You should exit out with `exit()` and run this command from the main system terminal (with a `C:\>` or `$` prompt). 

## Troubleshooting during workshop

### h5py build issues on Windows 32-bit 

If you get a build failure for h5py dependency and you're using a 32-bit Python 3 build rather than 64-bit, you can download [a pre-built binary from here](https://www.lfd.uci.edu/~gohlke/pythonlibs/#h5py) and install it from within your virtual environment with a command like:

```
pip install h5py‑2.10.0‑cp38‑cp38‑win32.whl
```
### Backup install option: Jupyter Hub

If none of the installation steps are working after a certain amount of time, you will be able to fall back onto our small unofficial demo installation of ARMI on a Jupyter notebook, which will be accessible at https://armi.2ran.net during the workshop (we will turn it off after the workshop though). This system may not scale to too many users without being slow. We will give you a login name and password in a breakout session. With this option you will not be able to use the GUI grid editor, but you probably will be able to still use Paraview to do the 3D visualization as long as you were able to download and install Paraview

**Jupyter Cheatsheet**

* Click `New ->` and then `Python 3`
* Click and type or paste Python commands into input field
* Press `SHIFT + Enter` to execute.

### Installing wxpython

Wxpython is an optional dependency that we will try out briefly for the ARMI grid GUI editor (a minor but fun feature). It often installs easily with `pip install wxpython` in your virtual environment, but has trouble sometimes on Linux. 

In Linux, you can often install it at the OS level with a command along the lines of: `sudo apt-get install python3-wxgtk4.0 python3-wxgtk-webview4.0 python3-wxgtk-media4.0` (will be different for different distributions). 

If you're running in WSL (Linux on Windows), then this may be even more challenging. 

### Just give me the output files
If you want to just download some pre-built output files, we made some and put them in [this repository](https://github.com/terrapower/workshop-outputs). You should be able to download them from their and, for example, load them in Paraview for 3D viewing. 

# Links you'll want to have handy during the workshop

* [ARMI Manual](https://terrapower.github.io/armi/)

  * [Installation](https://terrapower.github.io/armi/installation.html)
  * [Gallery](https://terrapower.github.io/armi/gallery/index.html)
  * [Data model tutorial](https://terrapower.github.io/armi/tutorials/data_model.html)

# Links you may find useful after the tutorial

(coming soon)