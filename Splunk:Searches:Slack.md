Generate a table of _user-X_ inviting _user-Y_ into _channel-Z_ for whatever the specified search period is:

`index="slack" action=user_channel_join | 
spath output=user path=actor.user.email | 
spath output=channel path=entity.channel.name | spath output=how path=details.type | where how="INVITED" | spath output=when path=date_create | spath output=by path=details.inviter.email | eval join_time=strftime(when,"%m/%d/%y %H:%M:%S") | eval english="User ".user." invited to channel \"".channel."\" by ".by | table user,join_time,channel,how,by`