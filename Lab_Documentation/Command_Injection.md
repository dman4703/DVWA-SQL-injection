# DVWA - Command Injection

The purpose of the command injection attack is to inject and execute commands specified by the attacker in the vulnerable application. In situation like this, the application, which executes unwanted system commands, is like a pseudo system shell, and the attacker may use it as any authorized system user. However, commands are executed with the same privileges and environment as the web service has. Command injection attacks are possible in most cases because of lack of correct input data validation, which can be manipulated by the attacker (forms, cookies, HTTP headers etc.). The syntax and commands may differ between the Operating Systems (OS), such as Linux and Windows, depending on their desired actions. This attack may also be called "Remote Command Execution (RCE)".

## Security Level: Low

![alt text](pics/ci_lowSec1.png)

We are presented with an input form, which prompts for an IP. The output is identical to that of running `ping` on the terminal. Out of due diligince and to not waste time, we use `&&` to chain an input. This is successful:

```
127.0.0.1 && echo "------" && whoami && hostname
```

![alt text](pics/ci_lowSec2.png)

## Security Level: Medium

The `&&` operator no longer works. However, `&&` is not the only operator. There is also `;`, `||`, `|`, and `&`. We will try `&`:

![alt text](pics/ci_medSec1.png)

The `||` also works:

![alt text](pics/ci_medSec2.png)

## Security Level: High

None of the operators work now; it seems like they are being blacklisted. We will instead intercept the request with burp and inject a newline character into the request body.

After intercepting the request, we can see:

```
POST /vulnerabilities/exec/ HTTP/1.1
Host: localhost:4280
Content-Length: 26
Cache-Control: max-age=0
sec-ch-ua: "Chromium";v="145", "Not:A-Brand";v="99"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
Accept-Language: en-US,en;q=0.9
Origin: http://localhost:4280
Content-Type: application/x-www-form-urlencoded
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Referer: http://localhost:4280/vulnerabilities/exec/
Accept-Encoding: gzip, deflate, br
Cookie: PHPSESSID=7902bd8724f5b9a630bf3fcb8845a32d; security=high
Connection: keep-alive

ip=127.0.0.1&Submit=Submit
```

We send it to Repeater (updates the `Content-Length` header automatically), and change `ip=127.0.0.1` to `ip=127.0.0.1%0Awhoami`. Here , `%0A` is the URL-encoded hex value for the Line Feed (LF) character (`\n`). When the server decodes this input, it receives `127.0.0.1`, followed by a generic "Enter" key press (the newline), followed by `whoami`. The shell interprets the newline as the end of the first command (`ping`) and immediately executes the next command (`whoami`) on the following line. This exploit is possible because the source code is blacklisting; it does not blacklist all command serparators.

![alt text](pics/ci_highSec1.png)

> Another solution is to check the source code/iteratively test inputs to figure out that the `|` operator was not correctly blacklisted, thus can be exploited

> Another solution is to use a vulnerability scanner such as [OWASP ZAP](https://www.zaproxy.org/) or a fuzzer like Fuzz [Faster U Fool](https://github.com/ffuf/ffuf).

## Security Level: Impossible

In the impossible level, the challenge has been re-written, only to allow a very stricted input. If this doesn't match and doesn't produce a certain result, it will not be allowed to execute. Rather than "black listing" filtering (allowing any input and removing unwanted), this uses "white listing" (only allow certain values).