# isucon@ip-192-168-0-11

## CPU
```
isucon@ip-192-168-0-11:~/webapp$ cat /proc/cpuinfo
processor	: 0
vendor_id	: GenuineIntel
cpu family	: 6
model		: 85
model name	: Intel(R) Xeon(R) Platinum 8124M CPU @ 3.00GHz
stepping	: 4
microcode	: 0x2006b06
cpu MHz		: 3406.143
cache size	: 25344 KB
physical id	: 0
siblings	: 2
core id		: 0
cpu cores	: 1
apicid		: 0
initial apicid	: 0
fpu		: yes
fpu_exception	: yes
cpuid level	: 13
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss ht syscall nx pdpe1gb rdtscp lm constant_tsc rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch invpcid_single pti fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm mpx avx512f avx512dq rdseed adx smap clflushopt clwb avx512cd avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves ida arat pku ospke
bugs		: cpu_meltdown spectre_v1 spectre_v2 spec_store_bypass l1tf mds swapgs taa itlb_multihit
bogomips	: 6000.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 46 bits physical, 48 bits virtual
power management:

processor	: 1
vendor_id	: GenuineIntel
cpu family	: 6
model		: 85
model name	: Intel(R) Xeon(R) Platinum 8124M CPU @ 3.00GHz
stepping	: 4
microcode	: 0x2006b06
cpu MHz		: 3409.896
cache size	: 25344 KB
physical id	: 0
siblings	: 2
core id		: 0
cpu cores	: 1
apicid		: 1
initial apicid	: 1
fpu		: yes
fpu_exception	: yes
cpuid level	: 13
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss ht syscall nx pdpe1gb rdtscp lm constant_tsc rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch invpcid_single pti fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm mpx avx512f avx512dq rdseed adx smap clflushopt clwb avx512cd avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves ida arat pku ospke
bugs		: cpu_meltdown spectre_v1 spectre_v2 spec_store_bypass l1tf mds swapgs taa itlb_multihit
bogomips	: 6000.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 46 bits physical, 48 bits virtual
power management:
```

## メモリ
```
isucon@ip-192-168-0-11:~/webapp$ free -h
              total        used        free      shared  buff/cache   available
Mem:          3.6Gi       455Mi       118Mi       0.0Ki       3.0Gi       2.9Gi
Swap:            0B          0B          0B
```

## サービス
```
isucon@ip-192-168-0-11:~/webapp$ systemctl list-units --type=service --state=running
  UNIT                        LOAD   ACTIVE SUB     DESCRIPTION       >
  accounts-daemon.service     loaded active running Accounts Service  >
  acpid.service               loaded active running ACPI event daemon >
  atd.service                 loaded active running Deferred execution>
  cron.service                loaded active running Regular background>
  dbus.service                loaded active running D-Bus System Messa>
  getty@tty1.service          loaded active running Getty on tty1     >
  irqbalance.service          loaded active running irqbalance daemon >
  isucondition.go.service     loaded active running isucondition.go   >
  jiaapi-mock.service         loaded active running jiaapi-mock       >
  mariadb.service             loaded active running MariaDB 10.3.31 da>
  multipathd.service          loaded active running Device-Mapper Mult>
  networkd-dispatcher.service loaded active running Dispatcher daemon >
  nginx.service               loaded active running A high performance>
  polkit.service              loaded active running Authorization Mana>
  rsyslog.service             loaded active running System Logging Ser>
  serial-getty@ttyS0.service  loaded active running Serial Getty on tt>
  ssh.service                 loaded active running OpenBSD Secure She>
  systemd-journald.service    loaded active running Journal Service   >
  systemd-logind.service      loaded active running Login Service     >
  systemd-networkd.service    loaded active running Network Service   >
  systemd-resolved.service    loaded active running Network Name Resol>
  systemd-timesyncd.service   loaded active running Network Time Synch>
  systemd-udevd.service       loaded active running udev Kernel Device>
  udisks2.service             loaded active running Disk Manager      >
  unattended-upgrades.service loaded active running Unattended Upgrade>
  user@1100.service           loaded active running User Manager for U>

LOAD   = Reflects whether the unit definition was properly loaded.
ACTIVE = The high-level unit activation state, i.e. generalization of >
SUB    = The low-level unit activation state, values depend on unit ty>

26 loaded units listed.
```



