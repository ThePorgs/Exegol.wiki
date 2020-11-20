# :fast_forward: Quick start
  Bear in mind that the install process can be long as it downloads a ~6GB image.
  ```
  git clone https://github.com/ShutdownRepo/Exegol && cd Exegol
  python3 -m pip install -r requirements.txt
  python3 exegol.py start
  ```

# :inbox_tray: Install
  The install process takes time. Install it before needing it.
  1. Install pre-requisites: python3, python3-pip, git, docker 
  2. Clone this repo: `git clone https://github.com/ShutdownRepo/Exegol`
  3. (optional) change branch : `git checkout <branch>`
  4. Install the python requirements to use the wrapper: `python3 -m pip install -r requirements.txt`
  5. (optional) Set the following alias in you zshrc/bashrc/whateverrc: `alias exegol='python3 /PATH/TO/Exegol/exegol.py'`
  6. Install : `exegol install`

# :mag_right: Usage
  1. Start : `exegol start`
  2. Stop : `exegol stop`
  3. Reset the container state : `exegol reset`
  4. Get help on advanced usage : `exegol --help`

# :closed_lock_with_key: Credentials
  Some tools are pre-configured with the following credentials
  | Element | User | Password |
  | ------- | ---- | -------- |
  | wso-webshell (PHP) | | exegol4thewin |
  | neo4j database | neo4j | exegol4thewin |
  | bettercap ui | bettercap | exegol4thewin |

