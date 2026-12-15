# KGSL

## Repo

- <https://github.com/qualcomm-linux/kgsl.git>

## Configs

- `CONFIG_QCOM_KGSL=m` enables `msm_kgsl.ko`
- `CONFIG_QCOM_ADRENO_DEFAULT_GOVERNOR="msm-adreno-tz"`
  - on gen7, hw does not support `ADRENO_GMU_BASED_DCVS`. `kgsl_pwrscale_init`
    defaults to tz-fw-based `msm-adreno-tz` than `simple_ondemand` governor
- `CONFIG_QCOM_KGSL_IOCOHERENCY_DEFAULT=y`
  - on gen7, hw supports `ADRENO_IOCOHERENT` and this tells the hw to use
    coherent gpu mappings
- `CONFIG_QCOM_KGSL_IDLE_TIMEOUT=80` affects the cpu idle timer
  - on gen7, `gmu_idle_timer -> gmu_idle_check -> gen7_power_off` powers off hw
- `CONFIG_QCOM_KGSL_CONTEXT_DEBUG=y` logs debug info when a process has too
  many contexts
- `CONFIG_QCOM_KGSL_SORT_POOL=y` sorts cached pages by paddrs in the pool
  - pages are added to `pool->pool_rbtree` instead of `pool->page_list`, such
    that pages with adjacent paddrs are returned instead of simple fifo
- `CONFIG_QCOM_KGSL_USE_SHMEM=y` disables pool and uses shmem for allocations
  - `kgsl_alloc_page` calls `shmem_read_mapping_page_gfp` instead of
    `kgsl_pool_alloc_page`
- `CONFIG_QCOM_KGSL_PROCESS_RECLAIM=y` depends on shmem and supports reclaim
  - it registers a shrinker
- `CONFIG_QCOM_KGSL_SYNX=y`
  - `kgsl_hw_fence_create` calls `synx_create` instead of
    `msm_hw_fence_create` for fence
- `CONFIG_QCOM_KGSL_RT_MUTEX=y`
  - `kgsl_mutex_init` expands to `rt_mutex_init` instead of `mutex_init`, to
    avoid priority inversion
- `CONFIG_QCOM_KGSL_DEVCOREDUMP=y`
  - `kgsl_device_snapshot -> kgsl_snapshot_save_frozen_objs` calls
    `kgsl_devcoredump`
- on android, it appears that shmem and pool can co-exist
  - `kgsl_alloc_page` always allocs from the pool
  - on reclaim, it can migrate the page from the pool to shmem for swap out

## `adreno_gpu_core_gen7_5_0`

- `.features`
  - `ADRENO_APRIV` (address privilege) protects ringbuffers
  - `ADRENO_IOCOHERENT` supports coherent memory
  - `ADRENO_IFPC` (Intra-Frame Power Collapse) allows gpu to sleep between draws
  - `ADRENO_PREEMPTION` allows high-prio job to preempt low-prio job
  - `ADRENO_L3_VOTE` votes on l3 freq
  - `ADRENO_DMS` (Dynamic Mode Switching) allows gmu to switch gpu modes
    dynamically for power saving
  - `ADRENO_LPAC` (Low Power Async Compute) is separate compute queues
- `.gpudev` is `adreno_gen7_gmu_gpudev`
  - it uses swsched (`adreno_dispatch.c`), unlike `adreno_gen7_hwsched_gpudev`
- `.sqefw_name` is `gen70500_sqe.fw`
  - Software Queue Engine fw runs on CP to parse and execute PM4 packets
- `.gmufw_name` is `gen70500_gmu.bin`
  - it runs on GMU to handle power, clock, thermal, IFPC, etc.
  - it provides HFI (Host-Firmware Interface) such that KMD can communicate
    - DCVS (Dynamic Clock and Voltage Scaling) is DVFS (Dynamic Voltage and
      Frequency Scaling)
    - `hfi_gx_bw_perf_vote_cmd` requests new freq/voltage and memory bw
- `.zap_name` is `gen70500_zap.mbn`
  - tz loads and authenticates the zap shader

## Initialization

