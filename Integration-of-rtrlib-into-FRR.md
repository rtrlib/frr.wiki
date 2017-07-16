An operator needs to be able to connect to various cache servers.
RTRlib uses groups to manage cache servers. groups are defined by their preference.

___
**Add group**
Command:
`rpki group <GROUP_PREFERENCE>`
GROUP_PREFERENCE must be in [0,4294967295]

This should create a new group, unless a group with the same GROUP_PREFERENCE already exists. In this case,
a new group should NOT be created. The FRR user should be told!
___
**Remove group**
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

