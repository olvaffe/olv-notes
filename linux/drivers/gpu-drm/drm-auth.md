DRM Auth
========

## Userspace Evolution

- modern stack
  - each compositor receives a primary fd from logind
    - logind sets/drops master on vt switch
  - each client opens a render fd directly
- legacy DRI3 xorg
  - compositor is no different than the modern stack
  - each client receives a unique fd from compositor
    - it may be primary or render fd
    - if primary, it is pre-authenticated
      - client may still choose to open render fd itself
- legacy DRI2 xorg
  - compositor is no different than the modern stack
  - each client receives the primary path from compositor
    - client must open and auth the primary fd
    - client must use flinks instead of dma-bufs
- legacy pre-logind compositor
  - compositor opens the primary node directly
    - compositor sets/drops master on vt switch
- kernel view
  - modern stack
    - one `drm_file` and one `drm_master` per-compositor
    - one `drm_file` and no `drm_master` per-client
  - legacy DRI3 xorg
    - one `drm_file` and one `drm_master` per-compositor
    - as for clients,
      - if primary, one `drm_file` and shared `drm_master` per-client
      - if render, one `drm_file` and no `drm_master` per-client
  - legacy DRI2 xorg
    - one `drm_file` and one `drm_master` per-compositor
    - one `drm_file` and shared `drm_master` per-client
  - legacy pre-logind compositor
    - one `drm_file` and one `drm_master` per-compositor
