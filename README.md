# Packer multi-platform vm image building project 

# Getting started
'''bash
# switch to packer project kit directory 

cd /opt/kickstart-packer

# Intialize packer template.

$packer init module/ubuntu-libux-24-04/virtualbox/amd64/server/main.pkr.hcl

# Validate Packer template.
$ packer validate module/ubuntu-linux-24-04/virtualbox/amd64/server/main.pkr.hcl

# Build VM image using Packer template.
$ packer build --force module/ubuntu-linux-24-04/virtualbox/amd64/server/main.pkr.hcl





## Get support 

-[Issue] https://github.com/LOGISG/packer/issue]