# edge-cleaner-win11
PowerShell tool that removes Microsoft Edge and disables all AI features in Windows 11, including Copilot, Bing Chat, and Edge Update. Delivers a clean, fast, and private system with no background AI processes or forced reinstalls.
# Remove-Edge-And-AI.ps1
# Author: David Salma
# Description: Fully removes Microsoft Edge and disables Copilot, Bing AI, and Edge Update on Windows 11.
# License: MIT

$ErrorActionPreference = 'SilentlyContinue'
Write-Host "`n=== EDGE & AI REMOVAL TOOL FOR WINDOWS 11 ===`n"

# --- 1. Stop and disable Edge Update services ---
Write-Host "Disabling Edge Update services..."
foreach ($svc in 'edgeupdate','edgeupdatem') {
    $s = Get-Service $svc -ErrorAction SilentlyContinue
    if ($s) {
        Stop-Service $svc -Force -ErrorAction SilentlyContinue
        Set-Service $svc -StartupType Disabled
        Write-Host "  [OK] Service $svc disabled"
    } else {
        Write-Host "  [SKIP] Service $svc not found"
    }
}

# --- 2. Disable scheduled Edge Update tasks ---
Write-Host "`nDisabling scheduled EdgeUpdate tasks..."
schtasks /Change /TN "\Microsoft\EdgeUpdate\MicrosoftEdgeUpdateTaskMachineCore" /Disable 2>$null
schtasks /Change /TN "\Microsoft\EdgeUpdate\MicrosoftEdgeUpdateTaskMachineUA" /Disable 2>$null
Write-Host "  [OK] Tasks disabled (if present)"

# --- 3. Remove Edge Appx packages for all users ---
Write-Host "`nRemoving Edge packages..."
Get-AppxPackage *Microsoft.MicrosoftEdge.Stable* -AllUsers | Remove-AppxPackage
Get-AppxProvisionedPackage -Online | Where-Object {$_.DisplayName -like "*MicrosoftEdge*"} | Remove-AppxProvisionedPackage -Online
Write-Host "  [OK] Appx packages removed (if any)"

# --- 4. Delete Edge program folders ---
Write-Host "`nDeleting Edge folders..."
Remove-Item -LiteralPath "C:\Program Files (x86)\Microsoft\Edge" -Recurse -Force
Remove-Item -LiteralPath "C:\Program Files\Microsoft\Edge" -Recurse -Force
Write-Host "  [OK] Edge folders removed (if any)"

# --- 5. Disable Edge AI features via registry policies ---
Write-Host "`nApplying Edge AI disable policies..."
New-Item -Path "HKLM:\SOFTWARE\Policies\Microsoft" -Name "Edge" -Force | Out-Null
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Edge" -Name "HubsSidebarEnabled" -Type DWord -Value 0
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Edge" -Name "NewTabPageBingChatEnabled" -Type DWord -Value 0
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Edge" -Name "ChatGPTIntegrationEnabled" -Type DWord -Value 0
Write-Host "  [OK] Edge AI disabled"

# --- 6. Disable Windows Copilot globally ---
Write-Host "`nDisabling Windows Copilot..."
New-Item -Path "HKCU:\Software\Policies\Microsoft\Windows" -Name "WindowsCopilot" -Force | Out-Null
Set-ItemProperty -Path "HKCU:\Software\Policies\Microsoft\Windows\WindowsCopilot" -Name "TurnOffWindowsCopilot" -Type DWord -Value 1
New-Item -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows" -Name "WindowsCopilot" -Force | Out-Null
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsCopilot" -Name "TurnOffWindowsCopilot" -Type DWord -Value 1
Write-Host "  [OK] Copilot disabled"

# --- 7. Disable Bing AI in Start/Search ---
Write-Host "`nDisabling Bing AI in Start/Search..."
New-Item -Path "HKCU:\Software\Policies\Microsoft\Windows" -Name "Explorer" -Force | Out-Null
Set-ItemProperty -Path "HKCU:\Software\Policies\Microsoft\Windows\Explorer" -Name "DisableSearchBoxSuggestions" -Type DWord -Value 1
New-Item -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion" -Name "Search" -Force | Out-Null
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Search" -Name "BingSearchEnabled" -Type DWord -Value 0
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Search" -Name "CortanaConsent" -Type DWord -Value 0
New-Item -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" -Force | Out-Null
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" -Name "ShowCopilotButton" -Type DWord -Value 0
Write-Host "  [OK] Bing/AI Search disabled"

# --- 8. Apply policies ---
Write-Host "`nApplying group policies..."
gpupdate /force

# --- 9. Verification output ---
Write-Host "`nVerification checks:"
Write-Host "  Get-AppxPackage *Microsoft.MicrosoftEdge* -AllUsers"
Write-Host "  Get-Service edgeupdate,edgeupdatem | Select Name,Status,StartType"
Write-Host "  schtasks /Query /TN \Microsoft\EdgeUpdate\MicrosoftEdgeUpdateTaskMachineCore"
Write-Host "  schtasks /Query /TN \Microsoft\EdgeUpdate\MicrosoftEdgeUpdateTaskMachineUA"
Write-Host "`nEdge & AI removal completed successfully. Restart is recommended.`n"
