# Doomsday — VulnHub CTF Penetration Test Report

**Name:** Siti Zahirah Amirah
**Class:** L01-B04

**Lab:** Individual Active Activity — VulnHub "Doomsday"
**Target:** [Doomsday](https://www.vulnhub.com/entry/doomsday-1,413/)
**Due date:** 26/12/2026

---

## 1. Objective

To perform an unauthenticated penetration test against the VulnHub "Doomsday" virtual machine, enumerate exposed services, and attempt to retrieve the flag.

## 2. Lab Setup

### Victim (Target)
- VulnHub box "Doomsday", imported into Oracle VirtualBox
- Appears on the network as two VMs: `HereBeICBMs` (Doomsday CTF Doomsday Server) and `stheno` (Doomsday CTF Control Server)
- Target IP observed: `192.168.56.105`
- Web application identifies itself as **"The Stheno Corporation"**, with a doomsday-device countdown theme

![Doomsday Server VM console](screenshots/07-vbox-doomsday-server-login.png)
![Control Server VM console](screenshots/08-vbox-control-server-login.png)
![Homepage in browser](screenshots/09-browser-doomsday-countdown.png)

### Attacker
- Kali Linux VM, host `Zahirah1706`
- Network interface `eth1` on the `192.168.56.0/24` host-only network, attacker IP `192.168.56.103`
- Tools used: `nmap`, `gobuster`, `curl`, `arping`, `nc`

---

## 3. Methodology & Findings

### 3.1 Host Discovery
```
sudo nmap -sn -e eth1 192.168.56.0/24
```
Identified live hosts on the subnet, including the target at `.105` and a second host at `.107`.

![Host discovery scan](screenshots/01-host-discovery-nmap-sn.png)

### 3.2 Port Scanning
```
sudo nmap -Pn -sC -sV -p- -T4 192.168.56.105
```
| Port | State | Service |
|------|-------|---------|
| 22/tcp | open | SSH (OpenSSH 7.9p1 Debian) |
| 80/tcp | open | HTTP (Apache 2.4.38, "The Stheno Corporation") |
| 110/tcp | open | Banner responds like POP3 ("+OK POP3 server ready") but fingerprint is inconclusive |
| 30109/tcp | open | Unknown — custom service |

![Full port scan part 1](screenshots/02-port-scan-fullscan-part1.png)
![Full port scan part 2](screenshots/03-port-scan-fullscan-part2.png)

A scan of the second host (`192.168.56.107`) with `nmap -Pn -sC -sV --top-ports 1000` returned **all ports filtered** — no services reachable directly.

![Top-1000 scan on .107 — filtered](screenshots/06-top1000-scan-host107-filtered.png)

**Anomaly:** `arping` to `192.168.56.107` returned replies from **two different MAC addresses** (`08:00:27:9b:8b:e0` and `08:00:27:c4:fb:18`), suggesting either an ARP-level trick, a duplicate IP, or a second decoy host on the subnet.

![ARP anomaly on .107](screenshots/04-arp-anomaly-host107.png)
![Connectivity timeout to .107](screenshots/05-connectivity-host107-timeout.png)

### 3.3 Service Enumeration — Port 30109
```
nc -nv 192.168.56.105 30109
```
Returned a custom banner: `Verison Out Of Date` (note the misspelling of "Version" — likely an intentional clue left by the box author).

![nmap probe on port 30109](screenshots/11-port-30109-nmap-unidentified.png)
![nc banner grab on port 30109](screenshots/12-port-30109-nc-banner.png)

### 3.4 Web Enumeration — Port 80

**Homepage:** a "Doomsday Device" countdown page with a live, server-side-driven countdown timer, custom fonts, and `countdown.js`.

![index.php source — CSS/style block](screenshots/20-index-php-css-headn100.png)
![index.php source — full page incl. countdown script](screenshots/21-index-php-source-full.png)
![Page source showing countdown.js reference](screenshots/22-countdown-js-source.png)
![Homepage source — CSS alternate capture](screenshots/23-homepage-css-headn80.png)

Polling `index.php` in a loop and grepping the countdown value confirmed it genuinely decrements server-side (not just client-side JS):

![Countdown value polling loop](screenshots/19-countdown-value-polling.png)

`robots.txt` is not present:

![robots.txt 404](screenshots/10-curl-robots-404.png)

**Directory brute-force:**
```
gobuster dir -u http://192.168.56.105/ -w /usr/share/wordlists/dirb/common.txt -x php,txt,bak,old -t 20
```
| Path | Status | Notes |
|------|--------|-------|
| `/flag.php` | 200 | **69 bytes — not yet opened/read** |
| `/index.php` | 200 | Homepage |
| `/javascript/` | 301 → 403 | Directory listing blocked |
| `/login/` | 301 | Custom login portal |
| `/phpmyadmin/` | 301 | phpMyAdmin instance, live |
| `/resources/` | 301 | Open directory listing |

![Gobuster on root — flag.php discovered](screenshots/14-gobuster-root-flag-found.png)
![Gobuster on root — common wordlist](screenshots/17-gobuster-root-common.png)

**`/resources/`** — open directory listing exposes: `FONT.otf`, `LED.ttf`, `LEDBOLD.ttf`, `USER-M.ttf`, `USER-T.ttf`

![/resources/ open directory listing](screenshots/18-curl-resources-listing.png)

**`/login/`** — custom login form (`username`/`password` POST to `index.php`); invalid credentials return "Username/Password Does not exist". A separate gobuster run scoped to `/login/` found no additional hidden files beyond the standard `.htaccess`/`.htpasswd`.

![/login/ response headers](screenshots/24-curl-login-headers.png)
![/login/ login form HTML](screenshots/25-login-page-html.png)
![Gobuster on /login/ with extensions](screenshots/15-gobuster-login-with-ext.png)
![Gobuster on /login/ common wordlist](screenshots/16-gobuster-login-common.png)

**`/phpmyadmin/`** — confirmed live and reachable (HTTP 200, valid session cookies issued), login page loads normally in-browser. Not yet tested for default/weak credentials.

![/phpmyadmin/ response headers](screenshots/26-phpmyadmin-headers.png)
![/phpmyadmin/ login page in browser](screenshots/27-phpmyadmin-browser.png)

**`/javascript/`** — returns 403 Forbidden (directory listing disabled).

![/javascript/ 403 Forbidden](screenshots/13-curl-javascript-403.png)

---

## 4. Limitations

- `flag.php` was located via directory brute-forcing but **has not yet been opened/read** — this is the most promising next lead.
- Port `30109` returns a custom banner but the underlying service has not been identified or interacted with beyond the initial banner grab.
- The login portal at `/login/` has not been tested for SQL injection, default credentials, or brute-force.
- phpMyAdmin has not been tested for default/weak credentials or known CVEs for the detected version.
- The second host (`192.168.56.107`) is unreachable on all scanned ports from the attacker machine; the dual-MAC ARP anomaly has not been investigated further.
- Port `110`'s POP3-like banner has not been interacted with beyond the nmap service probe.

## 5. Next Steps

- [ ] Read the contents of `/flag.php`
- [ ] Interact further with port 30109 to identify the service
- [ ] Attempt default/common credentials on `/login/` and `/phpmyadmin/`
- [ ] Investigate the ARP anomaly on `192.168.56.107`
- [ ] Attempt to connect to port 110 with `nc`/`telnet` to confirm the service
