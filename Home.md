# Current Fedora applications that use the RO FAS API

## supybot-fedora
https://github.com/fedora-infra/supybot-fedora
supybot-fedora is the plugin for supybot that give zodbot all of the things it needs for the Fedora community.

* `/user/list?search=a*` https://github.com/fedora-infra/supybot-fedora/blob/develop/plugin.py#L192
* `/json/person_by_username?username=ryanlerch` fasclient.person_by_username()

## sigul bridge
https://pagure.io/sigul

Used for: "User name and password for an account on the Fedora account system that can be used to verify group memberships"

## fedora_meta_fedora_infrastructure
Used in the `fasshim.py` module to map irc nicks to usernames and emails to usernames. The requested URL is `/user/list?search=a*` (with all ascii chars)

## datanommer
See fedora_meta_fedora_infrastructure

## Ambassadors map
https://fedoraproject.org/membership-map/

Used for: This script is for generating output for ambassadors map like this http://fedoraproject.org/membership-map

## badges
Used for: "The badges backend (fedmsg-hub) uses this to build a fas cache of ircnicks to fas usernames so it can act appropriately on certain message types."

## FMN
Used for: "The notification backend uses this to build a fas cache of ircnicks to fas usernames so it can act appropriately on certain message types."

## The New Hotness

## PDC
