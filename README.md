# What can I do?

| I want to… | Type this in Windows PowerShell | More |
|---|---|---|
| Fetch a web page as text | `curl.exe https://example.com/` | [p. 2](Windows-CLI.md#web) |
| Read just the response headers | `curl.exe --head https://example.com/` | [p. 2](Windows-CLI.md#web) |
| Show my current folder | `Get-Location` | [p. 3](Windows-CLI.md#files-and-logs) |
| List the files and folders here | `Get-ChildItem` | [p. 3](Windows-CLI.md#files-and-logs) |
| List just the PDFs here | `Get-ChildItem -File -Filter '*.pdf'` | [p. 12](Windows-CLI.md#p08) |
| See free space on each drive | `Get-PSDrive -PSProvider FileSystem` | [p. 3](Windows-CLI.md#files-and-logs) |
| Find this PC’s name | `hostname.exe` | [p. 5](Windows-CLI.md#this-pc) |
| Find out who I’m signed in as | `whoami.exe` | [p. 30](Windows-CLI.md#p26) |
| See this PC’s IP addresses | `ipconfig` | [p. 16](Windows-CLI.md#p12) |
| See which network links are up | `Get-NetAdapter` | [p. 4](Windows-CLI.md#network-and-printing) |
| List the installed printers | `Get-Printer` | [p. 15](Windows-CLI.md#p11) |
| List the configured printer ports | `Get-PrinterPort` | [p. 15](Windows-CLI.md#p11) |
| Check the print service | `Get-Service -Name Spooler` | [p. 21](Windows-CLI.md#p17) |
| See what’s running | `Get-Process` | [p. 5](Windows-CLI.md#this-pc) |
| Look up earlier commands | `Get-History` | [p. 10](Windows-CLI.md#p06) |
| Find other printer commands | `Get-Command -Noun '*Print*'` | [p. 8](Windows-CLI.md#p04) |
| See the options for listing files | `Get-Command Get-ChildItem -Syntax` | [p. 9](Windows-CLI.md#p05) |
| Browse commands in a window | `Show-Command -PassThru` | [p. 8](Windows-CLI.md#p04) |

**Open Windows PowerShell** with **Win+R**, type `powershell.exe` and press **Enter**. Pick any row. Each command stands alone. The web examples contact `example.com`.

**[Download the 38-page PDF](https://github.com/isomorphisms/windows-cli/raw/refs/heads/main/Windows-CLI.pdf)** · **[Read the book online](Windows-CLI.md)**

## What else can I do?

| Job | Windows PowerShell example | More commands |
|---|---|---|
| Follow redirects to the final page | `curl.exe --location https://example.com/` | [Web and downloads](Windows-CLI.md#web) |
| Watch a text log for new faults | `Get-Content 'D:\press.log' -Tail 0 -Wait` | [Files and logs](Windows-CLI.md#files-and-logs) |
| See jobs still in a queue | `Get-PrintJob -PrinterName 'Line 2'` | [Printing and networking](Windows-CLI.md#network-and-printing) |
| Find every service with “Print” in its label | `Get-Service -DisplayName '*Print*'` | [This PC](Windows-CLI.md#this-pc) |

Replace the example path and printer name with your own. Use **Ctrl+C** to stop watching a log.

[Error messages](Windows-CLI.md#p02) · [Command index](Windows-CLI.md#p31) · [Service ticket](Windows-CLI.md#p34)

*Windows at the command line* is a field book for technicians using Windows 10 and 11. Print the PDF on US Letter at actual size. Page 38 can be photocopied or filled in using a PDF reader.
