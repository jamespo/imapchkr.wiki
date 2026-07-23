Welcome to the imapchkr wiki!

imapchkr is a command line IMAP mail checker, inspired by [biff](https://en.wikipedia.org/wiki/Biff_(Unix)) & [MH](https://en.wikipedia.org/wiki/MH_Message_Handling_System)

Goals of this project:
* easy to deploy (single python 3 script, standard library only)
* quick (each IMAP server handled in its own thread)
* **not a mail client**
* suitable to embed in windowing systems, eg GNU screen, waybar & xbar.

# Deployment

## xbar

Set up the config file, test it by running imapchkr, then copy imapchkr into the xbar plugins folder:

`cp imapchkr   ~/Library/Application\ Support/xbar/plugins/001-imap-checker.1m`
