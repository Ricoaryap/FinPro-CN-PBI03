# Universitas X — Learning Management & Digital Classroom Network (Case Study 02)

**Course:** Computer Networks — Final Project  
**Program:** Undergraduate Information Systems | FIK UPN Veteran Jakarta  
**Platform:** Cisco Packet Tracer 9  

---

## 👥 Group Members (Group 3PBI)

| No | Name | NIM |
| :-: | :--- | :--- |
| 1 | Ignatius Gavrilla Reda | 2510512020 |
| 2 | Ahmad Nafis Ridho | 2510512048 |
| 3 | Rafael Christian Pramuditya | 2510512056 |
| 4 | Rania Lionar | 2510512085 |
| 5 | Rico Sandika Aryaputra | 2510512053 |

---

## 📦 Packet Tracer File & Quick Reference

* **Simulation File:** [`FinPro_CN_GROUP3PBI.pkt`](FinPro_CN_GROUP3PBI.pkt)
* **SSH Login (from `ADMIN-PC` `10.10.2.164`):** `ssh -l admin 10.10.2.161` | Password: `AdminUnivX2026`
* **Key Server IPs (Building A):**
  * **LMS:** `10.10.2.130` (`http://lms.univx.local` — VLAN 60)
  * **Content Server:** `10.10.2.131` (`http://content.univx.local` — VLAN 60)
  * **DHCP-DNS:** `10.10.2.132` (10 Pools + Internal DNS — VLAN 60)
  * **Public Portal (DMZ):** `10.10.2.146` (HTTP by IP — VLAN 70)
  * **Management (TFTP/Syslog):** `10.10.2.162` (VLAN 99)

---

## ✅ Evidence Manifest (`EV-01` – `EV-10`)

| Evidence ID | Requirement / Test | Description | File |
| :---: | :--- | :--- | :--- |
| **EV-01** | R-09 / T-08 | VLAN & Layer 3 SVI Status (`DIST-A` & `DIST-B`) | [View](evidence/EV-01_VLAN_SVI_Status.png) |
| **EV-02** | R-05 / T-04b | LACP EtherChannel Single-Link Failover (`82/83` replies) | [View](evidence/EV-02_LACP_EtherChannel_Failover.png) |
| **EV-03** | R-01, R-09 / T-08 | OSPF Area 0 Neighbor (`FULL`) & Routing Table | [View](evidence/EV-03_OSPF_Neighbor_Routes.png) |
| **EV-04** | R-06 / T-05 | Client `ipconfig /all` (DHCP Relay & Guest DNS `0.0.0.0`) | [View](evidence/EV-04_Client_DHCP_Relay_Guest_ZeroDNS.png) |
| **EV-05** | R-06 / T-01, T-05 | Centralized 10 DHCP Pools & DNS A-Records | [View](evidence/EV-05_Server_DHCP_Pools_DNS_Records.png) |
| **EV-06** | R-02 / T-02 | Extended SVI ACL Counters & Guest DMZ Isolation | [View](evidence/EV-06_SVI_ACLs_Guest_DMZ_Isolation.png) |
| **EV-07** | R-07 / T-06 | SSHv2 Access (`ADMIN-PC` Allowed vs. `STUDENT-A` Denied) | [View](evidence/EV-07_SSHv2_Admin_vs_Student.png) |
| **EV-08** | R-04, R-07 / T-10, T-11 | Local Device Logs (`show logging`) & TFTP Config Backups | [View](evidence/EV-08_Local_Logging_TFTP_Backups.png) |
| **EV-09** | R-10 / T-12 | WPA2-PSK Wireless AP Settings & VLAN Separation | [View](evidence/EV-09_WPA2_PSK_Wireless_Separation.png) |
| **EV-10** | R-01, R-02 / Sec 6.5 | Simulation Mode PDU Event List (`Successful` vs. `Failed`) | [View](evidence/EV-10_Simulation_Mode_PDU_Event_List.png) |
