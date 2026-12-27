installation for linux hyprland? easy! 
also beware that this works only for hyprland (as the method is hyprcursors/)
the shell shouldnt matter.. but i've been testting on caelestia just incase

1. put the nophenia-cursors folder into ~/.local/share/icons(alongside the other cursor-packs)
 NOT HYPRCURSORS/ BUT nophenia-cursors !

2. build the theme
(if u hab hyprcursor-util, which u should have (if not, sudo pacman hyprcursor-util or just sudo pacman hyprcursor))
open ur terminal and do the following command

hyprcursor-util --create ~/.local/share/icons/nophenia-cursors

done!
it creates theme_nophenia-cursors! dont touch manually anything inside it.

3. apply:

hyprctl setcursor theme_nophenia-cursors 48

regarding number.. its the cursor size.. but i dont suggest using anything besides 40 and 48.. sorry the cursor pack is a bit messy with the sizing so yeah :3


4. but applying it like that disappears on reboot

so ur hyprland config (differs from shell to shell) and write two env's (hyprland.conf - this is base hyperland config), caelestia is hypr-user.lua


 env = HYPRCURSOR_THEME,theme_nophenia-cursors
 env = HYPRCURSOR_SIZE,48

 if ur config uses lua
its hl.env("HYPRCURSOR_THEME", "theme_nophenia-cursors")  

then re-login.. or just reboot!


!!important notes!!

i suggest to use 40  or 48 as your cursor size.. anything smaller than that may cause issues with noticing the cursors.. but its up to you!

also having the manifest.hl is necessary.