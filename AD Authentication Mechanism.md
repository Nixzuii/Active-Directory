**AD or Active Directory** is a central database of users, computers and groups. The server that stores these are called **Domain Controller (DC)**.

- **Authentication**: Proving who you are.
- **Authorization**: Proving what you can access.

AD never needs your actual password to travel across the network. When you set a password, AD stores a secret key derived from it (a hash). Both you and the DC can compute that key, so it acts as the shared secret that proves identity. Two protocols use this secret:

- **Kerberos**. The modern default protocol
- **NTLM**, the old fallback
