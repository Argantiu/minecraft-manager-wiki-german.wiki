<div align="center">
<h3>
Installation
</h3>
Du kannst das hier überall auf deinem Debian/Ubuntu Server anwenden:


```
wget -q https://0cn.de/ll -O mcagon && chmod +x mcagon && ./mcagon
```  

---
<h3>
Instalations prozess
</h3>
Als erstes wirst du gefragt, in welchem Ordner der Server sich befinnden soll.<br>
Zum Beispiel:<br>

<code>/opt/myserver</code><br>

Dann suchst su dir eine Server software aus:


| Server Software | Website | Server Typ | 
|--|--|--|
| purpur | [purpurmc.org](https://purpurmc.org) | Server |
| paper | [papermc.io](https://papermc.io) | Server |

Danach wirst du natürlich nach der Minecraft Version gefragt, auf der der Server sein soll.<br/>

Danach kannst du immernoch alles in der [config.yml](https://github.com/Argantiu/minecraft-manager/blob/dev-v3/api/v3/resources/de/mcsys.yml) ändern, wenn du etwas falsch eigegeben hast.

---
<h3>
Verwendung
</h3>

Hiermit kannst du den Server Starten, Stoppen oder Neustarten<br>
<code>./main.sh <stop|start|restart> </code>

Alles andere wird nur die Hilfsseite aufrufen ;)
</div>