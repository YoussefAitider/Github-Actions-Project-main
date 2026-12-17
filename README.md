#Setup SonarQube
#sudo apt install docker.io 
#sudo usermod -aG docker $USER
#newgrp docker
#docker run -d --name sonar -p 9000:9000 sonarqube:lts-community
# unstall unzip on runner vm
#install docker on the runner
#sudo usermod -aG docker ubuntu
#newgrp docker
#actions-runner$ ./run.sh 

-install aws cli on server eks cluster
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip
unzip awscliv2.zip
sudo ./aws/install
--aws configure
-install terraform 
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common wget
wget -O- https://apt.releases.hashicorp.com/gpg | \
gpg --dearmor | \
sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt-get update && sudo apt-get install -y terraform
terraform -version
git clone https://github.com/YoussefAitider/EKS-Terraform-main.git on server
cd EKS-Terraform
terraform init
terraform apply --auto-approve

-kubectl
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
   sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
   kubectl version --client

   -kubeconfig

   get kubeconfig 
   cd..
   cat ~/.kube/config
   ADD github Action Secret -> EKS_KUBECONFIG
   


-install aws cli on runner
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip
unzip awscliv2.zip
sudo ./aws/install

