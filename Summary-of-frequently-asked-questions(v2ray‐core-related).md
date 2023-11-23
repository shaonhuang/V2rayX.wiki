# io read/write on closed pipe -- error log shows that

If the configuration is fine, it is likely to have something to do with your time setting, and the time difference of the Vmess protocol cannot exceed 90 seconds.

节点没问题的话很可能跟你的时间设定有关系，vmess协议时差不能超过90秒

解决方案：

> Windows 上Settings点击同步系统时间（其他操作系统同理）

[vmess-invalid-user](https://www.v2fly.org/guide/faq.html#vmess-invalid-user)

# Socks: Unknown Socks version: 67

Possible reason:

> You have enabled the Socks proxy but configured an HTTP proxy port number in the browser.

Solution:

> Configure an HTTP inbound proxy in V2Ray and point your browser settings to this proxy.

> Check Port mapping for the different kinds ports is correct.


可能的原因：

> 你开启的是 Socks 代理，但在浏览器中配置了 HTTP 代理。

解决方案：

> 在 V2Ray 中配置一个 HTTP 入站代理，然后把浏览器的设置指向这个代理。

[socks-unknown-socks-version-67](https://www.v2fly.org/guide/faq.html#socks-unknown-socks-version-67)