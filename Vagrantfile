# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  # The most common configuration options are documented and commented below.
  # For a complete reference, please see the online documentation at
  # https://docs.vagrantup.com.

  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://vagrantcloud.com/search.
  config.vm.box = "bento/ubuntu-22.04"
  config.vm.box_version = "202508.03.0"

  # Define Ansible master Node - Ansible VM
  config.vm.define "master-node" do |vm1|
    vm1.vm.hostname = "master-node"
    vm1.vm.network "private_network", ip: "192.168.56.10"
    
    # Sync ansible-configs directory to master node
    vm1.vm.synced_folder "./ansible-configs", "/home/vagrant/ansible-configs"
    
    vm1.vm.provider "virtualbox" do |vb|
      vb.name = "master-node"
      vb.memory = "4096"  # 4GB RAM
      vb.cpus = 4 # 4 CPUs
    end
    
    # Provision with shell script
    vm1.vm.provision "shell", path: "provision_control_node.sh"
  end

  # # Define VM2 - Master Node VM
  # config.vm.define "master-node" do |vm2|
  #   vm2.vm.hostname = "master-node"
  #   vm2.vm.network "private_network", ip: "192.168.56.11"
  #   vm2.vm.network "forwarded_port", guest: 80, host: 8079
    
  #   vm2.vm.provider "virtualbox" do |vb|
  #     vb.name = "master-node"
  #     vb.memory = "4096"  # 4GB RAM
  #     vb.cpus = 4 # 4 CPUs
  #   end
  # end

  # Define VM2 - Worker Node VM
  config.vm.define "worker-vm-1" do |vm2|
    vm2.vm.hostname = "worker-vm-1"
    vm2.vm.network "private_network", ip: "192.168.56.11"
    vm2.vm.network "forwarded_port", guest: 80, host: 8089
    
    vm2.vm.provider "virtualbox" do |vb|
      vb.name = "worker-vm-1"
      vb.memory = "4096"  # 4GB RAM
      vb.cpus = 4 # 4 CPUs
    end
  end
  

  # Define VM3 - Worker Node VM
  config.vm.define "worker-vm-2" do |vm3|
    vm3.vm.hostname = "worker-vm-2"
    vm3.vm.network "private_network", ip: "192.168.56.12"
    vm3.vm.network "forwarded_port", guest: 80, host: 8099
    
  vm3.vm.provider "virtualbox" do |vb|
    vb.name = "worker-vm-2"
    vb.memory = "4096"  # 4GB RAM
      vb.cpus = 4 # 4 CPUs
    end

    # Provision with shell script
    # vm3.vm.provision "shell", path: "provision_client.sh"
  end
end
