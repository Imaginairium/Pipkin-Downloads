# Pipkin on your phone

Watch Pipkin farm on your PC and control it from any phone or browser: health and mana live, your wizard's stats, drops and runs, start, stop, limits and a look at the game itself. It runs on your own server, there is no account, and only devices you pair can open it.

<p><img src="pictures/farm.png" width="250" alt="The Farm page on a phone, with health, mana and the Stop button"> <img src="pictures/wizard.png" width="250" alt="The wizard's stats, with a school picked"> <img src="pictures/drops.png" width="250" alt="Drops, with gold and drops an hour"> <img src="pictures/runs.png" width="250" alt="Battles a day and past runs"></p>

You need Pipkin 0.6 or newer, which has **Phone** under **Settings**. The **Wizard** page needs 0.7.2.

## 1. Start the server

In Dockge, press **Compose**, name the stack `pipkin`, paste this in, and press **Deploy**:

```yaml
services:
  pipkin:
    image: ghcr.io/imaginairium/pipkin-web:latest
    container_name: pipkin-web
    restart: unless-stopped
    ports:
      - "8421:8421"
    volumes:
      - data:/data
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true

volumes:
  data:
```

The log then shows your **pairing key**. That's all Dockge needs. Keep the key to yourself: anyone who has it and can reach the server can control Pipkin.

Without Dockge, save it as `compose.yaml`, run `docker compose up -d`, and read the key with `docker logs pipkin-web`.

## 2. Pair your PC

In Pipkin, open **Settings**, then **Phone**. Type the server's address, such as `192.168.1.20:8421`, and the pairing key.

## 3. Pair your phone

On the same page, press **Show a code** and scan it with your phone's camera. It works once, for ten minutes. You can also open the server's address on the phone and type the pairing key.

## Away from home, and alerts

At home it works right away. Don't open port 8421 to the internet as it is. Pick one of these, which also give you the **https** address that alerts need:

- **Tailscale.** Install it on the server and on your phone, then run `tailscale serve --bg 8421` on the server. It shows an https address that only your own devices can open. If you already use `tailscale serve` for something else, add `--https=8443` so both keep working.
- **A reverse proxy you already have**, such as Caddy, Nginx Proxy Manager or Traefik. Point a name with https at port 8421.

Then open the https address on your phone, press **Show a code** in Pipkin and type that code. From then on, new codes lead to that address by themselves. There's nothing to change in Dockge.

Alerts are under **Settings** on the phone: when Pipkin stops by itself, when you get a new drop, and when your gold is full. **On an iPhone or iPad**, first open the page in Safari, press **Share**, then **Add to Home Screen**, and open it from there.

## Good to know

- **Starting from your phone** needs Wizard101 open on the PC and the PC unlocked. Pipkin brings the game to the front.
- **Only watching:** turn off **Let phones control Pipkin** on the PC.
- **See the game** sends a picture of the Wizard101 window while you have it open, and only when it's in front. Pictures aren't kept.
- **Update:** press **Update** in Dockge. Pairings and drops are kept.
- **Lost a phone?** Remove it under **Settings** on another paired phone, and press **New pairing key**.