- `kgsl_3d_init` is the module entrypoint
  - `kgsl_core_init` registers `kgsl_fops`
  - `kgsl_mmu_init` registers `kgsl_mmu_driver` for `qcom,kgsl-smmu-v2`, etc.
  - `gmu_core_register` registers `gen7_gmu_driver` for `qcom,gen7-gmu`, etc.
  - itself registers `adreno_platform_driver` for `qcom,kgsl-3d0`, etc.
- component drivers
  - `kgsl_mmu_dev_probe` adds `kgsl_mmu_component_ops` and
    `kgsl_mmu_cb_component_ops` comps
    - `of_platform_populate` adds subdevs of compat `qcom,smmu-kgsl-cb`
  - `gen7_gmu_probe_dev` adds `gen7_gmu_component_ops` comp
  - `adreno_probe`
    - it adds matches from `adreno_component_match_legacy`
    - it adds `adreno_ops` master
- after all components are matched, `adreno_bind`
  - `adreno_identify_gpu` returns `adreno_gpu_core_gen7_5_0`, etc.
  - `gpucore->gpudev->probe` is `gen7_gmu_device_probe`
    - `gen7_probe_common`
      - `adreno_device_probe`
        - `adreno_setup_device`
        - `adreno_setup_speedbin`
        - `kgsl_bus_init`
        - `adreno_of_get_power`
        - `adreno_bind_components` binds component drivers
          - `kgsl_mmu_bind` calls `kgsl_iommu_bind`
          - `kgsl_mmu_cb_bind` is nop
          - `gen7_gmu_bind`
            - `gen7_gmu_probe`
            - `gen7_gmu_hfi_probe`
        - `adreno_irq_setup`
        - `kgsl_device_platform_probe`
        - `adreno_init_ubwc`
        - `kgsl_device_snapshot_probe`
        - `adreno_debugfs_init`
        - `adreno_sysfs_init`
        - `kgsl_pwrscale_init`
      - it inits `adreno_dev->preempt`
    - `adreno_dispatcher_init`
- when `/dev/kgsl-3d0` is opened,
  - `kgsl_open` calls `kgsl_open_device` which calls `adreno_first_open` in
    `adreno_functable::first_open`
  - `adreno_first_open` calls `gen7_gmu_first_open` in
    `gen7_gmu_power_ops::first_open`
    - `gen7_ringbuffer_init`
    - `gen7_microcode_read` loads `gen70500_sqe.fw`
    - `gen7_init`
    - `gen7_gmu_init` loads `gen70500_gmu.bin`
    - `gen7_gmu_first_boot` boots gmu
    - `gen7_gpu_boot`
      - `gen7_rb_start`
        - `adreno_zap_shader_load` loads `gen70500_zap.mbn`

## ioctls

- device
  - `IOCTL_KGSL_DEVICE_GETPROPERTY` and `kgsl_ioctl_device_getproperty`
    - `struct kgsl_device_getproperty`
      - `KGSL_PROP_DEVICE_INFO`: `chip_id`, `gmem_sizebytes`, etc.
      - `KGSL_PROP_GPU_RESET_STAT`: reset stat for drawctx for hang check
      - `KGSL_PROP_UCHE_GMEM_VADDR`: gmem iova
      - `KGSL_PROP_HIGHEST_BANK_BIT`: ubwc config
      - `KGSL_PROP_UBWC_MODE`: ubwc version
      - `KGSL_PROP_UCHE_TRAP_BASE`: always-on counter for shader clock
      - `KGSL_PROP_GPU_VA64_SIZE`: va size
      - `KGSL_PROP_IS_RAYTRACING_ENABLED`: rt
      - `KGSL_PROP_DEVICE_SHADOW`: mmap offset for drawctx timestamps
      - `KGSL_PROP_DEVICE_QTIMER`: better than `KGSL_PROP_UCHE_TRAP_BASE`
      - `KGSL_PROP_*SECURE*`: protected mem
      - `KGSL_PROP_SPEED_BIN`: speedbin
      - `KGSL_PROP_GAMING_BIN`: `gaming_bin` fuse cell
      - `KGSL_PROP_GPU_MODEL`: dt device name
      - `KGSL_PROP_VK_DEVICE_ID`: dt device id
      - `KGSL_PROP_IS_LPAC_ENABLED`: async compute queues
      - more
  - `IOCTL_KGSL_SETPROPERTY` and `kgsl_ioctl_device_setproperty`
    - `struct kgsl_device_getproperty`
      - `KGSL_PROP_PWRCTRL`: global slumber/dvfs disable, lock to pwr level 0 (peak)
      - `KGSL_PROP_PWR_CONSTRAINT`: per-drawctx constraint to specific pwr level
      - `KGSL_PROP_DCVS_PROFILE`: dvfs profiles
  - `IOCTL_KGSL_GET_FAULT_REPORT` and `kgsl_ioctl_get_fault_report`
    - `struct kgsl_fault_report`, for `VK_KHR_device_fault`
