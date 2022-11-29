The following [link](https://community.nethserver.org/t/domain-login-error-after-windows-11-22h2-update/20725/30) helped to get it working with a workaround.

Here is a short summary of what to do:

Found a work around for now:

Local Security Policy> Local Policies> Security Options> Network security: Configure encryption types allowed for Kerberos Check only DES_CBC_CRC and DES_CBC_MD5

Credit: u/cjbarone/ - [https://www.reddit.com/r/windowsinsiders/comments/t1f7hu/cannot_connect_to_samba_ad_dc_on_windows_11_dev/ 33](https://www.reddit.com/r/windowsinsiders/comments/t1f7hu/cannot_connect_to_samba_ad_dc_on_windows_11_dev/)