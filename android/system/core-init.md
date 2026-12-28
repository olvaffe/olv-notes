# Android System Overview

## Generic Boot Partition

- <https://source.android.com/docs/core/architecture/partitions/generic-boot>
  - bootloader loads `vendor_ramdisk.img` and `ramdisk.img` to memory
  - kernel decompresses both to initramfs
- `ramdisk.img` contents
  - `/init`
  - `/system/{bin,etc}`, for modprobe, start, stop, getprop, setprop, etc.
  - empty dirs as mountpoints
    - `/{debug_ramdisk,dev,metadata,mnt,proc,second_stage_resources,sys}`
    - `/first_stage_ramdisk/{debug_ramdisk,dev,metadata,mnt,proc,second_stage_resources,sys}`
- `vendor_ramdisk.img` contents
  - `/first_stage_ramdisk/system/bin` for e2fsprogs
  - `/lib/modules`
  - `/system/etc` for fstab
- `/init` is built from `first_stage_main.cpp`
  - `android::init::FirstStageMain`
    - mounts pseudo fs and tmpfs
    - logs `init first stage started!`
    - `LoadKernelModules` loads all modules under `/lib/modules`
    - `FirstStageMount::Create` parses fstab
    - `FirstStageMountVBootV2::DoCreateDevices` creates block devices and dm
    - `FirstStageMountVBootV2::DoFirstStageMount` mounts partitions
    - execs `/system/bin/init` with `selinux_setup`
- `/system/bin/init` with `selinux_setup`
  - `android::init::SetupSelinux`
    - `LoadSelinuxPolicyAndroid` loads selinux policy
    - execs `/system/bin/init` with `second_stage`
- `/system/bin/init` with `second_stage`
  - `android::init::SecondStageMain`
    - logs `init second stage started!`
    - `PropertyInit` inits props from dtb, cmdline, bootconfig, `build.prop`,
      `default.prop`, etc.
      - `ProcessKernelCmdline` and `ProcessBootconfig` translate
        `androidboot.*` to `ro.boot.*`
    - `MountExtraFilesystems` mounts `/apex`, etc.
    - `SelinuxRestoreContext` runs `restorecon`
    - `StartPropertyService` starts prop service over socket
    - `LoadBootScripts` loads `*.rc`
    - queues various actions
      - `SetupCgroups`
      - `SetKptrRestrict`
      - `TestPerfEventSelinux`
      - `early-init`
      - `ConnectEarlyStageSnapuserd`
      - `wait_for_coldboot_done`
      - `SetMmapRndBits`
      - `KeychordInit`
      - `init`
      - `late-init`
      - `queue_property_triggers`
    - runs the mainloop

## Init RC

- `SecondStageMain` triggers `early-init`, `init`, and `late-init`
- `on early-init`
  - `start ueventd`
- `on init`
  - `start logd`
  - `start lmkd` (low memory killer)
  - `start servicemanager`
  - `start hwservicemanager`
  - `start vndservicemanager` (if any)
  - `trusty_security_vm_launcher`
- `on late-init`
  - `trigger early-fs`
  - `trigger fs`
  - `trigger post-fs`
  - `trigger late-fs`
  - `trigger post-fs-data`
  - `trigger load-bpf-programs`
  - `trigger bpf-progs-loaded`
  - `trigger zygote-start`
  - `trigger firmware_mounts_complete`
  - `trigger early-boot`
  - `trigger boot`
- `on early-fs`
  - `start vold`
- `on late-fs`
  - `class_start early_hal`
    - `android.system.suspend-service`
    - `keystore2`
    - `android.hardware.boot-service`
    - `android.hardware.security.keymint-service`
  - device-specific rc typically has `mount_all --late`
    - init mounts according to fstabs and triggers `nonencrypted`
- `on nonencrypted`
  - `class_start main`
    - `netd`
    - `mdnsd`
    - `cameraserver`
    - `incidentd`
    - `installd`
    - `mediaserver`
    - `storaged`
    - `wificond`
  - `class_start late_start`
    - `traced`
    - `traced_probes`
    - `perfetto_persistent_sysui_tracing_for_bugreport`
    - `gatekeeperd`
    - `update_engine`
    - `logcatd`
- `on post-fs-data`
  - `start tombstoned`
- `on zygote-start`
  - `start statsd`
  - `start zygote`
    - `system_server`
    - `com.android.systemui`
    - more
  - `start zygote_secondary`
- `on boot`
  - `class_start hal`
    - `android.hardware.gatekeeper-service`
    - `android.hardware.power-service`
    - `android.hardware.graphics.allocator-service`
    - `android.hardware.composer.hwc3-service`
    - `android.hardware.camera.provider@2.7-service`
    - more
  - `class_start core`
    - `aconfigd-system`
    - `aconfigd-mainline`
    - `audioserver`
    - `gpuservice`
    - `surfaceflinger`
- `start` and `stop` are provided by `system/core/toolbox`
  - they assume `netd`, `surfaceflinger`, `audioserver`, and `zygote` by
    default

## processes

