Vagrant.configure("2") do |config|
  # Utilisation d'une image Ubuntu 22.04 (Jammy)
  config.vm.box = "ubuntu/jammy64"
  
  # Configuration VirtualBox (ressources requises pour Minikube)
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "4096" # 4 Go de RAM
    vb.cpus = 2        # 2 CPUs
  end

  # Script de provisionning pour installer les prérequis
  config.vm.provision "shell", inline: <<-SHELL
    export DEBIAN_FRONTEND=noninteractive

    echo "Mise à jour du système..."
    apt-get update -y

    echo "Installation de Docker (nécessaire pour Minikube)..."
    apt-get install -y ca-certificates curl gnupg lsb-release
    mkdir -p /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
    apt-get update -y
    apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
    
    # Ajout de l'utilisateur vagrant au groupe docker
    usermod -aG docker vagrant

    echo "Installation de Minikube..."
    curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
    install minikube-linux-amd64 /usr/local/bin/minikube
    rm minikube-linux-amd64

    echo "Installation de kubectl..."
    curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
    install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
    rm kubectl

    echo "Installation terminée ! Prêt pour le TP."
  SHELL
end