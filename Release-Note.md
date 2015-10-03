# Release Note

## v0.3.8
* Add webhook support.
* Better error handling.
* Add threaded parameter for telebot constructor. Allowing users to decide telebot to use thread for polling method.

## v0.3.7
* Bug fix : fix race-condition for register_for_reply.
* Add timeout parameter for polling method

## v0.3.6
* New type File supported.
* New method download_file added.

## v0.3.5
* Hotfix handler lambda bug.

## v0.3.4
* send_message add parse_mode parameter support. More information: [https://core.telegram.org/bots/api#recent-changes](https://core.telegram.org/bots/api#recent-changes)
* Add get_updates method to telebot class. Can use this method to get update object.
* Remove ```time.sleep()``` from polling method. Use optional ```block``` parameter
