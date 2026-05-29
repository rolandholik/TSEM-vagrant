# -*- mode: ruby -*-
# vi: set ft=ruby :
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "deCervantes"
  config.vm.box_check_update = false
  config.vm.provider "virtualbox" do |vb|
    vb.name = "TSEM-6.12_vagrant"
    vb.memory = "4096"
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
    git clone --depth=1 --branch TSEM-6.12 https://github.com/rolandholik/TSEM.git
    git clone --recurse-submodules https://github.com/rolandholik/Quixote.git
    
    # Fix Quixote submodule URL
    cd Quixote
    sed -i 's#url = git@github.com:Quixote-Project/HurdLib.git#url = https://github.com/Quixote-Project/HurdLib.git#g' .git/config
    git pull --recurse-submodules
    
    cd "${ROOTDIR}/TSEM"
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
