# TechUStart: VM Linux con Apache en Azure (Terraform)

Infraestructura como código que levanta en Azure una VM Ubuntu con Apache y solo el puerto 80 abierto.

## Archivos
- `variables.tf`: variables `azure_region` (default `eastus`) y `tamano_vm` (default `Standard_B1s`).
- `main.tf`: provider `azurerm ~> 4.0`, grupo de recursos, VNet, subred, IP pública, NSG (solo puerto 80), NIC, VM Linux y output de la IP.
- `.terraform.lock.hcl`: fija la versión exacta del provider para que el script no se rompa con actualizaciones.

## Recursos creados (8)
Resource group, virtual network, subnet, public IP (Standard, estática), network security group, network interface, asociación NSG-NIC y VM Linux (Ubuntu 22.04). El `custom_data` en Base64 instala Apache al arrancar.

## Requisitos
- Terraform y Azure CLI (`az login`)
- Llave SSH RSA: `ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa`
- Suscripción de Azure: `export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)`

## Uso
```bash
terraform init
terraform validate
terraform plan
terraform apply
curl http://$(terraform output -raw ip_publica)   # Apache tarda 1-3 min en instalarse
terraform destroy
```

## Nota sobre la región
La suscripción *Azure for Students* tiene una política que bloquea `eastus` y `Standard_B1s` solo está disponible en `canadacentral`. Se despliega sin modificar el código pasando la variable:
```bash
terraform apply -var azure_region=canadacentral
```

## Seguridad
El NSG solo permite HTTP (80) de entrada, por lo que no hay acceso SSH a la VM. No se versionan `terraform.tfstate` ni la carpeta `.terraform/`.
