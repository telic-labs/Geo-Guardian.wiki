
# GeoGuardian,Installation & Configuration Guide

GeoGuardian, is a Linux PAM (Pluggable Authentication Module) module designed to enforce or monitor location-based access controls on Debian & Ubuntu Linux systems.

It consists of two parts, a PAM module (geopam) and a Mobile App (GeoGuardian).

> [!WARNING]
> Warning: Ensure you have administrative access to the host. You can loose access to your host, if you misconfigure PAM.
> We take no responsibility.
---

## Installation Instructions

1. **Choose the Correct Package**  
   Download the appropriate `.deb` file for your system. The naming convention is as follows:  
   ```
   geopam_${VERSION}_${OS_NAME}_${OS_VERSION}_${TARGETARCH}.deb
   ```

   Example:  
   ```
   geopam_1.0_ubuntu_22.04_amd64.deb
   ```

   [Download Releases](https://github.com/telic-labs/Geo-Guardian/releases)

2. **Install the Package**  
   Use `dpkg` to install the GeoPAM `.deb` file:  
   ```bash
   sudo dpkg -i geopam_${VERSION}_${OS_NAME}_${OS_VERSION}_${TARGETARCH}.deb
   ```

3. **Request an API Key**  
   Contact the GeoPAM service via email at developer@telic.co.za to request an API key.

4. **Place the API Key**  
   Save the API key in a secure file located at `/etc/geopam/api.key`. Ensure the file permissions are restricted:  
   ```bash
   sudo chmod 600 /etc/geopam/api.key
   ```

5. **Update the Configuration File**  
   Modify the GeoPAM configuration file (`/etc/geopam/geopam.conf`) to point to your key file.  
   Example configuration:  
   ```ini
   [server]
   key = /etc/geopam/api.key
   ```
6. Download the Mobile Application

   [![Download on the App Store](https://raw.githubusercontent.com/telic-labs/Geo-Guardian/refs/heads/main/download-on-the-app-store.svg)](https://apps.apple.com/app/geoguardian/id6738304248)

   [![Get it on Google Play](https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg)](https://play.google.com/store/apps/details?id=za.co.telic.geoguardian&hl=en)

---

## Configuring Access Control

> [!NOTE]
>We recommend first time users, to configure the module with sudo, in a reporting mode. The PAM config in optional mode.

1. **Choose Module Behavior**  
   Configure the behavior of geopam in `/etc/geopam/geopam.conf`.  
   - **`optional`**: Optionally records the location but does not enforce access control.  
   - **`report`**: Records the location but performs no access control.
   - **`enforce`**: Enforces access control based on the user's location.

2. **Define Access Restrictions**  
   Update the `/etc/geopam/user.conf` file to specify access restrictions based on location.  
   Example format:  
   ```ini
    [root]
    locations = *

    [testuser1]
    locations = 40.1997,112.8822

    [testuser2]
    locations = 40.7128,-74.0060; 29.9792,31.1342

    [testuser3]
    locations = 40.7128,-74.0060; 29.9792,31.1342 ; *
   ``` 
---

## PAM Configuration

The PAM module can be configured for services like `sudo` or `ssh`. Update the respective PAM configuration files in `/etc/pam.d/`.

### PAM Options Explained

- **`required`**: The module must succeed for authentication to continue. If it fails, authentication will eventually fail after all modules are processed.
- **`requisite`**: If the module fails, authentication is denied immediately, without processing further modules.
- **`sufficient`**: If the module succeeds, no further modules are required. Failure does not deny authentication.
- **`optional`**: The module is not critical; its success or failure does not impact authentication unless no other module is available.

### Example Configuration for SSH (`/etc/pam.d/sshd`)

Add the following line near the top of configuration file:  
```plaintext
auth required geopam.so
```
> [!NOTE]
>It's important to note that the QR code will not be displayed during SSH authentication if KbdInteractiveAuthentication hansn't been set to yes in the /etc/ssh/ssdh_config file

Update the /etc/ssh/sshd_config to yes 
```paintext
KbdInteractiveAuthentication yes
```

### Example Configuration for Sudo (`/etc/pam.d/sudo`)

Add the following line near the top of configuration file:  
```plaintext
auth required geopam.so
```

---

## Testing and Debugging

1. **Log Files**  
   The PAM module logs its activity to `/var/log/geopam.log`. Review this file for debugging and monitoring.

2. **Testing**  
   Test your PAM setup by attempting to authenticate with `ssh` or `sudo` to verify the module's behavior.

---

GeoPAM is now ready to monitor and enforce location-based access controls on your system.
