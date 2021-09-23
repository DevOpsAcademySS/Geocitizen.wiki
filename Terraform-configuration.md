# Terraform intro

**Terraform** is a tool to manage the entire lifecycle of infrastructure using _infrastructure as code_. That means declaring infrastructure components in configuration files that are then used by Terraform to provision, adjust and tear down infrastructure in various cloud providers.

Terraform’s configuration language is declarative, meaning that it describes the desired end-state for your infrastructure, in contrast to procedural programming languages that require step-by-step instructions to perform tasks. Terraform providers automatically calculate dependencies between resources to create or destroy them in the correct order.

![Terrafom infrastructure](https://learn.hashicorp.com/img/terraform/terraform-iac.png)

To deploy infrastructure with Terraform:

- **Scope** - Identify the infrastructure for your project.
- **Author** - Write the configuration for your infrastructure.
- **Initialize** - Install the plugins Terraform needs to manage the infrastructure.
- **Plan** - Preview the changes Terraform will make to match your configuration.
- **Apply** - Make the planned changes.

# Get started

To get started with Terraform click [**here**](https://learn.hashicorp.com/terraform)

# Install Terraform

To install Terraform folow the [**official guide**](https://learn.hashicorp.com/tutorials/terraform/install-cli?in=terraform/aws-get-started).

# Verify the installation

Verify that the installation worked by opening a new terminal session and listing Terraform's available subcommands.
```sh
$ terraform -help
```

Output:

```sh
Usage: terraform [-version] [-help] <command> [args]

The available commands for execution are listed below.
The most common, useful commands are shown first, followed by
less common or more advanced commands. If you're just getting
started with Terraform, stick with the common commands. For the
other commands, please read the help and docs before usage.
##...
```

# Next steps

Folow official guide to learn how to **[Build][build-inf]**, **[Change][change-inf]** and **[Destroy][destroy-inf]** infrastructure.

Also you can check how to **[Define Input Variables][def-ipt-var]**, **[Query Data with Outputs][qry-data-out]** and **[Store Remote State][str-rmt-st]**.

[build-inf]:https://learn.hashicorp.com/tutorials/terraform/aws-build?in=terraform/aws-get-started
[change-inf]:https://learn.hashicorp.com/tutorials/terraform/aws-change?in=terraform/aws-get-started
[destroy-inf]:https://learn.hashicorp.com/tutorials/terraform/aws-destroy?in=terraform/aws-get-started
[def-ipt-var]:https://learn.hashicorp.com/tutorials/terraform/aws-variables?in=terraform/aws-get-started
[qry-data-out]:https://learn.hashicorp.com/tutorials/terraform/aws-outputs?in=terraform/aws-get-started
[str-rmt-st]:https://learn.hashicorp.com/tutorials/terraform/aws-remote?in=terraform/aws-get-started

# Credentials/Environment Variables

You can provide your credentials via the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, environment variables, representing your AWS Access Key and AWS Secret Key, respectively. Note that setting your AWS credentials using either these (or legacy) environment variables will override the use of `AWS_SHARED_CREDENTIALS_FILE` and `AWS_PROFILE`. The `AWS_DEFAULT_REGION` and `AWS_SESSION_TOKEN` environment variables are also used, if applicable:

Click [here][env-vars] for [more info][env-vars].

[env-vars]:https://registry.terraform.io/providers/hashicorp/aws/latest/docs#environment-variables

# Configuration

Here are [**official providers**](https://registry.terraform.io/browse/providers) documentation also check out [**Terraform Language documentation**](https://www.terraform.io/docs/language/index.html).

Create 4 files:

- [**main.tf**](#maintf)
- [**outputs.tf**](#outputstf)
- [**variables.tf**](#variablestf)
- [**security_group_rules.tf**](#securitytf)

After that you can do folowing steps.

- In `main.tf` paste following code: <a id="maintf"></a>

```tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 3.0"
    }
  }
  required_version = ">=0.14.9"
}

provider "aws" {
  region = var.default_region
}

resource "aws_instance" "redhat_geocitizen_service" {
  ami                    = "ami-0baa9e2e64f3c00db"
  instance_type          = "t3.micro"
  key_name               = "andre centos 7 core"
  vpc_security_group_ids = [aws_security_group.redhat_security.id]
  tags = {
    Name = "Red Hat Geocitizen"
  }
}

resource "aws_instance" "ubuntu_database_srvice" {
  ami                    = "ami-0ff338189efb7ed37"
  instance_type          = "t3.micro"
  key_name               = "andre ubuntu server 20.04"
  vpc_security_group_ids = [aws_security_group.ubuntu_security.id]
  tags = {
    Name = "Ubuntu PostgreSQL"
  }
}
```

- In `outputs.tf` paste following code: <a id="outputstf"></a>

```tf
output "redhat_public_ip_address" {
  value = aws_instance.redhat_geocitizen_service.public_ip
}

output "ubuntu_public_ip_address" {
  value = aws_instance.ubuntu_database_srvice.public_ip
}
```

- In `variables.tf` paste following code: <a id="variablestf"></a>

```tf
variable "default_region" {
  default = "eu-north-1"
}

variable "redhat_ports" {
  type    = list(number)
  default = [22, 80, 443, 53] # 8080
}
variable "ubuntu_ports" {
  type    = list(number)
  default = [22, 80, 443, 53] # 5432
}
```

- In `security_group_rules.tf` paste following code: <a id="securitytf"></a>

```tf
resource "aws_security_group" "redhat_security" {
  name        = "redhat_security"
  description = "Allow acces for Geocitizen"
  dynamic "ingress" {
    for_each = var.redhat_ports
    content {
      cidr_blocks      = ["0.0.0.0/0"]
      description      = "Allow all ingress ports"
      from_port        = ingress.value
      ipv6_cidr_blocks = ["::/0"]
      protocol         = "tcp"
      to_port          = ingress.value
    }
  }
}

resource "aws_security_group" "ubuntu_security" {
  name        = "ubuntu_security"
  description = "Allow PostgreSQL"
  dynamic "ingress" {
    for_each = var.ubuntu_ports
    content {
      cidr_blocks      = ["0.0.0.0/0"]
      description      = "Allow all ingress ports"
      from_port        = ingress.value
      ipv6_cidr_blocks = ["::/0"]
      protocol         = "tcp"
      to_port          = ingress.value
    }
  }
}

resource "aws_security_group_rule" "allow_all_redhat" {
  security_group_id = aws_security_group.redhat_security.id
  type              = "egress"
  cidr_blocks       = ["0.0.0.0/0"]
  description       = "Allow all egress ports"
  from_port         = 0
  ipv6_cidr_blocks  = ["::/0"]
  protocol          = "-1"
  to_port           = 0
}

resource "aws_security_group_rule" "allow_all_ubuntu" {
  security_group_id = aws_security_group.ubuntu_security.id
  type              = "egress"
  cidr_blocks       = ["0.0.0.0/0"]
  description       = "Allow all egress ports"
  from_port         = 0
  ipv6_cidr_blocks  = ["::/0"]
  protocol          = "-1"
  to_port           = 0
}

resource "aws_security_group_rule" "allow_tomcat" {
  type              = "ingress"
  security_group_id = aws_security_group.redhat_security.id
  cidr_blocks       = ["0.0.0.0/0"]
  description       = "Allow tomcat"
  from_port         = 8080
  ipv6_cidr_blocks  = ["::/0"]
  protocol          = "tcp"
  to_port           = 8080
}

resource "aws_security_group_rule" "allow_postgres" {
  type              = "ingress"
  security_group_id = aws_security_group.ubuntu_security.id
  cidr_blocks       = ["0.0.0.0/0"]
  description       = "Allow postgresql"
  from_port         = 5432
  ipv6_cidr_blocks  = ["::/0"]
  protocol          = "tcp"
  to_port           = 5432
}
```

# Run Terraform

Finally, run:

1. Initialize the project, with downloads providers specified in `.tf` files that allow Terraform to interact with them.

```sh
terraform init
```

2. Show the plan of Terraform that will be executed.

```sh
terraform plan
```

3. Apply Terraform plan and type **'yes'**.

```sh
terraform apply
```

4. Destroy your infrastructure when you're done.

```sh
terraform destroy
```

If you want more, check out [**Terraform CLI Documentation**](https://www.terraform.io/docs/cli/index.html) and [**Terraform Language documentation**](https://www.terraform.io/docs/language/index.html) for more information.