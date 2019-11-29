set realname="Fangrui Song"
set from=something
set folder="imaps://imap.gmail.com/"
set imap_user=something

set imap_authenticators="oauthbearer"
set imap_oauth_refresh_command="see https://neomutt.org/guide/optionalfeatures.html#oauth"

set postponed="+[Gmail]/Drafts"
set copy=no
set move=no
unset record
set spoolfile="+INBOX"
set sendmail="msmtp"

unmailboxes *
mailboxes =INBOX =ML =News ="[Gmail].Sent Mail"
