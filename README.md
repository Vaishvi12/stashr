# Stashr: Password Manager Backup Tool

**Stashr** is a simple, secure CLI tool for backing up your password manager vaults (Bitwarden, 1Password) to various storage destinations (Google Drive, USB, or local). Built with Go, it focuses on security, reliability, and ease of use.

## Key Features

* **Supports Bitwarden & 1Password** CLI tools.
* **Flexible Storage**: Google Drive, USB, and local.
* **Automatic Fallback**: Uses local storage if cloud or USB is unavailable.
* **Encryption**: AES-256-GCM encryption for secure backups.
* **Compression**: Reduces backup size with Gzip.
* **Retention**: Automatically cleans up old backups.
* **Cross-Platform**: Works on Linux, macOS, and Windows.
* **Easy Setup**: Interactive configuration wizard.
* **Security**: Secure file permissions and key handling.

## Quick Start

1. **Initialize Configuration**:

   ```bash
   stashr init
   ```

2. **Configure Password Manager**:

   * For Bitwarden:

     ```bash
     bw login your@email.com
     bw unlock
     export BW_SESSION="your-session-token"
     ```
   * For 1Password:

     ```bash
     op signin
     op whoami
     ```

3. **Set Up Google Drive (Optional)**:

   * Create OAuth2 credentials in Google Cloud Console and save to `~/.stashr/gdrive-credentials.json`.

4. **Run Backup**:

   ```bash
   stashr backup
   ```

## Usage

* **Backup**:

  * Backup all vaults to all destinations:

    ```bash
    stashr backup
    ```
  * Backup a specific manager:

    ```bash
    stashr backup --manager bitwarden
    ```

* **List Backups**:

  ```bash
  stashr list
  ```

* **Restore Backup**:

  ```bash
  stashr restore --file backup_bitwarden_20251004_143022.json.enc
  ```

## Security Considerations

* **Encryption**: AES-256-GCM for encrypted backups.
* **Password Handling**: Passwords are never stored, only held in memory during backup.
* **File Permissions**: Backup and config files are stored with restrictive permissions.

## Troubleshooting

* **Missing Configuration**: Run `stashr init`.
* **Bitwarden CLI Not Found**: Install with `brew install bitwarden-cli`.
* **Google Drive Credentials**: Ensure OAuth2 credentials are in `~/.stashr/gdrive-credentials.json`.

## Architecture

Stashr uses a modular design, with components for CLI commands, password manager integration, storage backends (Google Drive, USB), encryption, and logging.

## License

MIT License. See the [LICENSE](LICENSE) file for details.
