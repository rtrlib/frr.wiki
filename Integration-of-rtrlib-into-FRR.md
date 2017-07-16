An operator needs to be able to connect to various cache servers.
RTRlib uses groups to manage cache servers. groups are defined by their preference.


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

