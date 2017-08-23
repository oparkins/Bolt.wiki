The settings file is required for the application to run. The settings file is JSON formatted. The file must be called 'Bolt.Config'

## Example File Contexts
    {
        "MakeMKV_Location":"C:\\Program Files (x86)\\MakeMKV\\makemkvcon64.exe",
        "MakeMKV_Enabled" : "true",
        "MakeMKV_Min_Seconds" : "2700"
        "HandBrake_Location" : "C:\\Program Files\\Handbrake\\HandBrakeCLI.exe",
        "HandBrake_Enabled" : "true",
        "HandBrake_ConvertAllFiles" : "true",
        "HandBrake_DeleteOriginalFile" : "true",
        "OutputDirectory" : "C:\\Video\\",
    }

## Default Settings
There are default settings for each option. Hence, you do not have to specify each of the above options. But the application will not run unless a configuration file is provided. This is because this program is editing massive amounts of data (assuming your videos) and I do not want a default to ruin the media.

* MakeMKV_Location = "C:\\Program Files (x86)\\MakeMKV\\makemkvcon64.exe"
* MakeMKV_Enabled = false
* MakeMKV_Min_Seconds = 800
* HandBrake_Location = "C:\\Program Files\\Handbrake\\HandBrakeCLI.exe"
* HandBrake_Enabled = false
* HandBrake_ConvertAllFiles = false
* HandBrake_DeleteOriginalFile = false
* OutputDirectory = ".\"