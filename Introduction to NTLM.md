# Introduction to NTLM

**NTLM or New Technology LAN Manager** is an old Microsoft authentication protocol. It's only job is to answer one question: **"Are you really who you say you are?"**. It was built in the 1990s, before Kerberos became the default in Active Directory. It's still built into every Windows system today.

It lets a user prove their identity to a server without sending their password over the network. It does this with a challenge-response method, and uses the user's NTLM hash as the secret.
> **Analogy**: Imagine a bouncer who gives you a random math problem. You solve it using a secret formula only you and the bouncer's boss know, and hand back the answer. The bouncer never learns your formula, but can confirm you have it.
