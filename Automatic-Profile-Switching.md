The plugin will check the following in-game states, in this order and will activate any related profile (optional) :

* GalaxyMap
* SystemMap
* Orrery
* FSSMode
* SAAMode
* InFighter
* SrvTurret
* InSRV
* OnFoot (Odyssey)
* AnalysisMode
* CargoScoop
* Hardpoints

**Unfortunately, it's not so easy to set up :**

The reason is : that the elgato SDK only allows switching to profiles that are installed BY the plugin itself.\
And these profiles must be read-only.

I.e. you won't be able to edit the profiles, without a few extra steps.

You only have to define the profiles that you actually need.\
Above state name needs to be part of the name of the profile (e.g. 'Elite Dangerous Hardpoints XL'),\
so that the plugin will know which profile to activate at which game state change.

You will need at least two profiles:

One profile for one of the above states and a profile with 'main' in the name that will be the default profile (e.g. 'Elite Dangerous Main XL'), if none of the configured state profiles are active..

(If you don't use the profile feature, then you don't have to do anything)

If you want to use profiles on different size steamdecks (classic/mini/xl) then you will need to set up separate profiles for each streamdeck model.\
You can have different states active for the different streamdeck models.\
(e.g. you could set up a hardpoints profile, only for the classic streamdeck and not for the XL streamdeck)

However, if you have two of the same type of streamdeck, then they will all have the same profiles.

The first step is to set up profiles normally, for all the desired in-game states.\
The name must contain one of above state names and there must be a profile with 'main' in the name :

![](https://i.imgur.com/jNFHeWN.png)

Then, you need to export all the profiles to the plugin directory :

![](https://i.imgur.com/wrRUYxS.png)

`%appdata%\Elgato\StreamDeck\Plugins\com.mhwlng.elite.sdPlugin`

![](https://i.imgur.com/R9yr3Am.png)

Make sure that you don't change the file name, when exporting or in explorer.\
You can rename the profile, by double clicking in the profiles dialog box, before exporting.

Then edit the manifest.json file to tell the plugin, which profiles are now 'owned' by the plugin :
```
....
....
  "SDKVersion": 2,
  "Software": {
    "MinimumVersion": "4.6.1"
  },
  "Profiles": [
    {
      "Name":"Elite Dangerous Main XL",
      "ReadOnly":true,
      "DeviceType":2,
      "DontAutoSwitchWhenInstalled":false
    },
    {
      "Name":"Elite Dangerous HardPoints XL",
      "ReadOnly":true,
      "DeviceType":2,
      "DontAutoSwitchWhenInstalled":true
    }
  ]  
}
```



The DeviceType field is important (0=Classic, 1=Mini, 2=XL, 3=Mobile App)

Then, you need to DELETE the profiles, that you just exported.\
This is an important step and at this point all your buttons will have disappeared.

Now, restart the streamdeck software so that the plugin is reloaded.

You may get asked to install all the profiles immediately:

![](https://i.imgur.com/Sc8Q1Hl.png)

Or, you can always do this manually, by selecting 'more actions', scroll to the bottom and then click 'install profiles'.

![](https://i.imgur.com/8JxqO7z.png)

Now, the profiles, that you just deleted, should be back :

![](https://i.imgur.com/3lF6IDp.png)

But now they are read-only and can't be changed anymore.

The easiest way to check if a profile is read-only:\
Select one of the profiles, then try to drag an icon to another position.\
If the profile is read-only, then it won't let you.\
(note that you can still change the title/function etc. on read-only profiles for some reason)

The plugin should now be fully working and automatically switching profiles.

If you need to change a profile:
1. First delete the (read-only) profile again.
1. Then double click on the relevant streamDeckProfile file, that you exported previously.
1. Now the profile will be back and not read-only anymore. (So, now it can't be used by the plugin anymore)
1. Make the desired changes and then export again.
1. Then delete the profile again .
1. Select 'install profiles' again.
1. Now your read-only profile should be back and the plugin should be working again.

**Note that when you uninstall the plugin, the profile export files and manifest.json modifications will be gone, so keep backups.**