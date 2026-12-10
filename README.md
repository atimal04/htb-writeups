# Hack The Box writeups

Reports on retired Hack The Box machines, written in the format of a penetration test report: summary, enumeration, initial access, privilege escalation and remediation.

Only retired machines are published here, in line with the Hack The Box content policy.

| Machine | OS | Difficulty | Main techniques |
|---|---|---|---|
| [Forest](Forest/forest.md) | Windows (AD) | Easy | AS-REP roasting, BloodHound, DCSync |
| [Sauna](sauna/Sauna.md) | Windows (AD) | Easy | AS-REP roasting, Winlogon stored credentials, DCSync |
| [Garfield](Garfield/Garfield.md) | Windows (AD) | Hard | ACL abuse, RBCD, RODC golden ticket and KeyList attack |
| [Bounty](Bounty/bounty.md) | Windows | Easy | IIS web.config upload, JuicyPotato |
| [Grandpa](Grandpa/grandpa.md) | Windows | Easy | CVE-2017-7269 (IIS 6.0 WebDAV), SeImpersonate with Churrasco |
| [Nibbles](Nibbles/nibbles.md) | Linux | Easy | CVE-2015-6967 (Nibbleblog upload), sudo misconfiguration |
| [Inject](Inject/inject.md) | Linux | Easy | CVE-2022-22963 (Spring Cloud Function), Ansible playbook injection |
| [Vault](Vault/vault.md) | Linux | Medium | Pivoting across internal hosts, GPG-encrypted data |
