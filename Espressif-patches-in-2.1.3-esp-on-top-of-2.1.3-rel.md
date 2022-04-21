## List of commits on 2.1.3-esp

* on top of `2.1.3-rel` ([6ca936f6b588cee702c638eee75c2436e6cf75de](https://github.com/lwip-tcpip/lwip/commit/6ca936f6b588cee702c638eee75c2436e6cf75de)) `STABLE 2_1_3_RELEASE`

| commit id | summary/ MR | Status |
|-----------|-------------|-----------------|
| [2e7efc48](https://github.com/david-cermak/esp-lwip/commit/2e7efc48) | WIP: Temporarily break ipv6 zoning to pass IT_* tests | IDF-4856 |
| [22cae23c](https://github.com/david-cermak/esp-lwip/commit/22cae23c) | test/napt: Add unit test for IP forward with PBUF_REF | IDF-4797:  [PR13](https://github.com/lwip-tcpip/lwip/pull/13) |
| [a6c67f5d](https://github.com/david-cermak/esp-lwip/commit/a6c67f5d) | napt: Fix PBUF_REF type to clone the pbuf before forwarding | IDF-4800 |
| [87a4aa2d](https://github.com/david-cermak/esp-lwip/commit/87a4aa2d) | PPP: Add test exhibiting empty packet null-deref | IDF-4797:  [PR13](https://github.com/lwip-tcpip/lwip/pull/13) |
| [46d284ea](https://github.com/david-cermak/esp-lwip/commit/46d284ea) | PPP: Fix null-deref when processing wrong packet | IDF-4847:  [P10198](https://savannah.nongnu.org/patch/?10198), [P10013](https://savannah.nongnu.org/patch/?10013), [P10179](https://savannah.nongnu.org/patch/?10179), [B58817](https://savannah.nongnu.org/bugs/?58817) |
| [ac177623](https://github.com/david-cermak/esp-lwip/commit/ac177623) | dns: Add API to clear dns cache | IDF-4839 |
| [f0163d5a](https://github.com/david-cermak/esp-lwip/commit/f0163d5a) | timeout: Add function for deinit system timers | IDF-4847:  [P10198](https://savannah.nongnu.org/patch/?10198), [P10013](https://savannah.nongnu.org/patch/?10013), [P10179](https://savannah.nongnu.org/patch/?10179), [B58817](https://savannah.nongnu.org/bugs/?58817) |
| [142b21eb](https://github.com/david-cermak/esp-lwip/commit/142b21eb) | sntp: Fix client receive KOD packet that make pool MEMP_SYS_TIMEOUT not be freed | IDF-4847:  [P10198](https://savannah.nongnu.org/patch/?10198), [P10013](https://savannah.nongnu.org/patch/?10013), [P10179](https://savannah.nongnu.org/patch/?10179), [B58817](https://savannah.nongnu.org/bugs/?58817) |
| [230251b7](https://github.com/david-cermak/esp-lwip/commit/230251b7) | dns: Fix server_idx increasing to DNS_MAX_SERVERS and trigger the LWIP_ASSERT | IDF-4839 |
| [6d242aae](https://github.com/david-cermak/esp-lwip/commit/6d242aae) | tcp_in: Flag the pcb as closing if TCP_EVENT_CLOSED refused | IDF-4847:  [P10198](https://savannah.nongnu.org/patch/?10198), [P10013](https://savannah.nongnu.org/patch/?10013), [P10179](https://savannah.nongnu.org/patch/?10179), [B58817](https://savannah.nongnu.org/bugs/?58817) |
| [1a192d43](https://github.com/david-cermak/esp-lwip/commit/1a192d43) | dhcp: Add dhcp state debug info | IDF-4817:  [PR12](https://github.com/lwip-tcpip/lwip/pull/12), [P10194](https://savannah.nongnu.org/patch/?10194) |
| [70fdf906](https://github.com/david-cermak/esp-lwip/commit/70fdf906) | slip: Fix SLIP RX linked list append. | IDF-4847:  [P10198](https://savannah.nongnu.org/patch/?10198), [P10013](https://savannah.nongnu.org/patch/?10013), [P10179](https://savannah.nongnu.org/patch/?10179), [B58817](https://savannah.nongnu.org/bugs/?58817) |
| [ee4899bb](https://github.com/david-cermak/esp-lwip/commit/ee4899bb) | tcp_in: Fix for potential segment overflow | IDF-4852 |
| [fb4623a4](https://github.com/david-cermak/esp-lwip/commit/fb4623a4) | nd6: Queue IPv6 packets while ND6 inprogress | IDF-4849 |
| [b35d6385](https://github.com/david-cermak/esp-lwip/commit/b35d6385) | arp: Return ERR_MEM on ARP queue full | IDF-4849 |
| [6c65a09e](https://github.com/david-cermak/esp-lwip/commit/6c65a09e) | ip_frag: Drop IPv6 packets larger than MTU | IDF-4846:  [P10199](https://savannah.nongnu.org/patch/?10199) |
| [12bcb048](https://github.com/david-cermak/esp-lwip/commit/12bcb048) | ppp: Fix potential array overflow | IDF-4847:  [P10198](https://savannah.nongnu.org/patch/?10198), [P10013](https://savannah.nongnu.org/patch/?10013), [P10179](https://savannah.nongnu.org/patch/?10179), [B58817](https://savannah.nongnu.org/bugs/?58817) |
| [02048871](https://github.com/david-cermak/esp-lwip/commit/02048871) | sockets: Fix free-select-locked  after udp close | IDF-4794 |
| [afb13b4d](https://github.com/david-cermak/esp-lwip/commit/afb13b4d) | ip_frag: Drop IPv4 packets larger than MTU | IDF-4846:  [P10199](https://savannah.nongnu.org/patch/?10199) |
| [ca4c7662](https://github.com/david-cermak/esp-lwip/commit/ca4c7662) | api_msg: Fixes for sock close from another thread | IDF-4794 |
| [95d63b3e](https://github.com/david-cermak/esp-lwip/commit/95d63b3e) | sockets: Fix potential race when socket is closed already | IDF-4794 |
| [8188897e](https://github.com/david-cermak/esp-lwip/commit/8188897e) | sockets: Fix select-waiter when socket closed abruptly | IDF-4794 |
| [e98e90cb](https://github.com/david-cermak/esp-lwip/commit/e98e90cb) | ipv6: Support IPv4/IPv6 mapped PCBs | IDF-4845 |
| [2b38d2c8](https://github.com/david-cermak/esp-lwip/commit/2b38d2c8) | autoip: Make max-conflics and rate-limit configurable | IDF-4843 |
| [6a4b9f57](https://github.com/david-cermak/esp-lwip/commit/6a4b9f57) | dns: Support for fallback DNS server | IDF-4839 |
| [33e3d3eb](https://github.com/david-cermak/esp-lwip/commit/33e3d3eb) | igmp/mld6: Add on-demand timers config | IDF-4837 |
| [f978e87f](https://github.com/david-cermak/esp-lwip/commit/f978e87f) | dhcp: Add hook for appending extra client's request options | IDF-4817:  [PR12](https://github.com/lwip-tcpip/lwip/pull/12), [P10194](https://savannah.nongnu.org/patch/?10194) |
| [632ac61f](https://github.com/david-cermak/esp-lwip/commit/632ac61f) | dhcp/test: Add dhcp option tests for platform hooks | IDF-4817:  [PR12](https://github.com/lwip-tcpip/lwip/pull/12), [P10194](https://savannah.nongnu.org/patch/?10194) |
| [0633e7d1](https://github.com/david-cermak/esp-lwip/commit/0633e7d1) | dhcp: Continuously try to rebind in t2 (if failed in t1) | IDF-4817:  [PR12](https://github.com/lwip-tcpip/lwip/pull/12), [P10194](https://savannah.nongnu.org/patch/?10194) |
| [729d724c](https://github.com/david-cermak/esp-lwip/commit/729d724c) | dhcp: Set hostname for DISCOVER packets | IDF-4817:  [PR12](https://github.com/lwip-tcpip/lwip/pull/12), [P10194](https://savannah.nongnu.org/patch/?10194) |
| [73a92e31](https://github.com/david-cermak/esp-lwip/commit/73a92e31) | dhcp: Enable custom config for timeouts, thresholds, delays | IDF-4817:  [PR12](https://github.com/lwip-tcpip/lwip/pull/12), [P10194](https://savannah.nongnu.org/patch/?10194) |
| [14bba8e3](https://github.com/david-cermak/esp-lwip/commit/14bba8e3) | dhcp: Add post_init hook to allow skip discovery | IDF-4817:  [PR12](https://github.com/lwip-tcpip/lwip/pull/12), [P10194](https://savannah.nongnu.org/patch/?10194) |
| [319d4d3c](https://github.com/david-cermak/esp-lwip/commit/319d4d3c) | napt: Add basic support for NAT by martin-ger | IDF-4800 |
| [bc507222](https://github.com/david-cermak/esp-lwip/commit/bc507222) | ipv6: Add error check on joining incorrect multicast address | IDF-4799:  [P10199](https://savannah.nongnu.org/patch/?10199) |
| [72105e53](https://github.com/david-cermak/esp-lwip/commit/72105e53) | tcp: Make retransmission timeout (RTO) configurable | IDF-4798:  [P10197](https://savannah.nongnu.org/patch/?10197) |
| [0a9dad95](https://github.com/david-cermak/esp-lwip/commit/0a9dad95) | api_msg: Support sock close from another thread | IDF-4794 |
| [5f246f5f](https://github.com/david-cermak/esp-lwip/commit/5f246f5f) | ci: Add unit test suite to validate tcp state transitions | IDF-4797:  [PR13](https://github.com/lwip-tcpip/lwip/pull/13) |
| [4a2fb780](https://github.com/david-cermak/esp-lwip/commit/4a2fb780) | ci: Add github/lab build/run unit tests on linux | IDF-4797:  [PR13](https://github.com/lwip-tcpip/lwip/pull/13) |
| [08f1b41d](https://github.com/david-cermak/esp-lwip/commit/08f1b41d) | ci: Update esp-lwip's version to 2.1.3-esp | IDF-4797:  [PR13](https://github.com/lwip-tcpip/lwip/pull/13) |
| [dd27077a](https://github.com/david-cermak/esp-lwip/commit/dd27077a) | Fix compile error with GCC 8 in makefsdata | IDF-4797:  [PR13](https://github.com/lwip-tcpip/lwip/pull/13) |
