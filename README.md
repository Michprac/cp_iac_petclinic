# Infrastructure IaC for Spring PetClinic Appp Deployment

This repository contains the Infrastructure as Code (IaC) setup for the Capstone Project from the Internship in Grid Dynamics.

Original Capstone Project repo is under the [link](https://github.com/mboguslawsk/cp_main_capstone_project).


## Deployment

1. Manually start the **"IaC Terraform Automation"** pipeline in GitHub.
2. The pipeline will provision all required resources using Terraform.
3. After deployment, resources will be configured using an Ansible playbook (e.g., installing Docker, copying necessary files, etc.).

## Destroying Infrastructure

To remove the infrastructure, simply approve the **destroy job** in the same pipeline. This will clean up and destroy all provisioned resources.
