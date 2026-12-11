# OSS CAD Suite [repo](https://github.com/YosysHQ/oss-cad-suite-build)


Let’s use the prebuilt download from GitHub. It’s the easiest approach, and you can update it later by downloading a newer bundle.

* Step 1: Download the M2 version
    1. Open the OSS CAD Suite [releases page](https://github.com/YosysHQ/oss-cad-suite-build/releases).
    2. Under the latest release, expand Assets.
    3. Download the file whose name contains darwin-arm64 and ends in .tgz.
    If the latest release doesn’t have that file, check the release immediately below it.
* Step 2: Extract and move the folder
    1. Double-click the downloaded .tgz file in Finder to extract it.
    2. Move the resulting oss-cad-suite folder into your home folder ( I didn't use homefolder, my folder path is different).

    ```bash
    /Users/satish.karki/Desktop/Digital_Design/oss-cad-suite/
    ```


* Step 3: If you downloaded the suite from the official YosysHQ releases page, the project documents an activation step for macOS quarantine issues.
    1. Click Done on the popup. Don’t select Move to Trash.
    2. In your Fish terminal, make sure you’re in the extracted oss-cad-suite folder. Your previous screenshot suggests you already were.
    3. Check that the activation script is there:
```bash
ls activate
```

4. If it lists activate, run:
```bash
./activate
```
5. Then try loading the environment again:
```bash
source ./environment.fish
```
6. Check whether the tools run:
```bash
yosys -V
```
```bash
ghdl --version
```
The activation step changes macOS quarantine handling for the downloaded suite, so use it only if you recognize and trust the source of your download.


Since my project is stored somewhere else, I will have to source the software suite before using the commands in terminal:

```bash
source /Users/satish.karki/Desktop/Digital_Design/oss-cad-suite/environment.fish
```

Executing the OSS CAD Suite like this each time is not ideal for me. So in fish, I am creating a function that will run the above source command.

```bash
function CAD
    source /Users/satish.karki/Desktop/Digital_Design/oss-cad-suite/environment.fish
end
```
```bash
funcsave CAD_Start

# Now instead of typing the source command and the whole path, I can siply run the tool chain using the command `CAD_Start`
```

```bash
# This asks Icarus to compile the circuit and testbench. The -g2012 option enables its SystemVerilog language mode.

iverilog -g2012 -s and_gate_tb -o and_gate_sim and_gate.sv AND_GATE_tb.sv
```
```bash
# Run the simulation
vvp and_gate_sim
```
```bash
# Let's check gtkwave is installed
command -v gtkwave

# Open the waveform
gtkwave and_gate.vcd
```
Surfer is alternative to gtkwave, it should have been installed as well but it didn't. Let's fix that:

```bash
brew install surfer
```
```bash
# Open the wave form
surfer and_gate.vcd
```

# NetCrux

NetCrux uses Yosys, which you already installed with OSS CAD Suite. For VHDL designs, it also uses GHDL. NetCrux itself is a separate download, and its Open Core edition is free. NetCrux
* Step 1: Install NetCrux
    1. Go to the NetCrux [download page](https://netcrux.app/download?utm_source=chatgpt.com).
    2. Under macOS, click Download .dmg.
    3. Open the downloaded .dmg file.
    4. Drag NetCrux into your Applications folder.
    5. Open NetCrux from Applications.
    The developer lists the Mac download as a universal build, so it supports your M2 Mac.
* Step 2: Tell NetCrux where Yosys is

    Because your OSS CAD Suite is in a different folder from the one I originally assumed, let’s get the actual path from Fish.

    In the Terminal window where you see (OSS CAD Suite), run:
    ```bash
    command -v yosys
    ```

    You should get a full path ending in something like:
    ```bash
    /your/path/oss-cad-suite/bin/yosys
    ```

Then, in NetCrux:
1. Open Settings with ⌘,.
2. Go to Engines.
3. Under Yosys binary path, select Custom.
4. Paste the full path you got from command -v yosys.
NetCrux says it checks the executable and shows a detected version or an error. NetCrux Documentation

* Step 3: Open your AND-gate design
    1. In NetCrux, choose File → Open Source Files.
    2. Select your existing and_gate.sv design file.
    3. Open only the design file for this first schematic—not the AND_GATE_tb.sv testbench.
NetCrux should ask Yosys to process the design and then display its schematic. Look for the two inputs a and b, an AND operation, and the output y. NetCrux recognizes .sv as SystemVerilog. docs.netcrux.app

One clarification: the default view is an RTL schematic—a visual representation of the hardware described by the code. NetCrux lets you inspect and navigate it, but it does not turn the diagram into a Digital-style circuit where you toggle inputs. You’ll use your simulator and Surfer to check signal behavior.

For VHDL later, NetCrux also needs to find ghdl through its PATH. We’ll check that separately; setting the custom Yosys path alone doesn’t configure GHDL.


# HDLBoard
