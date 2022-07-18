Check exist Virtualization flag: VT-x and vmx
  lscpu

Check exist vmx flag
  grep --color vmx /proc/cpuinfo

Update packages list and install additional packages 
  sudo apt update; sudo apt upgrade -y; sudo apt full-upgrade -y; sudo apt install qemu-kvm     libvirt-clients libvirt-daemon-system bridge-utils virt-manager libvirt-bin virtinst cloud-image-utils -y

Check if embedded nested virtualization is active
  cat /sys/module/kvm_intel/parameters/nested

Install qemu
  sudo apt install qemu virt-manager -y

Turn on nested virtualization
  sudo vim /etc/modprobe.d/qemu-system-x86.conf

  In .conf file save:
  options kvm_intel nested=1

After reboot check flag:
  cat /sys/module/kvm_intel/parameters/nested

Check rights to execute qemu
  ls /var/lib/libvirt/ -la

Add user to libvirt-qemu group
  sudo adduser $(whoami) libvirt-qemu

Configure daemon which virtualization our machines
  sudo vim /etc/libvirt/libvirtd.conf
  
  In .config file save:
  - uncomment unix_sock_group = "libvirt"
  - uncomment unix_sock_rw_perms = "0770"

Restart libvirtd:
sudo systemctl restart libvirtd

------------------------------------------
mkdir cloudimage

-- Install cloud image --

  qemu-img info ubuntu.img

Resize image to 5 GB:
  qemu-img resize 5

Creating a directory to host the new pool (if it does not exist):
  sudo mkdir /media/work/kvm

Defining a new pool with name "default":
  virsh pool-define-as --name default --type dir --target /media/work/kvm

Set pool to be started when libvirt daemons starts:
  virsh pool-autostart default

Start pool:
  virsh pool-start default

Checking pool state:
  virsh pool-list

Create volume:
  virsh --connect qemu:///system vol-create-as default ubuntu_cloud 5G --format qcow2

List active volume:
  watch virsh --connect qemu:///system vol-list default

Upload vol
  virsh --connect qemu:///system vol-upload --pool default ubuntu_cloud ./ubuntu.img

List active volumin with specifications
  virsh --connect qemu:///system vol-info --pool default --vol ubuntu_cloud

Create file: user-data


virt-install --connect qemu:///system --import --name ubuntu_cloud --ram 2048 --vcpu 2 --disk vol=default/ubuntu_cloud --disk ./cidisk.iso,device=cdrom --network bridge=virbr0,model=virtio --os-variant=ubuntu16.04 --os-type=linux --noautoconsole --graphics spice





