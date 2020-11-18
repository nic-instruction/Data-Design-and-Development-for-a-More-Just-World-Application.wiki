
This is a guide to building and configuring an Open VPN Server using the code in this repository.  It is intended to be used with a sample teaching video.  

So, if you're here after the teaching sample, that's really exciting and I hope these documents take you through the process of building your Open VPN server quickly and painlessly!

If you stumbled upon this repository and want to build and Open VPN server, that's great too!  Just make sure you read the notes below carefully as you will have missed some context covered in the teaching sample.

A couple of things to note:
   * This tutorial assumes that you have built a virtual machine running in the region you wish your VPN server to operate in.  The example in the video is Germany, and the VPN server was built in europe-west-3c on Google Cloud as a result.
   * Your virtual machine must have a static external IP address and be configured to enable IP forwarding before it is launched.  This is demonstrated in the video.
   * Your Google Cloud firewall should be open on port 1194 udp. This is the port the VPN server will use to communicate with its clients.   
   * This tutorial assumes familiarity with vim, networking, and SSL certs.  For those not familiar with vim: press i to insert. Press escape followed by :wq to write and quit.
   * This vpn server will not be fully functional until you point a domain associated with the appropriate country to it, though it will hide your traffic and convince large swaths of the internet that your traffic is coming from the country where that ip is located, Google will continue to think you are in the US as long as you are using an IP that resolves to their domain, instead of yours.
   * Though the code below will appear in chunks, only paste one line at a time into your console.  Wait for the command to complete before pasting the next line.
   * The commands for this tutorial are adapted from [https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-an-openvpn-server-on-centos-7 ](https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-an-openvpn-server-on-centos-7 ) which though it did not work 'out of the box' for our environment, is an excellent tutorial and the configuration changes I made were to the client code presented in the tutorial, commands not needed when using root instead of sudo, commands not needed when wget'ing configuration files down from my repository.


