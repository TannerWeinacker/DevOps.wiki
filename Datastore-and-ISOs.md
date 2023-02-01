### Configuring DataStores
* First we want to rename the data-store to "datatore1-superX"
* Next we want to add a new data store, select "New Datastore" and name it "datastore2-superX"
* Create a directory named "ISOS"
* For this setup we will want to upload our ISOS from our cyber.local remote drive
![datastore](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/ESXi_datastore_isos.PNG)
* In the end it will look like this
### Configuring vSwitches
* For this you will want to go to the networking tab in ESXi
* Click the virtual switches tab and select "Add standard virtual switch"
* From here we will configure our 350-internal vswitch
* In the end it will look like this
![vswitch](https://github.com/TannerWeinacker/Enterprise-Virtualization/blob/e91ec1ea68163cac847603f1c2a729492c39e386/vswitch_proof.PNG)
### Configuring pfsense


Console Redirection
- Select console redirection, launch java applet, Under Virtual Media select Virtual Storage, Change type to ISO file, Select file from shared network drive under @cyber.local user