- drawctx
  - per-VkQueue
  - `IOCTL_KGSL_DRAWCTXT_CREATE` and `kgsl_ioctl_drawctxt_create`
    - `struct kgsl_drawctxt_create`
      - `KGSL_CONTEXT_SAVE_GMEM`: ignored
      - `KGSL_CONTEXT_NO_GMEM_ALLOC`: required, skip shadow gmem
      - `KGSL_CONTEXT_CTX_SWITCH`: force ctx switch even when current, for debugging
      - `KGSL_CONTEXT_PREAMBLE`: required, userspace inits gpu state in each cmdbuf
      - `KGSL_CONTEXT_PER_CONTEXT_TS`: always on, per-drawctx seqnos in memstore
      - `KGSL_CONTEXT_USER_GENERATED_TS`: drawctx seqnos are user-providied
      - `KGSL_CONTEXT_NO_FAULT_TOLERANCE`: disable fault tolerance (no transparent skip nor replay)
      - `KGSL_CONTEXT_PWR_CONSTRAINT`: per-drawctx pwr constraint
      - `KGSL_CONTEXT_PRIORITY_MASK`: prio 1 (high) to 15 (low), default to 8
      - `KGSL_CONTEXT_IFH_NOP`: skip all cmds, for benchmarking cpu overhead
      - `KGSL_CONTEXT_SECURE`: protected
      - `KGSL_CONTEXT_NO_SNAPSHOT`: no devcoredump
      - `KGSL_CONTEXT_PREEMPT_STYLE_MASK`: default, ringbuffer, finegrain
      - `KGSL_CONTEXT_TYPE_MASK`: vk, gl, etc. for debugging
      - `KGSL_CONTEXT_INVALIDATE_ON_FAULT`: disable transparent skip on fault
      - `KGSL_CONTEXT_LPAC`: async compute
  - `IOCTL_KGSL_DRAWCTXT_DESTROY` and `kgsl_ioctl_drawctxt_destroy`
    - `struct kgsl_drawctxt_destroy`
- submit
  - `IOCTL_KGSL_GPU_COMMAND` and `kgsl_ioctl_gpu_command`, for hw cmds
    - `struct kgsl_gpu_command`
      - `flags`
        - `KGSL_CMDBATCH_SUBMIT_IB_LIST`: ignored
        - `KGSL_CMDBATCH_PROFILING`: writes submit timings to obj
      - `cmdlist`, `cmdsize`, and `numcmds` are an array of `kgsl_command_object` for IB1s
        - `gpuaddr` and `size` are IB1 addr and size
        - `offset` and `id` are legacy and are ignored
        - `flags`
          - `KGSL_CMDLIST_IB`: IB1
      - `objlist`, `objsize`, and `numobjs` are legacy except for `KGSL_OBJLIST_PROFILE`
      - `synclist`, `syncsize`, and `numsyncs` are an array of `kgsl_command_syncpoint`
        - `KGSL_CMD_SYNCPOINT_TYPE_TIMESTAMP` and `kgsl_cmd_syncpoint_timestamp`
          - wait on the specified drawctx/timestamp to retire
        - `KGSL_CMD_SYNCPOINT_TYPE_FENCE` and `kgsl_cmd_syncpoint_fence`
          - wait on the specified dma-fence
        - `KGSL_CMD_SYNCPOINT_TYPE_TIMELINE` and `kgsl_cmd_syncpoint_timeline`
          - wait on the specified kgsl timeline point
      - `context_id` is the drawctx
      - `timestamp` is for `KGSL_CONTEXT_USER_GENERATED_TS`
  - `IOCTL_KGSL_GPU_AUX_COMMAND` and `kgsl_ioctl_gpu_aux_command`, for sw cmds
    - `struct kgsl_gpu_aux_command`
  - `IOCTL_KGSL_RECURRING_COMMAND` and `kgsl_ioctl_recurring_command`
    - `struct kgsl_recurring_command`
  - legacy
    - `IOCTL_KGSL_SUBMIT_COMMANDS`
    - `IOCTL_KGSL_RINGBUFFER_ISSUEIBCMDS`
