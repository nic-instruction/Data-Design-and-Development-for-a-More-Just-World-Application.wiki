
This is a guide to building and configuring an Open VPN Server using the code in this repository.  It is intended to be used with a sample teaching video.  

So, if you're here after the teaching video, that's really exciting and I hope these documents take you through the process of building your Open VPN server quickly and painlessly!

If you stumbled upon this repository and want to build and Open VPN server, that's great too!  Just make sure you read the notes below carefully as you will have missed some context covered in the teaching sample.

A couple of things to note:
   * This tutorial assumes familiarity with vim, networking, and SSL certs.  For those not familiar with vim: press i to insert. Press escape followed by :wq to write and quit.
   * This vpn server will not be fully functional until you point a domain associated with the appropriate country to it, though it will hide your traffic and convince large swaths of the internet that your traffic is coming from the country where that ip is located, Google will continue to think you are in the US as long as you are using an IP that resolves to their domain, instead of yours.
   * Though the code below will appear in chunks, only paste one line at a time into your console.  Wait for the command to complete before pasting the next line.
   * This tutorial assumes that you have built a virtual machine running in the region you wish your VPN server to operate in.  The example in the video is Germany, and the VPN server was built in europe-west-3c on Google Cloud as a result.
   * Your virtual machine must have a static external IP address and be configured to enable IP forwarding before it is launched.  This is demonstrated in the video.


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

We'll change ownership of the easy-rsa directory to nicolebade (instead of nicolebade use your username, it is the same as your gmail account username without the @gmail).  We'll wget an example `server.conf` file down from my repo, then generate a secret for tlsauth which will add an extra layer of protection, in addition to ssl, to our Open VPN server.  Last, we'll make a keys directory.

```
chown nicolebade /etc/openvpn/easy-rsa/  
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

We will whilst traffic from Open VPN and make our firewall do some 'Masquerading' for us.  This is similar to NAT'ing.  More info can be found here: [https://tldp.org/HOWTO/IP-Masquerade-HOWTO/ipmasq-background2.1.html](https://tldp.org/HOWTO/IP-Masquerade-HOWTO/ipmasq-background2.1.html).  Basically, we'll make all of the traffic from all of our users appear to be coming from the same machine.  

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

Once the Open VPN Server is up and running, all we need to do is bundle up our client files, tar them together, and download them.  Make sure you have the Open VPN client (Windows: https://openvpn.net/client-connect-vpn-for-windows/ & Linux: 