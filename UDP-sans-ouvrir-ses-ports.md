https://stackoverflow.com/questions/59484802/ice-vs-stun-vs-turn
La suite de ce document décrit l'API ISteamNetworking. Pour effectuer des connexions derrière le NAT d'origine, l'API réseau Steam utilise la bibliothèque de percement de NAT libjingle ou, si aucune connexion directe n'a pu être effectuée, elle utilise les serveurs relais de Steam.
https://partner.steamgames.com/doc/features/multiplayer/networking

Libjingle fait maintenant partie du projet WebRTC et de la base de code. WebRTC est un ensemble d'API qui simplifient l'interaction vidéo, audio et données via une connexion poste à poste. Where as Libjingle est utilisé dans le cadre de l'implémentation WebRTC pour gérer la traversée NAT et la gestion des flux.

Libjingle était initialement utilisé uniquement via XMPP pour créer une connexion point à point entre deux clients de chat. Les technologies utilisées sont ICE, STUN et TURN.

WebRTC met l'accent sur Javascript principalement parce que son utilité principale est d'utiliser la fonctionnalité via un navigateur. Cependant, WebRTC (avec Libjingle), peut être construit pour de nombreuses plates-formes et possède un certain nombre d'API différentes dans différentes langues.

Libjingle est écrit en C ++, donc peut être utilisé seul sans WebRTC. Cependant, je recommande d'utiliser les fonctionnalités de Libjingle via les API WebRTC.

https://stackoverflow.com/questions/10695205/how-webrtc-use-libjingle

https://medium.com/leaningtech/porting-a-c-multiplayer-game-to-the-web-with-cheerp-webrtc-and-firebase-29fbbc62c5ca

https://gist.github.com/zziuni/3741933

https://libnice.freedesktop.org/libnice/

https://github.com/peerborough/peerapi

https://github.com/peerborough/peerapi intéressant ?

https://github.com/paullouisageneau/libdatachannel

https://github.com/pjsip/pjproject OUI !