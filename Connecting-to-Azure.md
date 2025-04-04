# Connection to Azure

Get the `az` command line tool.

```sh
az login
```
Shows (for me) a list of subscriptions (Azure-speak for
containers-of-money) for selection. 

```sh
az account list --output table
```
List your subscriptions.

```sh
az resource list --output table
```
List all your resources (Azure-speak for VMs, storage, networks,
“cognitive services”)


