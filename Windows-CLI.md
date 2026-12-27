<a id="p01"></a>

# What can I do?

Press **Win+R**, type `powershell` and press **Enter**.

### Find the print service

**PowerShell • paste this line**

```powershell
Get-Service | Out-GridView
```

Type `spool` in **Filter**. Read the print spooler’s **Status**. Clear the box. Click a column heading to sort. The window shows a snapshot.

### See processes, printers or files

**PowerShell • pick any line**

```powershell
Get-Process | Out-GridView
Get-Printer | Out-GridView
dir $env:windir | Out-GridView
```

The left side supplies the rows. The right side displays them. Try `Get-Process` on its own.

### Call it “list”

**PowerShell • change • use an unused name for this session**

```powershell
Set-Alias list Get-ChildItem
list $env:windir -Directory
list $env:windir -File
```

`dir` and `ls` already work. Now try `list` by itself. If `list` is taken, pick a different name [p. 34](#p30).

### See the choices

**PowerShell • browse commands and their options**

```powershell
Show-Command -PassThru
```

Type `printer` in **Name**. Select `Get-Printer`. **OK** shows you the command without running it.

| I want to… | Windows PowerShell | More |
|---|---|---|
| Fetch a web page | `curl.exe https://example.com/` | [p. 2](#web) |
| List files and folders here | `dir` | [p. 3](#files-and-logs) |
| See my network addresses | `ipconfig` | [p. 4](#network-and-printing) |
| Find other printer commands | `Get-Command -Noun '*Print*'` | [p. 5](#this-pc) |

**[Printable PDF](Windows-CLI.pdf)** · Windows at the command line · Edition 3 · Print on US Letter at actual size.

References  ·  [Out-GridView](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/out-gridview?view=powershell-5.1)  ·  [Show-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/show-command?view=powershell-5.1)  ·  [Get-ChildItem](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem?view=powershell-5.1)  ·  [Set-Alias](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/set-alias?view=powershell-5.1)  ·  [Get-Alias](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-alias?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="web"></a>

## 02 · Fetch a page or download a manual

| I want to… | Type this in Windows PowerShell |
|---|---|
| See what the server sent | `curl.exe https://example.com/` |
| Read only status and headers | `curl.exe --head https://example.com/` |
| See headers and page text together | `curl.exe --include https://example.com/` |
| Follow a redirect to its destination | `curl.exe --location https://example.com/` |
| Limit the whole transfer to 10 seconds | `curl.exe --max-time 10 https://example.com/` |
| Check which curl is installed | `curl.exe --version` |
| Look up curl’s own switches | `curl.exe --help` |

**Read the result.** A line such as `HTTP/2 200` gives the protocol and status. A `301` or `302` response can point you to another address in `Location`. Some servers refuse a headers-only request with `405`. Try the ordinary request on the first line. The page text is usually HTML.

### Change • save a copy of this book

**PowerShell • check the destination before writing**

```powershell
Test-Path -LiteralPath "$HOME\field-book.pdf"
```

If you get `True`, choose a fresh name, check it and use the new name below. Continue only with `False` and no error. Use the same window for both lines.

**PowerShell • the second line writes the file and can replace an existing one**

```powershell
$url = 'https://raw.githubusercontent.com/isomorphisms/windows-cli/main/Windows-CLI.pdf'
curl.exe --fail --location --output "$HOME\field-book.pdf" "$url"
```

Type `$LASTEXITCODE` next. Zero means curl reported success. `--fail` makes most HTTP errors fail the transfer. Check the saved PDF’s title and pages. See [p. 13](#p09).

> **Which curl?** In Windows PowerShell 5.1, `curl` can mean `Invoke-WebRequest`. Use `curl.exe` for the lines above. The PowerShell spelling for reading the same sample page is `(Invoke-WebRequest -UseBasicParsing -Uri 'https://example.com/').Content`.

References  ·  [curl on Windows](https://learn.microsoft.com/en-us/windows/curl/)  ·  [curl options](https://curl.se/docs/manpage.html)  ·  [Invoke-WebRequest](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="files-and-logs"></a>

## 03 · Find files, read logs and copy a report

| I want to… | Type this in Windows PowerShell |
|---|---|
| Show the current folder | `Get-Location` |
| List files including hidden ones | `dir -File -Force` |
| List just the subfolders | `dir -Directory` |
| Go up one folder | `Set-Location ..` |
| Go to my home folder | `Set-Location $HOME` |
| Find PDFs under Downloads | `Get-ChildItem "$HOME\Downloads\*.pdf" -File -Recurse` |
| Check free space on drive C | `Get-PSDrive -Name C` |
| Open a known drawing | `Invoke-Item -LiteralPath 'D:\Line 2\Brake.pdf'` |

`dir` is short for `Get-ChildItem` in PowerShell. Use it alone to list this folder, or name it yourself on [p. 34](#p30). Substitute real paths for the examples. Check the full filename before opening it. Downloads may have moved. See [p. 12](#p08).

### Follow a fault as it happens

| I want to… | PowerShell • substitute your text log |
|---|---|
| Read the last 20 lines | `Get-Content 'D:\press.log' -Tail 20` |
| Watch only new lines arrive | `Get-Content 'D:\press.log' -Tail 0 -Wait` |
| Find every line containing “fault” | `Select-String 'fault' 'D:\press.log' -SimpleMatch` |

Start the watch before the fault occurs. Press **Ctrl+C** to stop watching. To see what came just before a fault, replace `-Tail 0` with `-Tail 20`. `-SimpleMatch` treats the search as ordinary text.

### Change • copy without moving the original

**PowerShell • preview only**

```powershell
Copy-Item -LiteralPath 'D:\press.log' -Destination 'D:\Reports\press-1.log' -WhatIf
```

The preview describes the action. Before copying, check that the folder exists and the new name is unused. The next command can replace a file.

**PowerShell • change • make the copy**

```powershell
Copy-Item -LiteralPath 'D:\press.log' -Destination 'D:\Reports\press-1.log'
```

References  ·  [Get-ChildItem](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem?view=powershell-5.1)  ·  [Get-Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-content?view=powershell-5.1)  ·  [Select-String](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-string?view=powershell-5.1)  ·  [Copy-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/copy-item?view=powershell-5.1)  ·  [Get-PSDrive](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-psdrive?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="network-and-printing"></a>

## 04 · Check the cable, network and printer

| I want to… | Type this in Windows PowerShell | More |
|---|---|---|
| Identify the wired adapter | `Get-NetAdapter` | [p. 16](#p12) |
| Check address, mask and DNS | `ipconfig /all` | [p. 16](#p12) |
| List the available printer names | `Get-Printer` | [p. 15](#p11) |
| See the port for one queue | `(Get-Printer -Name 'Line 2').PortName` | [p. 15](#p11) |
| Look up that port by name | `Get-PrinterPort -Name 'ShopEast'` | [p. 15](#p11) |
| See the jobs waiting there | `Get-PrintJob -PrinterName 'Line 2'` | [p. 21](#p17) |
| Check the local print service | `Get-Service -Name Spooler` | [p. 21](#p17) |

Use the printer **Name** from the print dialog in place of `Line 2`. Use its **PortName** in place of `ShopEast`. The printer panel supplies the actual device address. All names, addresses and ports below are examples.

| I want to… | PowerShell • substitute the actual target | More |
|---|---|---|
| Ask for two replies | `ping -n 2 192.0.2.71` | [p. 18](#p14) |
| See which adapter Windows chose | `Find-NetRoute -RemoteIPAddress 192.0.2.71` | [p. 19](#p15) |
| Check the local hardware address | `arp -a 192.0.2.71` | [p. 19](#p15) |
| Resolve the device name | `nslookup press.example.test.` | [p. 20](#p16) |
| Try its assigned TCP service | `Test-NetConnection 192.0.2.71 -Port 9100` | [p. 20](#p16) |

### Which test answers my question?

What could give the same symptom? Pick a test where the two causes predict different results. **Ping** asks whether an echo comes back. **TCP** asks if a connection opens on the specified port. **Get-PrintJob** asks what Windows still has in a queue. A printer can accept TCP while Windows refuses to install it. See [p. 22](#p18).

> **Keep the whole reply.** For `Destination host unreachable`, the address immediately after `Reply from` tells you who reported the failure. It can be your own PC. See [p. 18](#p14).

For a direct cable, record the original adapter settings on [p. 24](#p20) before changing anything on [p. 25](#p21).

References  ·  [ping](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping)  ·  [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)  ·  [Get-Printer](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printer)  ·  [Get-PrintJob](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printjob)  ·  [Find-NetRoute](https://learn.microsoft.com/en-us/powershell/module/nettcpip/find-netroute)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="this-pc"></a>

## 05 · Inspect this PC and see more choices

| I want to… | Type this in Windows PowerShell | More |
|---|---|---|
| See the computer name | `hostname.exe` | [p. 38](#p34) |
| See the account running this window | `whoami.exe` | [p. 30](#p26) |
| See the Windows version and build | `winver.exe` | [p. 31](#p27) |
| See the PowerShell version | `$PSVersionTable.PSVersion` | [p. 33](#p29) |
| List running programs and processes | `Get-Process` | [p. 28](#p24) |
| Look for a program by name | `Get-Process -Name 'notepad'` | [p. 28](#p24) |
| Find services with “print” in the label | `Get-Service -DisplayName '*print*'` | [p. 30](#p26) |
| Read Windows Search status | `Get-Service -Name WSearch` | [p. 28](#p24) |
| See clipboard service instances | `Get-Service -Name 'cbdhsvc*'` | [p. 29](#p25) |
| Open the Services window | `services.msc` | [p. 30](#p26) |
| Open Remote Desktop options | `mstsc.exe` | [p. 27](#p23) |
| Find the installed SSH client | `Get-Command ssh.exe -All` | [p. 26](#p22) |

### Find every command about a part

| I want to… | PowerShell • try changing the noun | More |
|---|---|---|
| List operations on a service | `Get-Command -Noun Service` | [p. 8](#p04) |
| List operations that mention a file | `Get-Command -Noun '*File*'` | [p. 8](#p04) |
| See which inputs go together | `Get-Command Get-Service -Syntax` | [p. 9](#p05) |
| Read how one option works | `Get-Help Get-Service -Parameter Name` | [p. 9](#p05) |
| See examples installed here | `Get-Help Get-Service -Examples` | [p. 9](#p05) |
| Choose inputs on a form | `Show-Command Get-Service -PassThru` | [p. 8](#p04) |

> The last line opens a form. Click OK to see the command before running it. Read the verb. `Get` retrieves information. `Stop` and `Restart` can interrupt other people. To see what a local shortcut actually runs, turn to [p. 34](#p30).

References  ·  [Get-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process?view=powershell-5.1)  ·  [Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service?view=powershell-5.1)  ·  [Get-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-command?view=powershell-5.1)  ·  [Get-Help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help?view=powershell-5.1)  ·  [Show-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/show-command?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p02"></a>

## 06 · What did Windows say?

Read the first error and the line immediately above it. A later error may only tell you that the first operation left nothing to work with.

| Words or symptom | Question worth asking | Page |
|---|---|---|
| `>>` instead of the usual prompt | PowerShell is waiting for the rest of a line. | [p. 7](#p03) |
| `is not recognized` | Which shell? Is the command installed there? | [p. 7](#p03) [p. 8](#p04) |
| `A parameter cannot be found` | Check this version’s syntax and spelling. | [p. 9](#p05) |
| `A positional parameter cannot be found` | Name the inputs. Check quotes and spaces. | [p. 9](#p05) [p. 34](#p30) |
| `Cannot find path` or `Could not find file` | Read the folder in the error. Is it yours? | [p. 12](#p08) [p. 13](#p09) |
| `null-valued expression` | Which earlier step failed to supply a value? | [p. 13](#p09) [p. 23](#p19) |
| `Destination host unreachable` | Who sent that message? Read the address. | [p. 18](#p14) [p. 19](#p15) |
| `Request timed out` | Did the intended service answer separately? | [p. 20](#p16) |
| `could not find host` | Compare the name with its numeric address. | [p. 20](#p16) |
| `TcpTestSucceeded : True` but no paper | Match the queue, address and protocol. | [p. 15](#p11) [p. 21](#p17) [p. 22](#p18) |
| `Access is denied` or `0x80070005` | Which operation was denied? Keep its name. | [p. 22](#p18) [p. 30](#p26) |
| `non-connected sockets` | Find the failed connection and its destination. | [p. 23](#p19) |
| `Connection refused` | Check the service and assigned port. | [p. 26](#p22) |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Stop and verify the machine’s identity. | [p. 26](#p22) |
| Start opens but ignores typing | Try the same keys in Notepad. | [p. 28](#p24) |
| Paste works but Win+V does nothing | Check history settings for this user. | [p. 29](#p25) |
| Monitor went black | Check the monitor’s own menu and input. | [p. 31](#p27) |

> Copy the exact message, including the address after `Reply from`. Keep it beside the command that produced it on [p. 38](#p34).

References  ·  [ping](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping)  ·  [Windows errors](https://learn.microsoft.com/en-us/windows/win32/seccrypto/common-hresult-values)  ·  [Resolve-Path](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/resolve-path?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p03"></a>

## 07 · Get a prompt you can use

**Win** means the Windows logo key. Hold it and tap **R** to open Run. Type the name in the middle column, then press **Enter**.

| Open | Type in Run | How to tell |
|---|---|---|
| Windows PowerShell | `powershell.exe` | Usually `PS C:\Users\Tech>`. Start here. |
| Command Prompt | `cmd.exe` | Usually `C:\Users\Tech>`. Use for CMD lines. |
| PowerShell 7 | `pwsh.exe` | Separate install. It may also say `PS`. |
| Notepad | `notepad.exe` | A plain text window for checking typing. |
| Services | `services.msc` | A list of Windows services. See [p. 30](#p26). |

### The window and the language

Windows Terminal can hold several tabs. Each tab runs its own program. The title and prompt are clues. In a PowerShell tab, ask the running program for its version.

**PowerShell**

```powershell
$PSVersionTable.PSVersion
```

Read **Major** and **Minor**. A result of `5` and `1` means Windows PowerShell 5.1. A major version of `7` means PowerShell 7. Some Windows modules differ between them.

### What goes on the line

**Example screen • do not type the prompt**

```text
PS C:\Users\Tech> Get-Location
```

Type only `Get-Location`, then **Enter**. Windows prints the current folder. When the prompt returns, the shell is ready for another line. The prompt returning alone says nothing about whether a job finished correctly.

> **Stuck at `>>`?** PowerShell expects more text, often a closing quote or bracket. At an unfinished prompt, press **Esc** to clear the line or **Ctrl+C** to cancel. Check the whole line before trying again.

**Either** means the example works in both Command Prompt and Windows PowerShell. **Run** means the Win+R box. Start with ordinary permissions. See [p. 30](#p26) if an approved change requires elevation.

References  ·  [Start PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/windows-powershell/starting-windows-powershell)  ·  [PowerShell 7](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows)  ·  [Command precedence](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_command_precedence?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p04"></a>

## 08 · Find commands by the thing you have

PowerShell names many commands **Verb-Noun**. The noun names the part. The verb says what you can do with it. If you know only “printer,” put stars around `Print` to allow other letters on either side.

**PowerShell • list matching names**

```powershell
Get-Command -Noun '*Print*'
```

Look down **Name**. `Get-Printer` lists queues. `Get-PrintJob` lists the work in one queue. Verbs like `Add`, `Set` and `Remove` warn that a command can change the setup. Listing their names runs none of them.

### See the options as a form

**Windows PowerShell • desktop**

```powershell
Show-Command Get-Printer -PassThru
```

Each tab groups inputs that can go together. A star marks a required input. A check box turns a switch on. Try typing `Line 2` in **Name**. Click **OK**. With `-PassThru`, the result is a line of text you can inspect before deciding to use it.

| If you want… | Ask PowerShell |
|---|---|
| The full command browser | `Show-Command -PassThru` |
| Only queries about printers | `Get-Command -Verb Get -Noun '*Print*'` |
| Everything in one module | `Get-Command -Module PrintManagement` |
| A service-related command | `Get-Command -Noun '*Service*'` |
| Every parameter name for one tool | `(Get-Command Get-Printer).Parameters.Keys` |
| Valid combinations of inputs | `Get-Command Get-Printer -Syntax` |
| Full help installed here | `Get-Help Get-Printer -Full` |

> **No window?** Try the text queries in `powershell.exe`. A module is a package of related commands. If yours is missing, check the shell on [p. 7](#p03) and local syntax on [p. 9](#p05).

For a table you can filter, try `Get-Command -Noun '*Print*' | Out-GridView` on [p. 1](#p01).

**CMD**  Type `help` to browse. Try `help dir` for directory listings or `ipconfig /?` for that program’s own menu.

References  ·  [Show-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/show-command?view=powershell-5.1)  ·  [Get-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-command?view=powershell-5.1)  ·  [Get-Help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p05"></a>

## 09 · Read the list of options

A ticket says “test port 9100.” The address belongs to the device. The port selects a service on that device. Ask Windows how to put both on one line.

**PowerShell • inspect the command**

```powershell
Get-Command Test-NetConnection -Syntax
Get-Help Test-NetConnection -Parameter Port
Get-Help Test-NetConnection -Examples
```

The first line reads installed command information. The next two use help text, which may be incomplete on an offline PC. Type `Test-NetConnection` followed by a space and a hyphen, then press **Tab** to cycle parameter names.

### Read one syntax line at a time

**Two shortened alternatives from the syntax listing**

```text
Test-NetConnection [[-ComputerName] <String>] -Port <Int32>
Test-NetConnection [[-ComputerName] <String>] [-TraceRoute]
```

| Mark on the page | What to type |
|---|---|
| `-ComputerName` | A label. Follow it with the destination name or IP. |
| `<String>` or `<Int32>` | Replace the whole item with text or a whole number. Omit the angle brackets. |
| `[-ComputerName]` | The label can be left out in that position. Keep it when learning or comparing notes. |
| `[-TraceRoute]` | Optional switch. Supply the switch alone to use it. |
| A second syntax line | An alternative combination. `-TraceRoute` and `-Port` do not go together. |

**PowerShell • one completed example**

```powershell
Test-NetConnection -ComputerName 192.0.2.71 -Port 9100
```

> Use the port assigned to the device. Read `RemoteAddress`, `RemotePort` and `TcpTestSucceeded` together on [p. 20](#p16). An empty target can lead a command to use a default destination.

References  ·  [PowerShell syntax](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_command_syntax?view=powershell-5.1)  ·  [Get-Help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help?view=powershell-5.1)  ·  [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p06"></a>

## 10 · Find the last line without running it

A command worked last week. You remember only the word `Printer`. Recover the line first and read it before pressing **Enter**.

| At the prompt | What it does |
|---|---|
| **Up** and **Down** | Move through earlier lines. Stop on one to edit it. |
| **Ctrl+R** in PowerShell | With the usual PSReadLine bindings, type `Printer` to search backward. Press **Ctrl+R** again for an earlier match. |
| **Right Arrow** in the search | With the usual bindings, leave the match on the edit line. Check the entire line before pressing **Enter**. |
| **Esc** or **Ctrl+C** | Discard an unfinished line. Ctrl+C can interrupt a running command. |
| **Tab** and **Shift+Tab** | Cycle possible completions in PowerShell. Try a folder name or a parameter. |

**PowerShell • inspect instead of replaying**

```powershell
Get-History
Get-PSReadLineKeyHandler
```

`Get-History` covers this session. The line editor may remember earlier sessions. Check `ReverseSearchHistory` in the key list for the actual binding. **CMD** uses `doskey /history`.

### Recognize shorthand from somebody else’s screen

| You see in PowerShell | Read it as |
|---|---|
| `history` | `Get-History` lists the session’s commands. |
| `ls` or `dir` | `Get-ChildItem` lists items here. In CMD, `dir` has different switches. |
| `cd` | `Set-Location` changes the working folder. |
| `select` | `Select-Object` keeps the fields you ask for. |
| `curl` | In Windows PowerShell 5.1 this can mean `Invoke-WebRequest`. For `curl.exe` examples, see [p. 2](#web). |

> **Before reusing a line**  Read the destination digit by digit, especially after reconnecting a laptop. Check where a short name leads with `Get-Command sc -All`. See the file-overwrite trap on [p. 30](#p26). Keep credentials out of history.

References  ·  [Get-History](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-history?view=powershell-5.1)  ·  [PSReadLine](https://learn.microsoft.com/en-us/powershell/module/psreadline/about/about_psreadline)  ·  [Key bindings](https://learn.microsoft.com/en-us/powershell/module/psreadline/get-psreadlinekeyhandler)  ·  [doskey](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/doskey)  ·  [curl on Windows](https://learn.microsoft.com/en-us/windows/curl/)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p07"></a>

## 11 · Find the column Windows left out

The screen shows a queue name but cuts off its port. PowerShell often has more fields than it displays. Ask for the ones you need.

**PowerShell • try these in order**

```powershell
Get-Printer
Get-Printer | Get-Member
Get-Printer | Select-Object Name,DriverName,PortName
Get-Printer | Format-List Name,DriverName,PortName
```

### Read the vertical bar as “send each result to”

`Get-Printer` supplies one record per printer connection or queue. `Get-Member` shows what fields those records have. Look for rows marked `Property` or `NoteProperty`. The comma-separated names tell `Select-Object` which columns to keep. `Format-List` puts each field on its own line for reading.

**Example screen • one queue**

```text
Name       : Line 2
DriverName : Example PCL Driver
PortName   : ShopEast
```

| I want to… | Add this to `Get-Printer` after the bar |
|---|---|
| See available fields and methods | `Get-Member` |
| Keep only two columns | `Select-Object Name,PortName` |
| See three sample records | `Select-Object -First 3` |
| Read long values vertically | `Format-List Name,PortName` |

**Next**  Use `Get-PrinterPort -Name 'ShopEast'` as a new command on [p. 15](#p11).

**Order matters.** Keep `Format-List` at the end. Once PowerShell prepares the page for display, the next command receives formatting instructions. A program such as `ipconfig.exe` usually sends lines of plain text instead of records with named fields.

> **Nothing came through?** Run the part to the left of the first bar by itself. If there are no records, there are no fields for `Get-Member` to inspect. Check for an error before drawing conclusions.

References  ·  [Get-Member](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-member?view=powershell-5.1)  ·  [Select-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-object?view=powershell-5.1)  ·  [Format-List](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/format-list?view=powershell-5.1)  ·  [Pipelines](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p08"></a>

## 12 · Find the drawing or manual

You downloaded a manual. The prompt says `PS C:\Windows\System32>`. Typing `cd Downloads` here asks for a Downloads folder **inside System32**.

**PowerShell • locate the folder first**

```powershell
Get-Location
$HOME
Get-ChildItem -LiteralPath "$HOME\Downloads" -Filter '*.pdf' -File
```

`$HOME` is the signed-in user’s home folder. Double quotes expand it, even if the path contains spaces. Downloads can be moved. If the normal path fails, open the actual folder in File Explorer, press **Alt+D**, then **Ctrl+C** to copy its address. Use that full path in quotes.

### Narrow the list

| Choice | Effect in Get-ChildItem |
|---|---|
| `-LiteralPath 'D:\Line 2'` | Look in this exact folder. Spaces stay together. |
| `-Filter '*.pdf'` | Find PDF candidates. The star matches any run of characters. Verify the complete extension. |
| `-Filter '*rev*'` | Only names containing `rev`. |
| `-File` or `-Directory` | Choose files or folders. |
| `-Recurse` | Include subfolders. Start with one small folder to avoid a long search. |
| `-Force` | Include hidden items. Access permissions still apply. |

**PowerShell • list revisions in one folder**

```powershell
Get-ChildItem -LiteralPath 'D:\Line 2' -Filter '*rev*.pdf' -File
```

**CMD**  Try `dir /b /a:-d "D:\Line 2\*rev*.pdf"`. Use `/b` for bare names. `/a:-d` includes hidden files. Drop `/b` to see dates and sizes. Add `/s` to include subfolders.

> **Move only if useful.** In PowerShell, `Set-Location -LiteralPath 'D:\Line 2'` changes folder. In CMD, `cd /d "D:\Line 2"` changes both drive and folder. Or stay where you are and use a full filename on [p. 13](#p09).

References  ·  [Get-ChildItem](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem?view=powershell-5.1)  ·  [Get-Location](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-location?view=powershell-5.1)  ·  [Set-Location](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-location?view=powershell-5.1)  ·  [dir](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dir)  ·  [Directory.GetFiles Method](https://learn.microsoft.com/en-us/dotnet/api/system.io.directory.getfiles?view=netframework-4.8.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p09"></a>

## 13 · Check the exact file before printing

Two editions can have nearly identical names. Use the filename as printed by Windows. If in doubt, use **Copy as path** in File Explorer and replace the outer double quotes with single quotes. Double an apostrophe inside the name.

**PowerShell • replace the sample path, then run one line at a time**

```powershell
$drawing = 'D:\Line 2\Brake [B] rev D.pdf'
Test-Path -LiteralPath $drawing -PathType Leaf
Resolve-Path -LiteralPath $drawing
Get-Item -LiteralPath $drawing | Format-List FullName,Length,LastWriteTime
```

| Result | Next check |
|---|---|
| `False` or red error | Stop. Check the drive, folder, spelling and account. Return to [p. 12](#p08). |
| `True` | An item of the requested kind exists. Read its full path. |
| `Length : 0` | The file is empty. Locate a complete copy. |
| Several revisions | Open the candidate and compare the title block with the work order. A later timestamp can belong to an older drawing. |

### Why a file in plain sight can still be missing

`-LiteralPath` treats `[B]` as part of the filename. With a wildcard-aware path, brackets can select characters instead. PowerShell’s current location and a .NET program’s working directory can also differ.

**PowerShell • compare both directories**

```powershell
Get-Location
[Environment]::CurrentDirectory
```

`[IO.File]::ReadAllBytes(...)` reads a whole file into memory. A relative name can send it looking under System32. If a program needs a path, pass the full filesystem name. A PDF viewer can open the file directly.

> **Open a trusted PDF**  In the same PowerShell window, confirm the full name ends in `.pdf`. This command can also run programs. For your verified file use `Invoke-Item -LiteralPath $drawing`. Check the page and selected printer in the viewer before sending one copy. Continue at [p. 14](#p10).

References  ·  [Resolve-Path](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/resolve-path?view=powershell-5.1)  ·  [Test-Path](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/test-path?view=powershell-5.1)  ·  [Invoke-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/invoke-item?view=powershell-5.1)  ·  [ReadAllBytes](https://learn.microsoft.com/en-us/dotnet/api/system.io.file.readallbytes)  ·  [Working directory](https://learn.microsoft.com/en-us/dotnet/api/system.environment.currentdirectory)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p10"></a>

## 14 · Nothing came out

A printer answers a ping, but no label comes out. What did the reply prove? Something at that address answered an echo request. You still have to connect the job to the machine.

### Where could the job be?

| Possibility | What would distinguish it? | Look here |
|---|---|---|
| Went elsewhere | The selected queue’s destination differs from the machine in front of you. | Port [p. 15](#p11), panel [p. 17](#p13) |
| Waiting on this PC | The same job ID is still visible with a hold or error. Record that status. | Jobs [p. 21](#p17) |
| Waiting on a server | The queue points to a share. The server has its own view of the job. | Share [p. 15](#p11) [p. 22](#p18) |
| Held at the printer | The panel lists a release code, stock mismatch or open cover for this job. | Panel and tray [p. 38](#p34) |
| Wrong document | Compare the title block and page range with the work order. | File [p. 13](#p09) |

### Does this PC reach the actual print service?

**PowerShell • sample direct connection, using the assigned address and port**

```powershell
Test-NetConnection 192.0.2.71 -Port 9100
```

**True** rules out a total loss of contact with that endpoint at that instant. The test sends no label. **False** leaves several possibilities, including a closed port, a filter and a broken path. See [p. 18](#p14) [p. 19](#p15) [p. 20](#p16). A USB queue has no need for this test.

### What would another station tell you?

If someone else just printed to the **same queue** and saw paper at the **same machine**, what differs? Compare the selected queue, account, document and time. Two queues can share a friendly name and use different ports.

> **Before retrying**   A held label can still emerge after a fault clears. A job that disappeared from one queue may be waiting in another. Check for duplicates before sending a second copy.

References  ·  [Get-Printer](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printer)  ·  [Get-PrinterPort](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printerport)  ·  [Get-PrintJob](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printjob)  ·  [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p11"></a>

## 15 · Match the queue to its port

Read **Name** as the entry in the application’s print dialog. **PortName** is the Windows connection label. A label that looks like an IP address can survive a change of address.

**PowerShell • find the exact name, then substitute it**

```powershell
Get-Printer | Format-List Name,DriverName,PortName
Get-Printer -Name 'Line 2' | Format-List Name,PortName
Get-PrinterPort -Name 'ShopEast' | Format-List Name,PrinterHostAddress,PortNumber
```

Use the **PortName** from the preceding result in place of `ShopEast`. Running `Get-PrinterPort` alone lists the local ports. For standard TCP/IP ports, this second view gives the protocol.

**PowerShell • one command**

```powershell
Get-CimInstance Win32_TCPIPPrinterPort | Format-List Name,HostAddress,PortNumber,Protocol,Queue
```

**Example screen • find the record whose Name equals PortName**

```text
Name        : ShopEast
HostAddress : 192.0.2.71
PortNumber  : 9100
Protocol    : 1
```

| Port or connection | What follows |
|---|---|
| Standard TCP/IP, `1` | RAW. Test the recorded host and actual port on [p. 20](#p16). |
| Standard TCP/IP, `2` | LPR. Record the host and remote `Queue` name. A RAW test would ask a different question. |
| WSD or IPP | Discovery or Internet Printing Protocol. Check printer properties and the device panel. A standard TCP/IP row may be absent. |
| `\\server\share` | Follow the print server and share. The server may own the device port. |
| USB or a file destination | Check the cable or output file. No network test is required. |

> Record both names. **Line 2** is for `Get-PrintJob` on [p. 21](#p17). **ShopEast** is for `Get-PrinterPort`. A blank host field alone cannot tell you the printer is offline.

References  ·  [Get-Printer](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printer)  ·  [Get-PrinterPort](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printerport)  ·  [TCP/IP port fields](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-tcpipprinterport)  ·  [Get-PrintJob](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printjob)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p12"></a>

## 16 · Which adapter has the cable?

A laptop has wired Ethernet, Wi-Fi and a USB dock. Read one adapter’s block at a time. Each has its own state and addresses.

**Either**

```text
ipconfig
```

**Example screen • selected lines**

```text
Ethernet adapter Ethernet:
   IPv4 Address. . . . . . . . . . : 192.0.2.20
   Subnet Mask . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . : 192.0.2.1
Wireless LAN adapter Wi-Fi:
   Media State . . . . . . . . . . : Media disconnected
```

`Media disconnected` belongs to **Wi-Fi** here. Ethernet has an address. That alone cannot establish which interface Windows will use for the printer. Check the route on [p. 19](#p15).

| To see… | Use |
|---|---|
| All adapter details, including DHCP and DNS servers | **Either**  `ipconfig /all` |
| Adapter names, interface numbers, hardware descriptions, status and speed | **PowerShell**  `Get-NetAdapter` |
| Addresses, gateways and DNS together | **PowerShell**  `Get-NetIPConfiguration` |
| Virtual and disconnected interfaces too | **PowerShell**  `Get-NetIPConfiguration -All` |
| One adapter, after finding its `ifIndex` | **PowerShell**  `Get-NetIPConfiguration -InterfaceIndex 12` |

### If this adapter has no usable address

Check the port, cable, dock and link indication. An automatically assigned `169.254.x.x` address on a network expecting a DHCP lease is a reason to investigate address assignment. Some direct links intentionally use those addresses.

> **Copy one block onto [p. 38](#p34).** Include the adapter name. A blank gateway can be normal on a direct cable. To decide whether the gateway is involved, see [p. 17](#p13).

References  ·  [ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)  ·  [Get-NetAdapter](https://learn.microsoft.com/en-us/powershell/module/netadapter/get-netadapter)  ·  [Get-NetIPConfiguration](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipconfiguration)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p13"></a>

## 17 · Compare the addresses digit by digit

Get the current address from the printer’s network screen or configuration sheet. A sticker, old screenshot or remembered command may belong to a previous setup.

| Where you read it | Example IPv4 | What it identifies |
|---|---|---|
| Ethernet on this PC | `192.0.2.20` | Source candidate |
| Printer panel | `192.0.2.71` | Intended device |
| Windows port `ShopEast` | `192.0.2.71` | Configured destination |
| Line recalled with **Up** | `192.0.2.17` | A different address |
| Default gateway | `192.0.2.1` | Router for other networks |

**Stop at the fourth row.** Correct the destination before interpreting a failure or sending a document. A reply from `.17` would only tell you about that address.

### When is the printer directly reachable?

The PC’s mask `255.255.255.0` is also written `/24`. The first 24 bits, or three groups of digits, name this network. With ordinary routes, a PC at `192.0.2.20/24` will look for `192.0.2.71` on its local link.

| With this mask | How Windows would normally send |
|---|---|
| `192.0.2.71` | Directly to the printer’s link address. See [p. 19](#p15). |
| `198.51.100.71` | Via a router if a route exists. Check the next hop. |
| `192.0.2.0` and `192.0.2.255` | Network and broadcast addresses of this `/24`. Neither is an ordinary host address here. |

> **A mask can split a group.** A `/25` uses one bit of the last group. The two ranges are 0 to 127 and 128 to 255. `.20` and `.200` fall in different halves. For a different mask, a VPN or two cables, read the selected route on [p. 19](#p15).

Matching numbers cannot establish that two switch ports share a network. A separated switch segment or an unplugged device can leave both screens looking correct.

References  ·  [Find-NetRoute](https://learn.microsoft.com/en-us/powershell/module/nettcpip/find-netroute)  ·  [New-NetIPAddress](https://learn.microsoft.com/en-us/powershell/module/nettcpip/new-netipaddress)  ·  [Get-NetRoute](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netroute)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p14"></a>

## 18 · Who said “unreachable”?

Start with the numeric address on the device. In the examples the PC is `192.0.2.20`, the printer is `192.0.2.71` and the router is `192.0.2.1`.

**Either • send two echo requests**

```text
ping -n 2 192.0.2.71
```

### Read one complete line

**Example A • the target address answers**

```text
Reply from 192.0.2.71: bytes=32 time<1ms TTL=64
```

The address matches and the reply carries echo data. The printer address answered this test. Check the printing service separately on [p. 20](#p16).

**Example B • the PC answers**

```text
Reply from 192.0.2.20: Destination host unreachable.
```

The PC itself is reporting failure. If the route is direct, check whether it could find a local hardware address on [p. 19](#p15). If a router’s address appears instead, keep that address for the network technician.

**Example C • no answer in time**

```text
Request timed out.
```

No echo reply arrived before the deadline. A device or firewall can ignore echo while allowing printing. Test the configured TCP service. A packet count can hide the difference between an error and an echo reply.

| Windows choice | Effect |
|---|---|
| `-n 2` | Send two requests. The default is four. |
| `-w 1500` | Wait up to 1,500 milliseconds for each reply. |
| `-4` | Use IPv4 when checking a name with more than one address family. |
| `-t` | Continue until **Ctrl+C**. Use briefly while watching an intermittent link. |

> **Control check**  `ping -n 2 192.0.2.1` tests this example’s gateway. A reply shows a path to the router. Local printer traffic may never pass through it.

References  ·  [ping](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping)  ·  [TCP/IP troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/troubleshoot-tcp-ip-communication-guidance)  ·  [arp](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/arp)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p15"></a>

## 19 · Which way did Windows send it?

A laptop connected to two networks may have two plausible ways out. Find the source address and route Windows would choose for this specific destination.

**PowerShell**

```powershell
Find-NetRoute -RemoteIPAddress 192.0.2.71
```

**Example screen • selected fields from two records**

```text
IPAddress         : 192.0.2.20
InterfaceAlias    : Ethernet
InterfaceIndex    : 12
DestinationPrefix : 192.0.2.0/24
NextHop           : 0.0.0.0
```

The first record identifies the local address. The second describes the route. For IPv4, `0.0.0.0` in **NextHop** means directly on this link. A router’s address there means the PC hands traffic to that router.

### Does the PC know the next hardware address?

After the attempt on [p. 18](#p14), inspect the neighbor entry. Ethernet uses ARP to look up the local hardware address for an IPv4 address. For a routed destination, look up the **router** instead. Use the interface number above.

**PowerShell • direct link example**

```powershell
Get-NetNeighbor -InterfaceIndex 12 -IPAddress 192.0.2.71
```

| State | Interpretation |
|---|---|
| `Reachable` | Recent confirmation on this link. Check the service on [p. 20](#p16). |
| `Stale` | A stored address without recent confirmation. It can still work. |
| `Incomplete` | Windows is still trying to resolve the hardware address. |
| `Unreachable` | Windows could not reach this neighbor. Check the panel address, link and assigned network segment. |
| No matching row | Check the chosen interface and next hop again. Entries expire. |

> **Either**  `arp -a 192.0.2.71` shows stored IPv4 mappings. Read the interface heading. A stored mapping can outlast the device’s connection. Clearing it would discard evidence.

References  ·  [Find-NetRoute](https://learn.microsoft.com/en-us/powershell/module/nettcpip/find-netroute)  ·  [Get-NetRoute](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netroute)  ·  [Get-NetNeighbor](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netneighbor)  ·  [arp](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/arp)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p16"></a>

## 20 · Does the intended service answer?

A name, an IP address and a TCP port answer three different questions. Use the service and port recorded for that machine. A shared queue may point to a print server instead of the printer.

### If you have a name

**Either • compare the addresses**

```text
nslookup press.example.test.
ping -4 -n 1 press.example.test
```

In `nslookup`, the first **Address** usually belongs to the DNS server. Look below the answer’s **Name** for the device address. The final dot asks for that full DNS name. The address in brackets on the ping heading shows which one Windows chose, even if echo times out.

If the number works and the name points elsewhere, record both answers. DNS, local entries and cached names can differ. Keep the evidence before anyone changes the settings.

### If you know the address and configured port

**PowerShell • example RAW printer port**

```powershell
Test-NetConnection -ComputerName 192.0.2.71 -Port 9100
```

**Example screen • selected fields**

```text
RemoteAddress    : 192.0.2.71
RemotePort       : 9100
InterfaceAlias   : Ethernet
SourceAddress    : 192.0.2.20
TcpTestSucceeded : True
```

| Result | What you learned |
|---|---|
| `True` | This PC opened a TCP connection to that address and port at that time. No print job was sent. |
| `False` | The connection failed. Compare the address, source interface and configured service. A filter, missing listener or network fault can give this result. |
| `PingSucceeded` only | You may have omitted `-Port`. Check the command on [p. 9](#p05). |

> `-InformationLevel Quiet` returns only a yes or no. Keep the full display for fault finding. A successful handshake cannot establish printer identity, install permission or PDF support. See [p. 22](#p18).

References  ·  [nslookup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup)  ·  [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)  ·  [ping](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p17"></a>

## 21 · Is the job still in the queue?

Use the queue name exactly as Windows prints it. Quotes keep the space in `Line 2`. The port name from [p. 15](#p11) would ask about the wrong thing.

**PowerShell • inspect the local spooler and this queue**

```powershell
Get-Service -Name Spooler
Get-Printer -Name 'Line 2' | Format-List Name,PrinterStatus,PortName
Get-PrintJob -PrinterName 'Line 2' | Format-List ID,JobStatus,SubmittedTime
```

The spooler is the Windows service that manages queued printing. **Running** tells you about the local service. For a shared queue, the server has its own spooler and permissions.

| What you see | Next move |
|---|---|
| Spooler stopped | Find out whether it was stopped intentionally. Record the state on [p. 30](#p26) before requesting a change. |
| Queue name missing | Check the application’s selected printer and this account’s `Get-Printer` list. See [p. 22](#p18). |
| Same job ID still waiting | Note the time and status. Check for pause, hold, release code, stock size or a device message. |
| A job appears and disappears | It left this view. Check the server queue, destination and physical result. |
| No jobs and no error | None visible now. A short job can come and go between commands. |
| An error instead of a list | Keep its exact text. A failed query is different from an empty queue. |

### What a controlled test can establish

If an extra page is acceptable, open the queue first. Print **one** identified page from the application. Watch for a new ID and have someone check the intended output tray. Record the time, queue and physical result, without copying another person’s document title.

> **Shared equipment**  Restarting the spooler can interrupt every queue it serves. Deleting or resubmitting jobs can lose work or create duplicates. Keep the queue intact while tracing the first failure.

References  ·  [Get-PrintJob](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printjob)  ·  [Get-Printer](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printer)  ·  [Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service?view=powershell-5.1)  ·  [Sc.exe query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-query)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p18"></a>

## 22 · A port opens, but adding a printer fails

Two results from one PC can both be accurate.

**Example screen • same address, two operations**

```text
Test-NetConnection 192.0.2.71 -Port 9100
TcpTestSucceeded : True
Add-Printer -IppURL "192.0.2.71"
Access is denied. (0x80070005)
```

The first operation reached a TCP listener. The second asked Windows to add a printer using Internet Printing Protocol (IPP) discovery. An IP address is a valid input for directed discovery on versions that support `-IppURL`. The error says access was denied. It does not identify the rule or component that refused.

### Choose the connection Windows is meant to use

| What you were given | What to do |
|---|---|
| Existing queue name | Check `Get-Printer` first. Follow the queue to [p. 15](#p11) and [p. 21](#p17). |
| Print server and share | Use the organization’s assigned share. An example is `\\print01\Line2`. |
| IPP address or URL | Check `Get-Command Add-Printer -Syntax` for `-IppURL`. Confirm the device supports IPP. |
| A RAW port such as 9100 | Confirm a driver and queue are configured for that port. TCP success cannot establish IPP support. |

### Change • only for an approved installation

**Run**  `rundll32 printui.dll,PrintUIEntry /il` opens the Add Printer wizard. The final letters are lowercase **i** and **l**. To connect an assigned share in PowerShell, use the following form instead.

**PowerShell • change • replace the sample share**

```powershell
Add-Printer -ConnectionName '\\print01\Line2'
```

> If denied, record the method, target, exact error and time for the administrator. See [p. 30](#p26). After an approved install, find the new queue and verify one page on [p. 21](#p17). Sending raw PDF bytes would bypass the queue and requires a printer that understands that format.

References  ·  [Add-Printer](https://learn.microsoft.com/en-us/powershell/module/printmanagement/add-printer)  ·  [PrintUIEntry](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/rundll32-printui)  ·  [Windows errors](https://learn.microsoft.com/en-us/windows/win32/seccrypto/common-hresult-values)  ·  [RAW printing](https://learn.microsoft.com/en-us/windows/win32/printdocs/writeprinter)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p19"></a>

## 23 · Two service calls, one printer

These reconstructed calls use invented names and addresses. Each line records one observation. Cover the right column and decide what you would check next.

### First call • can reach it, cannot add it

| Observed | What follows |
|---|---|
| `Test-NetConnection 192.0.2.71 -Port 9100` shows `TcpTestSucceeded : True`. | Keep the destination, port and time. The TCP path worked then. |
| An IPP add at `192.0.2.71` returns `0x80070005`. | Preserve the denied operation. Find out whether there is already an assigned queue. See [p. 22](#p18). |
| A PDF read fails under `C:\Windows\System32`. | Fix the file path on [p. 13](#p09). The printer cannot cause a local file lookup to use the wrong folder. |

### Later call • used to work, now unreachable

| Observed | What follows |
|---|---|
| Saved command targets `192.0.2.17`. The panel still says `192.0.2.71`. | Correct the transposed digits. Discard the first result as evidence about this printer. |
| At the corrected address, ping reports `Reply from 192.0.2.20: Destination host unreachable.` | `.20` is the PC. Check its selected route, then the neighbor on that interface. See [p. 19](#p15). |
| The old note says “9100 worked.” | Retest the recorded endpoint now. The old observation has a different time. |

### Read a failed script from the top

`New-Object Net.Sockets.TcpClient` creates a client. With host and port it attempts a connection immediately. Without them it needs `Connect()` before `GetStream()`. A failed `ReadAllBytes` can leave no new bytes for `Write`. Old variables can even survive a failed assignment. Stop on the first failed prerequisite.

> **Useful handoff**  “At 09:10 Ethernet selected. PC .20 reported unreachable for panel address .71. No new job submitted. Next check the route and neighbor.” Give full addresses on the job sheet [p. 38](#p34).

References  ·  [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)  ·  [ReadAllBytes](https://learn.microsoft.com/en-us/dotnet/api/system.io.file.readallbytes)  ·  [GetStream](https://learn.microsoft.com/en-us/dotnet/api/system.net.sockets.tcpclient.getstream)  ·  [TcpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.sockets.tcpclient.-ctor?view=netframework-4.8.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p20"></a>

## 24 · Automatic or fixed address?

Before taking a laptop to a bench, record how to put it back. Windows can get its address automatically from DHCP while using a manually entered list of name servers (DNS).

**PowerShell • find the adapter, then replace 12 on every line**

```powershell
Get-NetAdapter | Format-List Name,InterfaceDescription,ifIndex,Status
Get-NetIPConfiguration -InterfaceIndex 12 -Detailed
Get-NetIPInterface -InterfaceIndex 12 -AddressFamily IPv4
Get-NetIPAddress -InterfaceIndex 12 -AddressFamily IPv4
Get-DnsClientServerAddress -InterfaceIndex 12 -AddressFamily IPv4
```

Read **Dhcp** on the IP interface, then **IPAddress**, **PrefixLength**, **AddressState** and **PrefixOrigin** on each address. A DHCP server lends settings for a period of time. `Manual` indicates an address entered or assigned explicitly.

**CMD • replace Bench with the exact adapter name**

```bat
netsh interface ipv4 show config name="Bench"
```

Look for whether DNS servers are supplied through DHCP or set statically. Copy the gateway and every address before changing anything. If you see multiple addresses, gateways or a custom DNS arrangement, preserve the whole configuration and use the site procedure.

### Recognize what a saved script will change

| Command in the script | What to check before using it |
|---|---|
| `Set-NetIPInterface` | Which adapter and address family? `-Dhcp Enabled` requests automatic addressing. `-Dhcp Disabled` turns it off. |
| `New-NetIPAddress` | Adds an address. Can automatically disable DHCP on that interface. |
| `Remove-NetIPAddress` | Removes addresses. Check all matching records first. |
| `Set-DnsClientServerAddress` | Sets name servers separately. `-ResetServerAddresses` restores defaults. |
| `ipconfig /renew "Bench"` | Requests a lease for an adapter already using DHCP. |

> **Do you depend on this link to stay connected?** Changing the active adapter can terminate your session. Work locally on a dedicated adapter with a known return plan. See [p. 25](#p21).

References  ·  [Get-NetIPInterface](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipinterface)  ·  [Get-NetIPAddress](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipaddress)  ·  [Get-DnsClientServerAddress](https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclientserveraddress)  ·  [Netsh interface](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-interface)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p21"></a>

## 25 · A direct cable on the bench

**Change • elevated CMD • isolated test setup only.** This example starts with a dedicated adapter already named `Bench`, automatic IPv4 and automatic DNS, with no extra addresses, gateways or custom routes. Have the PC in front of you. Record its starting state on [p. 24](#p20).

### 1   Confirm both ends before switching

The example device is `192.0.2.71/24`. The bench plan assigns the laptop a different, unused address, `192.0.2.20/24`. Both share one cable. Neither end needs a gateway for this exchange. Substitute your approved values. A failed ping cannot establish that an address is free.

**CMD • check the name and initial settings**

```bat
netsh interface ipv4 show config name="Bench"
```

### 2   Set only the dedicated adapter

`set address` replaces previous static addresses and default gateways on that interface. This change persists across restarts. Restore DHCP in step 3. The next box contains **one line**.

**CMD • change • one line**

```bat
netsh interface ipv4 set address name="Bench" source=static address=192.0.2.20/24 gateway=none
```

**CMD • verify before using the device**

```bat
netsh interface ipv4 show config name="Bench"
ping -n 2 192.0.2.71
```

Expect the chosen address and mask, with no default gateway on Bench. If anything differs, re-read the configuration. Check the route on [p. 19](#p15) before attributing a failure to the device.

### 3   Restore this adapter’s original DHCP mode

**CMD • change • for this starting state only**

```bat
netsh interface ipv4 set address name="Bench" source=dhcp
```

Reconnect to the original authorized network. Check `ipconfig /all` and `netsh interface ipv4 show config name="Bench"`. If a new lease is needed, use `ipconfig /renew "Bench"`. Verify DNS, gateway and the original service.

> Returning to DHCP restores the method. The server may issue a different address. If access was denied, check the actual state before retrying. A series of commands can stop halfway through. See [p. 30](#p26).

References  ·  [Netsh interface](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-interface)  ·  [New-NetIPAddress](https://learn.microsoft.com/en-us/powershell/module/nettcpip/new-netipaddress)  ·  [ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p22"></a>

## 26 · Open a shell on a known machine

Get the assigned account, host, port and expected host key fingerprint from the machine owner. A PuTTY saved session can use a different port from the default.

**PowerShell • identify the local client**

```powershell
Get-Command ssh.exe -All
ssh.exe -V
```

If Windows cannot find the program, check whether OpenSSH Client is installed or use the site’s existing client. In **Either** shell `wsl.exe --list --verbose` lists installed Linux environments when WSL is available. A Linux shell can have its own SSH client, keys and saved host list.

### Enter the same settings in two clients

| Field | PuTTY | Windows OpenSSH |
|---|---|---|
| Host | Host Name | `press.example.test` |
| Connection type | SSH | `ssh.exe` |
| Login | User name when prompted | `tech@press.example.test` |
| TCP port | Port box | `-p 2222` here. Usually 22 if omitted. |

**Either • example with a nonstandard assigned port**

```text
ssh.exe -p 2222 tech@press.example.test
```

Use a space after `-p`. Keep the port out of the hostname. Compare the fingerprint with the trusted record before accepting a new key. Enter credentials only at the appropriate prompt. After login, commands run on the far machine. Use `exit` at a normal remote shell prompt to return.

| Message | Check |
|---|---|
| Could not resolve hostname | Spelling and DNS on [p. 20](#p16). |
| Connection refused | Check the assigned service and port. A filter can also reject a connection. |
| Permission denied | Check account and approved sign-in method. |
| Host identification changed | Stop. Confirm the new key independently with the owner. |

> If an old controller offers no compatible algorithm, keep the exact message for its maintainer. Preserve the identity checks. To copy a report or see a desktop, see [p. 27](#p23).

References  ·  [Windows SSH](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)  ·  [ssh manual](https://man.openbsd.org/ssh)  ·  [OpenSSH](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-overview)  ·  [WSL](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p23"></a>

## 27 · Copy a report or open a desktop

A remote shell runs programs on another machine. A transfer moves a copy. Remote Desktop opens a graphical session. Agree with the operator which job you need.

### Change • copy a report to the local PC

Use the **local** PowerShell prompt. Check that the receiving folder exists and the filename is unused. A transfer can overwrite a file. Choose an approved folder and a fresh filename.

**PowerShell • check both before copying**

```powershell
Test-Path -LiteralPath 'D:\Reports' -PathType Container
Test-Path -LiteralPath 'D:\Reports\press-0710.txt'
```

Proceed only if the first returns `True`, the second `False`, and neither reports an error. Here the remote account has a readable file at `/reports/shift.txt` on a Unix-like server.

**PowerShell • change • copy from the server**

```powershell
scp.exe -P 2222 tech@press.example.test:/reports/shift.txt 'D:\Reports\press-0710.txt'
```

The source comes first. `scp` uses **capital P** for the port. `ssh` uses lowercase `p`. The colon after the host introduces the remote path. Check the host identity on [p. 26](#p22), then verify the local copy on [p. 13](#p09).

### Change • connect to a Windows desktop

**Run**  `mstsc.exe` opens Remote Desktop Connection. Use **Show Options** to review computer, account and local resources. Check that clipboard and drive sharing fit site rules.

| Run entry | Effect |
|---|---|
| `mstsc.exe /v:desk.example.test` | Select a particular computer. |
| `mstsc.exe /v:desk.example.test /f` | Request a full-screen session. |
| `mstsc.exe /?` | Read the available switches locally. |

> **Coordinate first.** A connection can interrupt or lock the operator’s desktop. Verify the computer identity before proceeding. Disconnecting can leave a session running. Signing out can close its programs.

References  ·  [scp manual](https://man.openbsd.org/scp)  ·  [mstsc](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mstsc)  ·  [SSH key management](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p24"></a>

## 28 · Start opens but typing does nothing

A keyboard can work in ordinary programs while Search ignores it. Use one harmless word such as `pump` for each test. This keeps missing letters separate from missing search results.

| Try | What to watch |
|---|---|
| **Win+R**, type `notepad.exe`, press **Enter** | Can Run accept characters and launch an application? |
| Type `pump` in Notepad | Do all four letters appear? Try a second application. |
| Press **Win+S**, type `pump` | Does the panel appear? Does it echo the letters? |
| Try a known app name | If typing works, can Search find `notepad`? Check whether only file results are missing. |

### Inspect the affected parts

**PowerShell • Windows 11**

```powershell
Get-Process -Name SearchHost
Get-Service -Name WSearch
Get-Service -Name TextInputManagementService
```

Windows 10 may use `SearchUI`. Process and service names vary by build. A missing name means the query found no match. `WSearch` concerns search and indexing. File indexing is a poor first lead when the box cannot even display a typed letter.

**Run**  `services.msc` opens the service list. `ctfmon.exe` is associated with desktop text input. Seeing its name in an old fix does not establish the cause. Leave startup settings intact while isolating the symptom.

### Change • restart only the affected search process

With permission to interrupt Search, press **Ctrl+Shift+Esc**, open **Details** and identify your own `SearchHost.exe` on Windows 11 or `SearchUI.exe` on Windows 10. End that process only. Open Search again so Windows restarts it. Repeat the same word test.

> If Notepad also missed letters, check the keyboard and input layout. If only a shortcut fails, compare Win+R and Win+V on [p. 29](#p25). If Search accepts words but misses files, record one exact missing path from [p. 13](#p09).

References  ·  [Windows Search](https://learn.microsoft.com/en-us/troubleshoot/windows-client/shell-experience/fix-problems-in-windows-search)  ·  [Search indexing](https://learn.microsoft.com/en-us/troubleshoot/windows-client/shell-experience/windows-search-performance-issues)  ·  [Text services](https://learn.microsoft.com/en-us/windows/win32/tsf/64-bit-platform-considerations)  ·  [Get-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p25"></a>

## 29 · Paste works, but Win+V does nothing

Ordinary paste uses the current clipboard item. **Win+V** opens history, which has its own setting. Use invented text. A shared PC may retain copied items.

### Reproduce the symptom with two words

In Notepad, type `pump`. Select the word and press **Ctrl+C**. Put the cursor on a new line and press **Ctrl+V**. Now copy `valve` and open **Win+V**. If history was already on, look for both items.

| Result | Next check |
|---|---|
| Ctrl+V fails too | Repeat within one local Notepad window. Check the keyboard and whether another application is intercepting the keys. |
| Only Win+V fails | Use **Win+R** and type `ms-settings:clipboard`. Read the history setting and any management notice. |
| History is off | **Change**  Enabling it retains future copied items. If approved and wanted, turn it on and repeat with fresh words. |
| Win shortcuts fail together | Try the other Windows key. Check keyboard remapping software. In AutoHotkey scripts, `#v::` can bind Win+V. |

### Inspect without changing policy

**PowerShell • clipboard services for user sessions**

```powershell
Get-Service -Name 'cbdhsvc*' | Format-List Name,Status
```

A suffix can identify a per-user service instance. A list may include more than your session. Avoid restarting every match.

**CMD • read one machine policy value**

```bat
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\System" /v AllowClipboardHistory
```

> A value of `0x0` here disables history by this policy. “Unable to find” means this particular value or key was absent. There is nothing there to delete. Other settings can still apply. Sync between computers is a separate choice.

References  ·  [Clipboard](https://support.microsoft.com/en-us/windows/apps/using-the-clipboard)  ·  [Per-user services](https://learn.microsoft.com/en-us/windows/application-management/per-user-services-in-windows)  ·  [Settings shortcuts](https://learn.microsoft.com/en-us/windows/apps/develop/launch/launch-settings)  ·  [Clipboard policy](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience)  ·  [reg query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-query)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p26"></a>

## 30 · A service stopped or access was denied

Identify the account and exact action. Reading a service, starting it and changing what happens at boot can require different permissions.

**Either • identify this session and query the print service**

```text
whoami
sc.exe query Spooler
```

**PowerShell • compare names and status**

```powershell
Get-Service -Name Spooler | Format-List Name,DisplayName,Status
Get-Service -DisplayName '*Print*'
Get-Command sc -All
```

**Name** is the identifier used by `sc.exe`. **DisplayName** is the friendly, sometimes translated label. In `services.msc`, compare **Status** with **Startup Type**. A service can be configured to start on demand and be stopped now.

> **Always include .exe on sc.exe.** In Windows PowerShell 5.1 the short name `sc` can mean `Set-Content`. Typing `sc query Spooler` there can write to a file named `query`.

| Operation | What it does |
|---|---|
| `Get-Service`, `sc.exe query` | Read the current state. |
| `Start-Service`, `sc.exe start` | Start a stopped service if allowed. |
| `Restart-Service` | Interrupt the service and start it again. Check affected users first. |
| `sc.exe config` | Change saved settings. Inspect the intended startup setting first. |

### Change • when an approved task requires elevation

**PowerShell**  `Start-Process powershell.exe -Verb RunAs` requests a separate elevated window. For CMD substitute `cmd.exe`. Confirm the request only for authorized maintenance. Check `whoami` and the folder again in the new window.

`whoami /groups` can show membership with a deny-only flag. A group name alone cannot establish elevation. If denied, keep the command, target and error. An administrator may still be subject to policy. See [p. 22](#p18) and [p. 25](#p21).

References  ·  [Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service?view=powershell-5.1)  ·  [Set-Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-content?view=powershell-5.1)  ·  [Sc.exe query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-query)  ·  [UAC](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/how-it-works)  ·  [Start-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p27"></a>

## 31 · A monitor went blank

First establish whether you have a working display anywhere. If this is an operator station, arrange another way to observe the process before changing the display.

| What you can see | Check |
|---|---|
| No monitor menu | Power, indicator and the monitor’s own controls. |
| “No signal” | Compare the selected input with the actual cable. Check the dock and the PC end. |
| Only one screen works | On the working screen, open **Win+P** to inspect projection mode. |
| One program missing | Try **Alt+Tab**. A window may be on the other display. |
| Black screen with a pointer | Try **Ctrl+Alt+Delete** at the local console. If a Windows screen appears, record that result and press **Esc** to return. |

### Change • projection and graphics

**Win+P** gives four choices. Inspect them on a visible screen before changing mode. Use the arrow keys and **Enter** to select. Avoid cycling blindly on equipment in use.

| Mode | What appears |
|---|---|
| PC screen only | The main PC display is used. |
| Duplicate | The same desktop appears on both. |
| Extend | Windows can occupy different displays. |
| Second screen only | The external display is used. The laptop panel may go dark. |

With permission to interrupt the displays, **Win+Ctrl+Shift+B** requests a graphics reset. A beep or flicker can accompany it. Check both displays afterward. Avoid repeating it if the problem persists.

> **Once visible**  Use **Run** `winver` for version and build, or **CMD** `ver` for a short version string. Record which monitor failed, the selected input, projection mode and what restored the picture. See [p. 38](#p34).

References  ·  [Blank screens](https://support.microsoft.com/en-us/windows/hardware/display-graphics/troubleshooting-blank-screens-in-windows)  ·  [ver](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ver)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p28"></a>

## 32 · Check Windows before repairing it

Start here if there is evidence of damaged system components or a maintenance plan calls for it. A printer installation denial alone gives little reason to repair Windows. Use a local elevated Command Prompt on [p. 30](#p26).

### Inspect first

| CMD • elevated | Scope |
|---|---|
| `sfc /verifyonly` | Check protected system files without replacing them. |
| `DISM.exe /Online /Cleanup-Image /CheckHealth` | Check whether the current Windows image is already flagged as damaged. |
| `DISM.exe /Online /Cleanup-Image /ScanHealth` | Run a deeper corruption scan of the component store. Allow time. |

**SFC** is System File Checker. **DISM** maintains Windows images. Here `/Online` means the Windows installation currently running. The switch says nothing about internet access.

### Change • approved repair window

Save work first. Allow time for repairs and any required restart. On a managed station, establish where repair files will come from. DISM can need Windows Update or an approved matching source.

**CMD • elevated • repair the Windows image**

```bat
DISM.exe /Online /Cleanup-Image /RestoreHealth
```

Read the final result. If it reports missing source files or an error, keep the exact code and stop this sequence. After a successful repair, run the file check below and wait for its final report.

**CMD • elevated • check and repair protected files**

```bat
sfc /scannow
```

Record the result. Follow the approved restart procedure if required. Repeat the original failing operation. “Repaired files” is a finding about files. Whether the original symptom cleared is a second observation.

> **Package installation**  `DISM /Add-Package` installs a selected update package. Check the assigned update, Windows build, architecture and maintenance instructions before considering it.

References  ·  [sfc](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sfc)  ·  [File repair](https://support.microsoft.com/en-us/windows/experience/backup-recovery/using-system-file-checker-in-windows)  ·  [Windows image repair](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/repair-a-windows-image)  ·  [DISM packages](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/dism-operating-system-package-servicing-command-line-options)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p29"></a>

## 33 · Which PowerShell did I just open?

A software update may leave the old program exactly where it was. Windows PowerShell 5.1 and PowerShell 7 can coexist. A shortcut can still open the older one.

**PowerShell • identify this process and the installed choices**

```powershell
$PSVersionTable.PSVersion
$PSHOME
Get-Command powershell.exe -All
Get-Command pwsh.exe -All
```

`$PSHOME` is the program’s folder. `$HOME` is the user’s folder. A missing `pwsh.exe` result means this session could not discover it by that name. An installation outside the search path may still exist.

| Question | Command |
|---|---|
| Which copy opens from Run? | Try `powershell.exe`, then `pwsh.exe` separately. Read the version in each window. |
| Which PowerShell packages can Windows Package Manager see? | `winget list PowerShell` |
| Is the stable package listed by exact ID? | `winget list --id Microsoft.PowerShell --exact` |
| Which apps have upgrades? | `winget list --upgrade-available` |
| Which switches work here? | `winget upgrade --help` |

WinGet may consult configured software sources and ask about agreements. Follow the site’s software policy. If it is unavailable, the version checks above still work.

### Change • update an approved PowerShell 7 install

**Either • only after matching the installed ID**

```text
winget upgrade --id Microsoft.PowerShell --exact
```

Check the final result. Open a **new** `pwsh.exe` session and read `$PSVersionTable.PSVersion` there. Recheck the original command with `Get-Command` before concluding that a missing parameter is now available.

> For Windows printing and networking, try the installed `powershell.exe` first. If a command works in one shell only, record both versions and the command’s **Source** column on [p. 38](#p34).

References  ·  [PowerShell 7](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows)  ·  [WinGet list](https://learn.microsoft.com/en-us/windows/package-manager/winget/list)  ·  [WinGet upgrade](https://learn.microsoft.com/en-us/windows/package-manager/winget/upgrade)  ·  [Command precedence](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_command_precedence?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p30"></a>

## 34 · Give a command your own name

| I want to… | Windows PowerShell |
|---|---|
| List the files and folders here | `dir` |
| See what `dir` calls | `Get-Alias dir` |
| Find every alias for that command | `Get-Alias -Definition Get-ChildItem` |
| See my current aliases | `Get-Alias` |
| See whether `list` is taken | `Get-Command list -All` |
| See what runs if I type `curl` | `Get-Command curl -All` |

**Why “child”?** Open a folder. Its files and subfolders are its children. `Get-ChildItem` lists that level. Add `-Recurse` to go deeper. See [p. 12](#p08).

### Give a command a name

An unknown name gives a “not recognized” error. That’s what you want here. If a name already works, choose another. `Set-Alias` can redefine an alias or hide another command.

**PowerShell • change • pick a definition for this session**

```powershell
Set-Alias list Get-ChildItem
Set-Alias printers Get-Printer
Set-Alias processes Get-Process
```

Type `list -Directory`, `printers` or `processes`. The same options work under either name. Check someone else’s shortcuts with `Get-Command static,dhcp -All` before using them on an adapter [p. 24](#p20).

### Give a whole line a name

**PowerShell • change • functions remember the options too**

```powershell
function files { Get-ChildItem -File }
function folders { Get-ChildItem -Directory }
function pdfs { Get-ChildItem -File -Filter '*.pdf' }
```

Type `pdfs` in a folder with PDFs. Try `files` there. To read the definition, use `(Get-Command pdfs).Definition`. Close the session to discard these names.

> **Keep a name.** If personal profiles are allowed, `$PROFILE` shows the startup file for this user and host. Check with `Test-Path $PROFILE`. If it exists, open it with `notepad.exe $PROFILE`. Add just the definition on a new line, save and reopen the same shell. Leave existing lines intact. If it’s missing or blocked, use the temporary names above.

References  ·  [Aliases](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_aliases?view=powershell-5.1)  ·  [Set-Alias](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/set-alias?view=powershell-5.1)  ·  [Get-Alias](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-alias?view=powershell-5.1)  ·  [Profiles](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles?view=powershell-5.1)  ·  [Command precedence](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_command_precedence?view=powershell-5.1)  ·  [Functions](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p31"></a>

## 35 · Command index   /   $ to Get-Member

**PS** means Windows PowerShell. **CMD** means Command Prompt. **Run** means Win+R.

| Name on screen | Use | Page |
|---|---|---|
| `$HOME` | User’s home directory | [p. 12](#p08) |
| `$PROFILE` | Startup file for this PowerShell host | [p. 34](#p30) |
| `$PSHOME` | Running PowerShell installation | [p. 33](#p29) |
| `$PSVersionTable.PSVersion` | Version in this window | [p. 7](#p03) [p. 33](#p29) |
| `[Environment]::CurrentDirectory` | Process working directory | [p. 13](#p09) |
| `[IO.File]::ReadAllBytes` | Read a complete file into memory | [p. 13](#p09) [p. 23](#p19) |
| `Add-Printer` | Connect a share or discover an IPP device | [p. 22](#p18) |
| `arp -a` | Inspect IPv4 hardware mappings | [p. 19](#p15) |
| `cd`, `cd /d` | Change folder, including drive in CMD | [p. 12](#p08) |
| `cmd.exe` | Open Command Prompt | [p. 7](#p03) |
| `Copy-Item` | Preview or make a file copy | [p. 3](#files-and-logs) |
| `ctfmon.exe` | Recognize a text input component | [p. 28](#p24) |
| `curl`, `curl.exe` | Fetch web pages, headers and files | [p. 2](#web) [p. 10](#p06) |
| `dir` | List a folder in CMD or PS | [p. 1](#p01) [p. 34](#p30) |
| `DISM.exe` | Check or repair a Windows image | [p. 32](#p28) |
| `doskey /history` | Review recent CMD lines | [p. 10](#p06) |
| `exit` | Leave a remote shell | [p. 26](#p22) |
| `Find-NetRoute` | Determine source address and route | [p. 19](#p15) |
| `Format-List` | Read fields vertically | [p. 11](#p07) [p. 15](#p11) |
| `function` | Give a whole line a name | [p. 34](#p30) |
| `Get-Alias` | Look up a short name | [p. 34](#p30) |
| `Get-ChildItem` | List a folder as `dir` or `ls` | [p. 12](#p08) [p. 34](#p30) |
| `Get-CimInstance` | Read standard TCP/IP port records | [p. 15](#p11) |
| `Get-Command` | Discover commands and syntax | [p. 8](#p04) [p. 9](#p05) |
| `Get-Content` | Read or follow a log | [p. 3](#files-and-logs) |
| `Get-DnsClientServerAddress` | Show name servers | [p. 24](#p20) |
| `Get-Help` | Read one parameter or examples | [p. 5](#this-pc) [p. 9](#p05) |
| `Get-History` | Review this PowerShell session | [p. 10](#p06) |
| `Get-Item` | Inspect an exact name, length and date | [p. 13](#p09) |
| `Get-Location` | Show the current PowerShell folder | [p. 3](#files-and-logs) [p. 12](#p08) |
| `Get-Member` | Discover the available fields | [p. 11](#p07) |

References  ·  [Get-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-command?view=powershell-5.1)  ·  [Get-Help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help?view=powershell-5.1)  ·  [Automatic variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p32"></a>

## 36 · Command index   /   Get-Net to netsh

For a printer, follow **Name** to the Windows queue and **PortName** to its connection. For an adapter, follow **ifIndex** to its configuration.

| Name on screen | Use | Page |
|---|---|---|
| `Get-NetAdapter` | Identify the cable or wireless interface | [p. 16](#p12) [p. 24](#p20) |
| `Get-NetIPAddress` | Inspect source and state of an address | [p. 24](#p20) |
| `Get-NetIPConfiguration` | See IP, gateway and DNS together | [p. 16](#p12) [p. 24](#p20) |
| `Get-NetIPInterface` | Check automatic addressing by family | [p. 24](#p20) |
| `Get-NetNeighbor` | Inspect the next local hardware address | [p. 19](#p15) |
| `Get-Printer` | List installed queues and connections | [p. 14](#p10) [p. 15](#p11) |
| `Get-PrinterPort` | Look up the named port | [p. 15](#p11) |
| `Get-PrintJob` | List jobs visible in a specific queue | [p. 21](#p17) |
| `Get-Process` | List processes or find one by name | [p. 5](#this-pc) [p. 28](#p24) |
| `Get-PSDrive` | Check free space on a drive | [p. 3](#files-and-logs) |
| `Get-PSReadLineKeyHandler` | Look up keyboard bindings | [p. 10](#p06) |
| `Get-Service` | Check Windows service status | [p. 5](#this-pc) [p. 30](#p26) |
| `GetStream` | Recognize a socket error | [p. 23](#p19) |
| `help` | List CMD commands | [p. 8](#p04) |
| `history` | Recall PowerShell commands | [p. 10](#p06) |
| `hostname.exe` | Read this PC’s name | [p. 5](#this-pc) |
| `Invoke-Item` | Open a verified PDF | [p. 13](#p09) |
| `Invoke-WebRequest` | Read a web page in PowerShell | [p. 2](#web) |
| `ipconfig` | Read the PC’s addresses and mask | [p. 16](#p12) |
| `ipconfig /all` | Check DHCP, adapters and DNS | [p. 16](#p12) [p. 25](#p21) |
| `ipconfig /renew` | Request a lease on a DHCP adapter | [p. 24](#p20) [p. 25](#p21) |
| `list` | Make your own alias | [p. 1](#p01) [p. 34](#p30) |
| `ls` | List a folder | [p. 1](#p01) [p. 34](#p30) |
| `ms-settings:clipboard` | Open clipboard preferences | [p. 29](#p25) |
| `mstsc.exe` | Connect to a Windows desktop | [p. 27](#p23) |
| `netsh interface ipv4` | Inspect or change an adapter | [p. 24](#p20) [p. 25](#p21) |
| `Net.Sockets.TcpClient` | Recognize a direct connection attempt | [p. 23](#p19) |

### From the keyboard

**Win+R** opens Run [p. 7](#p03). **Ctrl+R** searches earlier lines [p. 10](#p06). **Win+S** opens Search [p. 28](#p24). **Win+V** opens clipboard history [p. 29](#p25). **Win+P** selects a display mode [p. 31](#p27). **Ctrl+Shift+Esc** opens Task Manager [p. 28](#p24).

References  ·  [Get-NetAdapter](https://learn.microsoft.com/en-us/powershell/module/netadapter/get-netadapter)  ·  [Get-Printer](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printer)  ·  [Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p33"></a>

## 37 · Command index   /   New to WSL

| Name on screen | Use | Page |
|---|---|---|
| `New-NetIPAddress` | Assign an IP address | [p. 24](#p20) |
| `New-Object` | Recognize a connection attempt | [p. 23](#p19) |
| `notepad.exe` | Test typing or inspect a profile | [p. 28](#p24) [p. 34](#p30) |
| `nslookup` | Check the DNS answer | [p. 20](#p16) |
| `Out-GridView` | Sort and filter results in a window | [p. 1](#p01) [p. 8](#p04) |
| `ping` | Request an echo and read the reporter | [p. 18](#p14) |
| `powershell.exe` | Open Windows PowerShell | [p. 7](#p03) [p. 33](#p29) |
| `PrintUIEntry` | Find the Add Printer wizard | [p. 22](#p18) |
| `pwsh.exe` | Open PowerShell 7 if installed | [p. 33](#p29) |
| `reg query` | Inspect one clipboard policy | [p. 29](#p25) |
| `Remove-NetIPAddress` | Recognize address removal | [p. 24](#p20) |
| `Resolve-Path` | Resolve an existing file’s path | [p. 13](#p09) |
| `Restart-Service` | Recognize a service interruption | [p. 30](#p26) |
| `rundll32` | Open the printer wizard | [p. 22](#p18) |
| `sc.exe` | Query service state by internal name | [p. 30](#p26) |
| `scp.exe` | Copy a remote report | [p. 27](#p23) |
| `select`, `Select-Object` | Keep selected fields or rows | [p. 11](#p07) |
| `Select-String` | Find a word in a text log | [p. 3](#files-and-logs) |
| `services.msc` | Inspect services graphically | [p. 28](#p24) [p. 30](#p26) |
| `Set-Alias` | Give a command your own name | [p. 1](#p01) [p. 34](#p30) |
| `Set-Content` | Recognize the short-name trap | [p. 30](#p26) |
| `Set-DnsClientServerAddress` | Change name server settings | [p. 24](#p20) |
| `Set-Location` | Change PowerShell folder | [p. 12](#p08) |
| `Set-NetIPInterface` | Change DHCP mode | [p. 24](#p20) |
| `sfc` | Check or repair system files | [p. 32](#p28) |
| `Show-Command` | Browse options in a form | [p. 8](#p04) |
| `ssh.exe` | Log in to the assigned machine | [p. 26](#p22) |
| `Start-Process`, `Start-Service` | Launch an app or start a service | [p. 30](#p26) |
| `Test-NetConnection` | Check one TCP endpoint | [p. 9](#p05) [p. 20](#p16) |
| `Test-Path` | Check file or directory existence | [p. 13](#p09) |
| `ver`, `winver` | Check Windows version | [p. 31](#p27) |
| `whoami` | Check current account and groups | [p. 5](#this-pc) [p. 30](#p26) |
| `winget` | Check installed software and updates | [p. 33](#p29) |
| `wsl.exe` | List local Linux environments | [p. 26](#p22) |

References  ·  [help](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/help)  ·  [Show-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/show-command?view=powershell-5.1)  ·  [PowerShell syntax](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_command_syntax?view=powershell-5.1)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)

---

<a id="p34"></a>

## 38 · What happened at the machine?

Print one copy per incident or type into the fields in a PDF reader. Remove private addresses, account names, filenames and document titles before sharing outside the site.

**Date and time / Technician / Station or asset**

........................................................................................................

**Reported symptom / Last known good time**

........................................................................................................

**Windows build / Shell and version / Ordinary or elevated**

........................................................................................................

**Device label / Panel message / Physical location**

........................................................................................................


### For a printer or network call

**Queue name / Windows port name / Protocol and TCP port**

........................................................................................................

**Panel address / Configured address / Address actually typed**

........................................................................................................

**Adapter and index / PC address and mask / Next hop**

........................................................................................................

**Full ping line including reporter / TCP result and time**

........................................................................................................


### What would distinguish the possible causes?

**Two possible causes / What would each predict?**

........................................................................................................

**Exact command or action / What actually happened / First error**

........................................................................................................

**Change made / Original settings and return plan**

........................................................................................................

**Same test afterward / Physical result / Time**

........................................................................................................

**Outstanding work / Who has the next action**

........................................................................................................


> **Quick route**  Queue [p. 15](#p11)   •   Adapter [p. 16](#p12)   •   Ping [p. 18](#p14)   •   Route [p. 19](#p15)   •   TCP [p. 20](#p16)   •   Jobs [p. 21](#p17)   •   Access [p. 30](#p26)

[Try it](#p01) · [Messages](#p02) · [Index](#p31) · [Job sheet](#p34)
