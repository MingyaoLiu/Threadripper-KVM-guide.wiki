echo "1" | sudo tee -a /sys/bus/pci/devices/0000\:10\:00.0/remove # <-GPU
echo "1" | sudo tee -a /sys/bus/pci/devices/0000\:10\:00.1/remove # <-HDMI/DP audio device

sudo systemctl suspend

echo “1” | sudo tee -a /sys/bus/pci/rescan

lspci -vv | grep vfio -B 12



<vcpu placement='static' cpuset='8-15,24-32'>16</vcpu>
  <iothreads>2</iothreads>
  <cputune>
    <vcpupin vcpu='0' cpuset='8'/>
    <vcpupin vcpu='1' cpuset='24'/>
    <vcpupin vcpu='2' cpuset='9'/>
    <vcpupin vcpu='3' cpuset='25'/>
    <vcpupin vcpu='4' cpuset='10'/>
    <vcpupin vcpu='5' cpuset='26'/>
    <vcpupin vcpu='6' cpuset='11'/>
    <vcpupin vcpu='7' cpuset='27'/>
    <vcpupin vcpu='8' cpuset='12'/>
    <vcpupin vcpu='9' cpuset='28'/>
    <vcpupin vcpu='10' cpuset='13'/>
    <vcpupin vcpu='11' cpuset='29'/>
    <vcpupin vcpu='12' cpuset='14'/>
    <vcpupin vcpu='13' cpuset='30'/>
    <vcpupin vcpu='14' cpuset='15'/>
    <vcpupin vcpu='15' cpuset='31'/>
    <emulatorpin cpuset='8-15,24-31'/>
    <iothreadpin iothread='1' cpuset='6,22'/>
    <iothreadpin iothread='2' cpuset='7,23'/>
  </cputune>


  <features>
    <acpi/>
    <apic/>
    <hyperv>
      <relaxed state='on'/>
      <vapic state='on'/>
      <spinlocks state='on' retries='8191'/>
    </hyperv>
    <vmport state='off'/>
  </features>


<numatune>
    <memory mode='strict' nodeset='0'/>
  </numatune>


  <cache level='3' mode='emulate'/>


  <numatune>
    <memory mode='strict' nodeset='0'/>
  </numatune>
<cpu mode='host-passthrough' check='partial'>
    <topology sockets='1' cores='8' threads='2'/>
    <numa>
      <cell id='0' cpus='0-15' memory='16777216' unit='KiB'/>
    </numa>
  </cpu>


<hostdev mode='subsystem' type='pci' managed='yes'>
      <source>
        <address domain='0x0000' bus='0x11' slot='0x00' function='0x0'/>
      </source>
      <rom bar='off'/>
      <address type='pci' domain='0x0000' bus='0x08' slot='0x00' function='0x0'$
    </hostdev>
    <hostdev mode='subsystem' type='pci' managed='yes'>
      <source>
        <address domain='0x0000' bus='0x11' slot='0x00' function='0x1'/>
      </source>
      <rom bar='off'/>
      <address type='pci' domain='0x0000' bus='0x08' slot='0x00' function='0x1'$
    </hostdev>


    <controller type='pci' index='8' model='pcie-root-port'>
      <model name='ioh3420'/>
      <target chassis='8' port='0x16'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x1c' function='0x0'$
    </controller>



  <qemu:commandline>
    <qemu:arg value='-cpu'/>
    <qemu:arg value='Penryn,kvm=on,vendor=GenuineIntel,+invtsc,vmware-cpuid-fre$
    <qemu:arg value='-device'/>
    <qemu:arg value='isa-applesmc,osk=ourhardworkbythesewordsguardedpleasedonts$
    <qemu:arg value='-smbios'/>
    <qemu:arg value='type=2'/>
  </qemu:commandline>




vfio vfio_iommu_type1 vfio_virqfd vfio_pci ids=1002:67df,1002:aaf0

vfio vfio_iommu_type1 vfio_pci ids=1002:67df,1002:aaf0

options vfio-pci ids=1002:67df,1002:aaf0


