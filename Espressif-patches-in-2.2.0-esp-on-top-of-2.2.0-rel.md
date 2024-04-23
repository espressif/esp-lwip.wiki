| commit id | summary/ MR | Status |
|-----------|-------------|-----------------|
| 30a81229 | fix(ci): Remove invalid/non-unicode chars |  |
| fb088850 | feat(lwip):add fall back dns config in menuconfig |  |
| c7b503cf | lwip_debug: Fixed string format error in ip6 and napt |  |
| 4fff9b34 | dns: fix init with only ipv4 enabled |  |
| 78c47ff4 | bugfix for optimize tcp connection |  |
| f2066346 | napt: restore to the initial state in deinit |  |
| 9906dc6f | napt: Fix ip_portmap_add() to keep only one port mapping |  |
| 425890ac | napt: Fix clean compilation |  |
| 669e9d83 | napt: Fix IP forwarding when forward netif enable NAPT |  |
| d62fde77 | napt/stats: Move some napt counters to stats module |  |
| e85a48cf | ip_napt_maint: Fix timestamp overflow handling (2.1.3) |  |
| c07ad66b | napt: Fixes and improvements (2.1.3) |  |
| 4f9a4b0b | Add sbom descripton file for Software BOM |  |
| e522d469 | lwip/napt: Added necessary #include to lwip_napt.h |  |
| 47a651f1 | lwip/napt: Added option to enable or disable Port mapping in NAPT. |  |
| 88921379 | lwip: add LWIP ND6 config |  |
| d0576b4b | Fix: Added check to ensure safe restart of dhcp fine timer |  |
| 62c3824c | Fix print format issues repored for -Wformat |  |
| c423df50 | test: Fix test apps linux port alloc size |  |
| 9bf9d5e0 | lower the dhcp discover and request retry backoff time |  |
| fd43ff8a | ip6: add a hook for ip6 source address selection |  |
| 7468d3ff | netdb:fixed bug for getaddrinfo returns null when IPV4 mapped address |  |
| a9db3e51 | dhcp: Fix dhcp_fine_tmr() not to use netif after free |  |
| 6d9860ff | tcp_in/ooseq: Fix incorrect segment trim when FIN moved |  |
| 32d6e478 | netdb:fixed addrtype and length in gethostbyname |  |
| 5c8fe2d7 | lwip/napt: Added api to enable/disable napt based on lwip netif. |  |
| f8a09fa9 | dhcp: Fixed ondemand fine timer to allow more dhcp clients |  |
| 18e04a66 | Fixes d058bbbe to unref socket for both core-lock configs |  |
| 32637b56 | dhcp:init fine timer when dhcp start |  |
| a9d1c7a3 | lwip:optimization lwip ip6 reassembly timer |  |
| 812bb8c3 | optimization lwip ip4 reassembly timer |  |
| d45b8f18 | lwip:optimization lwip dns timer |  |
| 6a503a09 | reduce the DHCP Request timeout |  |
| 0921e239 | lwip:Bugfix for get ip fail when stress test |  |
| 0bd00d76 | lwip timer:optimization dhcp fine timer |  |
| 0ea5ca5d | tcp/close: Fix clean socket closure when lignering |  |
| 962742ea | tcp_in: Fix incomplete closure if linger active |  |
| e2af82e3 | ci: fix whitespaces in 0866f578 |  |
| b1c9cf33 | dhcp: Add dhcp state debug info |  |
| bd25dcfd | test/napt: Add unit test for IP forward with PBUF_REF | IDF-4797:  [P10207](https://savannah.nongnu.org/patch/?10207) |
| f464a0ed | napt: Fix PBUF_REF type to clone the pbuf before forwarding | IDF-4800 |
| 3e6dc315 | timeout: Add function for deinit system timers | IDF-4847:  [P10198](https://savannah.nongnu.org/patch/?10198), [P10013](https://savannah.nongnu.org/patch/?10013), [P10179](https://savannah.nongnu.org/patch/?10179), [B58817](https://savannah.nongnu.org/bugs/?58817) |
| bdc34b85 | sntp: Fix client receive KOD packet that make pool MEMP_SYS_TIMEOUT not be freed | IDF-4847:  [P10198](https://savannah.nongnu.org/patch/?10198), [P10013](https://savannah.nongnu.org/patch/?10013), [P10179](https://savannah.nongnu.org/patch/?10179), [B58817](https://savannah.nongnu.org/bugs/?58817) |
| 6a1cf041 | dns: Fix server_idx increasing to DNS_MAX_SERVERS and trigger the LWIP_ASSERT | IDF-4839 |
| c89a1b14 | tcp_in: Flag the pcb as closing if TCP_EVENT_CLOSED refused | IDF-4847:  [P10198](https://savannah.nongnu.org/patch/?10198), [P10013](https://savannah.nongnu.org/patch/?10013), [P10179](https://savannah.nongnu.org/patch/?10179), [B58817](https://savannah.nongnu.org/bugs/?58817) |
| 34a106da | slip: Fix SLIP RX linked list append. | IDF-4847:  [P10198](https://savannah.nongnu.org/patch/?10198), [P10013](https://savannah.nongnu.org/patch/?10013), [P10179](https://savannah.nongnu.org/patch/?10179), [B58817](https://savannah.nongnu.org/bugs/?58817) |
| 3677b8ce | tcp_in: Fix for potential segment overflow | IDF-4852 |
| 0c1e70d7 | nd6: Queue IPv6 packets while ND6 inprogress | IDF-4849 |
| 8f913cfe | arp: Return ERR_MEM on ARP queue full | IDF-4849 |
| 8cae3546 | ip_frag: Drop IPv6 packets larger than MTU | IDF-4846:  [P10199](https://savannah.nongnu.org/patch/?10199) |
| 4c1b9985 | sockets: Fix free-select-locked  after udp close | IDF-4794 |
| 3263bed2 | ip_frag: Drop IPv4 packets larger than MTU | IDF-4846:  [P10199](https://savannah.nongnu.org/patch/?10199) |
| 271d4323 | api_msg: Fixes for sock close from another thread | IDF-4794 |
| 4cbc102d | sockets: Fix potential race when socket is closed already | IDF-4794 |
| a828c121 | sockets: Fix select-waiter when socket closed abruptly | IDF-4794 |
| 4d7f02ec | ipv6: Support IPv4/IPv6 mapped PCBs | IDF-4845 |
| 5db9e1aa | autoip: Make max-conflics and rate-limit configurable | IDF-4843 |
| 7aa24336 | fix(ci): Add  CI fixes or ESP_DNS opts |  |
| 8769d793 | dns: Add API to clear dns cache | IDF-4839 |
| bca92d70 | dns: Support for fallback DNS server | IDF-4839 |
| 357db3ba | igmp/mld6: Add on-demand timers config | IDF-4837 |
| f03f1e42 | fix(dhcp_test): Fix TEST_LWIP_DHCP_OPTS not to check nr of Tx ARPs |  |
| 58266d4a | dhcp/test: Add dhcp option tests for platform hooks | IDF-4817:  [P10207](https://savannah.nongnu.org/patch/?10207), [P10194](https://savannah.nongnu.org/patch/?10194) |
| 4d23c093 | dhcp: Continuously try to rebind in t2 (if failed in t1) | IDF-4817:  [P10207](https://savannah.nongnu.org/patch/?10207), [P10194](https://savannah.nongnu.org/patch/?10194) |
| fc99586f | dhcp: Add post_init hook to allow skip discovery | IDF-4817:  [P10207](https://savannah.nongnu.org/patch/?10207), [P10194](https://savannah.nongnu.org/patch/?10194) |
| 275a8055 | ip_forward: Reset IP checksums only on netifs with CHECKSUM_GEN_IP |  |
| bd421e97 | fix(ci): additional CI fixes |  |
| a667ef4d | fix(ci): Fix lwipopts for the default builds |  |
| d0d44faf | napt: Add basic support for NAT by martin-ger | IDF-4800 |
| cfe26ae7 | ipv6: Add error check on joining incorrect multicast address | IDF-4799:  [P10199](https://savannah.nongnu.org/patch/?10199) |
| ec05aa9e | api_msg: Support sock close from another thread | IDF-4794 |
| 0be9f4ae | CI: lingering not fixed yet -> pass the test by less attempts |  |
| ad22b700 | fix cmake list append |  |
| 2c344c56 | fix: Ci extra format args... |  |
| 7ea66d7c | ci: Added simple CI check |  |
| 8bfbff19 | optimize add TCP ooseq buf timeout configuration |  |
| 497960c2 | Lwip:add TCP Fin2 timeout configuration |  |
| 8078776b | ci: Update esp-lwip's version to 2.2.0-esp |  |