- [Configure Date & Time, Install Wget and Open VPN Packages](#configure-date---time--install-wget-and-open-vpn-packages)
- [Install Easy RSA & Configure Open VPN.](#install-easy-rsa---configure-open-vpn)
- [Configure Easy RSA & Generate Certs, Keys, and Pems](#configure-easy-rsa---generate-certs--keys--and-pems)
- [Configure the Firewall](#configure-the-firewall)
- [Preparing Client Files](#preparing-client-files)
- [Downloading Client Files & Starting Your VPN Connection](#downloading-client-files---starting-your-vpn-connection)
- [Conclusion](#conclusion)



## Configure Date & Time, Install Wget and Open VPN Packages

Become root.
```
sudo su
```

Set the time zone and country of your server, then check the configuration.  Note: our example server is in Germany
```
timedatectl set-timezone Europe/Berlin
timedatectl
```

Next, we'll turn on the system firewall and install wget & openvpn.  Normally we would update as well, but updates hang on the current Google Centos 7 image, and this is just a demo, so we're not going to force it.

```
systemctl enable firewalld
yum install -y openvpn wget
```

## Install Easy RSA & Configure Open VPN.

Next, we're going to use `wget` to pull down the Easy RSA package from their website.  The `-O` flag tells `wget` to put the package in `/tmp/easyrsa ` instead of our current directory.  We'll unpack it with `tar` and put it in the Open VPN configuration directory.

```
wget -O /tmp/easyrsa https://github.com/OpenVPN/easy-rsa-old/archive/2.3.3.tar.gz
cd /
tar xfz /tmp/easyrsa
mkdir /etc/openvpn/easy-rsa
cp -rf easy-rsa-old-2.3.3/easy-rsa/2.0/* /etc/openvpn/easy-rsa 
```

We'll `wget` an example `server.conf` file down from my repo, then generate a secret for tlsauth which will add an extra layer of protection, in addition to ssl, to our Open VPN server.  Last, we'll make a keys directory.

``` 
wget -O /etc/openvpn/server.conf https://raw.githubusercontent.com/nic-instruction/hello-nti-310/master/openvpn/complex-vpn/server.conf
openvpn --genkey --secret /etc/openvpn/myvpn.tlsauth
mkdir /etc/openvpn/easy-rsa/keys
```
## Configure Easy RSA & Generate Certs, Keys, and Pems

The items generated here will be used to ensure an encrypted client connection to your VPN server.

First, we'll install `bind-utils` which will give us the command `nslookup` to find our domain name from our IP address.
```
yum install bind-utils
```

Then, we're going to use the text editor `vim` to configure our Easy RSA `vars` file.  This will give the commands that follow a single source of information to create the SSL infrastructure we need to generate certs and sign them.

```
 vim /etc/openvpn/easy-rsa/vars
``` 
Scroll down to the bottom of the file (or if you're in vim escape mode, simply type :$ go get down there) until you see the exports of the `KEY_COUNTRY` and so on.  Reconfigure them to match the country your server is in.  For our example, we are using Germany as the country and Frankfort as the city.  Note that our time zone is set to Berlin because Frankfort isn't an option.  Because we haven't purchased a domain for this demo, we're using a fake email and domain.  The `KEY_NAME` must be server to match up with the rest of the tutorial code.

```
#export KEY_COUNTRY="DE"
#export KEY_PROVINCE="Hesse"
#export KEY_CITY="Frankfurt"
#export KEY_ORG="MyOrg"
#export KEY_EMAIL="me@email.com"
#export KEY_CN=my.domain.here.com
#export KEY_NAME="server"
#export KEY_OU="Community"
```

There are two remaining variables in the file and you can leave those as you find them.  When you're done press escape, then type : and wq to quit.

Next we're going to build a Certificate Authority, a Key Server, and a Certificate Signing Request.  These will still generate self-singed certs, but that's fine for our purposes.  They will also give us our pem file and keys.  These should have been covered in class, but the first answer in this Server Fault thread (answer 1870) does a great job of explaining the various components used for SSL: [https://serverfault.com/questions/9708/what-is-a-pem-file-and-how-does-it-differ-from-other-openssl-generated-key-file](https://serverfault.com/questions/9708/what-is-a-pem-file-and-how-does-it-differ-from-other-openssl-generated-key-file).

Note, some of the build commands may take a while.  As long as they're still printing new output to your screen, you're on the right track.  If you need to stop the process, just remember to source vars and run `./clean-all` before you start again.

```
cd /etc/openvpn/easy-rsa
source ./vars                
./clean-all
./build-ca                   
./build-key-server server    
./build-dh
```
Now that everything has been built we're going to put our server pem, ca cert, server cert and server key into the `openvpn` directory for the Open VPN server to use and generate a set of keys and certs for our client to use while authenticating to the Open VPN server.  We'll be back for those in a bit.  Finally, we'll copy the generic openssl configuration file that ships with easy-rsa to `/etc/openvpn/easy-rsa/openssl.cnf`.

```                 
cd /etc/openvpn/easy-rsa/keys
cp dh2048.pem ca.crt server.crt server.key /etc/openvpn
cd /etc/openvpn/easy-rsa     
./build-key client
cp /etc/openvpn/easy-rsa/openssl-1.0.0.cnf /etc/openvpn/easy-rsa/openssl.cnf
```

## Configure the Firewall

We will white list traffic from Open VPN and make our firewall do some 'Masquerading' for us.  This is similar to NAT'ing.  More info can be found here: [https://tldp.org/HOWTO/IP-Masquerade-HOWTO/ipmasq-background2.1.html](https://tldp.org/HOWTO/IP-Masquerade-HOWTO/ipmasq-background2.1.html).  Basically, we'll make all of the traffic from all of our users appear to be coming from the same machine.  

The `SHARK` variable here just finds and stores the interface name our machine is using.  It looks very fancy, but test its progressive parts on the command line, as we've done before in class, to see how it breaks down.  It's just parsing the output of the `ip route` command.  In most cases the value of the `SHARK` variable will be `eth0`

```
firewall-cmd --get-active-zones
firewall-cmd --zone=trusted --add-service openvpn
firewall-cmd --zone=trusted --add-service openvpn --permanent
firewall-cmd --list-services --zone=trusted
firewall-cmd --add-masquerade
firewall-cmd --permanent --add-masquerade
firewall-cmd --query-masquerade
SHARK=$(ip route get 8.8.8.8 | awk 'NR==1 {print $(NF-2)}')
firewall-cmd --permanent --direct --passthrough ipv4 -t nat -A POSTROUTING -s 10.8.0.0/24 -o $SHARK -j MASQUERADE
firewall-cmd --reload
```

We've already configured the virtual machine for IP forwarding, but now we have to configure the operating system.  When we're done, we'll restart networking to apply the change.  Since Linux boxes are mostly configured through flat text files, it is enough to add the `ipforwarding` line to `sysctl.conf` and then restart networking, causing it to re-read the conf file and enable IP forwarding.  Remember that in an environment configured by text, command like `cat` and `echo` can be quite powerful.

```
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf                           
systemctl restart network.service
```

Now for the moment of truth: we're going to enable, start, and examine the status of, our Open VPN server.  If something doesn't work, we'll use `journalctl` to look at the `systemd` logs.  It will usually be a configuration file error.  Reminder: to go to a particular line in a file using `vim` press escape, then : then the line number and press enter.

```
systemctl -f enable openvpn@server.service
systemctl start openvpn@server.service
systemctl status openvpn@server.service
```
We'll troubleshoot all problems as a class by using screen share.  Individual help is also available.

## Preparing Client Files

Once the Open VPN Server is up and running, all we need to do is move our client authentication files to the `/tmp` directory, download our client config, put our server IP in the client config, bundle up our client files, tar them together, and download them.  Make sure you have the Open VPN client (Windows: [https://openvpn.net/client-connect-vpn-for-windows/](https://openvpn.net/client-connect-vpn-for-windows/) & Linux: you'll want the OpenVPN 3 Linux Client (openvpn3) from [https://community.openvpn.net/openvpn/wiki/OpenVPN3Linux](https://community.openvpn.net/openvpn/wiki/OpenVPN3Linux).

Let's start by moving all our client authentication files to the /tmp directory.  

```
mkdir /tmp/client
cp /etc/openvpn/easy-rsa/keys/ca.crt /tmp/client
cp /etc/openvpn/easy-rsa/keys/client.crt /tmp/client
cp /etc/openvpn/easy-rsa/keys/client.key /tmp/client
cp /etc/openvpn/myvpn.tlsauth /tmp/client
cd /tmp
```

Now we've moved our certificate authority cert, client cert, client key and tlsauth to `/tmp/client`.  The last file we'll want to make sure is in there is the client Open VPN configuration file.  We'll need to modify that file to point towards your new VPN server or it won't work, so we'll use `vim` again to edit it.

```
wget -O /tmp/client/client.ovpn https://raw.githubusercontent.com/nic-instruction/hello-nti-310/master/openvpn/complex-vpn/client.conf
vim /tmp/client/client.ovpn 
```

The only thing we have to change in this file is the ip address of the remote server: 35.232.239.197.  This will be replaced with your new VPN servers's IP address.  So, let's pretend that my new VPN server had an IP address of 1.1.1.1.  My client.ovpn file would look like this:

```
client
tls-client
ca ca.crt
cert client.crt
key client.key
tls-crypt myvpn.tlsauth
remote-cert-eku "TLS Web Server Authentication"
proto udp
remote 1.1.1.1 1194 udp
dev tun
topology subnet
pull
user nobody
group nobody
dhcp-option DNS 8.8.8.8
```

Note that after ca, cert, key, and tls-crypt you can also provide a path to each of those files.  Bundling them all together with the client configuration means that we don't have to, though, because they're all in the same directory.

## Downloading Client Files & Starting Your VPN Connection

Finally, we're going to tar these up and download them to our client.

```
tar cvf client.tar client/
```

If you're using a google cloud ssh session, click on the gear in the upper-right-hand corner and select "Download File".  A box will pop up asking for the path to the file.  Just type in `/tmp/client.tar` and your file should download to your client computer.  Double click on the file to decompress it, then double click on `client.ovpn`.  Tunnelblick or Open VPN should launch and you should connect to your VPN.  To test what IP your traffic is coming from, visit  [ https://www.whatsmyip.org/ ]( https://www.whatsmyip.org/ ).  If your IP address is the same as your VPN server's IP address, then you've done it!  Congratulations!

If you built your VPN server in Germany, many of the sites you visit should show up in German.  Google will likely not think you're in Germany until the domain associated with your IP address is registered as a German domain.  Remember that registering a domain in a country you do not live in or own a business in is a crime in some countries.  Do some research before you go that route!

## Conclusion

I hope you've learned a bit about how VPN's work.  Consider how you might scale this design so that your client could connect to servers in different countries.  What about multiple nodes in the same country for redundancy?  Different countries have different laws about keeping VPN logs that could associate a client with VPN traffic.  How would you incorporate those laws into your design?

Happy browsing! 