# isucon@ip-192-168-0-12

## CPU
```
isucon@ip-192-168-0-12:~$ cat /proc/cpuinfo
processor	: 0
vendor_id	: GenuineIntel
cpu family	: 6
model		: 85
model name	: Intel(R) Xeon(R) Platinum 8124M CPU @ 3.00GHz
stepping	: 4
microcode	: 0x2006b06
cpu MHz		: 3401.255
cache size	: 25344 KB
physical id	: 0
siblings	: 2
core id		: 0
cpu cores	: 1
apicid		: 0
initial apicid	: 0
fpu		: yes
fpu_exception	: yes
cpuid level	: 13
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss ht syscall nx pdpe1gb rdtscp lm constant_tsc rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch invpcid_single pti fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm mpx avx512f avx512dq rdseed adx smap clflushopt clwb avx512cd avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves ida arat pku ospke
bugs		: cpu_meltdown spectre_v1 spectre_v2 spec_store_bypass l1tf mds swapgs taa itlb_multihit
bogomips	: 6000.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 46 bits physical, 48 bits virtual
power management:

processor	: 1
vendor_id	: GenuineIntel
cpu family	: 6
model		: 85
model name	: Intel(R) Xeon(R) Platinum 8124M CPU @ 3.00GHz
stepping	: 4
microcode	: 0x2006b06
cpu MHz		: 3430.102
cache size	: 25344 KB
physical id	: 0
siblings	: 2
core id		: 0
cpu cores	: 1
apicid		: 1
initial apicid	: 1
fpu		: yes
fpu_exception	: yes
cpuid level	: 13
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss ht syscall nx pdpe1gb rdtscp lm constant_tsc rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch invpcid_single pti fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm mpx avx512f avx512dq rdseed adx smap clflushopt clwb avx512cd avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves ida arat pku ospke
bugs		: cpu_meltdown spectre_v1 spectre_v2 spec_store_bypass l1tf mds swapgs taa itlb_multihit
bogomips	: 6000.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 46 bits physical, 48 bits virtual
power management:
```
## メモリ
```
isucon@ip-192-168-0-12:~$ free -h
              total        used        free      shared  buff/cache   available
Mem:          3.6Gi       232Mi       2.9Gi       0.0Ki       470Mi       3.2Gi
Swap:            0B          0B          0B
```

## サービス
```
isucon@ip-192-168-0-12:~$ systemctl list-units --type=service --state=running
  UNIT                        LOAD   ACTIVE SUB     DESCRIPTION       >
  accounts-daemon.service     loaded active running Accounts Service  >
  acpid.service               loaded active running ACPI event daemon >
  atd.service                 loaded active running Deferred execution>
  cron.service                loaded active running Regular background>
  dbus.service                loaded active running D-Bus System Messa>
  fwupd.service               loaded active running Firmware update da>
  getty@tty1.service          loaded active running Getty on tty1     >
  irqbalance.service          loaded active running irqbalance daemon >
  isucondition.go.service     loaded active running isucondition.go   >
  jiaapi-mock.service         loaded active running jiaapi-mock       >
  mariadb.service             loaded active running MariaDB 10.3.31 da>
  multipathd.service          loaded active running Device-Mapper Mult>
  networkd-dispatcher.service loaded active running Dispatcher daemon >
  nginx.service               loaded active running A high performance>
  polkit.service              loaded active running Authorization Mana>
  rsyslog.service             loaded active running System Logging Ser>
  serial-getty@ttyS0.service  loaded active running Serial Getty on tt>
  ssh.service                 loaded active running OpenBSD Secure She>
  systemd-journald.service    loaded active running Journal Service   >
  systemd-logind.service      loaded active running Login Service     >
  systemd-networkd.service    loaded active running Network Service   >
  systemd-resolved.service    loaded active running Network Name Resol>
  systemd-timesyncd.service   loaded active running Network Time Synch>
  systemd-udevd.service       loaded active running udev Kernel Device>
  udisks2.service             loaded active running Disk Manager      >
  unattended-upgrades.service loaded active running Unattended Upgrade>
  user@1100.service           loaded active running User Manager for U>

LOAD   = Reflects whether the unit definition was properly loaded.
ACTIVE = The high-level unit activation state, i.e. generalization of >
SUB    = The low-level unit activation state, values depend on unit ty>

27 loaded units listed.
```

