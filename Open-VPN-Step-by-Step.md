
This is a guide to building and configuring an Open VPN Server using the code in this repository.  It is intended to be used with a sample teaching video.  

So, if you're here after the teaching video, that's really exciting and I hope these documents take you through the process of building your Open VPN server quickly and painlessly!

If you stumbled upon this repository and want to build and Open VPN server, that's great too!  Just make sure you read the notes below carefully as you will have missed some context covered in the teaching sample.

A couple of things to note:
   * This tutorial assumes familiarity with vim.  For those not familiar: press i to insert and escape followed by :wq to write and quit.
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