- Processes and their sources

    /system/bin/servicemanager <- frameworks/base/cmds/servicemanager/
    /system/bin/installd <- frameworks/base/cmds/installd/
    /system/bin/mediaserver <- frameworks/base/media/mediaserver/
    /system/bin/vold <- system/core/vold/, replacing mountd
    /system/bin/app_process -Xzygote /system/bin --zygote --start-system-server <- frameworks/base/cmds/app_process/
- After `start zygote`,

    zygote
    system_server
    android.process.acore <- packages/apps/Launcher

## init

- Order of execution

    early-init
    init
    early-boot
    boot
    queue_all_property_triggers
- `init` setups up property area by `init_property_area`
  Listens on `/dev/socket/property_service`
- when init receives `PROP_MSG_SETPROP` msg, it calls `handle_property_set_fd`
  - if ro.XXX, read-only
  - if ctl.XXX, start or stop service
  - else, update system propery area
  - finally, notify `property_changed`
- `libcutils` provides `property_get` and `property_set`
  set sends a `PROP_MSG_SETPROP` msg to property service
  get reads directly from `__system_property_get`

## Create Android Chroot

- unpack `system.img` to `chroot/`
- unpack `vendor.img` to `chroot/vendor`
- manually bind apex
  - `jar -xf com.android.runtime.apex apex_payload.img`
  - unpack `apex_payload.img` to `chroot/apex/com.android.runtime`
- bind mounts
  - `mount --rbind /sys chroot/sys`
  - `mount --rbind /dev chroot/dev`
  - `mount --rbind /proc chroot/proc`
- `sudo chroot chroot /bin/sh`
- debug
  - copy statically-linked busybox to chroot/ and
    `sudo chroot chroot /busybox sh`
  - build statically-linked strace for debugging
    - `LDFLAGS=-static ./configure --enable-mpers=no`

## GSI image

- build image
  - <https://source.android.com/setup/build/gsi>
  - `repo init -u https://android.googlesource.com/platform/manifest -b android12-gsi`
  - `repo sync -c`
  - `. build/envsetup.sh`
  - `lunch gsi_x86_64-userdebug`
  - `make`
- create chroot
  - `mount -o ro system.img tmp`
  - `cp -a tmp chroot`
  - `umount tmp`
  - `mkdir chroot/usr`
    - this makes systemd-nspawn happy

## Properties

- `init` is the only writer
  - `PropertyInit` inits properties
    - it creates `/dev/__properties__` dir
    - `CreateSerializedPropertyInfo` creates `/dev/__properties__/property_info` file
      - it is from `/system/etc/selinux/**_property_contexts`
      - the file maps each prop to selinux `(ctx, type)`
      - each ctx is named similar to `u:object_r:*_prop:s0`
    - `__system_property_area_init` calls `ContextsSerialized::Initialize` to
      init storage
      - `InitializeProperties`
        - `PropertyInfoAreaFile::LoadPath` parses
          `/dev/__properties__/property_info`
        - `InitializeContextNodes` allocs an `ContextNode` array, one for each
          selinux context
      - it calls `ContextNode::Open` on each `ContextNode`
        - filename is `/dev/__properties__/u:object_r:*_prop:s0`
        - `prop_area::map_prop_area_rw` creates and maps the file
          - size is `PA_SIZE` (128KB)
          - `prop_area` uses the mmapped file
    - `ProcessKernelDt` populates `ro.boot.*` from dt
    - `ProcessBootconfig` populates `ro.boot.*` from `/proc/bootconfig`
    - `ProcessKernelCmdline` populates `ro.boot.*` from `/proc/cmdline`
    - `ProcessKernelConfigs` populates selected `ro.kernel.*` from `/proc/config.gz`
    - `ExportKernelBootProps` populates selected `ro.*` from `ro.boot.*`
    - `PropertyLoadBootDefaults` populates from
      - `/prop.default` if resovery
      - `/second_stage_resources/system/etc/ramdisk/build.prop` from first-stage
      - `/system/build.prop`
      - `/system_ext/etc/build.prop`
      - `/system_dlkm/etc/build.prop`
      - `/vendor/default.prop`
      - `/vendor/build.prop`
      - `/vendor_dlkm/etc/build.prop`
      - `/odm_dlkm/etc/build.prop`
      - `/odm/etc/build.prop`
      - `/product/etc/build.prop`
      - `/debug_ramdisk/adb_debug.prop`
      - the files are parsed in order, with latter values overriding former ones
      - it also populates derived props
    - `PropertyLoadDerivedDefaults` populates `ro.boot.hardware.cpu.pagesize`
  - `StartPropertyService` starts the service
    - one thread listens on `property_service_for_system`
    - one thread listens on `property_service`
    - `HandleInitSocket` handles persistent props from `/data/property`
    - `handle_property_set_fd` handles update
      - `__system_property_update` or `__system_property_add`
      - if `persist.*`, `WritePersistentProperty`
      - `NotifyPropertyChange`
- all other processes are readers
  - `__libc_init_common -> __system_properties_init -> SystemProperties::Init`
    - it mmaps `/dev/__properties__/u:object_r:*_prop:s0` for reading
  - `property_get -> __system_property_get -> SystemProperties::Get`
    - it reads from mmap directly
  - `property_set -> __system_property_set`
    - it connects to `init` for writing
