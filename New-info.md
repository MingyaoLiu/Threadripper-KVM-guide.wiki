
nano /etc/modprobe.d/kvm.conf
options kvm ignore_msrs=1


nano /etc/modprobe.d/blacklist.conf

blacklist radeon
blacklist nouveau
blacklist nvidia

## For Nvidia RTX Audio
nano /etc/modprobe.d/xhci_hcd.conf
softdep xhci_hcd pre: vfio_pci

## not needed if remap supported
nano /etc/modprobe.d/iommu_unsafe_interrupts.conf
options vfio_iommu_type1 allow_unsafe_interrupts=1

nano /etc/modprobe.d/vfio.conf
options vfio-pci ids=10de:2184,10de:1aeb,10de:1aec,10de:1aed,10de:1cb6,10de:0fb9 disable_vga=1

nano /etc/modules
vfio
vfio_iommu_type1
vfio_pci
vfio_virqfd
