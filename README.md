# Mailpit Global – macOS Setup

This guide explains how to create a global `mailpit` command on macOS and configure Laravel projects to use it.

Mailpit is managed via a script that runs the Docker Compose configuration located in this folder.

---

# Option 1 — Install globally using /usr/local/bin (recommended for single-user machines)

This makes the command available system-wide and works immediately without modifying your shell configuration.

Copy the script:

```bash
sudo cp mailpit /usr/local/bin/mailpit
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/mailpit
```

Verify:

```bash
which mailpit
```

You should see:

```
/usr/local/bin/mailpit
```

---

# Option 2 — Install locally using ~/bin (recommended for shared environments or no sudo)

Create a personal bin directory:

```bash
mkdir -p ~/bin
```

Copy the script:

```bash
cp mailpit ~/bin/mailpit
```

Make it executable:

```bash
chmod +x ~/bin/mailpit
```

Add the directory to your PATH:

```bash
nano ~/.zshrc
```

Add this line at the end:

```bash
export PATH="$HOME/bin:$PATH"
```

Reload the shell:

```bash
source ~/.zshrc
```

Verify:

```bash
which mailpit
```

You should see something like:

```
/Users/your_user/bin/mailpit
```

---

# Usage

You can now control Mailpit from any directory:

```bash
mailpit on
mailpit off
mailpit restart
mailpit logs
mailpit status
```

Mailpit Web UI:  
http://localhost:8025  

SMTP settings:  
Host: localhost  
Port: 1025  

---

# Laravel configuration

Edit your Laravel project's `.env` file.

If Laravel runs directly on macOS:

```
MAIL_MAILER=smtp
MAIL_HOST=127.0.0.1
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="test@example.com"
MAIL_FROM_NAME="${APP_NAME}"
```

If Laravel runs inside Docker:

```
MAIL_MAILER=smtp
MAIL_HOST=host.docker.internal
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="test@example.com"
MAIL_FROM_NAME="${APP_NAME}"
```

All outgoing emails will be captured and visible in the Mailpit web interface.