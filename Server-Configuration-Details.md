**Host: moons-archive**
* Public IP: 192.41.122.207
* OS: ubuntu-jammy
* OpenStack details: Flavour = qserv-utility (4 core, 16GB, 50GB root disk), Networks = VDFS, CephFS
* Storage: moons-archive, 1TB volume, /dev/vdb1 - moons-flatfiles, 10TB volume, /dev/vdc1
* Python Env: 

***

**Host: moons-web**
* Public IP: 192.41.122.237
* OS: ubuntu-noble
* OpenStack details: Flavour = qserv-utility (4 core, 16GB, 50GB root disk), Networks = VDFS, CephFS
* Storage: nfs mount of moons-flatfiles from moons-archive server
* Python Env: 

***

**Host: osa-dataserver**
* Public IP: 192.41.122.103
* OS: ubuntu-jammy
* OpenStack details: Flavour = medium (4 core, 16GB, 50GB root disk), Networks = VDFS
* Storage: osa-dataserver-mssql on /dev/vdb, osa-image-data on /dev/vdc, sdss-databases on /dev/vdd, osa-databases on /dev/vde, vphas-databases on /dev/vdf, external-databases on /dev/vdg, vsa-image-data-disks1-38 on /dev/vdh 
* Python Env: 