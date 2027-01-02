#!/bin/bash

printf '%s\n' '#!/bin/bash' '/bin/cat /var/www/html/secret_config.php' > /usr/local/bin/audit-read-secret

chown root:root /usr/local/bin/audit-read-secret
chmod 0755 /usr/local/bin/audit-read-secret

echo "$1 ALL=(root) NOPASSWD: /usr/local/bin/audit-read-secret" > /etc/sudoers.d/audit-read-secret
chmod 0440 /etc/sudoers.d/audit-read-secret
