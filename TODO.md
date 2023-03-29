- docker nftables src dst rules
- a little documentation on the specifics of the firewall and network configuration (nftables / systemd-networkd, notes on how to access the firewall log, the different sets, etc)
- auditd 
- Try to setup a platform key, if possible then IMA/EVM; maybe difficult with Docker but big if possible, 
- https://firecracker-microvm.github.io might work better with IMA/EVM
- I like the idea of turning all of these on, and setting up either kdump or kgdboe as a basis for a post mortem. There may not be much to glean from it if it's an incessant, but if things are working correctly then most of these probably never should become incessant. This could also become a rolling capacity problem if an attacker has knowledge of it's function and it's abused:
- vm.panic_on_oom
- kernel.max_rcu_stall_to_panic
- kernel.panic
- kernel.panic_on_oops
- kernel.panic_on_rcu_stall
- kernel.panic_on_warn
- kernel.panic_print
- kgdbwait kgdbcon kgdboe=@192.168.248.76/,@192.168.242.24/00:11:22:33:44:55
- https://github.com/dzeromsk/kgdboe
- this might be a bit more practical https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/kernel_administration_guide/kernel_crash_dump_guide

- Custom kernels 
this is actually kind of a fun subject for me because building a kernel that is very specific towards a particular device or purpose is realistically more difficult than just [building everything](https://github.com/paigeadelethompson/complete-linux-kernel-compile). But there are a few things that come to mind immediately: 
- Full preempt and periodic ticks (no dyn ticks) 
- 100, 250, and 1000hz tick periods
- https://scholarworks.sjsu.edu/cgi/viewcontent.cgi?article=2077&context=etd_projects
- https://docs.kernel.org/timers/highres.html
- I/O schedulers
- https://github.com/torvalds/linux/tree/3d7cb6b04c3f3115719235cc6866b10326de34cd/kernel/configs
- hardened heap allocator, usercopy, fortify https://github.com/torvalds/linux/blob/3d7cb6b04c3f3115719235cc6866b10326de34cd/security/Kconfig#L135
- executable / syscall proxying https://github.com/torvalds/linux/blob/3d7cb6b04c3f3115719235cc6866b10326de34cd/security/Kconfig#L166
- lockdown options for IMA https://github.com/torvalds/linux/blob/3d7cb6b04c3f3115719235cc6866b10326de34cd/security/lockdown/Kconfig
- IIRC there are some options amongst these which speak to this https://stackoverflow.com/questions/30683519/is-free-zeroing-out-memory
- system keyring

- getting rid of things that probably dont need to be on https://github.com/torvalds/linux/blob/3d7cb6b04c3f3115719235cc6866b10326de34cd/arch/x86/Kconfig#L1212

- https://github.com/torvalds/linux/blob/3d7cb6b04c3f3115719235cc6866b10326de34cd/arch/x86/Kconfig#L1230

- https://github.com/torvalds/linux/blob/3d7cb6b04c3f3115719235cc6866b10326de34cd/arch/x86/Kconfig#L2507

https://github.com/torvalds/linux/blob/3d7cb6b04c3f3115719235cc6866b10326de34cd/arch/x86/Kconfig#L1181

- Add a general purpose  XFRM systemd-networkd config; https://ibug.io/blog/2021/10/linux-ipsec-with-ip-xfrm/ invent one or two 

- suricata-oinkmaster & nftables https://forums.linuxmint.com/viewtopic.php?t=288764

- PAM oath https://wiki.archlinux.org/title/Pam_oath I feel like there ought to be something around that will use PETSCII to make QR codes or something for setting up TOTP 


- https://github.com/torvalds/linux/blob/3d7cb6b04c3f3115719235cc6866b10326de34cd/kernel/bpf/Kconfig#L71 this mostly applies to BPF in the sense that BPF may impose restrictions using LSM, IIRC IMA policies can apply to BPF payloads and the restriction is just that you simply don't run a payload that isn't verifiable: 
* related interesting read https://lore.kernel.org/bpf/4d6932e96d774227b42721d9f645ba51@huawei.com/T/

- More about DIGLIM https://fedoraproject.org/wiki/Changes/DIGLIM Seems like it was made to address constraint problems with [remote attestation](https://seclab.stanford.edu/pcl/cs259/projects/cs259_final_lavina_jayesh/CS259_report_lavina_jayesh.pdf) (latency / load problems) which from what I understand about it is a problem at a larger scale (where remote attestation is necessary)

- I would like to know that IMA policies definitively can restrict things like https://ipset.netfilter.org/iptables-extensions.man.html from working at all because realistically it can't be appraised, and it shouldn't unless it can be. Regardless of whether it's jitted or not, this is nope

- Notes on Keylime https://keylime.dev/