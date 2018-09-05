> This blog shows how you can bring up a BOSH-Lite directly on your VirtualBox using bosh quickly

##  Requirements on your machine

1. 8GB RAM and 100GB free disk space (smaller configurations may work)

2. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Run the following command to check you are on `VirtualBox 5.1+` since previous versions had a network connectivity bug.
```shell
 $ VBoxManage --version
```
3. Install Bosh2 CLI

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;## https://bosh.io/docs/cli-v2.html

##  Install Bosh-Lite Director
```shell
git clone https://github.com/cloudfoundry/bosh-deployment 
cd bosh-deployment
```
The command below will create your BOSH-Lite env using the `bosh.yml` as the base manifest while loading manifest operations from all the other `.yml-files` specified by -o command options and setting variables such as director name, director IP, gateway and network using -v command options. It will create `state.json` (for recording the latest running state) and `creds.yml` (for credentials and certs) in your `bosh-deployment` directory. It also will automatically create/enable [Host-only](https://github.com/cppforlife/bosh-virtualbox-cpi-release/blob/master/docs/networks-host-only.md) network `192.168.50.0/24` and [NAT network 'NatNetwork' with DHCP enabled](https://github.com/cppforlife/bosh-virtualbox-cpi-release/blob/master/docs/networks-nat-network.md).

```shell
bosh create-env bosh.yml \
  --state ./state.json \
  -o virtualbox/cpi.yml \
  -o virtualbox/outbound-network.yml \
  -o bosh-lite.yml \
  -o bosh-lite-runc.yml \
  -o jumpbox-user.yml \
  --vars-store ./creds.yml \
  -v director_name="Bosh Lite Director" \
  -v internal_ip=192.168.50.6 \
  -v internal_gw=192.168.50.1 \
  -v internal_cidr=192.168.50.0/24 \
  -v outbound_network_name=NatNetwork
```
### Setup Alias as vbox
```shell
bosh -e 192.168.50.6 --ca-cert <(bosh int ./creds.yml --path /director_ssl/ca) alias-env bosh
```
### Log into the Director
```shell
export BOSH_CLIENT=admin
export BOSH_CLIENT_SECRET=`bosh int ./creds.yml --path /admin_password`
```

### Enable bosh ssh
```shell
sudo route add -net 10.244.0.0/16    192.168.50.6 # Mac OS X
sudo route add -net 10.244.0.0/16 gw 192.168.50.6 # Linux
route add           10.244.0.0/16    192.168.50.6 # Windows
```
### SSH to the Director as jumpbox User
```shell
bosh int ./creds.yml --path /jumpbox_ssh/private_key > ~/.ssh/bosh-virtualbox.key
chmod 600 ~/.ssh/bosh-virtualbox.key
ssh -i ~/.ssh/bosh-virtualbox.key jumpbox@192.168.50.6
```

##  Keep your boshlite env preserved
Although it is really easy to install boshlite but still you may want to preserve the state of vm all the time.
These command may come handy
```shell
# To save state of vm
vboxmanage controlvm $(bosh int ~/bosh-deployment/state.json --path /current_vm_cid) savestate
# To start vm
vboxmanage startvm $(bosh int ~/bosh-deployment/state.json --path /current_vm_cid) --type headless
```

It is recommended to save `state.json` and `creds.yml` stored locally and the same `create-env` command can be run to resurrect bosh in worst scenerios.
 
**Pro Tip: Keep your boshlite safe, for the world is dark and full of terrors.**

## Hack for bringing back crashed BOSH-lite to life
To bring back a crashed BOSH-lite to life, just change something small like password in the `creds.yml` and deploy again using the earlier command. It would start working again!

[Source](https://www.starkandwayne.com/blog/bosh-lite-on-virtualbox-with-bosh2/)