# TSEM-vagrant

This is repository contains Vagrantfile which automatically deploys a headless
Ubuntu 22.04 virtual machine in VirtualBox with TSEM enabled kernel:
https://github.com/Quixote-Project/TSEM/tree/TSEM-6.12 and corresponding Quixote
utilities: https://github.com/Quixote-Project/Quixote installed.

This branch composes config from default Ubuntu 22.04 config. Therefore the
compilation takes more time. The bulkier config potentially enables broader
experiments and more overall flexibility. This branch is totally independent of
my forked TSEM/Quixote repositories.

Main downside of this approach is that, the compilation takes significantly more
time, requires more disk space and vagrant-disksize plugin to resize the disk of
the original image.

The vagrant-disksize plugin can be installed by running:

```
vagrant plugin install vagrant-disksize
```

To install and set up Vagrant, refer to
https://developer.hashicorp.com/vagrant/install

After cloning this repository, launching the Vagrantfile requires only single command:

```
vagrant up
```

To ssh into the virtual machine:

```
vagrant ssh
```
