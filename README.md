<h1 align="center"><img src="netgreen.png" width="48" height="48" alt="" align="absmiddle"> NetGreen</h1>

<p align="center">
  <strong>Сетевой монитор для Windows</strong><br>
  Следите за расходом трафика по приложениям и сайтам. Управляйте подключениями программ.
</p>

<p align="center">
  <a href="https://github.com/ivevkz/NetGreen/releases/latest/download/NetGreen-Setup-x64.exe"><strong>Скачать для Windows x64</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/ivevkz/NetGreen/releases/latest">Что нового</a> &nbsp; · &nbsp;
  <a href="GUIDE.md">Руководство</a> &nbsp; · &nbsp;
  <a href="#english">English</a> &nbsp; · &nbsp;
  <a href="#other-languages">Ещё 7 языков</a>
</p>

![Монитор трафика NetGreen в тёмной теме «Стекло». Слева объёмы по приложениям, справа скорость за пять минут](screenshots/ru/hero.png)

<p align="center"><sub>NetGreen 0.17.29 · Демонстрационные данные · <a href="#screenshots">Все скриншоты</a></sub></p>

## Как найти причину скачка трафика

Выделите мышью участок графика и нажмите **Подробнее**. NetGreen покажет программы, которые передавали данные в этот момент. Синяя стрелка **↓** обозначает приём, розовая **↑** — отдачу. Через **Фильтр** можно оставить на графике одно приложение.

## Трафик сайтов

Если больше всего трафика у браузера, откройте **Отчёты → Трафик сайтов**. Выберите браузер и нажмите **Открыть Chrome Web Store**. Установите **NetGreen Browser Traffic**, включите учёт в меню расширения и разрешите доступ к сайтам. Поддерживаются Google Chrome, Microsoft Edge и Яндекс Браузер.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ru/sites-dark.png">
  <img src="screenshots/ru/sites.png" alt="Отчёт по сайтам. Выбран YouTube, справа показаны серверы видео, изображений и других ресурсов">
</picture>

Слева видны приём, отдача и число запросов. Справа — хосты выбранного сайта. Их трафик уже входит в итог слева. Например, объём видео с `googlevideo.com` не нужно прибавлять к YouTube второй раз.

После закрытия браузера [сохранённые данные остаются в отчёте](screenshots/ru/sites-history.png). Когда вы снова откроете браузер с включённым расширением, NetGreen возобновит учёт прямо на этой вкладке. Значок глобуса рядом с часами показывает, есть ли у компьютера доступ к интернету.

Расширение оценивает объём по данным, доступным браузеру. Windows отдельно измеряет общий трафик приложения, поэтому суммы могут различаться. История сайтов хранится на компьютере в зашифрованном виде за последние 30 дней.

