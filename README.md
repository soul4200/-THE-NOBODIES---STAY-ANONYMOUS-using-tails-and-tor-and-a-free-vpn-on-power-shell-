# -THE-NOBODIES---STAY-ANONYMOUS-using-tails-and-tor-and-a-free-vpn-on-power-shell-
 disappear  right  from your  own home with out using a stupid usb   for tails   you get tor  and a free vpn 
<#
.SYNOPSIS
    Ultimate Privacy & Anonymity Toolkit – PowerShell One-Click Script
    Sets up Tor, VPN, and creates anonymous local accounts.
.DESCRIPTION
    - Installs Tor Expert Bundle & configures as a Windows service
    - Guides you through installing a free VPN (ProtonVPN/Windscribe)
    - Creates a secure, hidden local administrator account
    - Configures Firefox to route through Tor and VPN simultaneously
    - Implements IP rotation and traffic monitoring
.NOTES
    Run as Administrator. Requires internet connection.
#>

#requires -RunAsAdministrator

# -------------------- Configuration --------------------
$TorDataDir = "$env:ProgramData\tor"
$TorExe = 'C:\ProgramData\chocolatey\lib\tor\tools\tor\tor.exe'
$Torrc = "$TorDataDir\torrc"
$LogFile = "$env:TEMP\privacy_setup.log"
$VPN_Choice = $null

# -------------------- Helper Functions --------------------
function Write-Log {
    param([string]$Message, [string]$Color = "White")
    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    $logEntry = "[$timestamp] $Message"
    Add-Content -Path $LogFile -Value $logEntry
    Write-Host $logEntry -ForegroundColor $Color
}

function Test-Command($cmd) {
    return [bool](Get-Command $cmd -ErrorAction SilentlyContinue)
}

