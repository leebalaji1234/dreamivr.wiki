http://phpseclib.sourceforge.net/
`<?php`
`set_include_path(get_include_path() . PATH_SEPARATOR . 'phpseclib1.0.11');`
`include('Net/SSH2.php');`

`$ssh = new Net_SSH2("server5500.asd.com");`
`if (!$ssh->login("asd", "gh45@asd")) {`
    `exit('Login Failed');`
`}`

`echo $ssh->exec('ls -la');`
`?>`