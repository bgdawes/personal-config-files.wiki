# bspwm
## Find application name
> type xprop in the terminal and select the a window. The last string after "WM_CLASS(STRING)" is what I put in bspwmrc.

[reddit post](https://www.reddit.com/r/bspwm/comments/6sqw66/case_sensitivity_bspwmrc_and_sxhkdrc/)

# PGP
## Add PGP signatures
> What i usually do is take the line from the error and do gpg --search-keys (ID) gpg then invites me to add it

[reddit post](https://www.reddit.com/r/archlinux/comments/6ip8k6/newbie_trying_to_figure_out_aur_constantly/)

`==> Verifying source file signatures with gpg...`    
`libidn-1.33.tar.gz ... FAILED (unknown public key 860B7FBB32F8119D)`    
`==> ERROR: One or more PGP signatures could not be verified!`    
`gpg --search-keys 860B7FBB32F8119D`    

Enter number. Done!
