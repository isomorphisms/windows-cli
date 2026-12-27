# What can I do?

Press **Win+R**, type `powershell` and press **Enter**.

### Find the print service

```powershell
Get-Service | Out-GridView
```

Type `spool` in **Filter**. Read the print spooler’s **Status**. Clear the box. Click a column heading to sort. The window shows a snapshot.

### See processes, printers or files

```powershell
Get-Process | Out-GridView
Get-Printer | Out-GridView
dir $env:windir | Out-GridView
```

The left side supplies the rows. The right side displays them. Try `Get-Process` on its own.

### Call it “list” for this session

```powershell
Set-Alias list Get-ChildItem
list $env:windir -Directory
list $env:windir -File
```

`dir` and `ls` already work. Now try `list` by itself. If `list` is taken, pick a different name [p. 34](Windows-CLI.md#p30).

### See the choices

```powershell
Show-Command -PassThru
```

Type `printer` in **Name**. Select `Get-Printer`. **OK** shows you the command without running it.

| I want to… | Windows PowerShell | More |
|---|---|---|
| Fetch a web page | `curl.exe https://example.com/` | [p. 2](Windows-CLI.md#web) |
| List files and folders here | `dir` | [p. 3](Windows-CLI.md#files-and-logs) |
| See my network addresses | `ipconfig` | [p. 4](Windows-CLI.md#network-and-printing) |
| Find other printer commands | `Get-Command -Noun '*Print*'` | [p. 5](Windows-CLI.md#this-pc) |

**[Print one sheet](https://github.com/isomorphisms/windows-cli/raw/refs/heads/main/Try-PowerShell.pdf)** · [Make your own names](Windows-CLI.md#p30) · [Find a message](Windows-CLI.md#p02) · [Command index](Windows-CLI.md#p31) · [Full reference](Windows-CLI.md) · [Full PDF](Windows-CLI.pdf)
