**A word about RTRlib groups**
An operator needs to be able to connect to various cache servers.
RTRlib uses groups to manage cache servers. Groups are defined by their preference.
ROA contents learned from cache servers of the same group are stored in the same prefix trie.
Only one group is active at any point, hence only one prefix trie is used at any point. 
The group with the lowest preference is the *active* group. The other group are marked as *inactive*.

If the active group fulfils these conditions, it will be marked as inactive and the group with the next lowest
preference will become the new active group:
*condition1
*condition2
*etc.

Once a group becomes active, RTRlib will attempt to connect and synchronize will *all* cache servers in this group.

___
**Add group**

```
rpki
   rpki group <GROUP_PREFERENCE>
```
GROUP_PREFERENCE must be in [0,4294967295]

This command creates a new group, unless a group with the same GROUP_PREFERENCE already exists. In this case,
a new group should NOT be created. The FRR user should be told!
___
**Remove group**

```
rpki
    rpki no group <GROUP_PREFERENCE>
```
GROUP_PREFERENCE must be in [0,4294967295]

This command removes the group with preference equal to GROUP_PREFERENCE. If more than one group with
this preference exists, both groups will be removed. If a remove group contains active sockets, the FRR user should be warned and pressed for confirmation before removal.
___
**



rpki group <GROUP_PREFERENCE>
    rpki cache <A.B.C.D|WORD> <TCPPORT|SSHPORT SSH_UNAME SSH_PRIVKEY SSH_PUBKEY [SERVER_PUBKEY]>"






struct tr_ssh_config {
    char *host;
    unsigned int port;
    char *bindaddr;
    char *username;
    char *server_hostkey_path;
    char *client_privkey_path;
};

