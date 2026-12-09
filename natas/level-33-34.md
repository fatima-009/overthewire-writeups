# Natas 33-34: Final Notes

**Overview**

*Natas 34 is the final level of the OverTheWire Natas series.*

Unlike the previous levels, there is no Natas 35 to compromise. The password obtained from Natas 33 is therefore the final credential in the Natas series.


### What I Learned

Completing the Natas series introduced several important web-security concepts:

- Inspecting HTML and server-side source code.

- Understanding HTTP requests, headers, cookies, and sessions.

- Manipulating parameters and authentication mechanisms.

- Identifying command-injection vulnerabilities.

- Exploiting SQL injection and blind SQL injection.

- Understanding PHP type juggling.

- Exploiting insecure file handling and path traversal.

- Understanding PHP object serialization and magic methods.

- Working with Perl CGI vulnerabilities.

- Understanding how Phar archives can interact with PHP deserialization.

- Using Burp Suite Repeater to modify and replay HTTP requests.

- Using Kali Linux tools such as PHP CLI and curl.


### Tools Used

> Kali Linux

> Burp Suite

> PHP CLI

> Browser Developer Tools

> curl

### Conclusion

Natas was a useful progression from basic web enumeration to more advanced server-side vulnerabilities.

The most important lesson I took from the final levels is to read the source code carefully and trace user-controlled input all the way to its final sink. Rather than focusing only on individual functions, it is important to understand how different pieces of an application interact.
