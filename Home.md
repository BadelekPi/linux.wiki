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



