# Operation Pensieve Breach - 1 [383 pts]

**Category:** Forensics
**Solves:** 103

## Description
>The SOC of the Ministry of Magic received multiple critical alerts from the Domain Controller.<br><br>Everything seems to be out of control.<br><br><img src="https://heroctf.fr-par-1.linodeobjects.com/DC01-DCSync-meme.png" width="380"><br><br>It seems that a critical user has been compromised and is performing nasty magic using the DCsync spell.<br><br>You\re mandated to investigate the Principal Domain Controller event logs to find:<br>- sAMAccountName (lowercase) of the compromised account performing bad stuff.<br>- Timestamp of the beginning of the attack, format: DD/MM/YYYY-11:22:33 SystemTime.<br>- Source IP address used for this attack.<br>- The last legitimate IP used to login before the attack.<br><br>The findings have to be separated by a ";".<br><br>- [ministry_winevt.7z](https://heroctf.fr-par-1.linodeobjects.com/ministry_winevt.7z)<br><br>Here is an example flag format:<br><br>`Hero{john.stark;DD/MM/YYYY-11:22:33;127.0.0.1;127.0.0.1}`<br><br>Format: **`^Hero{\\S+}$`**<br>Author: **xThaz**

**Hint**
* -

## Solution

### Flag

