# The AutomatedLab settings system

Since AutomatedLab version X we are using two JSON files to control many moving parts of the lab deployments. These JSON files essentially contain all settings that were previously stored in our module manifests.

## Global settings

AutomatedLab uses a global settings file which is valid system-wide and is located in ```$env:ProgramData\AutomatedLab\settings.json```. Please do not remove any keys from this file, but feel free to alter them if necessary. Be aware that these settings will be overwritten when the module is updated however.

## User settings

A user settings file can be stored in ```$home\AutomatedLab\settings.json``` allowing you to override settings defined in the global configuration. To do this, simply copy the parts of the JSON document you would like to override. This file is not touched during updates.

## Available settings

will follow...