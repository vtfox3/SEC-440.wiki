## Availability and Redundancy Problem areas in my system architecture:
1) **Problem:** Ports 53, 22, and 80 are open (though on VYOS 22 and 80 are filtered) 
  
    * **Solution:** Research Domain, SSH, and HTTP vulnerabilities and how to mitigate them. As these ports can't be closed, their vulnerabilities should be known and shut down as much as possible.  
[SSH hardening](https://securitytrails.com/blog/mitigating-ssh-based-attacks-top-15-best-security-practices)  
[HTTP hardening](https://geekflare.com/10-best-practices-to-secure-and-harden-your-apache-web-server/)  
[DNS bypass vulnerabilities and how to fix them](https://beyondsecurity.com/scan-pentest-network-vulnerabilities-dns-bypass-firewall-rulesudp-53.html) 
  
2) **Problem:** All network traffic is allowed through firewall.
  
    * **Solution:** Traffic filtering should be implemented to not allow specific traffic through the firewall.  
[Best Firewall Practices](https://securityskeptic.typepad.com/the-security-skeptic/firewall-best-practices-egress-traffic-filtering.html)
  
3) **Problem:** SQL databases on u1-u3 machines are vulnerable to vulnerabilities such as SQL injection
  
    * **Solution:** Research SQL security and known vulnerabilities, and implement best-security practices in order to lock down SQL.  
[Securing SQL](https://docs.microsoft.com/en-us/sql/relational-databases/security/securing-sql-server?view=sql-server-ver15)  
[Best Security Practices](https://www.computer.org/publications/tech-news/trends/everything-you-need-to-know-about-sql-server-security)  
[Vulnerabilities](https://owasp.org/www-community/attacks/SQL_Injection)