### Realm commands 
realm, command, arguments
example:
realm join ad.example.com
realm permit user_name

###  Command	Description
Realm Commands	 
<p><strong>discover</strong> Run a discovery scan for domains on the network.</p>
<H4>join</H4>	Add the system to the specified domain.
<H4>leave</H4>	Remove the system from the specified domain.
<H4>list</H4>	List all configured domains for the system or all discovered and configured domains.
<H4>Login</H4> Commands	 
<H4>permit</H4>	Enable access for specified users or for all users within a configured domain to access the local system.
<H4>deny</H4>	Restrict access for specified users or for all users within a configured domain to access the local system.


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

