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

To get started with Terraform click [here](https://learn.hashicorp.com/terraform)

# Install Terraform

To install Terraform folow the [official guide](https://learn.hashicorp.com/tutorials/terraform/install-cli?in=terraform/aws-get-started).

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

# Configuration

Here are [official providers](https://registry.terraform.io/browse/providers) documentation.

Create 