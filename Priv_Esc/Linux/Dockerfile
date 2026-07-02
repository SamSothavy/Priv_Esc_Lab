# Use Ubuntu 22.04 LTS as base
FROM ubuntu:22.04

# Avoid interactive prompts
ENV DEBIAN_FRONTEND=noninteractive

# Install required packages: tools for privesc + SSH server + cron
RUN apt-get update -y && \
    apt-get install -y \
      sudo vim findutils coreutils cron curl wget netcat-traditional \
      gcc make python3 bash busybox \
      openssh-server && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Setup SSH basics
RUN mkdir -p /var/run/sshd && \
    # Enable password auth + root login (for lab only - insecure!)
    sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config && \
    sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
    # Generate host keys
    ssh-keygen -A

# Create low-priv user (your starting point for privesc)
RUN useradd -m -s /bin/bash lowpriv && \
    echo "lowpriv:letmein" | chpasswd

# ── a. SUID abuse ────────────────────────────────────────────────────────────────
RUN chmod u+s /usr/bin/find \
    && chmod u+s /usr/bin/vim.basic \
    && chmod u+s /bin/umount \
    && chmod u+s /usr/bin/python3

# ── b. Sudo misconfigurations ───────────────────────────────────────────────────
RUN echo "lowpriv ALL=(ALL) NOPASSWD: /usr/bin/vim" >> /etc/sudoers.d/lowpriv \
    && echo "lowpriv ALL=(ALL) NOPASSWD: /usr/bin/find" >> /etc/sudoers.d/lowpriv \
    && echo "lowpriv ALL=(ALL) NOPASSWD: /bin/bash" >> /etc/sudoers.d/lowpriv \
    && chmod 0440 /etc/sudoers.d/lowpriv

# ── c. Cron jobs with weak permissions / wildcards ──────────────────────────────
RUN echo '#!/bin/bash\n echo "Cron ran at $(date)" >> /tmp/cron.log' > /usr/local/bin/cleanup.sh \
    && chmod 777 /usr/local/bin/cleanup.sh \
    && echo "* * * * * root /usr/local/bin/cleanup.sh *" >> /etc/crontab \
    && touch /tmp/malicious

RUN mkdir -p /opt/scripts && chmod 777 /opt/scripts \
    && echo "* * * * * root /opt/scripts/backup.sh" >> /etc/crontab

# ── e. Weak file permissions ────────────────────────────────────────────────────
RUN chmod 666 /etc/passwd \
    && chmod 644 /etc/shadow

# ── f. PATH hijacking & writable services/scripts ───────────────────────────────
RUN echo 'export PATH=/tmp:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin' >> /home/lowpriv/.bashrc \
    && chmod 777 /tmp

RUN echo '#!/bin/bash\necho "Service running..."' > /usr/local/bin/backup-service.sh \
    && chmod 777 /usr/local/bin/backup-service.sh \
    && echo "* * * * * root /usr/local/bin/backup-service.sh" >> /etc/crontab

# Create simple entrypoint to start both sshd and cron
RUN echo '#!/bin/bash\n\
set -e\n\
# Start cron in background\n\
/usr/sbin/cron -L 15 &\n\
# Start SSH in foreground\n\
exec /usr/sbin/sshd -D' > /entrypoint.sh \
    && chmod +x /entrypoint.sh

# Expose SSH port
EXPOSE 22

# Use entrypoint script as main command
ENTRYPOINT ["/entrypoint.sh"]