# Copy Printer settings in Mac

When moving to a new mac or replace a died machine, the printer settings are usually gone. To back this up or copy it:

cd ~/Library/Preferences/com.apple.print.custompresets.forprinter.HP_Color_LaserJet_MFP_M283fdw__91431A_.plist

1. Copy the settings from original MAC
2. Install the printer on the new Mac
3. Overwrite the Preference file from the copied Mac with the new name.
4. Reboot the Mac (was the easiest)

The same can be performed when copying settings from one printer to another:
1. cp com.apple.print.custompresets.forprinter.TA_UTAX_5007ci.plist com.apple.print.custompresets.forprinter.TA_UTAX_5009ci.plist