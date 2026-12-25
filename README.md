<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:512BD4,100:1f6feb&height=190&section=header&text=Maciej%20Malina&fontColor=ffffff&fontSize=46&fontAlignY=36&desc=.NET%20developer%20%C2%B7%20Data%20Science%20(AI)%20%C2%B7%20self-hosting&descAlignY=58&descSize=17" alt="Maciej Malina" width="100%" />
</p>

I build add-ons and integrations for the **enova365 ERP** in C#/.NET, and I'm doing a Master's in **Data Science (AI)** at Cracow University of Technology. After hours I run my own home lab and see how much AI I can fit on hardware I already own.

## 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,py,php,symfony,js,react,postgres,docker,linux,raspberrypi,bash,git&perline=13" alt="C#, .NET, Python, PHP, Symfony, JavaScript, React, PostgreSQL, Docker, Linux, Raspberry Pi, Bash, Git" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Whisper-412991?style=flat-square" alt="Whisper" />
  <img src="https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white" alt="Tailscale" />
  <img src="https://img.shields.io/badge/enova365-0a66c2?style=flat-square" alt="enova365" />
</p>

## 🚀 Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🏠 <a href="https://github.com/MaciejMalina/homelab">JARVIS homelab</a></h3>
      My home assistant: an always-on Raspberry Pi, a server that wakes only when needed, a phone turned into a touch panel, a Discord bot and local AI.
      <br/><br/><code>Python</code> <code>C#</code> <code>Docker</code> <code>n8n</code> <code>Ollama</code>
    </td>
    <td width="50%" valign="top">
      <h3>📥 <a href="https://github.com/MaciejMalina/jarvis-inbox">Jarvis Inbox</a></h3>
      Send anything from Discord or Android. Rules sort the obvious cases, a local model handles the rest: tasks, calendar, notes, documents, films.
      <br/><br/><code>Python</code> <code>Android</code> <code>Ollama</code> <code>WebDAV</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏙️ <a href="https://github.com/MaciejMalina/FixOurCity">FixOurCity</a></h3>
      My engineering thesis: residents report city problems with a photo and a map pin, the administration handles them.
      <br/><br/><code>Symfony</code> <code>React</code> <code>PostgreSQL</code> <code>RabbitMQ</code>
    </td>
    <td width="50%" valign="top">
      <h3>📊 <a href="https://github.com/MaciejMalina/bench-gtx960">LLMs on a GTX 960</a></h3>
      What can an old graphics card still do? Benchmarks of local models: speed, answer quality and tool calling.
      <br/><br/><code>Python</code> <code>Ollama</code> <code>llama.cpp</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎮 Roblox games <sub>private repos</sub></h3>
      I design and ship games in Luau, with Python simulators that balance their economy and difficulty before players do.
      <br/><br/><code>Luau</code> <code>Python</code> <code>game balancing</code>
    </td>
    <td width="50%" valign="top">
      <h3>🛒 Metal-Mix <sub>private repo</sub></h3>
      Website and online shop for a company, connected with its ERP system.
      <br/><br/><code>PrestaShop</code> <code>Django</code> <code>SQL Server</code>
    </td>
  </tr>
</table>

## 🏠 How my home lab works

```mermaid
flowchart LR
    phone["📱 Phone panel<br/>voice commands"] --> pi
    discord["💬 Discord bot"] --> pi
    pc["🖥️ PC agent (C#)"] --> pi
    pi["🍓 Raspberry Pi · 24/7<br/>panel · tasks · DNS · proxy"] -- "Wake-on-LAN" --> server
    server["🗄️ Server · on demand<br/>Ollama · n8n · Nextcloud<br/>Paperless · Jellyfin · backups"]
    server -- "Wake-on-LAN" --> gaming["🎮 Gaming PC · GPU node<br/>heavy AI jobs, only when<br/>nobody is playing or working"]
    server -. "shuts down when idle" .-> server
```

## 🔭 Right now

- 🧠 Running speech recognition and language models **locally**, with no cloud where it isn't needed
- 🎮 Using a gaming PC as a part-time GPU node for the home lab
- 🕹️ Working on Roblox games

## 🏔️ Away from the keyboard

Hiking and football.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,100:512BD4&height=90&section=footer" alt="" width="100%" />
</p>
