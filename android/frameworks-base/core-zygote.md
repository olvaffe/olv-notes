# Android Zygote

## zygote

- zygote is a daemon that initializes Android runtime, forks the system server,
  and then waiting for connection
- When an app is launched, the system server asks zygote to spawn a new process
  and run the app.  Because the runtime has been initialized, the startup time
  is minimized.
- zygote is started by
  `/system/bin/app_process -Xzygote /system/bin --zygote --start-system-server`
- It will call
  `AndroidRuntime::start("com.android.internal.os.ZygoteInit", true)` defined by
  `libandroid_runtime.so`
  - In `startVm`, `JNI_CreateJavaVM` is called to create the VM (the same process)
  - In `startReg`, all native methods defined by the rumtime are reigserted to
    the VM
  - VM's `CallStaticVoidMethod` callback is called.  It is defined by
    `dalvik/vm/Jni.c:CALL_VIRTUAL` macro.  The callback will call to
    `dvmCallMethodV` and transition from C to Java.
- `com.android.internal.os.ZygoteInit.main`
  - `AndroidRuntime::start` runs the `main` method of the given class
  - it first creates a socket for connections (for process spawn)
  - it then preloads the runtime (common java classes for apps)
  - after forking the system server, it goes to sleep and listens for
    connections
- Spawning
  - zygote spawns app processes by calling `ZygoteConnection::runOnce`
    - it calls `forkAndSpecialize` to fork
    - parent calls `handleParentProc` quickly and sleeps again
    - child calls `handleChildProc` and never returns
      - `--runtime-init` is usually given, so `handleChildProc` calls
        `RuntimeInit::zygoteInit`
  - zygote spawns system server by calling `startSystemServer`
    - it calls `forkSystemServer` to fork
    - the parent returns
    - the child calls `handleSystemServerProcess` and never returns
      - `RuntimeInit::zygoteInit` is also called here
  - `RuntimeInit::zygoteInit` invokes `main` method of the given class
    - for apps, the class is `android.app.ActivityThread`
    - for system server, the class is `com.android.server.SystemServer`
- `ActivityManagerService` connects to zygote when there is an activity launched
  - it does so by calling `Process::start` with `android.app.ActivityThread`
    - the activity thread will talk back to AMS for the app's activity class
      name after spawned
  - for details, see `Process::startViaZygote`

## Old

- Class `Process`, `ZygoteConnection`, `ZygoteInit` and `RuntimeInit`
  - Call `Process::start` to start a new process (or thread if no zygote)
  - It sends `--runtime-init --setuid=xxx --setgid=xxx` to zygote.
  - `ZygoteConnection::runOnce` reads the options, does some checks, and forks the child.
  - Depending on whether `--runtime-init` is given, `RuntimeInit::zygoteInit` or
    `ZygoteInit::invokeStaticMain` is called.  Both methods requires a class
    name to start and throws `ZygoteInit.MethodAndArgsCaller` instead of
    returning to clear the stack frames.
  - `RuntimeInit::zygoteInit` runs the specified java class's main function
  - It calls `zygoteInitNative` to allow native functions like `onZygoteInit` to
    be executed.
- `ZygoteInit::main`
  - The Zygote.
  - It `startSystemServer` and `runSelectLoopMode`.
  - When a spawn request comes, it calls `ZygoteConnection::runOnce` and catch
    `ZygoteInit.MethodAndArgsCaller`.
  - The spawned system server starts from class
    `com.android.server.SystemServer` through `RuntimeInit::zygoteInit`.
  - `startSystemServer` is similar to `ZygoteConnection::runOnce`.  One
    important difference is that it skips the checks `runOnce` do.  They include
    security checks like restricted capabilities.
  - the default capabilities of system server is 121715744, which corresponds to

      CAP_KILL
      CAP_NET_BIND_SERVICE
      CAP_NET_BROADCAST
      CAP_NET_ADMIN
      CAP_NET_RAW
      CAP_SYS_MODULE
      CAP_SYS_BOOT
      CAP_SYS_RESOURCE
      CAP_SYS_TIME
      CAP_SYS_TTY_CONFIG
- app_process: AndroidRuntime, AndroidRuntime::start, JNI_CreateJavaVM,
  AndroidRuntime::startReg, (c -> jni -> java) com.android.internal.os.ZygoteInit::main
- In ZygoteInit main function,
  preloadClasses, preloadResources, startSystemServer, runSelectLoopMode
- startSystemServer spawns the system_server and logs "System server process blah has been created"
  It calls RuntimeInit.zygoteInit with args --runtime-init --nice-name=system_server \
  com.android.server.SystemServer
- zygote prints "Accepting command socket connections" and enters runSelectLoopMode.
  For each connection, a ZygoteConnection is created and its runOnce is called.
- zygote does not use binder! (see `/proc/<pid>/fd`)
  Thus, it does not call ProcessState!
- In activity manager's (part of system server) processNextBroadcast, it checks
  the existence of target process.  If no one exists, it calls
  startProcessLocked which finally calls Process.start("android.app.ActivityThread")
  to spawn a new process.
