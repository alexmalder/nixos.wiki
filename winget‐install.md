```
$apps = @(
    "7zip.7zip"
    "Microsoft.AppInstaller"
    "MichaelTippach.ASIO4ALL"
    "Git.Git"
    "Microsoft.VisualStudioCode"
    "Mozilla.Firefox"
    "Obsidian.Obsidian"
    "Eugeny.Tabby"
    "Telegram.TelegramDesktop"
    "qBittorrent.qBittorrent"
)

foreach ($id in $apps) {
    Write-Host "`nInstalling $id ..."
    winget install --id $id --exact --source winget `
        --accept-source-agreements --accept-package-agreements

    if ($LASTEXITCODE -ne 0) {
        Write-Warning "Install failed or was skipped for $id (exit code $LASTEXITCODE)."
    }
}
```