### A simple workflow for the deployment of resources (any piece of infrastructure VM, security group, network interface) will follow the steps:

- **Scope**: Confirm what resources need to be created for a given project
- **Author**: Create the configuration file in HashiCorp Configuration Language based on scoped parameters
- **Initialize**: `terraform init` in the project directory to download plugins 
- **Plan and apply**: `terraform plan` to verify creation process and the `terraform apply` to create resources

***
### Commands

```bash

terraform init # initialize a working directory containing the Terraform configuration files.

terraform apply # apply the changes required to reach the desired state of the configuration.

terraform plan # present you the difference between reality at a given time and config you intend to apply.
```

The `init` command must be called:

* On any new environment that configures a backend
* On any change of the backend configuration (including the type of backend)
* On removing backend configuration completely
***

### Configuration files

1) Provider block to configure the named provider (multiple providers can exists):

**maint.tf**
```json
# provider block

terraform {
  required_providers {
    google = {
      source = "hashicorp/google"
    }
  }
}


provider "google" {
  version = "3.5.0"

  project = "<PROJECT_ID>"
  region  = "us-central1"
  zone    = "us-central1-c"
}

#compute instance resource

resource "google_compute_instance" "vm_instance" {
  name         = "terraform-instance"
  machine_type = "f1-micro"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-9"
    }
  }

  network_interface {
    network = google_compute_network.vpc_network.name
    access_config {
    }
  }
}
```