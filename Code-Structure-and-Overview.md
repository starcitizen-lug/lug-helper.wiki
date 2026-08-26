**This is a high level overview of the Helper's functions as of LUG Helper Version 4.17**

## Setup
> [!note]
> The setup portion at the top of the script:
> - Performs dependency checks
> - Initializes variables
> - Sets configuration options for the rest of the script

## Helper abstractions
> [!note]
> These functions aim to provide easy access to actions frequently used by the Helper

#### Privilege escalation
* try_exec() 

#### Messaging and menu building
* debug_print() 
* message()
* progress_bar() 
* menu() 
* menu_loop_done() 

#### Fetch and set directories used by the Helper and Star Citizen
* getdirs() 

## Preflight Check Functions
> [!note]
> The preflight check is managed by one main function. It calls several auxiliary functions to perform its various actions

#### Main preflight check function
* preflight_check() 

#### Auxiliary preflight check functions
* memory_check() 
* avx_check() 
* mapcount_check() 
* mapcount_set() 
* mapcount_confirm() 
* filelimit_check() 
* filelimit_set() 
* filelimit_confirm() 

## Download functions
> [!note]
> Downloads are managed by one main function and a secondary function for each download type. It calls several auxiliary functions to perform its various actions

#### Main download managers
* download_manage() 
* runner_manage() 

#### Auxiliary download functions
* download_select_install() 
* download_install() 
* download_select_delete() 
* download_delete() 
* post_download() 
* download_file() 

## Maintenance menu functions
> [!note]
> The maintenance menu is managed by one main function. It calls several auxiliary functions to perform its various actions

#### Main maintenance menu
* maintenance_menu() 

#### Auxiliary maintenance functions
* switch_prefix()
* update_launch_script()
* edit_launch_script()
* call_launch_script()
* create_joystick_rules()
* install_powershell()
* reinstall_rsi_launcher()
* display_dirs() 
* show_logs()
* display_wiki() 
* reset_helper() 
* uninstall_game() 

## DXVK menu functions
> [!note]
> The DXVK menu is managed by one main function. It calls several auxiliary functions to perform its various actions

#### Main maintenance menu
* dxvk_menu() 

#### Auxiliary maintenance functions
* install_dxvk()
* install_standard_dxvk()
* install_async_dxvk()
* install_dxvk_nvapi()

## Install functions
> [!note]
> These functions handle game installation

* install_game() 
* prepare_reinstall()
* create_desktop_files() 
* set_desktop_file_paths() 
* copy_icons() 
* download_wine() 
* download_winetricks() 
* download_rsi_installer()

## Helper helper functions
> [!note]
> These helper functions perform actions needed by the Helper

* get_current_runner()
* set_latest_rsi_installer()
* set_latest_rsi_rc_installer()
* set_latest_default_runner()
* set_latest_winetricks()
* get_latest_release() 
* format_urls() 
* about_info()
* quit() 

## Main
> [!note]
> The main logic of the script begins after all the functions are declared
