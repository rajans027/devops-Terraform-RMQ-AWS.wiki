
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

# Jenkins credentials setup 

Accessed Jenkins on port 8080 and did the initial setup.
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
```
vagrant@Jenkins-master:~/devops-Terraform-RMQ-AWS/terraform/rmq$ cat variables.tf 
variable "name" {
    description = "name the instance on deploy"
}

variable "group" {
    description = "The group name that ansible's dynamic inventory will groups"
}

variable "profile" {
    description = "Which profile to use for IAM"
}
```
Pushed the changes made to git rep

```
git add .
git commit -m "initial commit with Terraform additions"
git push origin main
```
Ideally branching would help, but I went with no dev branch

# Jenkins job setup 

a new freestyle project with the name _RabbitMQ_Terraform_Build_

chose The project is parametrized option.


Parameters: : 
Action :  Choices = Plan, Apply, Deploy
Ansible (Boolean) = Check mark default value option  
Name (String) = rabbitmq
Group (string) = rmq

**Source code management** - https://github.com/rajans027/devops-Terraform-RMQ-AWS and chose credentials - ssh key pair (Github and Jenkins) previously setup
Down to **Build Environment** and select Use secret text(s) or file(s). Selected the AWS access key and secret key and choose the key from the credentials that you created in the prelim steps. 

In the **Build Steps ** 

```
whoami
sudo su
if [ $Action = "apply" ]; then
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq init
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq $Action -var "name=$Name" -var "profile=DevOpsUser" -var "group=$Group" -auto-approve
elif [ $Action = "plan" ]; then
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq init
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq $Action -var "name=$Name" -var "profile=DevOpsUser" -var "group=$Group"
else
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq init
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq $Action -var "name=$Name" -var "profile=DevOpsUser" -var "group=$Group" -auto-approve
fi    
```

Tried running the job in Jenkins with "Plan" parameter, went through with no issues indicating no issues with Terraform build

# Ansible with a Dynamic inventory

Within my Github repo clone direcotry on Jenkins-master

```
mkdir ansible
mkdir ansible/rmq
cd ansible/rmq
touch rmq_playbook.yml
```
added below info to /etc/ansible/ansible.cfg

```

[defaults]
host_key_checking = False

[inventory]
enable_plugins = aws_ec2
```

Also created /etc/ansible/group_vars/tag_group_rmq.yaml  and added below info. This is a cat output of the file

```
---
ansible_ssh_private_key_file: /var/lib/jenkins/.ssh/rabbitmq.pem
ansible_user: ubuntu

```
Next created a file /etc/ansible/aws_ec2.yaml and put the following content in .

```
plugin: amazon.aws.aws_ec2
boto_profile: DevOpsUser
regions:
  - us-east-1
strict: False
keyed_groups:
  - prefix: tag
    key: 'tags'
compose:
  ansible_host: ip_address
```

Moving on to devops-Terraform-RMQ-AWS/ansible/rmqrmq_playbook.yml

Used this template from rabbitmq docs

```
---
    - name: Configure Jenkins Playbook
      hosts: tag_group_rmq
      tasks:

        - name: install Rmq
          become: yes
          shell: |
            apt-get update -y
            apt-get install curl gnupg -y
            curl -fsSL https://github.com/rabbitmq/signing-keys/releases/download/2.0/rabbitmq-release-signing-key.asc | apt-key add -
            apt-get install apt-transport-https
            tee /etc/apt/sources.list.d/bintray.rabbitmq.list <<EOF
            deb https://dl.bintray.com/rabbitmq-erlang/debian bionic erlang
            deb https://dl.bintray.com/rabbitmq/debian bionic main
            EOF
            apt-get update -y
            apt-get install rabbitmq-server -y --fix-missing

        - name: Start RMQ
          become: yes
          shell: service rabbitmq-server start

        - name: Enable admin gui
          become: yes
          shell: rabbitmq-plugins enable rabbitmq_management

        - name: Add initial user
          become: yes
          shell: |
            rabbitmqctl add_user rabbitmq_admin  admin
            rabbitmqctl set_user_tags rabbitmq_admin administrator
```

# Another Jenkins job is to get Rabbitmq up and running on the AWS provisioned machine
Dashboard- new freestyle project - name I chose RabbitMQ_Config

Added the necessary info, git hub repo and under **Build Trigger** 

In the **Shell** ask to execute 
`ansible-playbook -i /etc/ansible/aws_ec2.yaml ansible/rmq/rmq_playbook.yml`

Chose Trigger builds remotely
for authentication token chose and rmqtoken  and saved it

GOing back to the RabbitMQ_Terraform_Build  job, edited the execution shell command to 


```
whoami
sudo su
if [ $Action = "apply" ]; then
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq init
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq $Action -var "name=$Name" -var "profile=DevOpsUser" -var "group=$Group" -auto-approve
    
    if [ $Ansible ]; then
  		whoami
        hostname
        curl http://localhost:8080/job/RabbitMQ_Configuration/build?token=rmqtoken \
        --user rabbitmq_admin:11d5d41a24e26f118b38052d5449e97420
    fi
    
elif [ $Action = "plan" ]; then
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq init
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq $Action -var "name=$Name" -var "profile=DevOpsUser" -var "group=$Group"
else
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq init
    terraform -chdir=/home/vagrant/devops-Terraform-RMQ-AWS/terraform/rmq $Action -var "name=$Name" -var "profile=DevOpsUser" -var "group=$Group" -auto-approve
fi    
```

at this point all the Jenkin jon parameters (apply, plan and destroy) should work fine and jobs should run without an error

FLow of things should look like this
RabbitMQ_Terraform_Build when ran with-param Apply (Ansible check box selected), an AWS EC2 host is provisioned and once is dynamically added to the inventory, upon which ansible job runs and sets up the rabbitmq server which can be accessed on EC2's public:15672

     
    














