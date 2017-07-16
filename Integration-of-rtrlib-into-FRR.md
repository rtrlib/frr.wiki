**A word about RTRlib groups**

An operator needs to be able to connect to various cache servers.
RTRlib uses groups to manage cache servers. Groups are defined by their preference.
ROA contents learned from cache servers of the same group are stored in the same prefix trie.
Only one group is active at any point, hence only one prefix trie is used at any point. 
The group with the lowest preference is the *active* group. The other group are marked as *inactive*.

If the active group fulfils these conditions, it will be marked as inactive and the group with the next lowest
preference will become the new active group:

1. blub
2. bla
3. etc

Once a group becomes active, RTRlib will attempt to connect and synchronize will *all* cache servers in this group.

___
**Add group**

```
rpki
   rpki add group <GROUP_PREFERENCE>
```
GROUP_PREFERENCE must be in [0,4294967295]

This command creates a new group, unless a group with the same GROUP_PREFERENCE already exists. In this case,
a new group should NOT be created. The FRR user should be told!
___
**Remove group**

```
rpki
    rpki remove group <GROUP_PREFERENCE>
```
GROUP_PREFERENCE must be in [0,4294967295]

This command removes the group with preference equal to GROUP_PREFERENCE. If a remove group contains active sockets, the FRR user should be warned and pressed for confirmation before removal.
___
**Add cache server to group**
```
rpki
    rpki add cache-server <GROUP_PREFERENCE> <A.B.C.D|WORD> <TCPPORT|SSHPORT SSH_UNAME SSH_PRIVKEY SSH_PUBKEY [SERVER_PUBKEY]>
```

This command adds a cache server to the group with preference equal to <GROUP_PREFERENCE>. If this group happens to be the currently active group, a connection to the newly added cache server will be started immediately.
If no group with preference <GROUP_PREFERENCE> does not exists, nothing will happen. The FRR should be told. 
RTRLib can use TCP or SSH to connect to a cache server. 
___
**Remove cache server from group**

```
rpki
    rpki remove cache-server <GROUP_PREFERENCE> <A.B.C.D|WORD> <TCPPORT|SSHPORT SSH_UNAME SSH_PRIVKEY SSH_PUBKEY [SERVER_PUBKEY]>
```

This command removes the specified cache server from the group with preference equal to <GROUP_PREFERENCE>. If this group does not exist, nothing happens. 
___