[Как подключить браузер и проверить учёт](GUIDE.md#sites) · [Что обрабатывает расширение](PRIVACY-BROWSER-TRAFFIC.md)

## Возможности

| Раздел | Что можно сделать |
| --- | --- |
| Монитор трафика | Сравнить скорость приёма и отдачи, отфильтровать приложения, открыть сводку по хостам, типам трафика и странам, карту или экспорт CSV. |
| Отчёты | Выбрать месяц или всё время, увидеть расход по программам. Для сайтов выбрать сегодня, 7 или 30 дней, один браузер или все сразу. |
| Тарифный план | Задать лимит, начало расчётного периода, подключение и порог предупреждения. |
| Защита | Управлять входящими и исходящими правилами брандмауэра Windows, сохранять профили, временно блокировать соединения и проверять файлы через Microsoft Defender. |
| Журнал сети | Найти первое подключение программы, изменение исполняемого файла или обрыв связи. Доступны поиск, календарь и переход от отметки на графике. |
| Локальная сеть | Посмотреть устройства, IP- и MAC-адреса, включить автоматическое сканирование выбранной сети. |
| Диагностика | Записать сетевой сеанс, измерить скорость и задержку, посмотреть нагрузку на процессор, память, диск и видеокарту. |
| Трей и внешний вид | Открыть мини-график, выбрать режим экономии, настроить тему, оттенок и прозрачность панелей. |
| Резервная копия | Сохранить настройки и правила в ZIP. При желании добавить историю, журнал и сетевые сеансы. |

## Установка и обновления

**[Скачать NetGreen для Windows x64](https://github.com/ivevkz/NetGreen/releases/latest/download/NetGreen-Setup-x64.exe)** · [Все выпуски](https://github.com/ivevkz/NetGreen/releases)

Подходит для Windows 10 версии 2004 (сборка 19041) и новее, включая Windows 11. В установщик входят .NET 10, Windows App Runtime 2 и служба NetGreen Monitor. После загрузки установка работает без интернета. Для общего учёта трафика расширение не требуется.

Закрытие окна сворачивает NetGreen в трей. В разделе **О программе** можно проверить версию и настроить автообновление. Приложение проверяет выпуски при запуске и каждые 30 минут. При включённом автообновлении оно скачивает установщик, сверяет подпись обновления и предупреждает перед перезапуском. Windows может запросить подтверждение администратора.

Язык выбирается при первом запуске или в **Настройки → Общие → Язык интерфейса**. Доступны русский, английский, испанский, немецкий, французский, итальянский, португальский (Бразилия), японский и китайский (упрощённый).

## Screenshots

На снимках показана версия 0.17.29 с демонстрационными данными. Нажмите на изображение, чтобы открыть его в полном размере.

| Расход по месяцам и программам | Правила входящих и исходящих соединений |
| :---: | :---: |
| [![Отчёты по трафику](screenshots/ru/reports.png)](screenshots/ru/reports.png) | [![Защита](screenshots/ru/firewall.png)](screenshots/ru/firewall.png) |
| **Настройки темы «Стекло»** | **Версия и автоматическое обновление** |
| [![Оформление и прозрачность](screenshots/ru/appearance.png)](screenshots/ru/appearance.png) | [![О программе](screenshots/ru/about.png)](screenshots/ru/about.png) |
| **Тёмное стекло** | **История при закрытом браузере** |
| [![Тёмная тема с лавандовым оттенком](screenshots/ru/appearance-dark.png)](screenshots/ru/appearance-dark.png) | [![Сохранённый отчёт по сайтам](screenshots/ru/sites-history.png)](screenshots/ru/sites-history.png) |

[Монитор в светлой теме](screenshots/ru/light.png) · [Уведомление об изменении файла](screenshots/ru/tray-notification.png) · [Руководство со скриншотами](GUIDE.md)

## English

**[Download NetGreen for Windows x64](https://github.com/ivevkz/NetGreen/releases/latest/download/NetGreen-Setup-x64.exe)** · [Release notes](https://github.com/ivevkz/NetGreen/releases/latest)

NetGreen is a free network monitor for Windows. Drag across a spike on the chart and open **View details** to see which apps were transferring data. Use **Filter** to follow a single app. Blue **↓** shows downloads and pink **↑** shows uploads.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/traffic.png">
  <img src="screenshots/light.png" alt="NetGreen traffic monitor with a five-minute chart and per-app totals">
</picture>

### Website traffic

1. In **Reports → Website traffic**, choose Google Chrome, Microsoft Edge or Yandex Browser. If the report is already visible, select **Connect extension**.
2. Open the Chrome Web Store from NetGreen and install **NetGreen Browser Traffic**. Choose **Start measuring** in the extension menu and grant website access.
3. Reload a page, then select its domain in the report. The hosts on the right are already included in the website total. Filter by browser or see all browsers together.

When you close your browser, [your saved report stays available](screenshots/sites-history.png). Reopen the browser with the extension enabled and the report resumes updating on the same tab. The globe next to the clock shows your computer’s internet connection status.

The extension estimates usage from the request and media sizes available to the browser. Windows measures app traffic separately, so the totals can differ. NetGreen encrypts the last 30 days of site history on your computer. You can pause collection from the browser at any time.

<details>
<summary>Website report, firewall, monthly totals and settings · English screenshots</summary>

![YouTube and its hosts in Website traffic](screenshots/sites.png)

| Windows Firewall rules | Monthly usage by app |
| :---: | :---: |
| [![Protection](screenshots/firewall.png)](screenshots/firewall.png) | [![Reports](screenshots/reports.png)](screenshots/reports.png) |
| **Glass theme settings** | **Automatic updates** |
| [![Appearance](screenshots/appearance.png)](screenshots/appearance.png) | [![About](screenshots/about.png)](screenshots/about.png) |
| **Dark glass** | **Site history with the browser closed** |
| [![Dark glass with a lavender tint](screenshots/appearance-dark.png)](screenshots/appearance-dark.png) | [![Saved website report](screenshots/sites-history.png)](screenshots/sites-history.png) |

[Save changes dialog](screenshots/confirm.png) · [File change notification](screenshots/tray-notification.png)

</details>

### Features

- **Traffic and reports** show usage by app, host, traffic type and country. Compare months, open a daily or weekly summary, export CSV files or set a data plan warning.
- **Protection and network journal** let you manage inbound and outbound firewall rules, set temporary blocks, check files with Microsoft Defender and review first connections, file changes and outages.
- **Network tools** show local devices, record sessions, test speed and latency, and show CPU, memory, disk and GPU activity.
- **System tray and settings** include a mini graph, energy saving, light and dark Glass themes and ZIP backups of settings, rules and optional history.

### Installation and updates

Windows 10 version 2004 (build 19041) or later, including Windows 11, is required. Setup bundles .NET 10, Windows App Runtime 2 and the NetGreen Monitor service. The browser extension is optional.

Closing the window keeps NetGreen in the tray. Open **About** to check for updates or enable automatic installation. NetGreen checks at startup and every 30 minutes, verifies the update and notifies you before restarting. Windows may ask for administrator approval.

Choose a language at first launch or under **Settings → General → Display language**. NetGreen supports English, Russian, Spanish, German, French, Italian, Brazilian Portuguese, Japanese and Simplified Chinese.

## Other languages

<details>
<summary>Español</summary>

NetGreen es un monitor de red gratuito para Windows. Elige el idioma al iniciar la aplicación por primera vez o en **Configuración → General → Idioma de la interfaz**.

- El **monitor de tráfico** muestra las velocidades de descarga y subida en tiempo real, permite filtrar por aplicación y ofrece un mapa de hosts. Los **informes** desglosan el consumo por mes y aplicación y permiten configurar un límite con aviso.
- En **Protección** puedes gestionar las reglas de entrada y salida del Firewall de Windows, guardar perfiles y aplicar bloqueos temporales. El **registro de red** recoge las primeras conexiones, los cambios en archivos ejecutables y los cortes y restablecimientos de Internet.
- Puedes **explorar la red local** para ver dispositivos y sus direcciones IP y MAC, grabar sesiones de red y medir la latencia y la velocidad de conexión. La vista de recursos muestra la actividad de la CPU, la memoria, el disco y la GPU.
- La aplicación sigue midiendo el tráfico desde el **área de notificación**, donde puedes abrir el minigráfico. Puedes personalizar el tema y guardar la configuración, las reglas y, si lo deseas, el historial en una **copia de seguridad ZIP**.
- En **Informes**, conecta la extensión opcional NetGreen Browser Traffic para ver las descargas, las subidas y las solicitudes de cada sitio. El historial de sitios se cifra y se conserva en el equipo durante 30 días.

</details>

<details>
<summary>Deutsch</summary>

NetGreen ist ein kostenloser Netzwerkmonitor für Windows. Die Sprache lässt sich beim ersten Start oder unter **Einstellungen → Allgemein → Anzeigesprache** auswählen.

- Der **Verkehrsmonitor** zeigt Download- und Uploadgeschwindigkeiten in Echtzeit. Er bietet Filter nach Anwendung und eine Karte der Hosts. **Berichte** schlüsseln den Verbrauch nach Monat und Anwendung auf. Ein Datenlimit kann mit einer Warnschwelle eingerichtet werden.
- Im Bereich **Schutz** lassen sich Regeln der Windows-Firewall für eingehende und ausgehende Verbindungen verwalten, Profile speichern und Sperren befristen. Das **Netzwerkprotokoll** erfasst erste Verbindungen, Änderungen an ausführbaren Dateien sowie Internetausfälle und die Wiederherstellung der Verbindung.
- Ein **Scan des lokalen Netzwerks** zeigt Geräte mit ihren IP- und MAC-Adressen. NetGreen kann Netzwerksitzungen aufzeichnen und Latenz sowie Verbindungsgeschwindigkeit messen. Die Ressourcenansicht zeigt die Aktivität von CPU, Arbeitsspeicher, Datenträger und GPU.
- Die Überwachung läuft im **Infobereich** weiter. Über das Symbol lässt sich das Minidiagramm öffnen. Das Design ist anpassbar. Eine **ZIP-Sicherung** speichert Einstellungen, Regeln und auf Wunsch den Verlauf.
- Mit der optionalen Erweiterung **NetGreen Browser Traffic** sehen Sie unter „Berichte“ die Downloads, Uploads und Anfragen pro Website. Der Verlauf bleibt 30 Tage lang verschlüsselt auf dem Computer.

</details>

<details>
<summary>Français</summary>

NetGreen est un moniteur réseau gratuit pour Windows. Choisissez la langue au premier démarrage ou dans **Paramètres → Général → Langue d’affichage**.

- Le **moniteur de trafic** affiche en direct les débits descendants et montants. Il propose des filtres par application et une carte des hôtes. Les **rapports** détaillent la consommation par mois et par application et permettent de définir un plafond avec un seuil d’alerte.
- La rubrique **Protection** permet de gérer les règles entrantes et sortantes du pare-feu Windows, d’enregistrer des profils et d’appliquer des blocages temporaires. Le **journal réseau** consigne les premières connexions, les changements de fichiers exécutables, ainsi que les coupures et les rétablissements de la connexion Internet.
- L’**analyse du réseau local** affiche les appareils et leurs adresses IP et MAC. NetGreen peut enregistrer des sessions réseau et mesurer la latence et les débits. La vue des ressources affiche l’activité du processeur, de la mémoire, du disque et du GPU.
- La surveillance continue dans la **zone de notification**, d’où vous pouvez ouvrir le mini-graphique. Le thème est personnalisable. La **sauvegarde ZIP** peut inclure les réglages, les règles et, au choix, l’historique.
- Dans les **rapports**, connectez l’extension facultative NetGreen Browser Traffic pour consulter les volumes reçus et envoyés ainsi que le nombre de requêtes par site. L’historique des sites est chiffré et conservé sur l’ordinateur pendant 30 jours.

</details>

<details>
<summary>Italiano</summary>

NetGreen è un programma gratuito per monitorare la rete su Windows. Puoi scegliere la lingua al primo avvio oppure in **Impostazioni → Generali → Lingua dell’interfaccia**.

- Il **monitor del traffico** mostra in tempo reale le velocità di download e upload, con filtri per applicazione e una mappa degli host. I **rapporti** mostrano i consumi per mese e applicazione. Puoi anche impostare un limite con una soglia di avviso.
- In **Protezione** puoi gestire le regole in entrata e in uscita di Windows Firewall, salvare profili e applicare blocchi temporanei. Il **registro di rete** tiene traccia delle prime connessioni, delle modifiche ai file eseguibili e delle interruzioni e dei ripristini della connessione Internet.
- La **scansione della rete locale** mostra i dispositivi e i relativi indirizzi IP e MAC. Puoi registrare sessioni di rete e misurare la latenza e la velocità della connessione. La schermata delle risorse mostra l’attività di CPU, memoria, disco e GPU.
- Il monitoraggio continua nell’**area di notifica**, da cui puoi aprire il mini grafico. Puoi scegliere il tema e salvare impostazioni, regole e, se vuoi, la cronologia in un **backup ZIP**.
- Nei **rapporti** puoi collegare l’estensione facoltativa NetGreen Browser Traffic per vedere i dati ricevuti e inviati e il numero di richieste per sito. La cronologia dei siti viene cifrata e conservata sul computer per 30 giorni.

</details>

<details>
<summary>Português (Brasil)</summary>

O NetGreen é um monitor de rede gratuito para Windows. Escolha o idioma na primeira execução ou em **Configurações → Geral → Idioma da interface**.

- O **monitor de tráfego** mostra as velocidades de download e upload em tempo real e oferece filtros por aplicativo e um mapa de hosts. Os **relatórios** detalham o consumo por mês e por aplicativo. Você pode definir um limite de dados e um aviso antecipado.
- Em **Proteção**, você pode gerenciar regras de entrada e saída do Firewall do Windows, salvar perfis e aplicar bloqueios temporários. O **registro de rede** acompanha primeiras conexões, alterações em arquivos executáveis, quedas e restabelecimentos da conexão à internet.
- A **verificação da rede local** lista os dispositivos e seus endereços IP e MAC. Você pode gravar sessões de rede e medir a latência e a velocidade da conexão. A tela de recursos mostra a atividade da CPU, da memória, do disco e da GPU.
- O monitoramento continua na **área de notificação**, onde você pode abrir o minigráfico. Personalize o tema e salve configurações, regras e, se quiser, o histórico em um **backup ZIP**.
- Nos **relatórios**, conecte a extensão opcional NetGreen Browser Traffic para ver os volumes de download e upload e o número de solicitações por site. O histórico dos sites fica criptografado no computador por 30 dias.

</details>

<details>
<summary>日本語</summary>

NetGreen は Windows 向けの無料ネットワークモニターです。表示言語は初回起動時、または **設定 → 一般 → 表示言語** で選択できます。

- **トラフィックモニター**では、ダウンロードとアップロードの速度をリアルタイムで確認できます。アプリによる絞り込みやホストの地図表示も可能です。**レポート**では月別・アプリ別の通信量を確認でき、通信量の上限と警告のしきい値を設定できます。
- **保護**では Windows ファイアウォールの受信・送信規則を管理し、プロファイルを保存したり、一時的に通信をブロックしたりできます。**ネットワークログ**にはアプリの初回接続、実行ファイルの変更、インターネットの切断と復旧が記録されます。
- **ローカルネットワークのスキャン**では、デバイスの IP アドレスや MAC アドレスを確認できます。ネットワークセッションの記録や、遅延と通信速度の測定も可能です。リソース画面には CPU、メモリ、ディスク、GPU の使用状況が表示されます。
- ウィンドウを閉じても監視は続きます。**通知領域**からミニグラフを開けます。テーマを変更でき、設定や規則、必要に応じて履歴を **ZIP バックアップ**に保存できます。
- **レポート**でオプションの拡張機能 NetGreen Browser Traffic を接続すると、サイト別のダウンロード量、アップロード量、リクエスト数を確認できます。サイトの履歴は暗号化され、パソコンに 30 日間保存されます。

</details>

<details>
<summary>简体中文</summary>

NetGreen 是一款免费的 Windows 网络监控工具。可在首次启动时或在 **设置 → 常规 → 界面语言** 中选择语言。

- **流量监控**实时显示下载和上传速度，支持按应用筛选，并提供主机地图。**报告**按月份和应用统计流量，还可以设置流量限额和预警阈值。
- 在**防护**中可以管理 Windows 防火墙的入站和出站规则、保存规则配置并设置临时阻止。**网络日志**记录应用首次联网、可执行文件变更，以及互联网连接中断和恢复。
- **局域网扫描**列出设备及其 IP 地址和 MAC 地址。还可以记录网络会话，测试延迟和连接速度，并查看 CPU、内存、磁盘和 GPU 的使用情况。
- 关闭主窗口后，程序会在**通知区域**继续监控流量，可从托盘菜单打开迷你图表。支持自定义主题，并将设置、规则及可选的历史记录保存到 **ZIP 备份**中。
- 在**报告**中连接可选的 NetGreen Browser Traffic 扩展程序，即可查看每个网站的下载量、上传量和请求数。网站流量记录会加密保存在本机，保留 30 天。

</details>

---

[ivevkz](https://github.com/ivevkz) · [Поддержка / Support](https://github.com/ivevkz/NetGreen/issues) · [Конфиденциальность](PRIVACY.md) · [Privacy](PRIVACY.en.md) · [Browser extension privacy](PRIVACY-BROWSER-TRAFFIC.md)
