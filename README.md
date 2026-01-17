Dokumentacja zadania 3.6.

## 1. Przygotowanie Serwera (Hetzner Cloud)

**Konfiguracja serwera:**
* Ubuntu 24.04 (lub 22.04)
* CPX22
* Klucz publiczny w projekcie.
* Wklej poniższy kod YAML w sekcji "Cloud Init & User Data":

```yaml
#cloud-config
package_update: true
package_upgrade: true
packages:
  - curl
  - git

write_files:
  - path: /root/dokku-iaas/plugin-list
    content: |
      postgres: [https://github.com/dokku/dokku-postgres.git](https://github.com/dokku/dokku-postgres.git)
      redis: [https://github.com/dokku/dokku-redis.git](https://github.com/dokku/dokku-redis.git)

  - path: /root/dokku-iaas/docker-compose.yml
    content: |
      services:
        dokku:
          image: dokku/dokku:0.37.0
          container_name: dokku
          network_mode: bridge
          ports:
            - "3022:22"
            - "8080:80"
          volumes:
            - "dokku-data:/mnt/dokku"
            - "/var/run/docker.sock:/var/run/docker.sock"
            - "./plugin-list:/mnt/dokku/plugin-list"
          environment:
            DOKKU_HOSTNAME: ${DOKKU_HOSTNAME}
            DOKKU_HOST_ROOT: /var/lib/dokku/home/dokku
            DOKKU_LIB_HOST_ROOT: /var/lib/dokku/var/lib/dokku
          restart: unless-stopped
      volumes:
        dokku-data:

  - path: /root/dokku-iaas/setup_keys.sh
    permissions: '0755'
    content: |
      #!/usr/bin/env bash
      echo "Oczekiwanie na gotowość Dokku..."
      until docker compose ps | grep "Up"; do sleep 2; done
      sleep 10

      AUTHORIZED_KEYS="$HOME/.ssh/authorized_keys"
      echo "Importowanie kluczy z: $AUTHORIZED_KEYS"
      
      while IFS= read -r line; do
        [[ -z "$line" || "$line" =~ ^[[:space:]]*# ]] && continue
        set -- $line
        key_type="$1"
        key_data="$2"
        shift 2
        NAME="$*"
        [ -z "$NAME" ] && NAME="admin_key"
        
        echo "Dodawanie: $NAME"
        docker compose exec -T dokku dokku ssh-keys:add "$NAME" <<<"$key_type $key_data"
      done < "$AUTHORIZED_KEYS"
```

## 2. Instalacja i konfiguracja

Po uruchomieniu serwera wykonaj te kroki.

```bash
  # W IP_SERWERA przekaz ip stworzonego serwera na Hetzner
  ssh root@<IP_SERWERA>

  # Instalacja docker
  curl -fsSL [https://get.docker.com](https://get.docker.com) | sh
  cd /root/dokku-iaas

  # Pobierz IP serwera i zapisz do .env
  IP=$(curl -s [http://169.254.169.254/hetzner/v1/metadata/public-ipv4](http://169.254.169.254     hetzner/v1/metadata/public-ipv4))
  echo "DOKKU_HOSTNAME=$IP.sslip.io" > .env
  docker compose up -d

  # Skrypt z zajec
  ./setup-keys.sh
```

## 3. Konfiguracja Klienta (Maszyna lokalna)

Wszystkie operacje na Dokku wykonujemy z lokalnego komputera.

```bash
  # Pobierz klienta Dokku
  curl [https://raw.githubusercontent.com/dokku/dokku/refs/heads/master/contrib/dokku_client.sh](https://raw.githubusercontent.com/dokku/dokku/refs/heads/master/contrib/dokku_client.sh) -o /tmp/dokku_client.sh

  # Ustaw alias (podmien IP_SERWERA)
  alias dokku-cli='DOKKU_HOST="IP_SERWERA" DOKKU_PORT="3022" bash /tmp/dokku_client.sh'
```

## 4. Wdrożenie Aplikacji Wharf

```bash
  # Pobierz kod
  git clone [https://github.com/palfrey/wharf.git](https://github.com/palfrey/wharf.git)
  cd wharf

  # Konfiguracja Usług (Postgres & Redis)
  dokku-cli apps:create wharf
  dokku-cli postgres:create wharf-db
  dokku-cli postgres:link wharf-db wharf
  dokku-cli redis:create wharf-redis
  dokku-cli redis:link wharf-redis whar

  # Deploy (podmien IP_SERWERA)
  git remote add dokku ssh://dokku@IP_SERWERA:3022/wharf
  git push dokku main

  # Migracja bazy danych
  dokku-cli run wharf rails db:migrate
```

## 5.

Aplikacja dostępna jest pod adresem: **http://wharf.IP_SERWERA.sslip.io:8080**
