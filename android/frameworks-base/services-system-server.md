# Android `system_server`

## `system_server`

- `ZygoteInit.main`
  - `forkSystemServer -> handleSystemServerProcess -> zygoteInit -> RuntimeInit.applicationInit -> findStaticMain`
    - `className` is `com.android.server.SystemServer`
    - `cl.getMethod` looks for `main` method
  - forked process calls `MethodAndArgsCaller.run -> invoke -> SystemServer.main -> SystemServer.run`
- `SystemServer.run`
  - `startBootstrapServices`
  - `startCoreServices`
  - `startOtherServices`
  - `startApexServices`
