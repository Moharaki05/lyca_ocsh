# OCSH by lyca

A simple POSIX compliant shell competitor to bash and zsh using C

# Demo

![Preview](assets/demo_asset.png)

![Download the demo video](https://github.com/Moharaki05/lyca_ocsh/raw/refs/heads/main/assets/demo_video.mp4)

# Directory Structure:

```
code
├── bin
├── include
└── src

4 directories
```

# Dependencies:

- Building the shell may need the installation of the GNU C compiler itself ``gcc`` or a LLVM C compiler like ``clang``, you may also need GNU Make ``make``, if you're willing to use it in "Building" section , which is really recommended cause it maintain groups of programs instructions, we will also use ``git`` for version control :

  - `gcc` or `clang`
  - `make`
  - `git`

## Installation of Dependencies:

- In a UNIX-like system like Linux, the installation varies depending on the linux distribution:
    
    - Debian/Ubuntu/Mint:
    
    ```bash
    sudo apt update -y
    sudo apt install build-essential git -y
    ```
    - Fedora/CentOS/RHEL/Rocky:
    
    ```bash
    sudo dnf check-update
    sudo dnf group install c-development -y
    sudo dnf install git -y
    ```
    - Arch Linux:
    
    ```bash
    sudo pacman -Syu
    sudo pacman -S --needed base-devel git 
    ```  
    
    - MacOS:

    ```bash
    brew install gcc make
    ```

# Building Process:

- To build the ``ocsh``, we have 2 approaches, whether to compile it manually using the GNU C compiler or by giving the whole job to GNU Make for (compiling,assembling,linking,and even installing):
 
    - First , we have to clone the repository from our github repository, assuming we are cloning it in the home directory :
   
    ```bash
    git clone https://github.com/Moharaki05/lyca_ocsh
    cd ~/lyca_ocsh/code
    ```
    - Method 1: Compiling with GNU C compiler:

     ```bash
     cc -O1 -Wall -Wextra -Werror -Wshadow -Iinclude src/*.c -o ocsh
     ```
    - Method 2: Using GNU Make (Really Recommended):
    
    ```bash
    make # Tip: use make run (if you prefer to build it and run it immediately) 
    ```
    or if you prefer using LLVM C compilers:
    
    ```bash
    make CC=clang # if you prefer using a LLVM compiler 
    ```

    * **Tip** : if you have low-end device, it's recommended to compile with all threads and this is achieved with:
    
    ```bash
    make -j$(nproc) # the same approach can be applied if you want to build and install ocsh with make default
    ```

# Installation:

- To install ``ocsh`` in your Linux machine with GNU Make:
    
    ```bash
    make install # before running it , verify if you're in ~/lyca_ocsh/code where the Makefile is stored

* Tip: you can also use `make default` which combines `all dep install`

- After adding it you have to add `~/bin` to `$PATH` on your shell config file (zsh or bash):
    
    ```bash
    echo 'export PATH="$HOME/bin:$PATH"' >> .bashrc # or .zshrc if you're using zsh
    source ~/.bashrc # if using zsh then use source ~/.zshrc
    ```
- Alternatively, you can use `make default PREFIX_BIN=/usr/bin/` as an example to install it in `/usr/bin'

- For more, run `make help` !

# Uninstalling:

- Simply run:

    ```bash
    rm -f ~/bin/ocsh
    ```
- Or you can use what we newly added to the Makefile:
    
    ```bash
    make uninstall
    source ~/.bashrc # or .zshrc
    ```

# Running Scripts with OCSH:

- To run `ocsh` , you may need to specify the full path of the ELF binary built by make with `./bin/ocsh` and an `.ocsh` shell script  as the first positional argument, assuming we are in `~/lyca_ocsh/code`:

    - Steps (Running with the full path):
        
        ```bash
        cd ~/lyca_ocsh/code && make
        ```
        
        ```bash
        ./bin/ocsh file.ocsh
        ```
     - Steps (After Following the installation section):
        
        ```bash
        ocsh file.ocsh
        ```

     - Comments :
        * Comments in `ocsh` are similar to GNU `bash` to "# example.com"

     
     - Variable Assignment:

        * similarly to GNU `bash`, `ocsh` variables are assigned with following way : `foo="hello world"`
    

     - Variable Expansions:

        * Done the same way as GNU `bash` with : `$foo`

     - Conditions :

        - Conditions are different in `ocsh`, they don't follow the GNU `bash` way but it has `-gt`, `-lt`, `-eq`, `-le` , `-ge` support to be used in conditions and loops :

            ```bash
            if <condition>
            then
                <instructions/commands>
            else if <condition>
            then
                <instructions/commands>
            else
                <instructions/commands>
            end
            ```
     - Loops:

        - For Loops:
            
            ```bash
            for <variable> in <values>
            do
                <intructions/commands>
            end        
            ```

        - While Loops:
            
            ```bash
            while <condition>
            do
                <instructions/commands>
            end
            ```
 *`ocsh` was tested in WSL (Ubuntu), Fedora, Arch, Debian !
