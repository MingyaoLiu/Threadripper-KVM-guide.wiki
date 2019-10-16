We need to set up bios to enable KVM functionalities, and better compatibility of pass-through devices. Here I will write every option that need to be changed in a code block `like this`, please don't copy the screenshot without looking at the code block.

#### 1. Disable Overclocking  _(optional)_

This step is recommended, however if you are 200% confident with your overclock, you can skip this. We will need to change memory interleaving to channel, which affects memory overclocking stability. Although usually change to NUMA will improve memory overclocking stability.

From my experience, a bad overclock doesn't mean you will yeild error when running stress test, however it is all about **corner cases** that stress test will never trigger the error. 

An example would be this: https://linustechtips.com/main/topic/1111835-dacamp-usb-mic-issue/?do=findComment&comment=12951817

#### 0. BIOS information
Here is my bios info at the time this guide is written:
![Bios Main](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_Main_version_info.png)

#### 1. Enable AMD-Vi SVM
```
Advanced -> CPU Configuration -> NX Mode -> Enabled
Advanced -> CPU Configuration -> SVM Mode -> Enabled
```

![Bios CPU NX SVM](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_CPU_NX_SVM.png)


#### 2. Enable NUMA

```
Advanced -> AMD CBS -> DF common options -> Memory interleaving -> Channel
Advanced -> AMD CBS -> DF common options -> Memory interleaving size -> 2KB (I don't think this is required)
Advanced -> AMD CBS -> DF common options -> Memory interleaving hashing -> Enabled (I don't think this is required)
Advanced -> AMD CBS -> DF common options -> Memory Clear -> Disabled (I don't think this is required)
```

![Bios NUMA Interleaving](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_NUMA_Interleaving.png)

#### 3. Enable IOMMU
```
Advanced -> AMD CBS -> NBIO Common Options -> NB Configuration -> IOMMU -> Enabled
```
![Bios IOMMU](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_IOMMU.png)


#### 4. Enable Enumalate All IOMMU
```
Advanced -> AMD PBS -> Enumerate all IOMMU in IVRS -> Enabled
```
![Bios Enumerate All IOMMU](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_enumerate_all_IOMMU.png)

#### 5. Enable ACS, ARI support, and PCIe reset
```
Advanced -> AMD CBS -> NBIO Common Options -> ACS Enable -> Enabled
Advanced -> AMD CBS -> NBIO Common Options -> PCIe ARI Support -> Enabled
Advanced -> AMD CBS -> NBIO Common Options -> PCIe RESET Control -> Enabled
```
![Bios ACS ARI](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_ACS_PCIe_ARI.png)
![Bios PCIe reset](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_PCIe_reset.png)


#### 6. Enable SR-IOV
```
Advanced -> PCI Subsystem Settings -> SR-IOV Support -> Enabled
```
![Bios SR-IOV](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_SR_IOV.png)

#### 7. Disable Fastboot
I recommend disable fastboot, but this is optional.
```
Boot -> Fast Boot -> Disabled
```
![Bios Fastboot](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_fastboot.png)

#### 8. Disable Secure Boot
```
Boot -> Secure Boot -> OS Type -> Other OS
```
![Bios secure boot](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_secure_boot.png)


#### 9. CSM Boot Setting _(optional)_
I don't think this is required, however I would recommend to change it to either "Disabled", or set everything to EFI driver first like below. This CSM setting was a requirement to do NVMe raid Boot on X399, and I kept this in here. Also had some issue with Unraid before when pass-through primary graphic card, disable CSM would cause the primary graphic card to be initiated in EFI, therefore can't be disconnected when passing through. However I have been against pass-through primary graphic card.

Important note: On Zenith Extreme, you **cannot** choose graphic output device for boot, therefore it will always use the top PCIe slot 1 GPU for boot. Resulting in no way to pass through the top GPU since it will always be the primary output when EFI initiate.

```
Boot -> CSM (Compatibility Support Module) -> Launch CSM -> Enabled
Boot -> CSM (Compatibility Support Module) -> Boot Device Control -> UEFI Only
Boot -> CSM (Compatibility Support Module) -> Boot from Network Devices -> UEFI driver first
Boot -> CSM (Compatibility Support Module) -> Boot from storage Devices -> UEFI driver first
Boot -> CSM (Compatibility Support Module) -> Boot from PCI-E Expansion Devices -> UEFI driver first
```
![Bios CSM](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_CSM.png)


#### 10. NTB _(optional, not tested)_
Some people say NTB enable help with networking, can't really tell by myself since I'm passing through a pcie network card through VFIO PCI, so I have set it to auto.
```
Advanced -> AMD CBS -> NTB Common Options -> NTB Enable -> Auto
```
![Bios NTB](https://github.com/MingyaoLiu/Threadripper-KVM-guide/blob/master/screenshots/BIOS/BIOS_NTB.png)