- alloc
  - `IOCTL_KGSL_GPUOBJ_ALLOC` and `kgsl_ioctl_gpuobj_alloc`
    - `struct kgsl_gpuobj_alloc`
      - `size`: obj size
      - `flags`
        - `KGSL_MEMFLAGS_SECURE`: protected mem
        - `KGSL_MEMFLAGS_USERMEM_MASK`: non-zero if imported
        - `KGSL_MEMTYPE_MASK`: for debugging and accounting
        - `KGSL_MEMALIGN_MASK`: iova alignment
        - `KGSL_MEMFLAGS_GPUREADONLY`: iommu read-only
        - `KGSL_CACHEMODE_MASK`: cpu cache mode, wc (default) or wb
        - `KGSL_MEMFLAGS_USE_CPU_MAP`: defer until mmap to use cpu addr as gpu iova
        - `KGSL_MEMFLAGS_IOCOHERENT`: cache coherent with cpu
        - `KGSL_MEMFLAGS_FORCE_32BIT`: force 32-bit iova
        - `KGSL_MEMFLAGS_VBO`: virtual bo, aka sparse
      - `va_len`: ignored
      - `mmap_size`: size for use with `mmap` (obj size plus optional guard)
      - `id`: obj id
      - `metadata_len`: user metadata
  - `IOCTL_KGSL_GPUOBJ_FREE` and `kgsl_ioctl_gpuobj_free`
    - `struct kgsl_gpuobj_free`
      - `KGSL_GPUOBJ_FREE_ON_EVENT` is deferred free
        - `KGSL_GPU_EVENT_TIMESTAMP` waits for drawctx/timestamp
        - `KGSL_GPU_EVENT_FENCE` waits for dma-fence
  - `IOCTL_KGSL_GPUOBJ_INFO` and `kgsl_ioctl_gpuobj_info`
    - `struct kgsl_gpuobj_info`
      - `id`: obj id to query
      - `gpuaddr`: iova, or 0 until mmap if `KGSL_MEMFLAGS_USE_CPU_MAP`
      - `flags`: obj flags
      - `size`: obj size
      - `va_len`: same as `mmap_size`
      - `va_addr`: legacy, always 0
  - `IOCTL_KGSL_GPUOBJ_IMPORT` and `kgsl_ioctl_gpuobj_import`
    - `struct kgsl_gpuobj_import`
      - `KGSL_USER_MEM_TYPE_DMABUF` and `kgsl_gpuobj_import_dma_buf`
      - `KGSL_USER_MEM_TYPE_ADDR` and `kgsl_gpuobj_import_useraddr`
  - `IOCTL_KGSL_GPUOBJ_SYNC` and `kgsl_ioctl_gpuobj_sync`
    - `struct kgsl_gpuobj_sync`
      - `KGSL_GPUMEM_CACHE_CLEAN`: flush cpu cache
      - `KGSL_GPUMEM_CACHE_INV`: invalidate cpu cache
      - `KGSL_GPUMEM_CACHE_FLUSH`: flush and invalidate cpu cache
      - `KGSL_GPUMEM_CACHE_RANGE`: honor bo range
      - nop if `KGSL_CACHEMODE_WRITECOMBINE`, `KGSL_MEMFLAGS_SECURE`, or `KGSL_MEMFLAGS_IOCOHERENT`
  - `IOCTL_KGSL_GPUOBJ_SET_INFO` and `kgsl_ioctl_gpuobj_set_info`, for debug aid
    - `struct kgsl_gpuobj_set_info`
      - update metadata and memtype
  - `IOCTL_KGSL_GPUMEM_BIND_RANGES` and `kgsl_ioctl_gpumem_bind_ranges`, for sparse
    - `struct kgsl_gpumem_bind_ranges`
  - legacy
    - `IOCTL_KGSL_GPUMEM_ALLOC` obsoleted by `IOCTL_KGSL_GPUOBJ_ALLOC`
    - `IOCTL_KGSL_GPUMEM_ALLOC_ID` obsoleted by `IOCTL_KGSL_GPUOBJ_ALLOC`
    - `IOCTL_KGSL_GPUMEM_FREE_ID` obsoleted by `IOCTL_KGSL_GPUOBJ_FREE`
    - `IOCTL_KGSL_GPUMEM_GET_INFO` obsoleted by `IOCTL_KGSL_GPUOBJ_INFO`
    - `IOCTL_KGSL_GPUMEM_SYNC_CACHE` obsoleted by `IOCTL_KGSL_GPUOBJ_SYNC`
    - `IOCTL_KGSL_GPUMEM_SYNC_CACHE_BULK` obsoleted by `IOCTL_KGSL_GPUOBJ_SYNC`
    - `IOCTL_KGSL_MAP_USER_MEM` obsoleted by `IOCTL_KGSL_GPUOBJ_IMPORT`
    - `IOCTL_KGSL_SHAREDMEM_FROM_PMEM` obsoleted by `IOCTL_KGSL_GPUOBJ_IMPORT`
    - `IOCTL_KGSL_SHAREDMEM_FREE` obsoleted by `IOCTL_KGSL_GPUOBJ_FREE`
    - `IOCTL_KGSL_SHAREDMEM_FLUSH_CACHE` obsoleted by `IOCTL_KGSL_GPUOBJ_SYNC`
    - `IOCTL_KGSL_CMDSTREAM_FREEMEMONTIMESTAMP_CTXTID` obsoleted by `IOCTL_KGSL_GPUOBJ_FREE`
