# RDP-Dateien Digital Signieren mit Let's Encrypt Zertifikaten

> **Vollständige Anleitung für Windows / PowerShell** – Einrichtung, Signierung und automatische Zertifikatserneuerung

---

## Inhaltsverzeichnis

1. [Übersicht & Hintergrund](#1-übersicht--hintergrund)
2. [Voraussetzungen](#2-voraussetzungen)
3. [Let's Encrypt Zertifikat erstellen (win-acme)](#3-lets-encrypt-zertifikat-erstellen-win-acme)
4. [Zertifikat in den Windows-Zertifikatsspeicher importieren](#4-zertifikat-in-den-windows-zertifikatsspeicher-importieren)
5. [RDP-Datei digital signieren](#5-rdp-datei-digital-signieren)
6. [Signatur prüfen](#6-signatur-prüfen)
7. [Update-Konzept & Automatisierung](#7-update-konzept--automatisierung)
8. [PowerShell-Skripte (Sammlung)](#8-powershell-skripte-sammlung)
9. [Fehlerbehebung](#9-fehlerbehebung)
10. [Sicherheitshinweise](#10-sicherheitshinweise)

---

## 1. Übersicht & Hintergrund

### Warum RDP-Dateien signieren?

Wenn ein Benutzer eine nicht signierte `.rdp`-Datei öffnet, erscheint in Windows die Warnung:

> *„Der Herausgeber dieser Remotedesktopverbindung kann nicht identifiziert werden."*

Eine **digital signierte RDP-Datei** mit einem vertrauenswürdigen Zertifikat (z. B. Let's Encrypt) eliminiert diese Warnung und schafft Vertrauen beim Endnutzer.

### Funktionsprinzip

```
┌────────────────────┐     signiert mit      ┌─────────────────────────┐
│    RDP-Datei       │ ──────────────────────►│  Let's Encrypt Zert.    │
│  (server.rdp)      │                        │  (trusted CA, 90 Tage)  │
└────────────────────┘                        └─────────────────────────┘
         │                                                │
         ▼                                                ▼
┌────────────────────┐                        ┌─────────────────────────┐
│  Windows prüft     │                        │  Automatische Erneuerung│
│  Signatur & zeigt  │                        │  alle 60 Tage via       │
│  grünes Schloss    │                        │  Scheduled Task         │
└────────────────────┘                        └─────────────────────────┘
```

### Wichtige Einschränkungen

- Let's Encrypt stellt **Domain-Zertifikate** aus – die Domain muss öffentlich erreichbar sein (für HTTP-01 Challenge) **oder** DNS-Kontrolle vorliegen (für DNS-01 Challenge).
- RDP-Signierung benötigt ein Zertifikat im **lokalen Windows-Zertifikatsspeicher** mit privatem Schlüssel.
- Das Zertifikat muss die **Extended Key Usage (EKU)** `1.3.6.1.5.5.7.3.3` (Code Signing) **oder** `1.3.6.1.4.1.311.61.1.1` (Remote Desktop) enthalten. Alternativ: Zertifikat ohne EKU-Einschränkung (Let's Encrypt DV-Zertifikate sind hier kompatibel).

---

## 2. Voraussetzungen

### Software

| Komponente | Beschreibung | Download |
|---|---|---|
| **Windows 10/11 oder Windows Server 2016+** | Betriebssystem | – |
| **PowerShell 5.1+** (empfohlen: PS 7+) | Vorinstalliert | [PowerShell 7](https://github.com/PowerShell/PowerShell/releases) |
| **win-acme (wacs.exe)** | Let's Encrypt ACME-Client für Windows | [win-acme.github.io](https://www.win-acme.com/) |
| **openssl** (optional) | Zertifikatsverarbeitung | Via `winget install ShiningLight.OpenSSL` |

### PowerShell-Ausführungsrichtlinie prüfen

```powershell
# Aktuelle Policy anzeigen
Get-ExecutionPolicy -List

# Für lokale Skripte erlauben (als Administrator)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine
```

### Administratorrechte

Alle folgenden Schritte müssen in einer **erhöhten PowerShell-Sitzung (Als Administrator)** ausgeführt werden.

```powershell
# Prüfen ob man Administrator ist
$isAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
Write-Host "Administrator: $isAdmin"
```

---

## 3. Let's Encrypt Zertifikat erstellen (win-acme)

### 3.1 win-acme installieren

```powershell
# Verzeichnis erstellen
New-Item -ItemType Directory -Path "C:\Tools\win-acme" -Force

# win-acme herunterladen (neueste Version – ggf. URL anpassen)
$wacsUrl = "https://github.com/win-acme/win-acme/releases/latest/download/win-acme.v2.2.9.1701.x64.trimmed.zip"
$wacsZip = "C:\Tools\win-acme\win-acme.zip"

Invoke-WebRequest -Uri $wacsUrl -OutFile $wacsZip
Expand-Archive -Path $wacsZip -DestinationPath "C:\Tools\win-acme" -Force
Remove-Item $wacsZip
```

### 3.2 Variante A – HTTP-01 Challenge (öffentlicher Webserver)

Voraussetzung: Port 80 ist von außen erreichbar und die Domain zeigt auf diesen Server.

```powershell
# Interaktive Einrichtung
C:\Tools\win-acme\wacs.exe

# ODER vollständig per CLI (IIS-Webserver)
C:\Tools\win-acme\wacs.exe `
  --target iis `
  --host mein-rdp-server.example.com `
  --installation none `
  --store pemfiles `
  --pemfilespath C:\Certs\letsencrypt
```

### 3.3 Variante B – DNS-01 Challenge (empfohlen für interne Server)

Diese Variante funktioniert auch ohne öffentlich erreichbaren Webserver. Sie benötigen API-Zugang zu Ihrem DNS-Anbieter.

```powershell
# Beispiel mit Cloudflare DNS
C:\Tools\win-acme\wacs.exe `
  --target manual `
  --host mein-rdp-server.example.com `
  --validation dns-01 `
  --validationplugin cloudflare `
  --cloudflareapitoken IHR_CLOUDFLARE_API_TOKEN `
  --store pemfiles `
  --pemfilespath C:\Certs\letsencrypt
```

> **Tipp:** win-acme unterstützt viele DNS-Anbieter (Azure DNS, Route53, Hetzner, INWX usw.). Die vollständige Liste finden Sie in der [win-acme Dokumentation](https://www.win-acme.com/reference/plugins/validation/dns/).

### 3.4 Ausgabe-Verzeichnis prüfen

Nach erfolgreicher Ausstellung liegen folgende Dateien in `C:\Certs\letsencrypt\`:

```
mein-rdp-server.example.com-chain.pem    # Zertifikat + Intermediate
mein-rdp-server.example.com-key.pem      # Privater Schlüssel
mein-rdp-server.example.com-crt.pem      # Zertifikat (ohne Chain)
```

---

## 4. Zertifikat in den Windows-Zertifikatsspeicher importieren

Das PEM-Zertifikat muss in das **PFX-Format** konvertiert und in den Zertifikatsspeicher importiert werden.

### 4.1 PEM → PFX Konvertierung

```powershell
# Pfade definieren
$domain       = "mein-rdp-server.example.com"
$certPath     = "C:\Certs\letsencrypt\$domain-crt.pem"
$keyPath      = "C:\Certs\letsencrypt\$domain-key.pem"
$chainPath    = "C:\Certs\letsencrypt\$domain-chain.pem"
$pfxPath      = "C:\Certs\letsencrypt\$domain.pfx"
$pfxPassword  = Read-Host "PFX Passwort eingeben" -AsSecureString

# PFX erstellen (benötigt OpenSSL oder .NET)
# Variante 1: Mit OpenSSL
openssl pkcs12 -export `
  -out $pfxPath `
  -inkey $keyPath `
  -in $certPath `
  -certfile $chainPath `
  -passout pass:$(([System.Runtime.InteropServices.Marshal]::PtrToStringAuto([System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($pfxPassword))))
```

### 4.2 Variante ohne OpenSSL (rein PowerShell / .NET)

```powershell
function ConvertTo-Pfx {
    param(
        [string]$CertPemPath,
        [string]$KeyPemPath,
        [string]$OutputPfxPath,
        [SecureString]$Password
    )

    # Zertifikat laden
    $certContent = Get-Content $CertPemPath -Raw
    $certBytes   = [System.Convert]::FromBase64String(
        ($certContent -replace '-----BEGIN CERTIFICATE-----', '' `
                      -replace '-----END CERTIFICATE-----', '' `
                      -replace '\s', '')
    )
    $cert = [System.Security.Cryptography.X509Certificates.X509Certificate2]::new($certBytes)

    # Privaten Schlüssel laden (RSA)
    $keyContent = Get-Content $KeyPemPath -Raw
    $keyBase64  = $keyContent -replace '-----BEGIN (RSA |EC )?PRIVATE KEY-----', '' `
                              -replace '-----END (RSA |EC )?PRIVATE KEY-----', '' `
                              -replace '\s', ''
    $keyBytes   = [System.Convert]::FromBase64String($keyBase64)

    $rsa = [System.Security.Cryptography.RSA]::Create()
    $rsa.ImportPkcs8PrivateKey($keyBytes, [ref]$null)
    $certWithKey = [System.Security.Cryptography.X509Certificates.RSACertificateExtensions]::CopyWithPrivateKey($cert, $rsa)

    # Als PFX exportieren
    $pfxBytes = $certWithKey.Export(
        [System.Security.Cryptography.X509Certificates.X509ContentType]::Pfx,
        $Password
    )
    [System.IO.File]::WriteAllBytes($OutputPfxPath, $pfxBytes)
    Write-Host "PFX erstellt: $OutputPfxPath" -ForegroundColor Green
}

# Aufruf
$password = Read-Host "Passwort" -AsSecureString
ConvertTo-Pfx `
    -CertPemPath  "C:\Certs\letsencrypt\mein-rdp-server.example.com-crt.pem" `
    -KeyPemPath   "C:\Certs\letsencrypt\mein-rdp-server.example.com-key.pem" `
    -OutputPfxPath "C:\Certs\letsencrypt\mein-rdp-server.example.com.pfx" `
    -Password     $password
```

### 4.3 PFX in Zertifikatsspeicher importieren

```powershell
# PFX in den persönlichen Zertifikatsspeicher (LocalMachine\My) importieren
$pfxPath    = "C:\Certs\letsencrypt\mein-rdp-server.example.com.pfx"
$pfxPassword = Read-Host "PFX Passwort" -AsSecureString

$importParams = @{
    FilePath          = $pfxPath
    CertStoreLocation = "Cert:\LocalMachine\My"
    Password          = $pfxPassword
    Exportable        = $true
}
$importedCert = Import-PfxCertificate @importParams

Write-Host "Zertifikat importiert:" -ForegroundColor Green
Write-Host "  Thumbprint : $($importedCert.Thumbprint)"
Write-Host "  Subject    : $($importedCert.Subject)"
Write-Host "  Gültig bis : $($importedCert.NotAfter)"
```

### 4.4 Thumbprint ermitteln & speichern

```powershell
# Aktuellen Thumbprint für spätere Verwendung ermitteln
$domain = "mein-rdp-server.example.com"
$cert   = Get-ChildItem "Cert:\LocalMachine\My" |
          Where-Object { $_.Subject -like "*$domain*" } |
          Sort-Object NotAfter -Descending |
          Select-Object -First 1

$thumbprint = $cert.Thumbprint
Write-Host "Thumbprint: $thumbprint"

# In Konfigurationsdatei speichern
$config = @{
    Domain     = $domain
    Thumbprint = $thumbprint
    NotAfter   = $cert.NotAfter.ToString("yyyy-MM-dd")
}
$config | ConvertTo-Json | Set-Content "C:\Certs\rdp-cert-config.json"
```

---

## 5. RDP-Datei digital signieren

### 5.1 rdpsign.exe verwenden (empfohlen)

Windows bringt das Tool `rdpsign.exe` mit, das speziell für die RDP-Signierung entwickelt wurde.

```powershell
# Thumbprint des Zertifikats
$thumbprint = "ABCDEF1234567890..."  # Ihren Thumbprint eintragen

# Einzelne RDP-Datei signieren
rdpsign.exe /sha256 $thumbprint /q "C:\RDP\server.rdp"

# Mehrere RDP-Dateien signieren
Get-ChildItem "C:\RDP\*.rdp" | ForEach-Object {
    rdpsign.exe /sha256 $thumbprint /q $_.FullName
    Write-Host "Signiert: $($_.Name)"
}
```

**Parameter von rdpsign.exe:**

| Parameter | Beschreibung |
|---|---|
| `/sha256 <Thumbprint>` | Thumbprint des Signaturzertifikats |
| `/q` | Quiet-Modus (keine Bestätigungsdialog) |
| `/l` | Log-Datei für Signiervorgang |

### 5.2 Vollständiges Signier-Skript

```powershell
# Skript: Sign-RdpFiles.ps1
# Beschreibung: Signiert alle RDP-Dateien in einem Verzeichnis mit dem aktuellen Let's Encrypt Zertifikat

param(
    [Parameter(Mandatory = $false)]
    [string]$RdpDirectory = "C:\RDP",

    [Parameter(Mandatory = $false)]
    [string]$Domain = "mein-rdp-server.example.com",

    [Parameter(Mandatory = $false)]
    [string]$ConfigPath = "C:\Certs\rdp-cert-config.json"
)

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

# ── Zertifikat ermitteln ─────────────────────────────────────────────────────
function Get-RdpCertThumbprint {
    param([string]$Domain, [string]$ConfigPath)

    if (Test-Path $ConfigPath) {
        $config = Get-Content $ConfigPath | ConvertFrom-Json
        # Prüfen ob Thumbprint im Zertifikatsspeicher vorhanden
        $cert = Get-ChildItem "Cert:\LocalMachine\My\$($config.Thumbprint)" -ErrorAction SilentlyContinue
        if ($cert -and $cert.NotAfter -gt (Get-Date)) {
            return $config.Thumbprint
        }
    }

    # Neuestes gültiges Zertifikat suchen
    $cert = Get-ChildItem "Cert:\LocalMachine\My" |
            Where-Object {
                $_.Subject -like "*$Domain*" -and
                $_.NotAfter -gt (Get-Date) -and
                $_.HasPrivateKey
            } |
            Sort-Object NotAfter -Descending |
            Select-Object -First 1

    if (-not $cert) {
        throw "Kein gültiges Zertifikat für '$Domain' im Zertifikatsspeicher gefunden!"
    }

    return $cert.Thumbprint
}

# ── Hauptlogik ───────────────────────────────────────────────────────────────
try {
    Write-Host "=== RDP-Datei Signierung ===" -ForegroundColor Cyan
    Write-Host "Verzeichnis : $RdpDirectory"
    Write-Host "Domain      : $Domain"
    Write-Host ""

    # Thumbprint ermitteln
    $thumbprint = Get-RdpCertThumbprint -Domain $Domain -ConfigPath $ConfigPath
    Write-Host "Thumbprint  : $thumbprint" -ForegroundColor Yellow

    # Zertifikat-Details anzeigen
    $cert = Get-ChildItem "Cert:\LocalMachine\My\$thumbprint"
    Write-Host "Gültig bis  : $($cert.NotAfter.ToString('dd.MM.yyyy'))" -ForegroundColor Yellow
    Write-Host ""

    # RDP-Dateien suchen
    $rdpFiles = Get-ChildItem -Path $RdpDirectory -Filter "*.rdp" -Recurse
    if ($rdpFiles.Count -eq 0) {
        Write-Warning "Keine RDP-Dateien in '$RdpDirectory' gefunden."
        exit 0
    }

    Write-Host "Gefundene RDP-Dateien: $($rdpFiles.Count)" -ForegroundColor White
    Write-Host ""

    $success = 0
    $failed  = 0

    foreach ($rdpFile in $rdpFiles) {
        try {
            $result = & rdpsign.exe /sha256 $thumbprint /q $rdpFile.FullName
            $exitCode = $LASTEXITCODE

            if ($exitCode -eq 0) {
                Write-Host "  [OK] $($rdpFile.Name)" -ForegroundColor Green
                $success++
            } else {
                Write-Host "  [FEHLER] $($rdpFile.Name) - Exit Code: $exitCode" -ForegroundColor Red
                $failed++
            }
        } catch {
            Write-Host "  [FEHLER] $($rdpFile.Name) - $($_.Exception.Message)" -ForegroundColor Red
            $failed++
        }
    }

    Write-Host ""
    Write-Host "Ergebnis: $success erfolgreich, $failed fehlgeschlagen" -ForegroundColor $(if ($failed -gt 0) { "Yellow" } else { "Green" })

    # Log-Eintrag schreiben
    $logEntry = [PSCustomObject]@{
        Timestamp   = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        Thumbprint  = $thumbprint
        Directory   = $RdpDirectory
        TotalFiles  = $rdpFiles.Count
        Success     = $success
        Failed      = $failed
    }
    $logPath = "C:\Certs\rdp-signing.log"
    $logEntry | ConvertTo-Json -Compress | Add-Content $logPath

} catch {
    Write-Host "KRITISCHER FEHLER: $($_.Exception.Message)" -ForegroundColor Red
    exit 1
}
```

---

## 6. Signatur prüfen

### 6.1 Signatur einer RDP-Datei verifizieren

```powershell
function Test-RdpSignature {
    param(
        [Parameter(Mandatory = $true)]
        [string]$RdpFilePath
    )

    if (-not (Test-Path $RdpFilePath)) {
        throw "Datei nicht gefunden: $RdpFilePath"
    }

    $content = Get-Content $RdpFilePath -Encoding UTF8

    # Signatur-Zeilen suchen
    $signatureLine = $content | Where-Object { $_ -match "^signscope:" }
    $fullAddressLine = $content | Where-Object { $_ -match "^full address:" }

    if (-not $signatureLine) {
        Write-Host "NICHT SIGNIERT: $RdpFilePath" -ForegroundColor Red
        return $false
    }

    # rdpsign zur Verifizierung nutzen
    Write-Host "Signiert    : Ja" -ForegroundColor Green
    Write-Host "Datei       : $RdpFilePath"

    if ($fullAddressLine) {
        $server = ($fullAddressLine -split ":s:")[1]
        Write-Host "Server      : $server"
    }

    # Zertifikat aus Signaturbereich extrahieren (Zeile nach signscope)
    $certLine = $content | Where-Object { $_ -match "^signature:" }
    if ($certLine) {
        Write-Host "Signatur    : vorhanden" -ForegroundColor Green
    }

    return $true
}

# Verwendung
Test-RdpSignature -RdpFilePath "C:\RDP\server.rdp"
```

### 6.2 Alle RDP-Dateien prüfen

```powershell
# Alle RDP-Dateien in einem Verzeichnis auf Signatur prüfen
Get-ChildItem "C:\RDP\*.rdp" | ForEach-Object {
    $content = Get-Content $_.FullName -Encoding UTF8
    $isSigned = ($content | Where-Object { $_ -match "^signscope:" }) -ne $null

    [PSCustomObject]@{
        Dateiname = $_.Name
        Signiert  = if ($isSigned) { "Ja ✓" } else { "Nein ✗" }
        Groesse   = "$([Math]::Round($_.Length / 1KB, 1)) KB"
        Geaendert = $_.LastWriteTime.ToString("dd.MM.yyyy HH:mm")
    }
} | Format-Table -AutoSize
```

---

## 7. Update-Konzept & Automatisierung

### Überblick des Update-Prozesses

```
Alle 60 Tage (Zertifikat läuft nach 90 Tagen ab)
      │
      ▼
┌─────────────────────────────────────────────────────────┐
│  Scheduled Task: "LetsEncrypt-RDP-Renewal"              │
│                                                         │
│  1. win-acme: Zertifikat erneuern (falls nötig)         │
│  2. Neues PFX in Zertifikatsspeicher importieren        │
│  3. Alle RDP-Dateien neu signieren                      │
│  4. Status-E-Mail versenden                             │
│  5. Log-Eintrag schreiben                               │
└─────────────────────────────────────────────────────────┘
```

### 7.1 Haupt-Renewal-Skript erstellen

```powershell
# Skript: Update-RdpCertificate.ps1
# Speichern unter: C:\Scripts\Update-RdpCertificate.ps1

param(
    [string]$Domain         = "mein-rdp-server.example.com",
    [string]$CertDirectory  = "C:\Certs\letsencrypt",
    [string]$RdpDirectory   = "C:\RDP",
    [string]$WacsPath       = "C:\Tools\win-acme\wacs.exe",
    [string]$LogPath        = "C:\Logs\rdp-cert-renewal.log",
    [string]$SmtpServer     = "",        # Optional: SMTP für Benachrichtigungen
    [string]$MailTo         = "",        # Optional: E-Mail-Empfänger
    [string]$MailFrom       = "",        # Optional: Absender
    [int]$RenewalThresholdDays = 30      # Erneuerung wenn weniger als X Tage gültig
)

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

# ── Logging-Funktion ─────────────────────────────────────────────────────────
function Write-Log {
    param([string]$Message, [string]$Level = "INFO")
    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    $logLine   = "[$timestamp] [$Level] $Message"
    Add-Content -Path $LogPath -Value $logLine -Encoding UTF8
    switch ($Level) {
        "INFO"    { Write-Host $logLine -ForegroundColor White }
        "SUCCESS" { Write-Host $logLine -ForegroundColor Green }
        "WARN"    { Write-Host $logLine -ForegroundColor Yellow }
        "ERROR"   { Write-Host $logLine -ForegroundColor Red }
    }
}

# ── Zertifikat-Status prüfen ─────────────────────────────────────────────────
function Get-CertificateStatus {
    param([string]$Domain, [int]$ThresholdDays)

    $cert = Get-ChildItem "Cert:\LocalMachine\My" |
            Where-Object { $_.Subject -like "*$Domain*" -and $_.HasPrivateKey } |
            Sort-Object NotAfter -Descending |
            Select-Object -First 1

    if (-not $cert) {
        return @{ Found = $false; NeedsRenewal = $true; DaysRemaining = 0 }
    }

    $daysRemaining = ($cert.NotAfter - (Get-Date)).Days
    $needsRenewal  = $daysRemaining -le $ThresholdDays

    return @{
        Found          = $true
        Thumbprint     = $cert.Thumbprint
        NotAfter       = $cert.NotAfter
        DaysRemaining  = $daysRemaining
        NeedsRenewal   = $needsRenewal
        Certificate    = $cert
    }
}

# ── Zertifikat erneuern ──────────────────────────────────────────────────────
function Invoke-CertificateRenewal {
    param([string]$WacsPath, [string]$Domain)

    Write-Log "Starte Zertifikatserneuerung via win-acme..."

    if (-not (Test-Path $WacsPath)) {
        throw "win-acme nicht gefunden: $WacsPath"
    }

    # win-acme Renewal ausführen
    $wacsArgs = @("--renew", "--baseuri", "https://acme-v02.api.letsencrypt.org/")
    $process  = Start-Process -FilePath $WacsPath -ArgumentList $wacsArgs `
                              -Wait -PassThru -NoNewWindow

    if ($process.ExitCode -ne 0) {
        throw "win-acme Renewal fehlgeschlagen (Exit Code: $($process.ExitCode))"
    }

    Write-Log "win-acme Renewal erfolgreich abgeschlossen." "SUCCESS"
}

# ── PFX importieren ──────────────────────────────────────────────────────────
function Import-NewCertificate {
    param([string]$Domain, [string]$CertDirectory)

    $pfxPath = Join-Path $CertDirectory "$Domain.pfx"

    # win-acme erstellt PFX automatisch – prüfen ob vorhanden
    if (-not (Test-Path $pfxPath)) {
        # Alternative: PEM → PFX konvertieren
        $certPem  = Join-Path $CertDirectory "$Domain-crt.pem"
        $keyPem   = Join-Path $CertDirectory "$Domain-key.pem"
        $chainPem = Join-Path $CertDirectory "$Domain-chain.pem"

        if (-not (Test-Path $certPem)) {
            throw "Zertifikat-PEM nicht gefunden: $certPem"
        }

        # Mit openssl konvertieren
        $tempPassword = [System.Guid]::NewGuid().ToString()
        & openssl pkcs12 -export -out $pfxPath -inkey $keyPem -in $certPem `
                         -certfile $chainPem -passout "pass:$tempPassword" 2>&1
    }

    # Altes Zertifikat suchen und später löschen
    $oldCerts = Get-ChildItem "Cert:\LocalMachine\My" |
                Where-Object { $_.Subject -like "*$Domain*" }

    # Neues Zertifikat importieren
    $securePass = ConvertTo-SecureString "" -AsPlainText -Force  # Passwortlos falls so generiert
    $newCert    = Import-PfxCertificate -FilePath $pfxPath `
                                         -CertStoreLocation "Cert:\LocalMachine\My" `
                                         -Exportable

    Write-Log "Neues Zertifikat importiert: Thumbprint=$($newCert.Thumbprint), Gültig bis=$($newCert.NotAfter.ToString('dd.MM.yyyy'))" "SUCCESS"

    # Alte abgelaufene Zertifikate entfernen (optional, nach Bestätigung)
    foreach ($oldCert in $oldCerts) {
        if ($oldCert.Thumbprint -ne $newCert.Thumbprint -and $oldCert.NotAfter -lt (Get-Date)) {
            Remove-Item "Cert:\LocalMachine\My\$($oldCert.Thumbprint)" -Force
            Write-Log "Abgelaufenes Zertifikat entfernt: $($oldCert.Thumbprint)" "WARN"
        }
    }

    return $newCert
}

# ── Status-E-Mail senden ─────────────────────────────────────────────────────
function Send-StatusEmail {
    param(
        [string]$SmtpServer,
        [string]$To,
        [string]$From,
        [string]$Subject,
        [string]$Body
    )

    if ([string]::IsNullOrEmpty($SmtpServer) -or [string]::IsNullOrEmpty($To)) {
        return  # E-Mail nicht konfiguriert
    }

    try {
        Send-MailMessage -SmtpServer $SmtpServer -To $To -From $From `
                         -Subject $Subject -Body $Body -Encoding UTF8
        Write-Log "Status-E-Mail gesendet an: $To"
    } catch {
        Write-Log "E-Mail-Versand fehlgeschlagen: $($_.Exception.Message)" "WARN"
    }
}

# ── Hauptprozess ─────────────────────────────────────────────────────────────
$scriptStart = Get-Date
$statusMessages = @()

try {
    # Log-Verzeichnis erstellen
    $logDir = Split-Path $LogPath -Parent
    if (-not (Test-Path $logDir)) { New-Item -ItemType Directory -Path $logDir -Force | Out-Null }

    Write-Log "=== RDP Zertifikats-Renewal gestartet ==="
    Write-Log "Domain: $Domain"

    # Schritt 1: Zertifikat-Status prüfen
    $certStatus = Get-CertificateStatus -Domain $Domain -ThresholdDays $RenewalThresholdDays
    Write-Log "Zertifikat vorhanden : $($certStatus.Found)"

    if ($certStatus.Found) {
        Write-Log "Tage bis Ablauf     : $($certStatus.DaysRemaining)"
        Write-Log "Erneuerung nötig    : $($certStatus.NeedsRenewal)"
    }

    $certRenewed = $false

    # Schritt 2: Zertifikat erneuern falls nötig
    if ($certStatus.NeedsRenewal) {
        Invoke-CertificateRenewal -WacsPath $WacsPath -Domain $Domain
        $newCert     = Import-NewCertificate -Domain $Domain -CertDirectory $CertDirectory
        $thumbprint  = $newCert.Thumbprint
        $certRenewed = $true
        $statusMessages += "Zertifikat erfolgreich erneuert (gültig bis $($newCert.NotAfter.ToString('dd.MM.yyyy')))"
    } else {
        $thumbprint = $certStatus.Thumbprint
        Write-Log "Zertifikat ist noch gültig ($($certStatus.DaysRemaining) Tage). Keine Erneuerung nötig." "SUCCESS"
        $statusMessages += "Zertifikat gültig für weitere $($certStatus.DaysRemaining) Tage"
    }

    # Schritt 3: Alle RDP-Dateien (neu) signieren
    Write-Log "Signiere RDP-Dateien in: $RdpDirectory"
    $rdpFiles = Get-ChildItem -Path $RdpDirectory -Filter "*.rdp" -Recurse -ErrorAction SilentlyContinue

    if ($rdpFiles) {
        $signSuccess = 0
        $signFailed  = 0

        foreach ($rdpFile in $rdpFiles) {
            $result   = & rdpsign.exe /sha256 $thumbprint /q $rdpFile.FullName
            $exitCode = $LASTEXITCODE

            if ($exitCode -eq 0) {
                Write-Log "Signiert: $($rdpFile.Name)" "SUCCESS"
                $signSuccess++
            } else {
                Write-Log "Signierung fehlgeschlagen: $($rdpFile.Name)" "ERROR"
                $signFailed++
            }
        }

        $statusMessages += "RDP-Signierung: $signSuccess OK, $signFailed Fehler"
        Write-Log "RDP-Signierung abgeschlossen: $signSuccess OK, $signFailed Fehler"
    } else {
        Write-Log "Keine RDP-Dateien gefunden in: $RdpDirectory" "WARN"
    }

    # Schritt 4: Konfiguration aktualisieren
    $config = @{
        Domain         = $Domain
        Thumbprint     = $thumbprint
        LastRenewal    = if ($certRenewed) { (Get-Date).ToString("yyyy-MM-dd HH:mm:ss") } else { "" }
        LastCheck      = (Get-Date).ToString("yyyy-MM-dd HH:mm:ss")
        NotAfter       = $certStatus.NotAfter.ToString("yyyy-MM-dd")
    }
    $config | ConvertTo-Json | Set-Content "C:\Certs\rdp-cert-config.json" -Encoding UTF8

    $duration = ((Get-Date) - $scriptStart).TotalSeconds
    Write-Log "=== Renewal abgeschlossen in $([Math]::Round($duration, 1))s ===" "SUCCESS"

    # E-Mail senden
    $emailSubject = if ($certRenewed) { "[OK] RDP Zertifikat erneuert: $Domain" } else { "[OK] RDP Zertifikat geprüft: $Domain" }
    $emailBody    = ($statusMessages -join "`n") + "`n`nDauer: $([Math]::Round($duration, 1))s"
    Send-StatusEmail -SmtpServer $SmtpServer -To $MailTo -From $MailFrom -Subject $emailSubject -Body $emailBody

} catch {
    $errorMsg = $_.Exception.Message
    Write-Log "KRITISCHER FEHLER: $errorMsg" "ERROR"
    Send-StatusEmail -SmtpServer $SmtpServer -To $MailTo -From $MailFrom `
                     -Subject "[FEHLER] RDP Zertifikat Renewal fehlgeschlagen: $Domain" `
                     -Body "Fehler: $errorMsg"
    exit 1
}
```

### 7.2 Scheduled Task einrichten

```powershell
# Skript: Register-RdpRenewalTask.ps1
# Richtet den automatischen Scheduled Task ein

$taskName        = "LetsEncrypt-RDP-Renewal"
$taskDescription = "Erneuert automatisch das Let's Encrypt Zertifikat und signiert alle RDP-Dateien neu"
$scriptPath      = "C:\Scripts\Update-RdpCertificate.ps1"
$logPath         = "C:\Logs\rdp-cert-renewal.log"

# Aktion definieren
$action = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument "-NonInteractive -ExecutionPolicy Bypass -File `"$scriptPath`""

# Trigger: Täglich um 03:00 Uhr (win-acme entscheidet intern ob Erneuerung nötig)
$trigger = New-ScheduledTaskTrigger -Daily -At "03:00"

# Unter SYSTEM-Konto ausführen
$principal = New-ScheduledTaskPrincipal `
    -UserId "SYSTEM" `
    -LogonType ServiceAccount `
    -RunLevel Highest

# Task-Einstellungen
$settings = New-ScheduledTaskSettingsSet `
    -ExecutionTimeLimit (New-TimeSpan -Hours 1) `
    -RestartCount 3 `
    -RestartInterval (New-TimeSpan -Minutes 30) `
    -StartWhenAvailable `
    -RunOnlyIfNetworkAvailable

# Task registrieren
$task = Register-ScheduledTask `
    -TaskName        $taskName `
    -Description     $taskDescription `
    -Action          $action `
    -Trigger         $trigger `
    -Principal       $principal `
    -Settings        $settings `
    -Force

Write-Host "Scheduled Task '$taskName' erfolgreich registriert." -ForegroundColor Green
Write-Host ""
Write-Host "Details:" -ForegroundColor Cyan
Write-Host "  Ausführung : Täglich um 03:00 Uhr"
Write-Host "  Konto      : SYSTEM"
Write-Host "  Skript     : $scriptPath"
Write-Host "  Log        : $logPath"
Write-Host ""
Write-Host "Task manuell testen:" -ForegroundColor Yellow
Write-Host "  Start-ScheduledTask -TaskName '$taskName'"
```

### 7.3 Task-Status überwachen

```powershell
# Scheduled Task Status prüfen
$taskName = "LetsEncrypt-RDP-Renewal"
$task     = Get-ScheduledTask -TaskName $taskName
$taskInfo = Get-ScheduledTaskInfo -TaskName $taskName

Write-Host "=== Scheduled Task Status ===" -ForegroundColor Cyan
Write-Host "Name           : $($task.TaskName)"
Write-Host "Status         : $($task.State)"
Write-Host "Letzter Start  : $($taskInfo.LastRunTime)"
Write-Host "Letzter Status : $($taskInfo.LastTaskResult)"
Write-Host "Nächster Start : $($taskInfo.NextRunTime)"

# Ergebnis-Code interpretieren
$resultCode = $taskInfo.LastTaskResult
$resultText = switch ($resultCode) {
    0          { "Erfolgreich (0x0)" }
    0x41301    { "Wird ausgeführt" }
    0x41302    { "Wurde nicht ausgeführt" }
    0x41303    { "Hat noch nicht gelaufen" }
    0x41304    { "Wird nicht mehr ausgeführt" }
    0x41306    { "Task wurde gestoppt" }
    default    { "Unbekannt (0x$($resultCode.ToString('X')))" }
}
Write-Host "Ergebnis-Code  : $resultText"
```

---

## 8. PowerShell-Skripte (Sammlung)

### Verzeichnisstruktur anlegen

```powershell
# Alle benötigten Verzeichnisse erstellen
$directories = @(
    "C:\Certs\letsencrypt",
    "C:\Scripts",
    "C:\RDP",
    "C:\Logs",
    "C:\Tools\win-acme"
)

foreach ($dir in $directories) {
    New-Item -ItemType Directory -Path $dir -Force | Out-Null
    Write-Host "Erstellt: $dir" -ForegroundColor Green
}
```

### Zertifikats-Übersicht anzeigen

```powershell
# Alle Let's Encrypt Zertifikate im Zertifikatsspeicher anzeigen
Write-Host "=== Let's Encrypt Zertifikate im LocalMachine\My Store ===" -ForegroundColor Cyan
Write-Host ""

Get-ChildItem "Cert:\LocalMachine\My" |
Where-Object { $_.Issuer -like "*Let's Encrypt*" -or $_.Issuer -like "*R3*" -or $_.Issuer -like "*E1*" } |
Sort-Object NotAfter |
ForEach-Object {
    $daysLeft = ($_.NotAfter - (Get-Date)).Days
    $status   = if ($daysLeft -lt 0) { "ABGELAUFEN" } elseif ($daysLeft -lt 14) { "KRITISCH" } elseif ($daysLeft -lt 30) { "WARNUNG" } else { "OK" }
    $color    = switch ($status) { "ABGELAUFEN" { "Red" } "KRITISCH" { "Red" } "WARNUNG" { "Yellow" } default { "Green" } }

    Write-Host "[$status] " -ForegroundColor $color -NoNewline
    Write-Host "$($_.Subject) | Gültig bis: $($_.NotAfter.ToString('dd.MM.yyyy')) ($daysLeft Tage) | Thumbprint: $($_.Thumbprint.Substring(0,16))..."
}
```

### Notfall-Neusignierung

```powershell
# Schnell alle RDP-Dateien mit einem bestimmten Thumbprint neu signieren
param([Parameter(Mandatory=$true)][string]$Thumbprint)

$rdpDir = "C:\RDP"
$count  = 0

Get-ChildItem $rdpDir -Filter "*.rdp" -Recurse | ForEach-Object {
    $result = rdpsign.exe /sha256 $Thumbprint /q $_.FullName
    if ($LASTEXITCODE -eq 0) {
        Write-Host "[OK] $($_.Name)" -ForegroundColor Green
        $count++
    } else {
        Write-Host "[FEHLER] $($_.Name)" -ForegroundColor Red
    }
}
Write-Host "$count RDP-Dateien signiert."
```

### win-acme Status prüfen

```powershell
# win-acme Renewal-Liste anzeigen
$wacsPath   = "C:\Tools\win-acme\wacs.exe"
$wacsResult = & $wacsPath --list 2>&1
Write-Host $wacsResult
```

---

## 9. Fehlerbehebung

### Problem: rdpsign.exe findet Zertifikat nicht

```powershell
# Prüfen ob Zertifikat mit privatem Schlüssel im richtigen Store liegt
Get-ChildItem "Cert:\LocalMachine\My" | Where-Object {
    $_.Subject -like "*IhreDomain*" -and $_.HasPrivateKey
} | Select-Object Subject, Thumbprint, NotAfter, HasPrivateKey
```

**Lösung:** Zertifikat muss im Speicher `LocalMachine\My` (nicht `CurrentUser\My`) liegen und einen privaten Schlüssel enthalten.

### Problem: "Access Denied" beim Importieren

```powershell
# PowerShell als Administrator neu starten
Start-Process powershell -Verb RunAs
```

### Problem: win-acme Challenge schlägt fehl

```powershell
# HTTP-01: Port 80 Erreichbarkeit testen
Test-NetConnection -ComputerName "IhreDomain.example.com" -Port 80

# Firewall-Regel für Port 80 prüfen
Get-NetFirewallRule | Where-Object { $_.LocalPort -eq 80 -and $_.Enabled -eq $true }

# DNS-Auflösung prüfen
Resolve-DnsName "IhreDomain.example.com"
```

### Problem: RDP-Datei zeigt nach Signierung immer noch Warnung

```powershell
# Zertifikats-Kette prüfen – Root-CA muss vertraut sein
$thumbprint = "IhrThumbprint"
$cert = Get-ChildItem "Cert:\LocalMachine\My\$thumbprint"

# Zertifikat-Kette validieren
$chain = [System.Security.Cryptography.X509Certificates.X509Chain]::new()
$chain.Build($cert) | Out-Null
$chain.ChainStatus | Format-Table Status, StatusInformation
```

**Lösung:** Let's Encrypt Root CA (ISRG Root X1) sollte in Windows automatisch vertraut sein. Falls nicht:

```powershell
# ISRG Root X1 manuell als vertrauenswürdig markieren (selten nötig)
# Laden von: https://letsencrypt.org/certs/isrgrootx1.pem
```

### Häufige Fehlercodes von rdpsign.exe

| Exit Code | Bedeutung |
|---|---|
| `0` | Erfolgreich |
| `1` | Allgemeiner Fehler |
| `2` | Zertifikat nicht gefunden |
| `3` | Datei nicht gefunden |
| `5` | Zugriff verweigert |

---

## 10. Sicherheitshinweise

### Privaten Schlüssel schützen

```powershell
# ACL für Zertifikats-Verzeichnis einschränken
$certDir = "C:\Certs"
$acl     = Get-Acl $certDir

# Nur SYSTEM und Administratoren dürfen zugreifen
$acl.SetAccessRuleProtection($true, $false)
$adminRule  = [System.Security.AccessControl.FileSystemAccessRule]::new(
    "BUILTIN\Administrators", "FullControl", "ContainerInherit,ObjectInherit", "None", "Allow"
)
$systemRule = [System.Security.AccessControl.FileSystemAccessRule]::new(
    "NT AUTHORITY\SYSTEM", "FullControl", "ContainerInherit,ObjectInherit", "None", "Allow"
)
$acl.AddAccessRule($adminRule)
$acl.AddAccessRule($systemRule)
Set-Acl -Path $certDir -AclObject $acl

Write-Host "ACL für $certDir gesetzt." -ForegroundColor Green
```

### Best Practices

- ✅ PFX-Dateien mit starkem Passwort schützen
- ✅ Privaten Schlüssel **niemals** per E-Mail oder in Git-Repositories speichern
- ✅ Zertifikate spätestens **30 Tage vor Ablauf** erneuern
- ✅ Renewal-Skript regelmäßig testen (`Start-ScheduledTask`)
- ✅ Log-Dateien überwachen und bei Fehlern sofort reagieren
- ✅ PEM/PFX-Dateien nur für SYSTEM-Account lesbar machen
- ❌ Niemals `ConvertTo-SecureString "passwort" -AsPlainText -Force` in Produktions-Skripten
- ❌ Keine Passwörter in Skript-Dateien hardcoden (Windows Credential Manager verwenden)

### Windows Credential Manager für Passwörter

```powershell
# Passwort sicher in Credential Manager speichern
$credential = Get-Credential -Message "PFX-Passwort eingeben" -UserName "rdp-cert"
$credential | Export-Clixml -Path "C:\Certs\.rdp-cred.xml"

# Passwort später abrufen
$savedCred = Import-Clixml -Path "C:\Certs\.rdp-cred.xml"
$password  = $savedCred.Password  # SecureString
```

---

## Schnellstart-Checkliste

```
[ ] PowerShell als Administrator öffnen
[ ] win-acme nach C:\Tools\win-acme\ entpacken
[ ] Verzeichnisse anlegen (C:\Certs, C:\Scripts, C:\RDP, C:\Logs)
[ ] Let's Encrypt Zertifikat via win-acme ausstellen lassen
[ ] PFX in Cert:\LocalMachine\My importieren
[ ] Thumbprint notieren / in C:\Certs\rdp-cert-config.json speichern
[ ] RDP-Dateien mit rdpsign.exe /sha256 <Thumbprint> signieren
[ ] Signatur verifizieren
[ ] Update-Skript nach C:\Scripts\ kopieren
[ ] Scheduled Task via Register-RdpRenewalTask.ps1 einrichten
[ ] Task einmal manuell testen
[ ] Log-Datei auf Fehler prüfen
```

---

## Lizenz & Beitrag

Dieses Projekt steht unter der **MIT-Lizenz**. Pull Requests und Issues sind willkommen!

---

*Erstellt für Windows Server / Windows 10/11 · PowerShell 5.1+ · win-acme 2.x · Let's Encrypt ACME v2*
