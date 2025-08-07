To create a hang report (aka spin dump), first create an infinite loop or deadlock that blocks the main thread.

```obj-c
- (IBAction)hangApp:(id)sender {
    NSLock *lock = [[NSLock alloc] init];
    [lock lock];
    [lock lock];
}
```

The most reliable way to generate a hang report is to create an xcarchive (Build > Archive) and copy it to another machine. For some reason, macOS doesn't seem to like creating hang reports for applications built on the current machine. If the app hasn't been signed, you'll need to allow it to run by disabling Gatekeeper.

```bash
xattr -dr com.apple.quarantine /path/to/Application.app
```

Verify that macOS thinks the application has hung by opening the Force Quit Applications window with `⌘ + ⌥ + ESC`

<img width="450" height="425" alt="Screenshot 2025-08-07 at 8 25 42 AM" src="https://github.com/user-attachments/assets/f0b71ba8-1f21-451d-95ef-8121761055bd" />

Force quit the app and choose `Report` to generate a `.hang` report. The hang report will contain a `Heaviest stack for the main thread of the target process` which is what we're interested in. The hang report can be found in `/Library/Logs/DiagnosticReports`. The following is a trimmed version of what this report will look like.

```
Date/Time:        2025-08-07 08:16:17.005 -0400
End time:         2025-08-07 08:16:18.800 -0400
OS Version:       macOS 15.5 (Build 24F74)
Architecture:     arm64e
Report Version:   60
Incident Identifier: 34B701EB-3696-41EB-8CEE-4D87227EBFB3
Share With Devs:  Yes

Data Source:      Stackshots
Shared Cache:     D7397D7F-8DF9-3920-81A7-C0A144BE9C51 slid base address 0x186be0000, slide 0x6be0000 (System Primary)
Shared Cache:     CA9782E8-A954-3134-81A4-A7C6CB9CA2BD slid base address 0x188b4c000, slide 0x8b4c000 (DriverKit)
Shared Cache:     6E28F2B9-5B29-30C6-AF7C-47D23BF9EC34 slid base address 0x7ff814a24000, slide 0x14a24000 (Rosetta)

Command:          BugSplatTest-macOS-UIKit-ObjC
Path:             /Users/USER/Desktop/*/BugSplatTest-macOS-UIKit-ObjC.app/Contents/MacOS/BugSplatTest-macOS-UIKit-ObjC
Identifier:       com.bugsplat.BugSplatTest-macOS-UIKit-ObjC
Version:          1.0 (1)
Is First Party:   No
Beta Identifier:  EDB7ACBB-593C-5026-A709-1A8309A420DA
Architecture:     arm64
PID:              27770
Time Since Fork:  49s
Deadlocked:       1 thread - Thread 0x84d27d DispatchQueue "com.apple.main-thread"(1)

Event:            hang
Duration:         1.80s
Steps:            18 (100ms sampling interval)

Hardware model:   Mac14,9
Active cpus:      10
Memory size:      16 GB
HW page size:     16384
VM page size:     16384
Shared cache residency: 17.33% (813.44 MB / 4694.53 MB)

Time Since Boot:  1764636s
Time Awake Since Boot: 269328s
Time Since Wake:  1669s

Fan speed:        0 rpm
Total CPU Time:   2.922s (6.5G cycles, 10.2G instructions, 0.63c/i)
Advisory levels:  Battery -> 1, User -> 2, ThermalPressure -> 0, Combined -> 1
Free disk space:  19.58 GB/460.43 GB, low space threshold 3072 MB
Vnodes Available: 70.07% (175734/250796)
Models:           none

Deadlock:         BugSplatTest-macOS-UIKit-ObjC [27770] [unique pid 625705] thread 0x84d27d DispatchQueue "com.apple.main-thread"(1) -> BugSplatTest-macOS-UIKit-ObjC [27770] [unique pid 625705] thread 0x84d27d DispatchQueue "com.apple.main-thread"(1)
Blocked by Deadlock: 1 task - BugSplatTest-macOS-UIKit-ObjC [27770] [unique pid 625705]

Preferred User Language: en-US
Country Code:     US
OS Cryptex File Extents: 4363
Network mount:    (smbfs) blocking thread 0x84b7b3


--------------------------------------------------
Timeline format: stacks are sorted chronologically
Use -i and -heavy to re-report with count sorting
--------------------------------------------------


Heaviest stack for the main thread of the target process:
  18  start + 6076 (dyld + 27544) [0x186cb2b98]
  18  NSApplicationMain + 880 (AppKit + 17244) [0x18b02d35c]
  18  -[NSApplication run] + 520 (AppKit + 187532) [0x18b056c8c]
  18  -[NSApplication _handleEvent:] + 60 (AppKit + 6124588) [0x18b60042c]
  18  -[NSApplication(NSEventRouting) sendEvent:] + 1504 (AppKit + 10322736) [0x18ba01330]
  18  -[NSWindow(NSEventRouting) sendEvent:] + 288 (AppKit + 1444112) [0x18b189910]
  18  -[NSWindow(NSEventRouting) _reallySendEvent:isDelayedEvent:] + 492 (AppKit + 1445060) [0x18b189cc4]
  18  -[NSWindow(NSEventRouting) _handleMouseDownEvent:isDelayedEvent:] + 3664 (AppKit + 1920084) [0x18b1fdc54]
  18  -[NSControl mouseDown:] + 492 (AppKit + 1924600) [0x18b1fedf8]
  18  -[NSButtonCell trackMouse:inRect:ofView:untilMouseUp:] + 580 (AppKit + 1927500) [0x18b1ff94c]
  18  -[NSCell trackMouse:inRect:ofView:untilMouseUp:] + 144 (AppKit + 1927892) [0x18b1ffad4]
  18  NSControlTrackMouse + 1492 (AppKit + 1929428) [0x18b2000d4]
  18  -[NSButtonCell _sendActionFrom:] + 96 (AppKit + 1940264) [0x18b202b28]
  18  -[NSCell _sendActionFrom:] + 204 (AppKit + 1940524) [0x18b202c2c]
  18  __26-[NSCell _sendActionFrom:]_block_invoke + 100 (AppKit + 1940740) [0x18b202d04]
  18  -[NSControl sendAction:to:] + 72 (AppKit + 1940928) [0x18b202dc0]
  18  -[NSApplication(NSResponder) sendAction:to:from:] + 560 (AppKit + 1941536) [0x18b203020]
  18  ??? (BugSplatTest-macOS-UIKit-ObjC + 3368) [0x10016cd28]
  18  _pthread_mutex_firstfit_lock_slow + 220 (libsystem_pthread.dylib + 6208) [0x18704d840]
  18  __psynch_mutexwait + 8 (libsystem_kernel.dylib + 14492) [0x18701389c]
 *18  psynch_mtxcontinue + 0 (com.apple.kec.pthread + 9968) [0xfffffe000bcfda30]


Process:          BugSplatTest-macOS-UIKit-ObjC [27770] [unique pid 625705]
UUID:             DC2AFAC7-2204-3A4D-8AFD-92D6C58C799B
Path:             /Users/USER/Desktop/*/BugSplatTest-macOS-UIKit-ObjC.app/Contents/MacOS/BugSplatTest-macOS-UIKit-ObjC
Identifier:       com.bugsplat.BugSplatTest-macOS-UIKit-ObjC
Version:          1.0 (1)
Is First Party:   No
Beta Identifier:  EDB7ACBB-593C-5026-A709-1A8309A420DA
Shared Cache:     D7397D7F-8DF9-3920-81A7-C0A144BE9C51 slid base address 0x186be0000, slide 0x6be0000 (System Primary)
Architecture:     arm64
Footprint:        17.24 MB
Time Since Fork:  49s
Num samples:      18 (1-18)
CPU Time:         0.007s (18.0M cycles, 14.9M instructions, 1.20c/i)
Num threads:      4
Note:             1 idle work queue thread omitted
Deadlocked:       1 thread - Thread 0x84d27d DispatchQueue "com.apple.main-thread"(1)

  Thread 0x84d27d    DispatchQueue "com.apple.main-thread"(1)    18 samples (1-18)    priority 47 (base 47)
  <thread QoS user interactive (requested user interactive, promote user interactive), process unclamped, process received importance donation from WindowServer [402], process received importance donation from distnoted [580], IO tier 0>
  18  start + 6076 (dyld + 27544) [0x186cb2b98] 1-18
    18  NSApplicationMain + 880 (AppKit + 17244) [0x18b02d35c] 1-18
      18  -[NSApplication run] + 520 (AppKit + 187532) [0x18b056c8c] 1-18
        18  -[NSApplication _handleEvent:] + 60 (AppKit + 6124588) [0x18b60042c] 1-18
          18  -[NSApplication(NSEventRouting) sendEvent:] + 1504 (AppKit + 10322736) [0x18ba01330] 1-18
            18  -[NSWindow(NSEventRouting) sendEvent:] + 288 (AppKit + 1444112) [0x18b189910] 1-18
              18  -[NSWindow(NSEventRouting) _reallySendEvent:isDelayedEvent:] + 492 (AppKit + 1445060) [0x18b189cc4] 1-18
                18  -[NSWindow(NSEventRouting) _handleMouseDownEvent:isDelayedEvent:] + 3664 (AppKit + 1920084) [0x18b1fdc54] 1-18
                  18  -[NSControl mouseDown:] + 492 (AppKit + 1924600) [0x18b1fedf8] 1-18
                    18  -[NSButtonCell trackMouse:inRect:ofView:untilMouseUp:] + 580 (AppKit + 1927500) [0x18b1ff94c] 1-18
                      18  -[NSCell trackMouse:inRect:ofView:untilMouseUp:] + 144 (AppKit + 1927892) [0x18b1ffad4] 1-18
                        18  NSControlTrackMouse + 1492 (AppKit + 1929428) [0x18b2000d4] 1-18
                          18  -[NSButtonCell _sendActionFrom:] + 96 (AppKit + 1940264) [0x18b202b28] 1-18
                            18  -[NSCell _sendActionFrom:] + 204 (AppKit + 1940524) [0x18b202c2c] 1-18
                              18  __26-[NSCell _sendActionFrom:]_block_invoke + 100 (AppKit + 1940740) [0x18b202d04] 1-18
                                18  -[NSControl sendAction:to:] + 72 (AppKit + 1940928) [0x18b202dc0] 1-18
                                  18  -[NSApplication(NSResponder) sendAction:to:from:] + 560 (AppKit + 1941536) [0x18b203020] 1-18
                                    18  ??? (BugSplatTest-macOS-UIKit-ObjC + 3368) [0x10016cd28] 1-18
                                      18  _pthread_mutex_firstfit_lock_slow + 220 (libsystem_pthread.dylib + 6208) [0x18704d840] 1-18
                                        18  __psynch_mutexwait + 8 (libsystem_kernel.dylib + 14492) [0x18701389c] 1-18
                                         *18  psynch_mtxcontinue + 0 (com.apple.kec.pthread + 9968) [0xfffffe000bcfda30] (blocked by turnstile waiting for this thread - part of a deadlock) 1-18

  Thread 0x84d2a2    18 samples (1-18)    priority 31 (base 31)
  <thread QoS default (requested default), process unclamped, process received importance donation from WindowServer [402], process received importance donation from distnoted [580], IO tier 0>
  18  thread_start + 8 (libsystem_pthread.dylib + 7040) [0x18704db80] 1-18
    18  _pthread_start + 136 (libsystem_pthread.dylib + 27660) [0x187052c0c] 1-18
      18  exception_server_thread + 180 (CrashReporter + 56120) [0x100225b38] 1-18
        18  mach_msg + 24 (libsystem_kernel.dylib + 4008) [0x187010fa8] 1-18
          18  mach_msg_overwrite + 484 (libsystem_kernel.dylib + 38756) [0x187019764] 1-18
            18  mach_msg2_trap + 8 (libsystem_kernel.dylib + 3124) [0x187010c34] 1-18
             *18  ??? (kernel.release.t6020 + 258504) [0xfffffe00087d71c8] 1-18

  Thread 0x84d2a3    Thread name "com.apple.NSEventThread"    18 samples (1-18)    priority 46 (base 46)    cpu time 0.007s (18.0M cycles, 14.9M instructions, 1.20c/i)
  <thread QoS user interactive (requested user interactive), process unclamped, process received importance donation from WindowServer [402], process received importance donation from distnoted [580], IO tier 0>
  18  thread_start + 8 (libsystem_pthread.dylib + 7040) [0x18704db80] 1-18
    18  _pthread_start + 136 (libsystem_pthread.dylib + 27660) [0x187052c0c] 1-18
      18  _NSEventThread + 140 (AppKit + 1435644) [0x18b1877fc] 1-18
        18  CFRunLoopRunSpecific + 572 (CoreFoundation + 502872) [0x18713bc58] 1-18
          18  __CFRunLoopRun + 1208 (CoreFoundation + 505752) [0x18713c798] 1-18
            18  __CFRunLoopServiceMachPort + 160 (CoreFoundation + 511612) [0x18713de7c] 1-18
              18  mach_msg + 24 (libsystem_kernel.dylib + 4008) [0x187010fa8] 1-18
                18  mach_msg_overwrite + 484 (libsystem_kernel.dylib + 38756) [0x187019764] 1-18
                  18  mach_msg2_trap + 8 (libsystem_kernel.dylib + 3124) [0x187010c34] 1-18
                   *18  ??? (kernel.release.t6020 + 258504) [0xfffffe00087d71c8] 1-18

  Binary Images:
           0x10016c000 -        0x100177fff  com.bugsplat.BugSplatTest-macOS-UIKit-ObjC 1.0 (1) <DC2AFAC7-2204-3A4D-8AFD-92D6C58C799B>             /Users/USER/Desktop/*/BugSplatTest-macOS-UIKit-ObjC.app/Contents/MacOS/BugSplatTest-macOS-UIKit-ObjC
           0x100218000 -        0x100247fff  com.microsoft.CrashReporter 1.12.0 (1.12.0)        <A6CF3611-D1FA-31D3-AA84-3BDA9D87C3EA>             /Users/USER/Desktop/*/BugSplatTest-macOS-UIKit-ObjC.app/Contents/Frameworks/CrashReporter.framework/Versions/A/CrashReporter
           0x186cac000 -        0x186d474cf  dyld (1285.19)                                     <9CF0401A-A938-389E-A77D-9E9608076CCF>             /usr/lib/dyld
           0x187010000 -        0x18704b653  libsystem_kernel.dylib (11417.121.6)               <60485B6F-67E5-38C1-AEC9-EFD6031FF166>             /usr/lib/system/libsystem_kernel.dylib
           0x18704c000 -        0x187058a47  libsystem_pthread.dylib (536)                      <647B91FC-96D3-3BBB-AF08-970DF45257C8>             /usr/lib/system/libsystem_pthread.dylib
           0x1870c1000 -        0x1875fffff  com.apple.CoreFoundation 6.9 (3502.1.401)          <DF489A59-B4F6-32B8-9BB4-9B832960AA52>             /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
           0x18b029000 -        0x18c4bac7f  com.apple.AppKit 6.9 (2575.60.5)                   <5D0DA1BD-412C-3ED8-84E9-40CA62FE7B42>             /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   *0xfffffe0008798000 - 0xfffffe0009097fff  kernel.release.t6020 (11417.121.6)                 <E573DECF-AF89-32CC-9CC2-A08B157C4825>__TEXT_EXEC  /System/Library/Kernels/kernel.release.t6020
   *0xfffffe000bcfb340 - 0xfffffe000bd01037  com.apple.kec.pthread (536)                        <6FEEDCE7-2184-3192-B98E-F71DE2AD4BF5>__TEXT_EXEC  com.apple.kec.pthread
```