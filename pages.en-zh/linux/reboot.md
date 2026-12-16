# reboot

## English

> Reboot the system.
> More information: <https://manned.org/reboot.8>.

- Reboot the system:

`reboot`

- Power off the system (same as `poweroff`):

`reboot --poweroff`

- Halt the system (same as `halt`):

`reboot --halt`

- Reboot immediately without contacting the system manager:

`reboot --force`

- Write the wtmp shutdown entry without rebooting the system:

`reboot --wtmp-only`

## 中文

> 重新启动系统。
> 更多信息：<https://manned.org/reboot.8>.

- 立即重新启动：

`reboot`

- 立即重启，而无需正常关闭：

`reboot -f`
