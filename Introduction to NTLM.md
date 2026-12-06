# Introduction to NTLM

**NTLM or New Technology LAN Manager** is an old Microsoft authentication protocol. It's only job is to answer one question: **"Are you really who you say you are?"**. It was built in the 1990s, before Kerberos became the default in Active Directory. It's still built into every Windows system today.

It lets a user prove their identity to a server without sending their password over the network. It does this with a challenge-response method, and uses the user's NTLM hash as the secret.
> **Analogy**: Imagine a bouncer who gives you a random math problem. You solve it using a secret formula only you and the bouncer's boss know, and hand back the answer. The bouncer never learns your formula, but can confirm you have it.

## NTLM Working Mechanism

**NTLM** uses 3 messages, we will often see it described as a "3-way handshake":

1. **Message 1 Negotiate:** The client says: *"I would like to login. Here is what I support."*
2. **Message 2 Challenge:** The server replies with a random 8-byte number (the challenge): *"Prove yourself using this."*
3. **Message 3 Authenticate:** The client encrypts the challenge using their NTLM hash and sends back the result (the response), along with their username and domain.
4. **Verification:** The server doesn't have the user's hash, so it passes the username. challenge, and response to the domain controller (DC). The DC looks up the user's hash, does the calculation, and compares:
   - **Match**: Access granted
   - **No match**: Access denied

```bash
Client                    Server                   Domain Controller
  |--- 1. "I want in" ----->|                              |
  |<-- 2. Random challenge -|                              |
  |--- 3. Response -------->|                              |
  |                         |--- "Is this valid?" -------->|
  |                         |<-- "Yes / No" ---------------|
  |<-- Access granted/denied|                              |
```

The key point is that the password never travels, and the challenge changes every time.

## Why is NTLM needed?

As we already know Kerberos has succeeded NTLM and now its is the default for every new Microsoft system. NTLM is still used even though it is depricated because Kerberos has requirements NTLM doesn't:

| **Situation** | **Why NTLM is used** |
| :--- | :--- |
| Connecting via IP address (`\\192.168.1.7`) | Kerberos needs a proper hostname |
| Workgroup computers (no domain) | No domain controller or Kerberos ticket system |
| DC unreachable | Kerberos needs to contact the DC for tickets |
| Legacy apps/devices | Old software, printers, and scanners only know NTLM |
| Kerberos failure | Windows falls back to NTLM automatically |

Basically, NTLM is the fallback that works almost anywhere, and that's also why it's hard to get rid of.

## NTLM Vulnerabilities

NTLM was designed in a simpler era, and it has design weaknesses. Here are the main ones at a high level:

1. **The hash is the password (Pass-the-Hash)**: NTLM authentication only needs the hash, not the actual password. If an attacker steals a hash from memory or from a database, they can log in as that user without ever cracking it.
2. **No server authentication**: In basic NTLM, the client proves itself to the server, but the server doesn't properly prove itself to the client. An attacker sitting in the middle can forward (relay) a victim's login to a different server and be treated as that victim.
3. **Offline cracking**: If an attacker captures the challenge and response (the Net-NTLM data), they can guess passwords offline, trying millions of candidates until one produces the same response. Weak passwords fall quickly.
4. **Weak cryptography**: The hash uses MD4 with no salt. Two users with the same password have the same hash, and modern hardware can test enormous numbers of guesses per second.
