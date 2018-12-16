`Dovecot:
adding user:
/etc/dovecot/passwd

#config of location of vmail directory
/etc/dovecot/conf.d/10-mail.conf

# log for dovecot
/var/log/dovecot/dovecot.log

# on fedora use for grepping logs
journalctl -f -n 1000 | grep xyz

# add new mail domain domain ...
vi /etc/postfix/main.cf

#edit virtual_mailbox_domains

#restart postfix and dovecot
service postfix restart
service dovecot restart
`