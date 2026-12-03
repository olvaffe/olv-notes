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

## Master

- on modern stack, logind shares a `drm_file` and a `drm_master` with each
  compositor
  - first `drm_open_helper` call becomes master automatically
    - `drm_file_alloc` allocs the `drm_file`
    - `drm_master_open` calls `drm_new_set_master`
      - `fpriv->master` points to the new `drm_master`
      - `fpriv->is_master` is set
      - `fpriv->authenticated` is set
      - `drm_set_master` sets `dev->master`
  - on vt swtich, logind calls `drm_dropmaster_ioctl`
    - `drm_is_current_master_locked` returne true
    - `drm_drop_master` resets `dev->master`
  - depending on if the new vt has a `drm_file` already,
    - if not, `drm_open_helper` call becomes master again
      - because logind has dropped master for the old vt
    - if yes, `drm_setmaster_ioctl`
      - `drm_set_master` sets `dev->master`
- on modern stack, each client has a `drm_file` and no `drm_master`
  - because it opens the render node
- on legacy dri2/dri3, each client has a `drm_file` but it may share
  `drm_master` with the compositor
  - this happens when the client uses primary node (always on dri2; uncommon
    on dri3) and the compositor is already the master (always)
    - `drm_open_helper` still calls `drm_master_open`
    - `drm_master_get` refs the existing master
    - comparing to `drm_new_set_master`,
      - `fpriv->master` points to the existing `drm_master`
      - `fpriv->is_master` is not set
      - `fpriv->authenticated` is not set
  - on dri2, client needs to authenticate
    - client calls `drm_getmagic`
    - compositor calls `drm_authmagic`
      - `file->authenticated` is set
