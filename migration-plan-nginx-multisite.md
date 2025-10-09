# Migration Plan: nginx-multisite

**TLDR**: This cookbook is designed to configure and manage multiple Nginx sites on a single server. It includes recipes for installing Nginx, configuring security settings, and setting up multiple sites.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **default**: The default Nginx site configuration.
  - Location/Path: /etc/nginx/sites-available/default
  - Port/Socket: 80
  - Key Config: server_name, root, index

- **ssl**: The SSL configuration for Nginx.
  - Location/Path: /etc/nginx/sites-available/ssl
  - Port/Socket: 443
  - Key Config: server_name, root, index, ssl_certificate, ssl_certificate_key

- **security**: The security configuration for Nginx.
  - Location/Path: /etc/nginx/sites-available/security
  - Port/Socket: 80
  - Key Config: server_name, root, index, security settings

- **sites**: The configuration for multiple Nginx sites.
  - Location/Path: /etc/nginx/sites-available/sites
  - Port/Socket: 80
  - Key Config: server_name, root, index, site-specific settings

- **test.cluster.local**: A test site configuration.
  - Location/Path: /etc/nginx/sites-available/test.cluster.local
  - Port/Socket: 80
  - Key Config: server_name, root, index, site-specific settings

- **ci.cluster.local**: A continuous integration site configuration.
  - Location/Path: /etc/nginx/sites-available/ci.cluster.local
  - Port/Socket: 80
  - Key Config: server_name, root, index, site-specific settings

- **status.cluster.local**: A status site configuration.
  - Location/Path: /etc/nginx/sites-available/status.cluster.local
  - Port/Socket: 80
  - Key Config: server_name, root, index, site-specific settings

## Component Explanation

The cookbook performs operations in this order:

1. **nginx** (`recipes/nginx.rb`):
   - Installs Nginx packages: nginx, nginx-common, nginx-full
   - Creates Nginx system user and group
   - Creates base directories: /etc/nginx, /var/log/nginx
   - Resources: package, user, group, directory (4 resources)

2. **security** (`recipes/security.rb`):
   - Deploys security.conf template to /etc/nginx/conf.d/security.conf
   - Sets security settings: server_tokens, ssl_protocols, ssl_ciphers
   - Resources: template (1)

3. **sites** (`recipes/sites.rb`):
   - Deploys site.conf template to /etc/nginx/sites-available/site.conf
   - Sets site-specific settings: server_name, root, index
   - Resources: template (1)
   - Iterations: Runs for each site (default, ssl, security, test.cluster.local, ci.cluster.local, status.cluster.local)
     - Creates site-specific configuration file
     - Enables site-specific configuration

4. **ssl** (`recipes/ssl.rb`):
   - Deploys ssl.conf template to /etc/nginx/conf.d/ssl.conf
   - Sets SSL settings: ssl_certificate, ssl_certificate_key
   - Resources: template (1)

## Dependencies

**External cookbook dependencies**: none

**System package dependencies**: nginx, nginx-common, nginx-full

**Service dependencies**: none

## Checks for the Migration

**Files to verify**:

- /etc/nginx/nginx.conf
- /etc/nginx/sites-available/default
- /etc/nginx/sites-available/ssl
- /etc/nginx/sites-available/security
- /etc/nginx/sites-available/sites
- /etc/nginx/sites-available/test.cluster.local
- /etc/nginx/sites-available/ci.cluster.local
- /etc/nginx/sites-available/status.cluster.local
- /etc/nginx/conf.d/security.conf
- /etc/nginx/conf.d/ssl.conf

**Service endpoints to check**:

- Ports listening: 80, 443
- Unix sockets: none

**Templates rendered**:

- security.conf.erb (1 time)
- site.conf.erb (6 times, once for each site)
- ssl.conf.erb (1 time)

## Pre-flight checks:

```bash
# Service status
systemctl status nginx

# Configuration validation
nginx -t

# Site-specific checks
for site in default ssl security test.cluster.local ci.cluster.local status.cluster.local; do
  curl -I http://localhost/$site
done

# SSL checks
curl -I https://localhost/ssl

# Security checks
curl -I http://localhost/security

# Logs
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```