- sync
  - each drawctx maintains 3 seqnos, aka timestamps
    - they are QUEUED, CONSUMED, and RETIRED
    - each submit is assigned a seqno
  - `IOCTL_KGSL_DEVICE_WAITTIMESTAMP_CTXTID` and `kgsl_ioctl_device_waittimestamp_ctxtid`, wait for RETIRED
    - `struct kgsl_device_waittimestamp_ctxtid`
  - `IOCTL_KGSL_TIMESTAMP_EVENT` and `kgsl_ioctl_timestamp_event`, create a sync fd signaled when RETIRED
    - `struct kgsl_timestamp_event`
  - legacy
    - `IOCTL_KGSL_CMDSTREAM_READTIMESTAMP_CTXTID` obsoleted by direct mmap of timestamps
    - `IOCTL_KGSL_SYNCSOURCE_CREATE` obsoleted as it works similar to the bad sw sync
    - `IOCTL_KGSL_SYNCSOURCE_DESTROY`
    - `IOCTL_KGSL_SYNCSOURCE_CREATE_FENCE`
    - `IOCTL_KGSL_SYNCSOURCE_SIGNAL_FENCE`
- timeline (similar to timeline drm syncobj; also backed by dma-fences)
  - `IOCTL_KGSL_TIMELINE_CREATE` and `kgsl_ioctl_timeline_create`
    - `struct kgsl_timeline_create`
  - `IOCTL_KGSL_TIMELINE_WAIT` and `kgsl_ioctl_timeline_wait`
    - `struct kgsl_timeline_wait`
  - `IOCTL_KGSL_TIMELINE_QUERY` and `kgsl_ioctl_timeline_query`
    - `struct kgsl_timeline_val`
  - `IOCTL_KGSL_TIMELINE_SIGNAL` and `kgsl_ioctl_timeline_signal`
    - `struct kgsl_timeline_signal`
  - `IOCTL_KGSL_TIMELINE_FENCE_GET` and `kgsl_ioctl_timeline_fence_get`
    - `struct kgsl_timeline_fence_get`
  - `IOCTL_KGSL_TIMELINE_DESTROY` and `kgsl_ioctl_timeline_destroy`
