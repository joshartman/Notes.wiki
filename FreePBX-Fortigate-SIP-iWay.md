# Setting up a Fortigate for use with FreePBX to iWay SIP Trunks

## FreePBX

The default settings for the trunk in FreePBX. No need to change anything other than the username and password

## Fortigate

It is needed to disable all SIP helpers. Use the CLI.

### How to disable SIP-ALG (SIP Helper) on Fortinet

Open the Fortigate CLI from the dashboard. Enter the following commands in FortiGate’s CLI:

```
config system settings
set sip-expectation disable
set sip-nat-trace disable
reboot the device
```
After the device rebooted
```
config system session-helper
show // you need to find the entry for SIP, usually 12, but it may vary
delete 12 // or the number that you identified from the previous command
```
Create a new "Firewall Policy" rule:

![image](https://user-images.githubusercontent.com/6637577/215288723-ae8a8ce8-3931-48c1-bbb5-7332e0ceb28a.png)

Reboot the device and it should be ready.


