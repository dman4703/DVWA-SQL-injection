# DVWA- Weak Session IDs

Knowledge of a session ID is often the only thing required to access a site as a specific user after they have logged in, if that session ID is able to be calculated or easily guessed, then an attacker will have an easy way to gain access to user accounts without having to brute force passwords or find other vulnerabilities such as Cross-Site Scripting.

Objective: work out how the ID is generated and then infer the IDs of other system users.

## Security Level: Low

We are presented with a button that sets a new cookie called `dvwaSession` each time the button is clicked.

![alt text](pics/wsi_lowSec1.png)

Opening up Dev Tools and looking at the cookies tab, we see that the cookie is currently equal to 1:

![alt text](pics/wsi_lowSec2.png)

and clicking on the button increments the session ID by 1 each time:

![alt text](pics/wsi_lowSec3.png)

This indicates that the ID is simply an integer that increments by 1. We can thus infer that we are assigned `dvwaSession=n`, there are `n-1` other sessions/users. And it is likely that the very first session (`dvwaSession=1`) belongs to the system administrator.

## Security Level: Medium

![alt text](pics/wsi_medSec1.png)

This time the cookie does not have an immediately obvious pattern. Generating some cookies gives the following:

```
1771731634
1771731718
1771731725
1771731732
1771731739
1771731750
1771731757
```

Notice that only the last 3 digits change, and the IDs are strictly larger than the one before it. This is quite reminisicent of *time* passing, and indeed these cookies are Unix Timestamps - the number of seconds that have passed since January 1st, 1970.

To infer the ID of another system user, an attacker would just need to know roughly when that user logged in. Suppose an administrator logs in every morning around 8:00 AM. A plausabile attempt would be to convert 8:00 AM to 8:05 AM on that specific date into Unix timestamps. Five minutes is only 300 seconds. This means there are only 300 possible session IDs that could belong to the administrator during that window. From there, the attacker would brute-force the session.


## Security Level: High

This time, we are assigned a cookie that also does not change when the button is pressed. To gather meaningful information, we turn to Burp Suite's Sequencer tool to analyze the Raw `Set-Cookie` Headers. After intercepting the request (from pressing the button), we send it to the Sequencer:

![alt text](pics/wsi_highSec1.png)

We are able to extract the following tokens:

```
72f60ff980ec8d44dedd38bf3d56eeb0a07edf20
513be701f2b2891cbd52317c840f7e5c677c3280
5e03be85d8ef75eec18427225cb377e821d0d3f3
b050ea3b94bb7d4c6f3f45dd5dcc8eaa58b450f8
2ce5833818ffbc4325c6d88c9cdb07773771729e
2aacd44c1251be98a67ae84a2a7005123e661786
d3a7794c2111edba9422177e4480fcd786555d5d
c71a56c243a980742e9bb6331f1563801f1891cb
dc7b77ec8b398efe86a97d2650eca72c16e4b74b
10e07b17fc3ba9f0200c7f68524b87fbac8c31e2
```

These IDs are 40 characters long and alphanumeric. They are very likely SHA-1 hashes. Cracking the hashes with `john` shows that an incrementing integer is used as the ID, just like in the low level. An attacker can exploit the high security level by configuring Burp Suite Intruder with a sequential numbers payload to guess the underlying integer-based user IDs. By applying a hash payload processing rule, the tool automatically hashes each number before injecting it into the session cookie, revealing valid hijacked sessions through changes in the HTTP response lengths.

## Security Level: Impossible

The cookie value should not be predictable at this level - As well as the extra flags, the cookie is being tied to the domain and the path of the challenge. 