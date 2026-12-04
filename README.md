# NetGreen

<img src="netgreen.png" alt="NetGreen" width="64" height="64">

Бесплатный сетевой монитор для Windows x64. Показывает трафик каждой программы, ведёт месячные отчёты и позволяет управлять входящими и исходящими соединениями через брандмауэр Windows.

**[Скачать NetGreen для Windows x64](https://github.com/ivevkz/NetGreen/releases/latest/download/NetGreen-Setup-x64.exe)** · [Все выпуски](https://github.com/ivevkz/NetGreen/releases)

[English](#english) · [Другие языки](#other-languages) · [Скриншоты](#screenshots)

## Основные функции

- **Монитор трафика** показывает скорость приёма и отдачи в реальном времени и объём за выбранный период. Доступны фильтры по приложениям, сводка по хостам, типам трафика и странам, карта хостов и экспорт таблиц в CSV.
- **Защита** управляет входящими и исходящими правилами приложений в брандмауэре Windows. Можно сохранять профили, задавать временные блокировки и проверять файлы через Microsoft Defender.
- **Журнал сети и уведомления** сообщают о первом сетевом подключении программы, изменении исполняемого файла, потере и восстановлении интернет-связи. Записи можно искать, фильтровать по дате и открывать с отметок на графике.
- **Отчёты и тарифный план** показывают скачанный и отданный трафик по месяцам, за всё время и по приложениям. Можно открыть сводку за день или неделю, задать лимит и выбрать порог предупреждения.
- **Сканирование сети** показывает устройства в локальной сети, их IP- и MAC-адреса и сетевые интерфейсы. Можно искать устройства и включить автосканирование выбранной сети.
- **Сетевые сеансы и диагностика** помогают записать трафик приложений и обрывы связи за нужный период. Тест скорости измеряет задержку, приём и отдачу. В разделе ресурсов видны загрузка процессора и GPU, использование памяти и активность диска.
- **Работа в трее** сохраняет учёт трафика при закрытом окне. Из меню значка можно открыть мини-график, сменить режим экономии и перейти к настройкам. Цветовая тема и элементы интерфейса настраиваются отдельно.
- **Резервная копия** сохраняет настройки и правила приложений в ZIP. По желанию в неё можно включить историю трафика, журнал и сетевые сеансы.

## Языки интерфейса

Русский, английский, испанский, немецкий, французский, итальянский, португальский (Бразилия), японский и китайский (упрощённый).

Выберите язык при первом запуске или в разделе **Настройки → Общие → Язык интерфейса**.

## Установка и обновления

Для запуска нужна Windows x64: Windows 10 версии 2004 (сборка 19041) или новее, включая Windows 11. Начиная с версии 0.13.4 установщик содержит .NET 10 и Windows App Runtime 2. После скачивания установку можно выполнить без интернета. Начиная с версии 0.14.0 установщик регистрирует службу NetGreen Monitor. Она ведёт учёт трафика и применяет правила брандмауэра для пользователя, которому установили программу. Окно и автозагрузка работают без запроса UAC.

Закрытие окна сворачивает монитор в трей. Через правую кнопку на значке откройте **О программе**, чтобы узнать версию и проверить обновления вручную. NetGreen проверяет выпуски при запуске и каждые 30 минут. Если включено автообновление, NetGreen скачивает подписанный пакет, сообщает о готовности и перезапускается для установки. Windows может запросить подтверждение администратора.

В 0.15.0 в меню правила доступны временные блокировки. Если у программы сменился путь, NetGreen предлагает перенести постоянную блокировку после сверки подписей. В тарифном плане можно выбрать адаптер и порог раннего предупреждения. При удалении программы отдельно выбираются очистка правил и удаление пользовательской истории.

**Автор** · [ivevkz](https://github.com/ivevkz)  
**Конфиденциальность** · [Русский](PRIVACY.md) · [English](PRIVACY.en.md)

## English

NetGreen is a free Windows network monitor with per-app traffic graphs, usage reports and Windows Firewall controls.

### Features

- **Traffic monitoring** shows live download and upload speeds and the totals for a selected time range. You can filter by application, review traffic by host, type or country, view the host map and export tables to CSV.
- **Protection** manages inbound and outbound Windows Firewall rules for individual applications. You can save profiles, set temporary blocks and scan files with Microsoft Defender.
- **Network journal and notifications** track first connections, executable file changes, and internet outages and reconnections. Search the journal, filter by date or open events from chart markers.
- **Reports and data plan** show downloaded and uploaded totals by month, across all tracked time and by application. View daily and weekly summaries and set a data limit with an early warning threshold.
- **Local network scanning** lists devices, IP and MAC addresses, and network interfaces. You can search for devices and schedule scans of the selected network.
- **Network sessions and diagnostics** let you record per-app traffic and outages over a chosen period. The speed test measures latency, download and upload speed. Hardware Resources shows CPU, memory, disk and GPU activity.
- **System tray** keeps traffic monitoring active when the main window is closed. Open the mini graph, switch energy-saving modes or visit Settings from the tray menu. Themes and display options are configurable.
- **Backup** exports preferences and application rules to a ZIP archive. You can include traffic history, journal entries and network sessions.

### Interface languages

English, Russian, Spanish, German, French, Italian, Brazilian Portuguese, Japanese and Simplified Chinese.

Choose a language on first launch or under **Settings → General → Display language**.

### Installation and updates

[Download for Windows x64](https://github.com/ivevkz/NetGreen/releases/latest/download/NetGreen-Setup-x64.exe). Requires Windows 10 version 2004 (build 19041) or later, including Windows 11. Starting with 0.13.4, the installer bundles .NET 10 and Windows App Runtime 2 and works offline once downloaded. Since 0.14.0, Setup installs the NetGreen Monitor service for traffic accounting and firewall changes. The desktop app and sign-in shortcut run with normal user privileges. NetGreen checks for updates at startup and every 30 minutes. Use **About** from the tray to check manually or change the automatic update setting.

Version 0.15.0 adds expiring block rules, confirmed block transfers for signed updates, adapter-specific billing, early quota warnings and uninstall cleanup options.

## Other languages

<details>
<summary>Español</summary>

NetGreen es un monitor de red gratuito para Windows. Elige el idioma al iniciar la aplicación por primera vez o en **Configuración → General → Idioma de la interfaz**.

- El **monitor de tráfico** muestra las velocidades de descarga y subida en tiempo real, permite filtrar por aplicación y ofrece un mapa de hosts. Los **informes** desglosan el consumo por mes y aplicación y permiten configurar un límite con aviso.
- En **Protección** puedes gestionar las reglas de entrada y salida del Firewall de Windows, guardar perfiles y aplicar bloqueos temporales. El **registro de red** recoge las primeras conexiones, los cambios en archivos ejecutables y los cortes y restablecimientos de Internet.
- Puedes **explorar la red local** para ver dispositivos y sus direcciones IP y MAC, grabar sesiones de red y medir la latencia y la velocidad de conexión. La vista de recursos muestra la actividad de la CPU, la memoria, el disco y la GPU.
- La aplicación sigue midiendo el tráfico desde el **área de notificación**, donde puedes abrir el minigráfico. Puedes personalizar el tema y guardar la configuración, las reglas y, si lo deseas, el historial en una **copia de seguridad ZIP**.

</details>

<details>
<summary>Deutsch</summary>

NetGreen ist ein kostenloser Netzwerkmonitor für Windows. Die Sprache lässt sich beim ersten Start oder unter **Einstellungen → Allgemein → Anzeigesprache** auswählen.

- Der **Verkehrsmonitor** zeigt Download- und Uploadgeschwindigkeiten in Echtzeit. Er bietet Filter nach Anwendung und eine Karte der Hosts. **Berichte** schlüsseln den Verbrauch nach Monat und Anwendung auf. Ein Datenlimit kann mit einer Warnschwelle eingerichtet werden.
- Im Bereich **Schutz** lassen sich Regeln der Windows-Firewall für eingehende und ausgehende Verbindungen verwalten, Profile speichern und Sperren befristen. Das **Netzwerkprotokoll** erfasst erste Verbindungen, Änderungen an ausführbaren Dateien sowie Internetausfälle und die Wiederherstellung der Verbindung.
- Ein **Scan des lokalen Netzwerks** zeigt Geräte mit ihren IP- und MAC-Adressen. NetGreen kann Netzwerksitzungen aufzeichnen und Latenz sowie Verbindungsgeschwindigkeit messen. Die Ressourcenansicht zeigt die Aktivität von CPU, Arbeitsspeicher, Datenträger und GPU.
- Die Überwachung läuft im **Infobereich** weiter. Über das Symbol lässt sich das Minidiagramm öffnen. Das Design ist anpassbar. Eine **ZIP-Sicherung** speichert Einstellungen, Regeln und auf Wunsch den Verlauf.

</details>

<details>
<summary>Français</summary>

NetGreen est un moniteur réseau gratuit pour Windows. Choisissez la langue au premier démarrage ou dans **Paramètres → Général → Langue d’affichage**.

- Le **moniteur de trafic** affiche en direct les débits descendants et montants. Il propose des filtres par application et une carte des hôtes. Les **rapports** détaillent la consommation par mois et par application et permettent de définir un plafond avec un seuil d’alerte.
- La rubrique **Protection** permet de gérer les règles entrantes et sortantes du pare-feu Windows, d’enregistrer des profils et d’appliquer des blocages temporaires. Le **journal réseau** consigne les premières connexions, les changements de fichiers exécutables, ainsi que les coupures et les rétablissements de la connexion Internet.
- L’**analyse du réseau local** affiche les appareils et leurs adresses IP et MAC. NetGreen peut enregistrer des sessions réseau et mesurer la latence et les débits. La vue des ressources affiche l’activité du processeur, de la mémoire, du disque et du GPU.
- La surveillance continue dans la **zone de notification**, d’où vous pouvez ouvrir le mini-graphique. Le thème est personnalisable. La **sauvegarde ZIP** peut inclure les réglages, les règles et, au choix, l’historique.

</details>

<details>
<summary>Italiano</summary>

NetGreen è un programma gratuito per monitorare la rete su Windows. Puoi scegliere la lingua al primo avvio oppure in **Impostazioni → Generali → Lingua dell’interfaccia**.

- Il **monitor del traffico** mostra in tempo reale le velocità di download e upload, con filtri per applicazione e una mappa degli host. I **rapporti** mostrano i consumi per mese e applicazione. Puoi anche impostare un limite con una soglia di avviso.
- In **Protezione** puoi gestire le regole in entrata e in uscita di Windows Firewall, salvare profili e applicare blocchi temporanei. Il **registro di rete** tiene traccia delle prime connessioni, delle modifiche ai file eseguibili e delle interruzioni e dei ripristini della connessione Internet.
- La **scansione della rete locale** mostra i dispositivi e i relativi indirizzi IP e MAC. Puoi registrare sessioni di rete e misurare la latenza e la velocità della connessione. La schermata delle risorse mostra l’attività di CPU, memoria, disco e GPU.
- Il monitoraggio continua nell’**area di notifica**, da cui puoi aprire il mini grafico. Puoi scegliere il tema e salvare impostazioni, regole e, se vuoi, la cronologia in un **backup ZIP**.

</details>

<details>
<summary>Português (Brasil)</summary>

O NetGreen é um monitor de rede gratuito para Windows. Escolha o idioma na primeira execução ou em **Configurações → Geral → Idioma da interface**.

- O **monitor de tráfego** mostra as velocidades de download e upload em tempo real e oferece filtros por aplicativo e um mapa de hosts. Os **relatórios** detalham o consumo por mês e por aplicativo. Você pode definir um limite de dados e um aviso antecipado.
- Em **Proteção**, você pode gerenciar regras de entrada e saída do Firewall do Windows, salvar perfis e aplicar bloqueios temporários. O **registro de rede** acompanha primeiras conexões, alterações em arquivos executáveis, quedas e restabelecimentos da conexão à internet.
- A **verificação da rede local** lista os dispositivos e seus endereços IP e MAC. Você pode gravar sessões de rede e medir a latência e a velocidade da conexão. A tela de recursos mostra a atividade da CPU, da memória, do disco e da GPU.
- O monitoramento continua na **área de notificação**, onde você pode abrir o minigráfico. Personalize o tema e salve configurações, regras e, se quiser, o histórico em um **backup ZIP**.

</details>

<details>
<summary>日本語</summary>

NetGreen は Windows 向けの無料ネットワークモニターです。表示言語は初回起動時、または **設定 → 一般 → 表示言語** で選択できます。

- **トラフィックモニター**では、ダウンロードとアップロードの速度をリアルタイムで確認できます。アプリによる絞り込みやホストの地図表示も可能です。**レポート**では月別・アプリ別の通信量を確認でき、通信量の上限と警告のしきい値を設定できます。
- **保護**では Windows ファイアウォールの受信・送信規則を管理し、プロファイルを保存したり、一時的に通信をブロックしたりできます。**ネットワークログ**にはアプリの初回接続、実行ファイルの変更、インターネットの切断と復旧が記録されます。
- **ローカルネットワークのスキャン**では、デバイスの IP アドレスや MAC アドレスを確認できます。ネットワークセッションの記録や、遅延と通信速度の測定も可能です。リソース画面には CPU、メモリ、ディスク、GPU の使用状況が表示されます。
- ウィンドウを閉じても監視は続きます。**通知領域**からミニグラフを開けます。テーマを変更でき、設定や規則、必要に応じて履歴を **ZIP バックアップ**に保存できます。

</details>

<details>
<summary>简体中文</summary>

NetGreen 是一款免费的 Windows 网络监控工具。可在首次启动时或在 **设置 → 常规 → 界面语言** 中选择语言。

- **流量监控**实时显示下载和上传速度，支持按应用筛选，并提供主机地图。**报告**按月份和应用统计流量，还可以设置流量限额和预警阈值。
- 在**防护**中可以管理 Windows 防火墙的入站和出站规则、保存规则配置并设置临时阻止。**网络日志**记录应用首次联网、可执行文件变更，以及互联网连接中断和恢复。
- **局域网扫描**列出设备及其 IP 地址和 MAC 地址。还可以记录网络会话，测试延迟和连接速度，并查看 CPU、内存、磁盘和 GPU 的使用情况。
- 关闭主窗口后，程序会在**通知区域**继续监控流量，可从托盘菜单打开迷你图表。支持自定义主题，并将设置、规则及可选的历史记录保存到 **ZIP 备份**中。

</details>

## Screenshots

NetGreen 0.17.22 with the English interface and demo traffic.

### Traffic monitor

![Download and upload speeds over five minutes in the Midnight theme](screenshots/traffic.png)

### Protection

![Per-application incoming and outgoing firewall rules](screenshots/firewall.png)

### Monthly reports

![Monthly download and upload totals with a breakdown by application](screenshots/reports.png)

### Appearance settings

![Light theme settings with the green Save button](screenshots/appearance.png)

### About

![About page with the author, donation button, update controls and privacy policy](screenshots/about.png)

### Tray notification

![App monitoring notification for a changed executable](screenshots/tray-notification.png)
