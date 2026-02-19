# Installing MySQL on macOS for _Learning SQL_ (Alan Beaulieu)

This guide covers two reliable ways to install MySQL Community Server locally on macOS (compatible with recent versions like Sequoia and later in 2026).  
Both methods work perfectly with the book's MySQL-based examples.

---

## Recommended: Homebrew Method (Easiest for Developers)

Homebrew is the preferred choice — fast, clean, command-line friendly, and easy to update.

### Prerequisites

- macOS (Apple Silicon or Intel)
- Terminal app

### Steps

1. **Install Homebrew** (skip if already installed)  
   Open Terminal and run:

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

   Follow prompts (may install Xcode Command Line Tools).

2. **Update Homebrew**

   ```bash
   brew update
   ```

3. **Install MySQL** (latest stable 8.x series)

   ```bash
   brew install mysql
   ```

   > Want a specific version like 8.0? Use: `brew install mysql@8.0`

4. **Start MySQL server** (with auto-start on boot)

   ```bash
   brew services start mysql
   ```

   > One-time start: `mysql.server start`

5. **Secure the installation** (strongly recommended)

   ```bash
   mysql_secure_installation
   ```

   - Set a strong root password
   - Answer `Y` to most questions (remove anonymous users, disallow remote root login, remove test DB, reload privileges)

6. **Test the connection**
   ```bash
   mysql -u root -p
   ```
   Enter your root password → you should see the `mysql>` prompt.  
   Type `exit;` to quit.

### Common Homebrew Locations

| Resource | Apple Silicon             | Intel                  |
| -------- | ------------------------- | ---------------------- |
| Binary   | `/opt/homebrew/bin/mysql` | `/usr/local/bin/mysql` |
| Data dir | `/opt/homebrew/var/mysql` | `/usr/local/var/mysql` |

---

## Alternative: Official DMG Installer (GUI Preference Pane)

Good if you prefer a System Settings panel for start/stop.

1. Go to: <https://dev.mysql.com/downloads/mysql/>
2. Choose **MySQL Community Server** → **macOS** → Download the DMG for your architecture (Apple Silicon or Intel).
3. Open the `.dmg` → run the `.pkg` installer
4. Follow the wizard (admin password required)
   > May prompt to set a root password during install

**After install:**

- MySQL preference pane appears in **System Settings** → use it to Start/Stop the server
- Or via Terminal:
  ```bash
  sudo /usr/local/mysql/support-files/mysql.server start
  ```

**Secure it** (if not done during setup):

```bash
/usr/local/mysql/bin/mysql_secure_installation
```

**Test:**

```bash
/usr/local/mysql/bin/mysql -u root -p
```

### Add MySQL to PATH (DMG method, if "command not found")

Add to `~/.zshrc` (or `~/.bash_profile`):

```bash
echo 'export PATH="/usr/local/mysql/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

---

## Next Steps for the Book

With MySQL running, follow Chapter 2:

- Use the `mysql` CLI to create the sample database
- Copy-paste the book's `CREATE TABLE` and `INSERT` statements
- **Optional:** Download [MySQL Workbench](https://www.mysql.com/products/workbench/) (free) for a nice GUI later

---

## Troubleshooting Tips

| Problem            | Solution                                                     |
| ------------------ | ------------------------------------------------------------ |
| Port 3306 conflict | `lsof -i :3306` to check, then stop the conflicting process  |
| Permission errors  | Re-run `mysql_secure_installation` or fix data dir ownership |
| Command not found  | Verify PATH (Homebrew usually auto-adds it)                  |
| General check      | `brew doctor` or inspect logs in the data directory          |

---

Happy SQL learning!
