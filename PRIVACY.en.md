# NetGreen Privacy Policy

15 December 2026 · ivevkz

NetGreen is free and requires no account. Network activity history stays on your computer. NetGreen does not send it to the author or use advertising analytics.

## Data on your computer

NetGreen stores preferences, traffic history and reports in %LOCALAPPDATA%\NetScope. Depending on the features you use, these can include application names and paths, byte counts, connection times, addresses and ports, host names from the DNS cache, network device identifiers and security events. Wi-Fi monitoring can use access point identifiers. IP country lookups use a database bundled with the app.

The installed Windows service temporarily stores pending traffic measurements locally in a protected ServiceData folder under the installation directory. The desktop app imports them into the existing history and acknowledges receipt. The service keeps up to 24 hours or 64 MB of pending measurements, whichever limit is reached first.

NetGreen stores publisher certificate fingerprints locally to suggest moving block rules after signed updates. Windows may contact certificate validation services during verification. Daily adapter and application byte counts are also stored locally.

## Website traffic

NetGreen Browser Traffic starts measuring when you select Start measuring and grant website access. It sends site and host names, request counts, the day, byte totals, browser name and a random session ID to NetGreen through local Native Messaging.

The extension reads resource sizes from the browser. To estimate uploads, the extension measures the length of the request path and query and the available size of the request body locally. NetGreen receives byte counts. The extension does not send paths, query strings or request bodies to NetGreen.

Site icons come from the browser's local cache or the tab itself. On YouTube the extension also measures audio and video segment sizes as they enter the player buffer. The extension sends totals, site icons and, for unambiguous video host matches, the server IP and request times to NetGreen for local comparison with system counters. The website report keeps encrypted counters and a keyed match identifier without the raw server address.

Traffic statistics do not store full page URLs, request contents, passwords or cookies. The extension queues measurements in browser session memory. NetGreen encrypts the last 30 calendar days of website traffic with AES-256-GCM and protects the key using the current Windows user account. You can pause measurement at any time in the extension menu.

## External connections and sharing

• Error reports. The Send error reports checkbox is selected by default. You can clear it before completing first-time setup. When reporting is enabled, the desktop app sends technical reports about interface, background task and monitoring failures to Sentry. The developer can see the time, exception type, component, NetGreen method names in the call stack, and the NetGreen and Windows versions. Reports omit exception messages, file paths, user and computer names, traffic history and connection addresses. Sentry sees the source IP address of the request and may add an approximate location based on it to the event. To stop reporting, clear the checkbox under Settings → About and save your settings. Backups do not transfer this choice.

• Updates. Manual and automatic checks contact GitHub Releases. GitHub and its delivery network receive ordinary request information, including your IP address. You can disable automatic updates under About.

• File checks. On request, NetGreen sends a file’s SHA-256 hash to VirusTotal and includes your key for API requests. NetGreen does not upload the file contents there. Windows encrypts the stored key for the current user. You can remove it in File checks. Microsoft Defender follows your Windows protection settings, including your cloud protection preferences.

• Speed tests. Participating servers, such as Cloudflare or LibreSpeed endpoints, see your IP address and exchange test data with the app. Server suggestions use the Windows region.

• Threat lists and device discovery. When enabled, NetGreen downloads the Feodo Tracker address list and compares connections locally. Device discovery sends requests to devices on the selected local network. By default, NetGreen also sends echo requests to known devices on the same router, including while running in the tray. You can turn these checks off in Settings → Network scan.

• Exports and remote viewing. You choose the destination for exported reports. If you enable snapshot sharing, the selected folder receives the computer name, graph, connections and recent events. Folder permissions control access to these files. You can also enable writing security events to the Windows event log.

## Retention and contact

Choose how long to keep detailed history in General settings. Monthly reports are retained separately. To erase the local database and preferences, quit NetGreen from the tray and delete %LOCALAPPDATA%\NetScope. Exports, shared snapshots, Windows event logs and firewall rules are managed separately.

Contact the author at https://github.com/ivevkz/NetGreen/issues. Issues are public. Remove keys, private paths and network addresses before attaching files.
