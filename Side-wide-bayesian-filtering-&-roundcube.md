DRAFT !!!

in `/etc/spamassassin/local.cf`
    #   Site wide bayesian database
    bayes_path /var/lib/amavis/.spamassassin/bayes


Create two `spam` and `ham` learning mailboxes

> mkdir /var/mail/salearn  
> maildirmake.dovecot /var/mail/salearn/spam  
> maildirmake.dovecot /var/mail/salearn/ham  

Install roundcube webmail and the markasjunk2 plugin

Edit the plugin configuration `roundcube/plugins/markasjunk/config.inc.php`