### Testing Environment

#### virtual machine

https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/

#### virtual display driver

multiple monitors test for virtual machine.

https://kaanlabs.com/create-persistent-virtual-displays-in-windows-with-usbmmidd/

### C#'s Automaition

23H3's Taskbar is AppList window handle in the middle itself is there, but GetRegion from the window handle returns a smaller size than it looks.

AppList size from "TaskbarFrame"(Automation ID).

These frames do not have a window handle, this app get size from element of windows automation.

* `System.Windows.Automation` … high cpu usage.
* `Interop.UIAutomationClient` … good performance.