03:00.0 Ethernet controller [0200]: Intel Corporation I211 Gigabit Network Connection [8086:1539] (rev 03)
	Subsystem: ASUSTeK Computer Inc. I211 Gigabit Network Connection [1043:85f0]
	Kernel driver in use: igb
	Kernel modules: igb

43:00.0 Ethernet controller [0200]: Aquantia Corp. AQC107 NBase-T/IEEE 802.3bz Ethernet Controller [AQtion] [1d6a:d107] (rev 02)
	Subsystem: ASUSTeK Computer Inc. AQC107 NBase-T/IEEE 802.3bz Ethernet Controller [AQtion] [1043:872e]
	Kernel driver in use: atlantic
	Kernel modules: atlantic

IOMMU Group 42:
	43:00.0 Ethernet controller [0200]: Aquantia Corp. AQC107 NBase-T/IEEE 802.3bz Ethernet Controller [AQtion] [1d6a:d107] (rev 02)


IOMMU Group 20:
	10:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Vega 10 XT [Radeon RX Vega 64] [1002:687f] (rev c3)
IOMMU Group 21:
	10:00.1 Audio device [0403]: Advanced Micro Devices, Inc. [AMD/ATI] Device [1002:aaf8]


#!/bin/bash
shopt -s nullglob
for g in /sys/kernel/iommu_groups/*; do
    echo "IOMMU Group ${g##*/}:"
    for d in $g/devices/*; do
        echo -e "\t$(lspci -nns ${d##*/})"
    done;
done;

1002:687f,1002:aaf8

sudo nano /etc/initramfs-tools/modules


sudo nano /etc/modules

sudo nano /etc/modprobe.d/vfio.conf

sudo update-initramfs -u -k all



10de:1e07,10de:10f7,10de:1ad6,10de:1ad7
sudo nano /etc/modules


lspci -n -s 0000:00:07.1


virsh nodedev-dumpxml pci_0000_00_07_1

dmesg | egrep -i 'ivrs|ivh|amd-vi|mmu'


qemu-system-x86_64 -machine help
kvm -M ?

readlink -f /sys/bus/usb/devices/usb*

echo 7550 > /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages


https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/


systemctl start hugetlb-gigantic-pages.service 


    <disk type="block" device="disk">
      <driver name="qemu" type="raw" cache="writeback"/>
      <source dev="/dev/disk/by-id/ata-ST3000DM001-1CH166_Z1F3H2BA"/>
      <target dev="hdd2" bus="virtio"/>
      <address type="pci" domain="0x0000" bus="0x07" slot="0x00" function="0x0"/>
    </disk>


    echo 0000:0b:00.2 > /sys/bus/pci/devices/0000:0b:00.2/driver/unbind
sudo echo 10de 1ad7 > /sys/bus/pci/drivers/vfio-pci/new_id



dmesg | grep vfio



egrep '^flags.*(vmx|svm)' /proc/cpuinfo



git clone https://github.com/qemu/qemu.git
$ cd qemu
$ git checkout v3.0.0
$ git submodule init
$ git submodule update --recursive


./configure --target-list=x86_64-softmmu


    <controller type="pci" index="8" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="8" port="0xf"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x01" function="0x7"/>
    </controller>
    <controller type="pci" index="9" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="9" port="0x10"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x02" function="0x0" multifunction="on"/>
    </controller>
    <controller type="pci" index="10" model="pcie-root-port">
      <model name="pcie-root-port"/>
      <target chassis="10" port="0x11"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x02" function="0x1"/>
    </controller>

<network>
  <name>default</name>
  <uuid>21fb24f7-6734-495c-9a46-7b1bf6d9abb0</uuid>
  <forward mode="nat"/>
  <bridge name="virbr0" stp="on" delay="0"/>
  <mac address="52:54:00:4d:e9:de"/>
  <ip address="192.168.122.1" netmask="255.255.255.0">
    <dhcp>
      <range start="192.168.122.2" end="192.168.122.254"/>
    </dhcp>
  </ip>
</network>
