DRAFT!!!

Install memcached
> apt-get install memcached php5-memcache

Edit roundcube config file `roudcube/config/main.inc.php`

    $rcmail_config['imap_cache'] = 'memcache';
    $rcmail_config['session_storage'] = 'memcache';
    $rcmail_config['memcache_hosts'] = array('localhost:11211');
    

Eventually edit the cache size in `/etc/memcached.conf`  

    # memory
    -m 255

Do this only if needed by tracking the memcached memory usage with:

> telnet 10.10.1.24 23456  
> stats  
> quit

Restart memcached and apache

> service memcached restart  
> service apache2 restart