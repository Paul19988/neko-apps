ARG BASE_IMAGE=ghcr.io/m1k1o/neko/base:latest
FROM $BASE_IMAGE

LABEL m1k1o.neko_rooms.api_version=2

USER root

# Install Flatpak, D-Bus, and audio/OpenGL libraries needed by Plex
RUN apt-get update && apt-get install -y --no-install-recommends \
    flatpak \
    dbus \
    dbus-x11 \
    libgl1 \
    libegl1 \
    libpulse0 \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Add Flathub system-wide and pre-download Plex Desktop without bwrap triggers
RUN flatpak remote-add --system --if-not-exists flathub https://flathub.org && \
    flatpak install --system --noninteractive --no-deploy flathub tv.plex.PlexDesktop

# Create runtime directories for neko user (UID 1000) and dbus
RUN mkdir -p /var/run/dbus /run/user/1000 /etc/neko/supervisord && \
    chown -R neko:neko /run/user/1000

# Write supervisord configuration directly inside the image
RUN cat <<EOF > /etc/neko/supervisord/plex.conf
[program:dbus]
command=/usr/bin/dbus-daemon --system --nofork --nopidfile
user=root
autorestart=true
priority=100

[program:plex]
command=/bin/bash -c "flatpak install --system --noninteractive --or-update flathub tv.plex.PlexDesktop && exec flatpak run --system tv.plex.PlexDesktop"
user=neko
environment=DISPLAY=":99.0",HOME="/home/neko",XDG_RUNTIME_DIR="/run/user/1000",PULSE_SERVER="unix:/tmp/pulseaudio.socket"
autorestart=true
priority=800
EOF
