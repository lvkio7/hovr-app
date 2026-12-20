<img src="assets/banner.svg" alt="hovr — voice, chat and squads for friends who play together" width="100%">

<p>
  <img src="https://img.shields.io/badge/status-closed%20beta-c084fc?style=flat-square" alt="Status: closed beta">
  <img src="https://img.shields.io/badge/source-closed-30363d?style=flat-square" alt="Source: closed">
  <img src="https://img.shields.io/badge/platforms-Windows%20%C2%B7%20Linux%20%C2%B7%20Android%20%C2%B7%20Web-30363d?style=flat-square" alt="Platforms">
</p>

**Hovr** is a voice and chat app for groups of friends who play together. I designed and built it end to end, from the server to the desktop and mobile apps, and I run it in production.

> **This repository is a showcase only.** Hovr is closed source: the code, infrastructure and builds live in a private repository. Nothing here is meant to be installed or reused.

## What it does

- **Points**: shared spaces for a squad, with text chats, voice rooms and roles.
- **Voice calls** with screen sharing, per-person volume and a mini call bar.
- **Direct messages** with replies, reactions, read receipts and quick search.
- **Live activity**: friends see what you're playing or listening to, with playtime per game.
- **Connected accounts** (Steam, Spotify, Xbox, PlayStation, Riot and more) shown on your profile.
- **Drops**: share a screenshot or photo with friends, a bit like stories.
- **Per-point profiles**: a different name and avatar in each point.
- **Mobile-first layout** on Android, plus native desktop apps with auto-update.

## Screenshots

<img src="assets/desktop.webp" alt="Hovr on desktop: direct messages and friends' activity" width="100%">

<p>
  <img src="assets/mobile.webp" alt="Hovr on Android: home screen" width="32%">
  <img src="assets/connections.webp" alt="Connected accounts settings" width="66%">
</p>

<sub>Names in the screenshots are fictional.</sub>

## Built with security in mind

I study cybersecurity, so the product was built with the attacker in mind:

- **Anti-phishing profile links**: each platform only accepts its own profile-URL format. Redirects, URL shorteners and look-alike domains are rejected, and the server rebuilds the link instead of storing what was pasted.
- **Verified support account**, tied to the account ID rather than the username, plus reserved names (leet-speak variants included) so nobody can impersonate staff.
- **Rate limiting** on sensitive routes, short-lived WebSocket tickets and audit logging.
- **Trusted devices and QR-code login** between devices.
- **Automated tests** (about 200) run on every release before anything ships.

## Under the hood

| Layer | Stack |
|---|---|
| Server | TypeScript · Fastify · PostgreSQL · Drizzle · WebSocket |
| Clients | Vite web app · Electron (Windows, Linux) · Android |
| Delivery | GitHub Actions: tests → installers → automatic server deploy |

## Status

Hovr is in **closed beta**, invite only.

<details>
<summary><b>🇧🇷 Em português</b></summary>
<br>

O **Hovr** é um app de voz e chat para grupos de amigos que jogam juntos. Eu criei e desenvolvi tudo, do servidor aos apps de PC e celular, e mantenho o app no ar.

**Este repositório é só uma vitrine.** O código do Hovr é fechado e fica num repositório privado.

- Points (espaços do grupo), calls de voz com compartilhamento de tela, mensagens diretas, atividade ao vivo (jogando / ouvindo), contas conectadas, drops e perfil diferente em cada point.
- Segurança: links de perfil validados contra golpe, conta de suporte verificada, nomes reservados, limite de tentativas e cerca de 200 testes automáticos a cada versão.
- Status: beta fechado, só por convite.

</details>

---

<p align="center"><sub>© 2026 Caio Santos (<a href="https://github.com/lvkio7">@lvkio7</a>) · All rights reserved</sub></p>