# isucon@ip-192-168-0-13
```
isucon@ip-192-168-0-13:~$ cat /proc/cpuinfo
processor	: 0
vendor_id	: GenuineIntel
cpu family	: 6
model		: 85
model name	: Intel(R) Xeon(R) Platinum 8124M CPU @ 3.00GHz
stepping	: 4
microcode	: 0x2006b06
cpu MHz		: 3416.108
cache size	: 25344 KB
physical id	: 0
siblings	: 2
core id		: 0
cpu cores	: 1
apicid		: 0
initial apicid	: 0
fpu		: yes
fpu_exception	: yes
cpuid level	: 13
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss ht syscall nx pdpe1gb rdtscp lm constant_tsc rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch invpcid_single pti fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm mpx avx512f avx512dq rdseed adx smap clflushopt clwb avx512cd avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves ida arat pku ospke
bugs		: cpu_meltdown spectre_v1 spectre_v2 spec_store_bypass l1tf mds swapgs taa itlb_multihit
bogomips	: 6000.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 46 bits physical, 48 bits virtual
power management:

processor	: 1
vendor_id	: GenuineIntel
cpu family	: 6
model		: 85
model name	: Intel(R) Xeon(R) Platinum 8124M CPU @ 3.00GHz
stepping	: 4
microcode	: 0x2006b06
cpu MHz		: 3412.898
cache size	: 25344 KB
physical id	: 0
siblings	: 2
core id		: 0
cpu cores	: 1
apicid		: 1
initial apicid	: 1
fpu		: yes
fpu_exception	: yes
cpuid level	: 13
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss ht syscall nx pdpe1gb rdtscp lm constant_tsc rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch invpcid_single pti fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm mpx avx512f avx512dq rdseed adx smap clflushopt clwb avx512cd avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves ida arat pku ospke
bugs		: cpu_meltdown spectre_v1 spectre_v2 spec_store_bypass l1tf mds swapgs taa itlb_multihit
bogomips	: 6000.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 46 bits physical, 48 bits virtual
power management:
```

## メモリ
```
isucon@ip-192-168-0-13:~$ free -h
              total        used        free      shared  buff/cache   available
Mem:          3.6Gi       182Mi       3.0Gi       0.0Ki       452Mi       3.2Gi
Swap:            0B          0B          0B
```

## サービス
```
systemctl list-units --type=service --state=running
  UNIT                        LOAD   ACTIVE SUB     DESCRIPTION       >
  accounts-daemon.service     loaded active running Accounts Service  >
  acpid.service               loaded active running ACPI event daemon >
  atd.service                 loaded active running Deferred execution>
  cron.service                loaded active running Regular background>
  dbus.service                loaded active running D-Bus System Messa>
  getty@tty1.service          loaded active running Getty on tty1     >
  irqbalance.service          loaded active running irqbalance daemon >
  isucondition.go.service     loaded active running isucondition.go   >
  jiaapi-mock.service         loaded active running jiaapi-mock       >
  mariadb.service             loaded active running MariaDB 10.3.31 da>
  multipathd.service          loaded active running Device-Mapper Mult>
  networkd-dispatcher.service loaded active running Dispatcher daemon >
  nginx.service               loaded active running A high performance>
  polkit.service              loaded active running Authorization Mana>
  rsyslog.service             loaded active running System Logging Ser>
  serial-getty@ttyS0.service  loaded active running Serial Getty on tt>
  ssh.service                 loaded active running OpenBSD Secure She>
  systemd-journald.service    loaded active running Journal Service   >
  systemd-logind.service      loaded active running Login Service     >
  systemd-networkd.service    loaded active running Network Service   >
  systemd-resolved.service    loaded active running Network Name Resol>
  systemd-timesyncd.service   loaded active running Network Time Synch>
  systemd-udevd.service       loaded active running udev Kernel Device>
  udisks2.service             loaded active running Disk Manager      >
  unattended-upgrades.service loaded active running Unattended Upgrade>
  user@1100.service           loaded active running User Manager for U>

LOAD   = Reflects whether the unit definition was properly loaded.
ACTIVE = The high-level unit activation state, i.e. generalization of >
SUB    = The low-level unit activation state, values depend on unit ty>

26 loaded units listed.
```