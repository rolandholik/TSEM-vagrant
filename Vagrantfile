# -*- mode: ruby -*-
# vi: set ft=ruby :
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "deCervantes"
  config.vm.box_check_update = false
  
  unless Vagrant.has_plugin?("vagrant-disksize")
    raise "vagrant-disksize plugin is not installed. Run: vagrant plugin install vagrant-disksize"
  end
  config.disksize.size = '80GB'
  
  config.vm.provider "virtualbox" do |vb|
    vb.name = "TSEM-6.12_vagrant-full"
    vb.memory = "8192"
    max_cpus = `nproc`.to_i - 2
    vb.cpus = max_cpus > 0 ? max_cpus : 1
  end
  
  config.vm.provision "shell", inline: <<-SHELL
    
    # Update and install dependencies
    sudo apt-get update -y && sudo apt-get upgrade -y
    sudo apt-get install -y libncurses5-dev gcc make git libssl-dev fakeroot build-essential ncurses-dev xz-utils flex libelf-dev bison libcap-dev libxen-dev pkg-config elfutils exuberant-ctags libcurl4-gnutls-dev
    
    ROOTDIR="/root"

    cd "${ROOTDIR}"
    # Clone repositories
    git clone --depth=1 --branch TSEM-6.12 https://github.com/Quixote-Project/TSEM.git
    git clone --recurse-submodules https://github.com/Quixote-Project/Quixote.git
    
    # Fix Quixote submodule URL
    cd Quixote
    sed -i 's#url = git@github.com:Quixote-Project/HurdLib.git#url = https://github.com/Quixote-Project/HurdLib.git#g' .git/config
    git pull --recurse-submodules
    
    # Configure and build kernel
    cd "${ROOTDIR}/TSEM"
    rm -f .config
    cp /boot/config-$(uname -r) .config
    yes "" | make olddefconfig
    
    # Kernel configuration
    scripts/config --disable SYSTEM_TRUSTED_KEYS
    scripts/config --disable SYSTEM_REVOCATION_KEYS
    scripts/config --disable SYSTEM_TRUSTED_KEYRING
    scripts/config --disable SYSTEM_REVOCATION_LIST
    scripts/config --set-str SYSTEM_TRUSTED_KEYS ""
    scripts/config --set-str SYSTEM_REVOCATION_KEYS ""
    scripts/config --set-str LOCALVERSION "-tsem"
    
    # Disable SELinux
    scripts/config --disable SECURITY_SELINUX
    scripts/config --disable SECURITY_SELINUX_BOOTPARAM
    scripts/config --disable SECURITY_SELINUX_DEVELOP
    
    # Enable TSEM
    scripts/config --enable SECURITY_TSEM
    
    # Update LSM list
    echo "=== Current LSM config ==="
    grep "CONFIG_LSM=" .config || echo "No CONFIG_LSM found"
    
    # Extract current LSMs and prepend tsem
    CURRENT_LSM=$(grep '^CONFIG_LSM=' .config | cut -d'"' -f2)
    echo "Current LSM: ${CURRENT_LSM}"
    NEW_LSM="tsem,${CURRENT_LSM}"
    echo "New LSM: ${NEW_LSM}"
    scripts/config --set-str LSM "${NEW_LSM}"
    
    yes "" | make olddefconfig
    
    echo "=== Final LSM Configuration ==="
    grep "CONFIG_LSM=" .config
    echo "================================"
    
    # Build kernel
    make -j"$(nproc)" 2>&1 | tee /tmp/kernel-build.log
    
    # Get new kernel version before installation
    KVER=$(make kernelrelease)
    echo "New kernel version: ${KVER}"
    
    # Install kernel modules and kernel
    sudo make modules_install
    sudo make install
    
    # Build and install Quixote
    cd "${ROOTDIR}/Quixote"
    sed -i "s|^# BUILD_KERNEL_SOURCE$|BUILD_KERNEL_SOURCE = ${ROOTDIR}/TSEM|" Config.mk
    make
    sudo make install
    
    # Update PATH
    echo "export PATH=\"/opt/Quixote/sbin:/opt/Quixote/bin:$PATH\"" | sudo tee -a /etc/environment
    
    # Install TSEM module for new kernel
    sudo mkdir -p /lib/modules/${KVER}/extra
    if [ -f TSEM/tsem-integrity.ko ]; then
      sudo cp TSEM/tsem-integrity.ko /lib/modules/${KVER}/extra/
      sudo depmod -a ${KVER}
    else
      echo "Warning: tsem-integrity.ko not found"
    fi
    
    # Configure GRUB
    sudo sed -i 's/^GRUB_TIMEOUT=0/GRUB_TIMEOUT=10/' /etc/default/grub
    sudo sed -i 's/^GRUB_TIMEOUT_STYLE=hidden/GRUB_TIMEOUT_STYLE=menu/' /etc/default/grub
    sudo sed -i 's/^#GRUB_TIMEOUT_STYLE=hidden/GRUB_TIMEOUT_STYLE=menu/' /etc/default/grub
    sudo sed -i 's/^GRUB_CMDLINE_LINUX_DEFAULT=".*"/GRUB_CMDLINE_LINUX_DEFAULT=""/' /etc/default/grub
    sudo sed -i 's/^GRUB_CMDLINE_LINUX=".*"/GRUB_CMDLINE_LINUX="tsem_mode=no_root_modeling"/' /etc/default/grub
    
    # Update GRUB
    sudo update-grub
    
    echo "=========================================="
    echo "Provisioning complete!"
    echo "New kernel: ${KVER}"
    echo "Rebooting..."
    echo "=========================================="
    
  SHELL
  
  # Reboot trigger
  config.trigger.after :up do |trigger|
    trigger.info = "Rebooting VM to load new kernel..."
    trigger.run_remote = {inline: "sudo reboot"}
  end
end
