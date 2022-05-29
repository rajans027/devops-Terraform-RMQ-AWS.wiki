
Goal: Creating a parameterized Jenkins project to **plan, create and destroy project**. (Button-click philosophy) 

AWS account - with an IAM role setup 
Jenkins
Ansible 
Terraform



* Project main node

Used a Ubuntu** Debian vm for Virtual box** spun up using this vagrant file 

```
Vagrant.configure("1") do |config|
    servers=[
        {
          :hostname => "Jenkins-master",
          :box => "bento/ubuntu-18.04",
          :ip => "192.168.56.1",
          :ssh_port => '2200'
        },
     
      ]

    servers.each do |machine|
        config.vm.define machine[:hostname] do |node|
            node.vm.box = machine[:box]
            node.vm.hostname = machine[:hostname]
            node.vm.network :private_network, ip: machine[:ip]
            node.vm.network "forwarded_port", guest: 22, host: machine[:ssh_port], id: "ssh"
            node.vm.provider :virtualbox do |vb|
                vb.customize ["modifyvm", :id, "--memory", 512]  

```

# AWS setup 
* Created IAM role for a new user with AmazonEC2FullAccess.On the ubuntu node Jenkins-master installed aws cli and 

``` aws configure --profile DevOpsUser ```

Saved the generated content to the below Jenkins directory for our jenkins user (Jenkins in my case)
```
sudo mkdir /var/lib/jenkins/.aws
sudo cp ~/.aws/* /var/lib/jenkins/.aws
sudo chown jenkins:jenkins /var/lib/jenkins/.aws/*
````

Generated a key pair for AWS and named it _rabbitmq_. Saved  it on the Jenkins-master since that's where the Jenkins/Ansible server will be
```
sudo mv ~/Downloads/rabbitmq.pem /var/lib/jenkins/.ssh
sudo chmod 400 /var/lib/jenkins/.ssh/rabbitmq.pem
sudo chown jenkins:jenkins /var/lib/jenkins/.ssh/rabbitmq.pem
```

Create a new Security group and Set Custom TCP for everywhere with the port 15672. This will be important for RMQ Later. Also, add an SSH rule to your preference

# GITHUB

For Jenkins to access and view the config files, created a repo **DevOps-Terraform-RMQ-AWS**. Cloned it on the Jenkins-master node. Setup ssh key pairs to enable secure connection between Jenkins tool and Gihtub. Alternatively the standard username/password can be used too

Referred to https://medium.com/appgambit/ssh-authentication-between-github-and-jenkins-d873dd138db0#:~:text=Configure%20SSH%20Key%20for%20GitHub,allow%20write%20access'%20as%20well. 

NOTE: in my parent GitHub repo, included a .gitingore file to avoid terraform files to be pushed when working on the node

# Accessed Jenkins on port 8080 and did the initial setup.
Installed plugin CloudBees AWS CredentialsEnter your Access Key and Secret key from ~/.aws/credentials file and gave the Id the IAM username for reference.

Manage jenkins > manage users > configure > API token - added and saved this token securely

# Terraform 

created the directory structure before going forward:

```
mkdir terraform
mkdir terraform/rmq
cd terraform/rmq
touch main.tf variables.tf
```
ls command looks like this at this point
```
vagrant@Jenkins-master:~/devops-Terraform-RMQ-AWS/terraform/rmq$ ls
main.tf   variables.tf
```

```
vagrant@Jenkins-master:~/devops-Terraform-RMQ-AWS/terraform/rmq$ cat main.tf 
provider "aws" {
    region = "us-east-1"
    profile = var.profile
}

resource "aws_instance" "rmq" {
    ami = "ami-07ebfd5b3428b6f4d"
    instance_type = "t2.micro"
    key_name = "rabbitmq"
    vpc_security_group_ids = ["sg-0ef6a5d4a00929e9c"]

    tags = {
        Name = var.name
        group = var.group
    }
}

```

AMI is that of t2.micro
Security group is from what we created when setting up AWS







