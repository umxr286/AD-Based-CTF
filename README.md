# AD-Based-CTF
This CTF Involved using a variety of tools and methods within the provided linux environment to find flags across 4 vulnerable Active Directory environments. These contain weaknesses that can be exploited via escalating privileges.

With Active Directory, there are 2 Machines that work together to make account management streamlined:

1. Windows Server
2. Domain Controller

In this case, the DC was provided its own credentials and portal.

Within the linux environment, 3 important files existed to aid the exploitation:

Passwords.txt
Usernames.txt
worldlist.txt

What was the Challenge?

While hacking into the DC would help me change the group policy and security rules, it felt very hard to break in even with all the methods I pursued...it was advanced level however.

In this repository, I will provide a documentation of what I did and what I learnt from a practical perspective.
