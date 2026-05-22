To configure imapchkr in waybar:

To a modules section, add:

`	"custom/imap"`

Then add a root section:

`    "custom/imap": {
        "format": " {} ",
        "exec": "/home/james/bin/imapchkr -s -w",
	"on-click": "thunderbird",
        "interval": 180,
        "return-type": "json",
        "tooltip": "true"
    },`

Add CSS as required:

`#custom-imap {
    background-color:  #332233;
    color: #665566;
}

#custom-imap.newmail {
    color:  lime;
}`