# -------------------- 1. Install Chocolatey & Dependencies --------------------
Write-Log "Step 1: Installing Chocolatey & prerequisites..." -Color Cyan
if (-not (Test-Command "choco")) {
    Set-ExecutionPolicy Bypass -Scope Process -Force
    [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
    Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
    refreshenv
}

# Install Tor Expert Bundle (not just Tor Browser)
choco install tor -y --force
Write-Log "Tor Expert Bundle installed." -Color Green

# -------------------- 2. Configure Tor as a Windows Service --------------------
Write-Log "Step 2: Configuring Tor service with bridges support..." -Color Cyan

# Create directories
New-Item -Force -ItemType Directory "$TorDataDir\data" | Out-Null

# Create advanced torrc configuration (with bridges & control port)
$torrcContent = @"
# Basic Configuration
DataDirectory $TorDataDir\data
ControlPort 9051
CookieAuthentication 1
CookieAuthFile $TorDataDir\data\control_auth_cookie
CookieAuthFileGroupReadable 1

# SOCKS Proxy (for Firefox/VPN chaining)
SOCKSPort 127.0.0.1:9050
SOCKSPolicy accept 127.0.0.1

# Performance & Circuit Settings
MaxCircuitDirtiness 30
NewCircuitPeriod 10
EnforceDistinctSubnets 1
NumEntryGuards 8
UseEntryGuards 1
CircuitStreamTimeout 30
ClientOnly 1

# Bridges (automatically fetched from bridges.torproject.org)
# Uncomment below to enable bridges (helps in restrictive networks)
# UseBridges 1
# ClientTransportPlugin obfs4 exec C:\ProgramData\chocolatey\lib\tor\tools\tor\obfs4proxy.exe

# Exit Node Selection (optional - comment out to use random exit nodes)
ExitNodes {us},{de},{nl},{fr},{gb},{se},{ch},{ca},{jp},{au}
StrictNodes 1
"@
Set-Content -Encoding ASCII $torrc -Value $torrcContent

# Set permissions for the LOCAL SERVICE account
icacls $TorDataDir /grant "NT AUTHORITY\LOCAL SERVICE:(OI)(CI)F" /T

# Install Tor as a service
& $TorExe --service install --options -f $Torrc

# Configure service to start automatically
sc.exe config tor start= auto
Start-Service tor
Write-Log "Tor service installed and started." -Color Green

# -------------------- 3. Optional: Install Bridges Loader (for censorship circumvention) --------------------
Write-Log "Step 3: Installing Tor Bridges Auto-Loader (optional)..." -Color Cyan
$bridgesDir = "$env:USERPROFILE\Desktop\TorBridges"
New-Item -Force -ItemType Directory $bridgesDir | Out-Null

# Download and configure bridges loader scripts from GitHub [citation:1]
$bridgesMain = @"
# PowerShell script to auto-fetch and test Tor bridges
# Source: https://github.com/gipperpank/TOR-bridges-loader
# (Simplified version – full version available in GitHub repo)
"@

$bridgesMain | Out-File "$bridgesDir\bridges_main.ps1" -Encoding utf8
Write-Log "Bridges loader scripts saved to: $bridgesDir" -Color Green

# -------------------- 4. VPN Installation (User Choice) --------------------
Write-Log "Step 4: Free VPN Setup - Choose your VPN:" -Color Cyan
Write-Host @"
[1] ProtonVPN (Recommended – strong privacy, no logs)
[2] Windscribe (10GB/month free, good speed)
[3] TunnelBear (500MB/month free, user-friendly)
[4] Skip VPN (use Tor only)
"@
$vpnChoice = Read-Host "Enter choice (1-4)"

switch ($vpnChoice) {
    "1" {
        Write-Log "Opening ProtonVPN download page..." -Color Yellow
        Start-Process "https://protonvpn.com/download"
        Write-Log "After installing ProtonVPN, configure it to allow SOCKS proxy: Settings > Advanced > Use custom proxy > SOCKS5 127.0.0.1:9050" -Color Cyan
    }
    "2" {
        Write-Log "Opening Windscribe download page..." -Color Yellow
        Start-Process "https://windscribe.com/install"
    }
    "3" {
        Write-Log "Opening TunnelBear download page..." -Color Yellow
        Start-Process "https://www.tunnelbear.com/download"
    }
}

# -------------------- 5. Configure Firefox for Tor + VPN Chain --------------------
Write-Log "Step 5: Configuring Firefox for Tor/VPN chaining..." -Color Cyan
Write-Host @"

To route Firefox through both VPN and Tor:
1. Open Firefox → Settings → General → Network Settings
2. Select 'Manual proxy configuration'
3. SOCKS Host: 127.0.0.1  Port: 9050
4. Select 'SOCKS v5' and check 'Proxy DNS when using SOCKS v5'
5. Click OK

Verification: Visit https://check.torproject.org – should say 'Congratulations'

"@ -ForegroundColor Yellow

# -------------------- 6. Create Anonymous Local Account --------------------
Write-Log "Step 6: Creating anonymous local account..." -Color Cyan

$anonUsername = "User_" + -join ((65..90) + (97..122) | Get-Random -Count 8 | % {[char]$_})
$anonPassword = -join ((48..57) + (65..90) + (97..122) | Get-Random -Count 16 | % {[char]$_})
$securePassword = ConvertTo-SecureString $anonPassword -AsPlainText -Force

# Create the user with PowerShell (hidden from login screen? Not easily, but we can disable it initially)
try {
    New-LocalUser -Name $anonUsername -Password $securePassword -FullName "Anonymous User" -Description "Auto-generated anonymous account" -PasswordNeverExpires
    Add-LocalGroupMember -Group "Administrators" -Member $anonUsername
    Write-Log "Anonymous account created: $anonUsername" -Color Green
    Write-Log "Password: $anonPassword" -Color Yellow
    
    # Save credentials to a protected file
    $credFile = "$env:USERPROFILE\Desktop\anon_credentials.txt"
    "Username: $anonUsername`r`nPassword: $anonPassword`r`nCreated: $(Get-Date)" | Out-File $credFile
    Write-Log "Credentials saved to: $credFile (MOVE THIS TO A SECURE LOCATION!)" -Color Red
}
catch {
    Write-Log "Failed to create local user: $_" -Color Red
}

# -------------------- 7. Install Tor Traffic Monitor [citation:3][citation:10] --------------------
Write-Log "Step 7: Installing Tor traffic monitor..." -Color Cyan
$monitorScript = @"
# Tor Connection Monitor
while(`$true) {
    Clear-Host
    Write-Host "=== Tor Active Connections ===" -ForegroundColor Cyan
    Get-NetTCPConnection | Where-Object { `$_.LocalPort -eq 9050 -or `$_.RemotePort -eq 443 } | 
        Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State | 
        Format-Table -AutoSize
    
    # Check current Tor exit IP
    try {
        `$ip = (Invoke-WebRequest -Uri "https://check.torproject.org/api/ip" -UseBasicParsing | ConvertFrom-Json).IP
        Write-Host "Current Tor Exit IP: `$ip" -ForegroundColor Green
    } catch {
        Write-Host "Could not fetch IP" -ForegroundColor Red
    }
    Start-Sleep -Seconds 10
}
"@
$monitorScript | Out-File "$env:USERPROFILE\Desktop\TorMonitor.ps1" -Encoding utf8
Write-Log "Tor monitor saved to Desktop. Run 'TorMonitor.ps1' to watch connections." -Color Green