- counter
  - `IOCTL_KGSL_PERFCOUNTER_GET` and `adreno_ioctl_perfcounter_get`
    - `struct kgsl_perfcounter_get`
  - `IOCTL_KGSL_PERFCOUNTER_PUT` and `adreno_ioctl_perfcounter_put`
    - `struct kgsl_perfcounter_put`
  - `IOCTL_KGSL_PERFCOUNTER_QUERY` and `adreno_ioctl_perfcounter_query`
    - `struct kgsl_perfcounter_query`
  - `IOCTL_KGSL_PERFCOUNTER_READ` and `adreno_ioctl_perfcounter_read`
    - `struct kgsl_perfcounter_read`
  - `IOCTL_KGSL_PREEMPTIONCOUNTER_QUERY` and `adreno_ioctl_preemption_counters_query`
    - `struct kgsl_preemption_counters_query`
  - `IOCTL_KGSL_READ_CALIBRATED_TIMESTAMPS` and `adreno_ioctl_read_calibrated_ts`
    - `struct kgsl_read_calibrated_timestamps`

## Secure Context and Buffer

- init
  - `kgsl_mmu_bind -> kgsl_iommu_bind`
    - `iommu_probe_secure_context` sets up `gfx3d_secure`
  - more
- prop queries
  - `KGSL_PROP_SECURE_CTXT_SUPPORT` requires `ADRENO_CONTENT_PROTECTION` and
    `CONFIG_QCOM_SECURE_BUFFER`
  - `KGSL_PROP_SECURE_BUFFER_ALIGNMENT` returns `PAGE_SIZE`
  - `KGSL_PROP_GPU_SECURE_VA_SIZE` returns fixed secure iommu va size
  - `KGSL_PROP_GPU_SECURE_VA_INUSE` returns current total secure alloc size
- `KGSL_CONTEXT_SECURE`
  - when a submit is to a secure drawctx, `F_SECURE` is set
    - it adds `CP_SET_SECURE_MODE` to rb for the ib
- `KGSL_MEMFLAGS_SECURE`
  - `kgsl_allocate_secure` instead of `kgsl_alloc_pages`
    - `kgsl_alloc_page` calls `kgsl_alloc_secure` to alloc from buddy directly
    - `kgsl_lock_sgt` calls downstream-only `hyp_assign_table` to transfer
      from `VMID_HLOS` to `VMID_CP_PIXEL`
  - `kgsl_iommu_secure_map` instead of `kgsl_iommu_default_map`

## Snapshots

- `a3xx_snapshot`
- `a5xx_snapshot`
- `a6xx_snapshot`

## devfreq

- kgsl registers devfreq
  - `kgsl_devfreq_target` sets the next freq
    - `kgsl_pwrctrl_pwrlevel_change -> adreno_gpu_clock_set` sets the pwrlevel
      - `gen7_gmu_clock_set` sends `H2F_MSG_GX_BW_PERF_VOTE`
      - `gen8_hwsched_clock_set` also sends `H2F_MSG_GX_BW_PERF_VOTE`
      - `trace_kgsl_pwrlevel` emits `kgsl/kgsl_pwrlevel`
      - `KGSL_TRACE_GPU_FREQ` emits `power/gpu_frequency`
- kgsl does not register devfreq cooling, but its own
  `kgsl_thermal_of_cooling_device_register`
  - `kgsl_cooling_set_cur_state` sets the power state
    - `trace_kgsl_thermal_constraint` emits `kgsl/kgsl_thermal_constraint`
- kgsl registers `DEV_PM_QOS_MAX_FREQUENCY`
  - `pmqos_max_notifier_call`
    - `trace_kgsl_thermal_constraint` emits `kgsl/kgsl_thermal_constraint`
  - voters
    - devfreq `devfreq->user_max_freq_req`
    - kgsl's own `pwr->sysfs_thermal_req`
- `_adjust_pwrlevel` applies all the internal/external pwrlevel constraints
