# systemd Targets

CentOS 6 and earlier used 'runlevels' to define what a server looked like after it finished booting. CentOS 7 and later versions improved upon this by adding systemd to manage 'targets'. A target is made up of multiple services and other unit files. 

## Display and set default targets

Display the current target with `systemctl get-default`

Change the target with `systemctl set-default multi-user.target`

Make sure you're in that target with `systemctl isolate multi-user.target`


Target configurations live in `usr/lib/systemd/system`

## Create a custom target
To make your own target, go to `/etc/systemd/system` and create custom.target

Or copy existing target

`cp /usr/lib/systemd/system/multi-user.target ./custom.target`

Open the custom target in vim

    [Unit]
    Description=Custom Target
    Documentation=man:systemd.special(7)
    Requires=basic.target
    Wants=httpd.service
    Conflicts=rescue.service rescue.target
    After=basic.target rescue.service rescue.target
    AllowIsolate=yes

`systemctl isolate custom.target`

Check that httpd is installed since the custom.target wants it `rpm -q httpd`

If not, then run `yum install httpd -y` and `systemctl status httpd`

Run `systemctl isolate custom.target` and `systemctl status httpd` again

Make sure that apache is now running

Change back to multi-user.target and verify that apache is gone with `systemctl isolate multi-user.target` and `systemctl status httpd`


# Service Management

There are six important commands when you're trying to manage services. They all start with the systemctl binary, a command, and then a service. You do not always have to include .service at the end but it is good practice because there are other unit files like .socket, .mount, .path, and .target located in /usr/lib/systemd/system/.

Quick note: When you install a new service, Linux is going to place the service file in /usr/lib/systemd/system/. You can find out where it went exactly by using `updatedb` (which indexes all the files in your file system) and then `locate nginx.service` (tells you anywhere in the file system that that file name lives). 

`systemctl start nginx.service`

`systemctl stop nginx.service`

`systemctl restart nginx.service`

`systemctl reload nginx.service`

`systemctl enable nginx.service`

`systemctl disable nginx.service`

The reload command is helpful if you want to pull new changes of a configuration file into a service that is already running and don't want to interrupt it. Sometimes reload is not an option for services. If that's the case, then you'll have to use restart. 


# Networking

nmcli is the go-to CLI tool for managing a network in CentOS 8. Previous versions had you edit /etc/sysconfig/network-scripts. You can still do this in 8 but you must also do `nmcli connection reload` to pick up the change without rebooting. There is a GUI version of this tool called Network Manager. 


# firewalld

While nftables replaced iptables as the firewalld backend, the normal user-facing part of firewalld is the same as previous versions of CentOS. Commands that were covered in the course were:4

`firewall-cmd --zone=public --add-service=http`
`firewall-cmd --add-port=<your port>/tcp`

For more commands, use Google
https://www.thegeekdiary.com/5-useful-examples-of-firewall-cmd-command/

# Writing Your Own Service File

This is the anatomy of a service file

    [Unit]
    Description=service_description
    After=network.target
    
    [Service]
    ExecStart=path_to_executable
    Type=forking
    PIDFile=path_to_pidfile
    
    [Install]
    WantedBy=default.target

## Type Options

**simple** - The default value. The process started with ExecStart is the main process of the service. 
**forking** - The process started with ExecStart spawn a child process that becomes the main process of the service. The parent process exits when the startup is complete.
**oneshot**
**dbus**
**notify**
**idle**