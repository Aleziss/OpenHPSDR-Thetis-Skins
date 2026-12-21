# Skins for OpenHPSDR-Thetis SDR software.
 
 ### VA2CST Dark Glass Preview v2026-04-03-00

 ![](/VA2CST%20Dark%20Glass/VA2CST%20Dark%20Glass.png)

 ### VA2CST Black Glass Preview v2026-04-03-00

 ![](/VA2CST%20Black%20Glass/VA2CST%20Black%20Glass.png)

<details>

 <summary>Instructions:</summary>

 ## Thetis versions
 | Skin | Made for |
 |---|---|
 | VA2CST Dark Glass | [Thetis 2.10.3.15-HL2 by MI0BOT](https://github.com/mi0bot) |
 | VA2CST Black Glass | [Thetis 2.10.3.15-HL2 by MI0BOT](https://github.com/mi0bot) |

 Using an older version of Thetis or PowerSDR? Download the [legacy release](https://github.com/Aleziss/OpenHPSDR-Thetis-Skins/releases). It contains the files and renaming instructions for Thetis 2.10.0 to 2.10.3.12.

 ## To download
 Directly from within Thetis, under `Setup`, `Appearance` then chose `Skin Server` tab, pick `DH1KLM's big collection` in the drop down menu, find `VA2CST Dark Glass` or `VA2CST Black Glass` and click `Download` button. To apply the skin, go to Thetis `Setup` menu, chose `Appearance` then `General` tabs and select `VA2CST Dark Glass` or `VA2CST Black Glass` in the `Skins` drop down menu.

 Note: the Skin Server copy may be older than this page. For the most recent version, install manually.

 ## To install manually
 Click the `Code` button and select `Download ZIP`, or pick a version in [Releases](https://github.com/Aleziss/OpenHPSDR-Thetis-Skins/releases).

 Copy the `VA2CST Dark Glass` and/or `VA2CST Black Glass` folders to your Thetis skins folder located at `C:\Users\YourName\AppData\Roaming\OpenHPSDR\Skins`. You might need to restart Thetis in order for the skin to be selected.

 ## Optional files
 * `Console\_options\panelOptions.full.png` - Taller options panel for the xPA buttons. Copy it to `Console\` and rename it to `panelOptions.png` if you use the xPA buttons.

 ## Folders you can ignore
 * `Console\_templates` (Dark Glass) - Button and panel templates by size, used to build the skin. Not read by Thetis.
 * `Console\_old` - Files for controls that no longer exist in recent Thetis versions. Not read by Thetis.

 ## VA2CST Dark Glass - Skin description
 This skin uses high resolution quality graphics with colored glass style buttons with color change feedback effect. With a dark grey tone background and deep black fade spectral area color, hopefully it will suit for dark viewing environments.
 
 ## VA2CST Black Glass - Skin description
 This skin uses high resolution quality graphics with black glass style buttons with press feedback effect. With an almost fully blacken background (050505) and deep black fade spectral area color, hopefully it will suit for deeper dark viewing environments.

 ## Credits
 Dark Glass and Black Glass button graphics are based on the Encompass template by NTDesigns LLC, used with permission for this free, open-source project. These graphics are not covered by the MIT License of this repository. Please contact the author before reusing them elsewhere.

 ## Notes
 The skins are provided as-is without any warranty that there will be no visual defects or create instability on any of the OpenHPSDR family softwares.
 
 There are known graphical issues in "Collapse" Mode where some of the graphics go out of their visual aspect positions as some graphics are stretched within Thetis software.

 Some RX2 panels are very tight because their buttons fill the whole panel in Thetis itself; the frames are placed as close as possible.

 You can adjust the appearance to your liking. Note that you SHOULD NOT change the background color as buttons won't look as good since there does not seem to be support for transparency as of this moment. The background color is matched to the buttons color.

</details>

<details>
  <summary>Revisions:</summary>

 ## 2026-12-21-02.
 * Black Glass - Added missing RX2 panels
 * Black Glass - Fix panelVFO was not displayed correctly
 * Black Glass - New panelOptions without xPA space, xPA version moved to `Console\_options`
 * Black Glass - Moved unused files to `Console\_old`
 * Black Glass - Tested skins with most recent release of [Thetis 2.10.3.15-HL2 by MI0BOT](https://github.com/mi0bot).

 ## 2026-12-21-01.
 * Removed author prefix from revision notes
 * Update to this file: simplified instructions, older Thetis versions now in the legacy release
 * Dark Glass - Moved templates to `Console\_templates`, unused files to `Console\_old`, xPA panel to `Console\_options`

 ## 2026-12-21-00.
 * Update to this file
 * Added Dark Glass missing panels
 * Fix Dark Glass panelVFO was not displayed correctly
 * Dark Glass - Tested skins with most recent release of [Thetis 2.10.3.15-HL2 by MI0BOT](https://github.com/mi0bot).

 ## 2026-04-03-00.
 * Update to this file
 * Added Dark & Black Glass missing CW APF type buttons
 * Updated Dark & Black Glass screen preview with Thetis 2.10.3.12-HL2
 * Dark & Black Glass - Tested skins with most recent release of [Thetis 2.10.3.12-HL2 by MI0BOT](https://github.com/mi0bot).
 
 ## 2024-02-26-00.
 * Update to this file
 * Dark & Black Glass - Tested skins with most recent release of [Thetis 2.10.3.4-HL2 by MI0BOT](https://github.com/mi0bot).

 ## 2024-01-16-02.
 * Update to this file
 * Dark Glass - Added panels to Display2, DSP and MultiRX area.
 * Dark Glass - Update preview picture with latest panels.

 ## 2024-01-16-01.
 * Dark & Black Glass - Updates on preview pictures to reflect most recent version of Thetis.
   
 ## 2024-01-16-00.
 * Update to this file
 * Dark & Black Glass - Updates on various panels to reflect proper alignment in the lastest version of Thetis.

 ## 2024-01-07-00.
 * Updates to this file, removed pre-release description in 2023-12-22-00

 ## 2023-12-22-00.
 * Happy Holydays to everyone !
 * VA2CST Dark & Black Glass - The current files in both folders are **still for use with Thetis v2.10.3.4.**
 * VA2CST Dark & Black Glass - Added and modified 3 panels to fit Thetis v2.10.3.5.
 	* Visual aspect of graphics positioning has been adjusted and centered properly.
  	* Once Thetis v2.10.3.5 final release will be available, file names will be updated to match the most recent version of Thetis.
   		* Previous file names will still be in both folders with the addition this current version e.g. `panelVFO-v2.10.3.4.png` 
	* If you wish to use Thetis v2.10.3.5, rename the following files in both folders by:
  		* `panelOptions-v2.10.3.5.png` to `panelOptions.png`
		* `panelSoundControls-v2.10.3.5.png` to `panelSoundControls.png`
		* `panelVFO-v2.10.3.5.png` to `panelVFO.png`
 * VA2CST Dark & Black Glass - Enjoy the upgraded skins with Thetis v2.10.3.5 ! 

 ## 2023-12-18-04.
 * VA2CST Black Glass - Initial commit to the skin folder.
 * VA2CST Black Glass - Added xPA buttons to the option panel.
	* If you are in need to use the xPA buttons, rename `panelOptions.full.png` to `panelOptions.png`. This add space to the panel so the buttons won't overlap the previous smaller panel.
 * VA2CST Black Glass - Update preview picture to reflect new xPA buttons and larger option panel.
 * Modified this file to reflect updates.

 ## 2023-12-18-03.
 * VA2CST Dark Glass - Added xPA buttons to the option panel.
	* If you are in need to use the xPA buttons, rename `panelOptions.full.png` to `panelOptions.png`. This add space to the panel so the buttons won't overlap the previous smaller panel.
 * VA2CST Dark Glass - Update preview picture to reflect new xPA buttons and larger option panel.
 * Modified this file to reflect updates.
 
 ## 2023-12-18-02.
 * Reorder some of the previous modifications.

 ## 2023-12-18-01.
 * Corrections in the previous modifications.

 ## 2023-12-18-00.
 * Modified description details in this file for future new skins.
  
 ## 2023-12-07-04.
 * Update visual aspect of this file with separators for each updates.
 * Added separators to the instruction section.
 * Simplified some of the update description.
 
 ## 2023-12-07-03.
 * Reorder text in this file to show Preview Picture at the top and documentation below with pull down menues.

 ## 2023-12-07-02.
 * VA2CST Dark Glass - Upgraded Preview picture to reflect Thetis v2.10.3.4.

 ## 2023-12-07-01. 
 * VA2CST Dark Glass - Modified new Sub RX buttons as they have change size in Thetis v2.10.3.x. The previous Multi RX larger buttons are named `chkEnableMultiRX-0/1-v2.10.0.png` and still in the folder.
 	* Rename `chkEnableMultiRX-0/1-v2.10.0.png` to `chkEnableMultiRX-0/1.png` to get the larger Multi RX buttons version for Thetis v2.10.0.0. 
	
 ## 2023-12-07-00.
 * VA2CST Dark Glass - Multiple upgrade and adjustments to Thetis v2.10.3.4.
 * VA2CST Dark Glass - Upgraded panels resolution.
 * VA2CST Dark Glass - Modified VFO panel to be better adjusted around the VFO group of buttons. The previous VFO Panel is renamed `panelVFO-v2.10.0.png` and still in the folder.
	* Rename `panelVFO-v2.10.0.png` to `panelVFO.png` in case you would like to keep the previous version of Thetis 2.10.0.0.
 * VA2CST Dark Glass - Upgraded resolution of RIT and XIT buttons along with their Reset buttons.
 * VA2CST Dark Glass - There is a Panel Option named `panelOptions.full.png` that can be set for the full height of the Panel.
 	* Rename `panelOptions.full.png` to `panelOptions.png`. This add space to the panel so two other buttons could be added.

 ## 2023-12-05-01.
 * Correction of software names in this file.
 
 ## 2023-12-05-00.
 * VA2CST Dark Glass - Modified the preview screen picture to include tune slider. 

 ## 2023-12-04-01.
 * VA2CST Dark Glass - Added Tune slider bar and button cap that were missing.
  
 ## 2023-12-04-00.
 * Initial commit.

</details>
