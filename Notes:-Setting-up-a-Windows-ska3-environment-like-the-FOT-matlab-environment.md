## Setting up a Windows ska3 environment like the FOT matlab environment

See https://occweb.cfa.harvard.edu/twiki/bin/view/Aspect/Ska3Windows

## Setting a minimal Windows VM using Parallels (no matlab, just Ska)

- Create a new Windows VM with parallels
- Share SKA/data folder from OSX with the Windows VM. In my case, I see the shared SKA/data folder in `Z:\ska\data`
- copy `.netrc` into `~/.netrc`
- to be able to work with github on windows:
  - set script execution policy to RemoteSigned (more detailed needed here)
  - start the ssh-agent service (from a powershell running as admin)
    ```
    Get-Service ssh-agent | Set-Service -StartupType Automatic
    Start-Service ssh-agent
    ```
- copy the SSH key used for github into `~/.ssh` (double check permissions)
- Install miniforge conda (more detailed needed here)
- install vscode
- define environment variables (search for "environment variables" in the Start menu search bar and select "Edit environment variables for your account")
  - SKA: `C:\Users\javierg\SAO\ska`
  - SKA_ACCESS_REMOTELY: `False`
- Add user permission to create symlinks (needed to run testr and to setup SKA/data)
  - Press Win + R (option + R), type secpol.msc, and press Enter (requires admin rights).
  - Go to Local Policies > User Rights Assignment.
  - Double-click the "Create symbolic links" policy.
  - Add User/Group: Click "Add User or Group...", type the user's name or the Users group, click Check Names, then OK.
  - log out and back in
- create SKA/data directory (I have it at `C:\Users\javierg\SAO\ska`)
  - on cmd terminal create symlinks pointing to SKA/data shared from OSX (**the exceptions to this are mica and chandra_models**)
    (e.g. cd into SKA/data and do `mklink /d C:\Users\javierg\SAO\ska\data\mica Z:\ska\data\mica`)
  - clone chandra_models in SKA/data
    `git clone https://github.com/sot/chandra_models.git`
  - create the SKA/data/mica directory. The problem with mica is that it relies heavily on links. Data needs to be rsync'ed separately, or links need to be created by  hand.


Notes:

1. OSX links do not work when shared with Windows. They appear as shortcuts in the file manager, but they are not visible from the terminal. In other words: OSX symlinks != Windows symlinks. That is why I create the symlinks in the terminal window doing e.g. `mklink /d C:\Users\javierg\SAO\ska\data\mica Z:\ska\data\mica`
1. To run the command prompt in admin mode, I search `cmd` in the Start menu search bar, right-click on `Command Prompt` and select `Run as administrator`