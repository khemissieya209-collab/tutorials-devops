# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Base Box: Ubuntu 22.04 LTS (Jammy)
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "devops-vm"

  # IP de la Machine Virtuelle
  config.vm.network "private_network", ip: "192.168.56.10"

  # Redirection des Ports (Port Forwarding)
  # Jenkins
  config.vm.network "forwarded_port", guest: 8080, host: 8081, auto_correct: true
  # Frontend Angular
  config.vm.network "forwarded_port", guest: 4200, host: 4200, auto_correct: true
  # Backend Spring Boot
  config.vm.network "forwarded_port", guest: 8082, host: 8082, auto_correct: true
  # MySQL
  config.vm.network "forwarded_port", guest: 3306, host: 3307, auto_correct: true

  # Configuration VirtualBox (Ressources RAM / CPU)
  config.vm.provider "virtualbox" do |vb|
    vb.name = "devops-environment"
    vb.memory = "4096"
    vb.cpus = 2
    vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
  end

  # Installation automatique de Docker, Docker Compose et Git à l'intérieur de la VM
  config.vm.provision "shell", inline: <<-SHELL
    echo ">>> [1/4] Mise a jour des paquets..."
    apt-get update -y
    apt-get install -y ca-certificates curl gnupg lsb-release git

    echo ">>> [2/4] Configuration du depot officiel Docker..."
    install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    chmod a+r /etc/apt/keyrings/docker.gpg

    echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
      $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null

    echo ">>> [3/4] Installation de Docker & Docker Compose..."
    apt-get update -y
    apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

    echo ">>> [4/4] Configuration des permissions utilisateur vagrant..."
    usermod -aG docker vagrant
    systemctl enable docker
    systemctl start docker

    echo "=========================================================="
    echo "   Machine Virtuelle DevOps prete avec succes !"
    echo "   IP de la VM : 192.168.56.10"
    echo "   Le projet est partage dans : /vagrant"
    echo "=========================================================="
  SHELL
end
