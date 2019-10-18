# Package Checking
Several programs are needed before utilizing Github for any project, especially websites. Therefore, fetching the following packages is basically required. In some cases, multiple programs are listed. These are programs other developers have found useful during their work. Give them a try, see how they work for you:

-----

## Git & Git GUIs

### Git: https://git-scm.com/

*Arch Linux:*

    pacman -S git

*Solus:*

    eopkg install git

*FreeBSD:*

    pkg install git

Use the following website to set up Git correctly:

https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup

### Gitkraken: https://www.gitkraken.com/

*Arch Linux:*

    # The following requires 'fakeroot' to be installed, done by: pacman -S fakeroot
    git clone https://aur.archlinux.org/gitkraken.git
    cd gitcraken
    makepkg -si

### GitHub Desktop: https://desktop.github.com/

*Windows:*

(Install SSH key on computer and record pub on user account on GitHub)

BE SURE to add the ssh key to the ssh agent:

https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

https://github.com/PowerShell/Win32-OpenSSH/releases

You will have to open the SSH file whenever it is downloaded and click on 'ssh-keygen' and follow the steps the command prompt gives you.

If you are getting an licensing error and believe you have done everything right, visit this page for solutions:

https://help.github.com/articles/error-permission-denied-publickey/

-----

## Text Editors

At least one of these are required so you can edit .toml, .yaml, and .json files used with HUGO.

- **Micro (Windows/MacOS/Linux/BSD, CLI)**
https://micro-editor.github.io/

- **Brackets (Windows/Linux, GUI)**
http://brackets.io/

- **NotePad++ (Windows, GUI)**
https://notepad-plus-plus.org/download/

**DO NOT USE NOTEPAD, IT WILL BREAK YOUR CONFIG FILES!**

-----

## Go & HUGO

### Go: https://golang.org/dl/

Documentation: https://golang.org/doc/

*Arch Linux:*

    pacman -S go

*Solus:*

    eopkg install go

*FreeBSD:*

    pkg install go

### HUGO: https://gohugo.io/

Documentation: https://gohugo.io/documentation/

*Arch Linux:*

    pacman -S hugo

*Solus:*

    eopkg install hugo

*FreeBSD:*

    pkg install hugo

*Windows:*

Extract the zip file. Move hugo.exe to '~/Go/bin`



Install NLM

https://knowledge.autodesk.com/customer-service/network-license-administration/get-ready-network-license/download- the-network-license-manager

Clone repositories

Do the following in sequence:

    cd Documents/GitHub/ElijahSkinner
    git clone git@github.com:ElijahSkinner/elijah.web-source-.git
    cd elijah.web-source-.git/
    git submodule add -b master git@github.com:ElijahSkinner/elijah.davsk.net.git public
    cd themes
    git clone https://github.com/kakawait/hugo-tranquilpeak-theme.git
    cd ..
    git submodule init
    git pull --recurse-submodules

Deploy web site

Win10 Using your File-Manager

    navigate to Documents/GitHub/ElijahSkinner/elijah.web-source-/
    context menu (right click) Git Bash here

Run ./deploy.sh "Your optional commit message" to send changes to elijah.web-source- and deploy to your active site on elijah.davsk.net.git