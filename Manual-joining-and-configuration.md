### Realm commands 
realm, command, arguments
example:
realm join ad.example.com
realm permit user_name

###  Command	Description
Realm Commands	 
<p><strong>Discover</strong> Run a discovery scan for domains on the network.</p>
<p><strong>Join</strong>	Add the system to the specified domain.</p>
<p><strong>Leave</strong>	Remove the system from the specified domain.</p>
<p><strong>List</strong>	List all configured domains for the system or all discovered and configured domains.</p>
<p><strong>LoginCommands</strong> </p>	 
<p><strong>Permit</strong>	Enable access for specified users or for all users within a configured domain to access the local system.</p>
<p><strong>Deny</strong>	Restrict access for specified users or for all users within a configured domain to access the local system.</p>


### Discover
$ realm discover
$ realm discover domain.example.com

### Join
$ realm join domain.example.com
$ realm join --user=admin --computer-ou=OU=Special domain.example.com

### Leave
$ realm leave
$ realm leave domain.example.com

### List
$ realm list

### Permit
$ realm permit --all
$ realm permit user@example.com
$ realm permit DOMAIN\\User2
$ realm permit --withdraw user@example.com

### Deny
$ realm deny --all
$ realm deny -R : Specify the name of the realm to deny users login to.

### Users
$ id user@domain_name
$ id user : depending of the sssd setup

### Service
$ service sssd restart

### SSSD.conf
<a href="https://github.com/PierreGode/AD_config/blob/master/sssd/sssd.conf">SSSD.conf configurations example</a>

### nsswitch.conf
<a href="https://github.com/PierreGode/AD_config/blob/master/nsswitch.conf">nsswitch.conf configurations example</a>