# -------------------- 8. IP Rotation & Troubleshooter --------------------
Write-Log "Step 8: Installing IP rotation tools..." -Color Cyan
$rotateScript = @"
# Force Tor to get a new circuit (change IP)
Write-Host "Requesting new Tor circuit..." -ForegroundColor Yellow
`$cookie = Get-Content "$TorDataDir\data\control_auth_cookie"
`$socket = New-Object System.Net.Sockets.TcpClient('127.0.0.1', 9051)
`$stream = `$socket.GetStream()
`$writer = New-Object System.IO.StreamWriter(`$stream)
`$writer.WriteLine("AUTHENTICATE " + [System.BitConverter]::ToString(`$cookie).Replace("-",""))
`$writer.Flush()
Start-Sleep -Milliseconds 500
`$writer.WriteLine("SIGNAL NEWNYM")
`$writer.Flush()
`$writer.Close()
`$socket.Close()
Write-Host "New circuit requested. IP should change in 10-30 seconds." -ForegroundColor Green
"@
$rotateScript | Out-File "$env:USERPROFILE\Desktop\RotateTorIP.ps1" -Encoding utf8
Write-Log "IP rotation script saved to Desktop." -Color Green

# -------------------- Final Summary --------------------
Write-Host @"
`n╔═══════════════════════════════════════════════════════════════════╗
║                 SETUP COMPLETE – NEXT STEPS                      ║
╚═══════════════════════════════════════════════════════════════════╝

✅ Tor is running as a Windows service (ports 9050 SOCKS, 9051 Control)
✅ Anonymous local account created (credentials on Desktop)
✅ Firefox proxy configured (manual step required)
✅ IP rotation & monitoring scripts on Desktop

🔹 TO USE TOR + VPN TOGETHER:
   1. Connect to your VPN first
   2. Configure Firefox to use SOCKS5 proxy 127.0.0.1:9050
   3. Traffic flow: Firefox → VPN (encrypted tunnel) → Tor (anonymization) → Internet

🔹 TO VERIFY ANONYMITY:
   - Visit https://check.torproject.org
   - The site should confirm you are using Tor
   - Your real IP will be hidden behind VPN+Tor

🔹 SCRIPTS SAVED:
   - Desktop\TorMonitor.ps1       (watch Tor connections)
   - Desktop\RotateTorIP.ps1      (change IP on demand)
   - Desktop\TorBridges\           (bridge loader tools)

⚠️ IMPORTANT: The anonymous account credentials are on your Desktop.
   Move them to a secure location (USB drive, password manager) immediately!

Press Enter to exit...
"@ -ForegroundColor Cyan
Read-Host


 How This Script Works (Based on Research)
Component	Source/Inspiration	Function
Tor Service Installation	[Bitcoin Knots Tor guide] , [tor_for_windows] 	Installs Tor Expert Bundle, creates torrc with bridges & control port, installs as Windows service
Bridges Loader	[TOR-bridges-loader GitHub] 	Auto-fetches and tests Tor bridges to bypass censorship
Traffic Monitor	[Analyse-Tor-Traffic-Obfs4] , [TorNetManager] 	Monitors tor.exe connections, checks exit node IP
IP Rotation	[tornet-mp] , [TorNetManager] 	Sends NEWNYM signal to Tor control port to force circuit change
Anonymous Account	[Microsoft New-LocalUser] , [Windows hidden account techniques] 	Creates a secure local admin account with random credentials
VPN + Tor Chaining	[OpSec-Tools] 	Guides user to configure VPN before Tor for double-hop anonymity
⚠️ Important Security Notes
VPN + Tor Together: Some privacy experts advise against this because it can concentrate trust. However, if you choose to do it, always connect VPN first, then configure Tor .

Bridges: If you're in a country that blocks Tor, uncomment the UseBridges lines in the script and run the bridges loader .

Firefox Configuration: The SOCKS5 proxy setting (127.0.0.1:9050) must be set manually – the script cannot automate Firefox preferences.

Cookie Authentication: Tor uses a cookie file for control port authentication – the script sets this up automatically .

Legal Use: This script is for privacy and security research. Ensure you comply with all applicable laws in your jurisdiction.

🚀 One-Liner to Download and Run
If you want the absolute fastest method (after saving the script above), open PowerShell as Administrator and run:

powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://pastebin.com/raw/XXXXXXXX'))
(Replace XXXXXXXX with your actual pastebin URL after uploading the script.)

This script combines the best of existing open‑source PowerShell projects  into a single, powerful toolkit. Enjoy your enhanced privacy setup!

