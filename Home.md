# Metasploitable3

Metasploitable3 is a VM that is built from the ground up with a large amount of security vulnerabilities. It is intended to be used as a target for testing exploits with [metasploit](https://github.com/rapid7/metasploit-framework).

## Differences between Metasploitable 3 and the older versions

Previous versions of Metasploitable were distributed as a VM snapshot where everything was set up and saved in that state. Metasploitable 3 introduces a new approach: dynamically building the VM image. It utilizes [Packer](https://www.packer.io/), [Vagrant](https://www.vagrantup.com/), and a ton of scripts to go from nothing to a fully functional, exploitable VM within minutes.

## Benefits of the new approach

There are a lot of benefits to this new method of building. We can easily apply the same exploits on multiple operating systems, build for multiple virtualization platforms, and best of all, accept contributions from the community.

## Building Metasploitable 3

Now that we've covered the what and the why, let's take a look at the requirements for running Metasploitable 3:

* [Packer](https://www.packer.io/intro/getting-started/setup.html)
* [Vagrant](https://www.vagrantup.com/docs/installation/) NOTE: There is a bug in the latest version of Vagrant that is causing the provisioning to fail. This can be worked around by using Vagrant 1.8.1.
* [Vagrant Reload Plugin](https://github.com/aidanns/vagrant-reload#installation)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* Internet connection

To build Metasploitable 3:

1. Clone this repo and navigate to the main directory.
2. Build the base VM image by running `packer build windows_2008_r2.json`. This will take a while the first time you run it since it has to download the OS installation ISO.
3. After the base Vagrant box is created you need to add it to your Vagrant environment. This can be done with the command `vagrant box add windows_2008_r2_virtualbox.box --name=metasploitable3`.
4. To start the VM, run the command `vagrant up`. This will start up the VM and run all of the installation and configuration scripts necessary to set everything up. This takes about 10 minutes.
5. Once this process completes, you can open up the VM within VirtualBox and login. The default credentials are U: vagrant and P: vagrant.

To re-build:
You can easily wipe the system out and start over if you break something, or just want to start from scratch. Simply run the command `vagrant destroy` and it will delete the box from your virtualization platform. Running `vagrant up` again will re-create and re-provision the VM.

## Vulnerable Applications and Services
* [GlassFish](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#glassfish)
* [Apache Struts](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#apache-struts)
* [Tomcat](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#tomcat)
* [Jenkins](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#jenkins)
* [IIS FTP](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#iis---ftp)
* [IIS HTTP](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#iis---http)
* [psexec](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#psexec)
* [SSH](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#ssh)
* [WinRM](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#winrm)
* [chinese caidao](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#chinese-caidao)
* [ManageEngine](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#manageengine)
* [ElasticSearch](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#elasticsearch)
* [Apache Axis2](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#apache-axis2)
* [WebDAV](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#webdav)
* [SNMP](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#snmp)
* [MySQL](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#mysql)
* [JMX](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#jmx)
* [Wordpress](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#wordpress)
* [SMB](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#psexec)
* [Remote Desktop](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#remote-desktop)
* [PHPMyAdmin](https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities#phpmyadmin)




## Contributing
Want to add more vulnerabilities to Metasploitable3, or just want to fix a few bugs? Check out [this page](https://github.com/rapid7/metasploitable3/wiki/Contributing) for more details.

## Plans for the future
Check out our [roadmap](https://github.com/rapid7/metasploitable3/wiki/Road-Map).

