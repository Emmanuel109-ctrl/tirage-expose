# Tirage au sort — répartition d'un exposé

Application web mobile, sans inscription, pour répartir équitablement les rôles d'un exposé entre 7 membres.

## Fonctionnalités

- 7 prénoms configurables et deux rôles avec quotas (3 + 4 par défaut).
- Contrôle automatique : les prénoms sont uniques et la somme des quotas vaut 7.
- Tirage équitable parmi les places restantes : les quotas sont garantis à la fin.
- Un seul tirage par personne, prénom verrouillé ensuite.
- Mode local : l'appareil circule dans le groupe.
- Mode direct : un salon partageable, chaque membre tire depuis son téléphone.
- Récapitulatif final copiable pour WhatsApp.

## Utilisation

1. Ouvrir l'application et saisir les 7 prénoms.
2. Vérifier les quotas, puis choisir « Lancer le tirage » ou « Créer un salon en direct ».
3. En mode direct, copier le lien du salon et l'envoyer au groupe.
4. Garder la page de l'organisateur ouverte pendant le tirage : c'est elle qui valide les demandes.
5. À la fin, copier le récapitulatif pour WhatsApp.

## Mode direct

Le mode direct utilise le courtier MQTT public `broker.emqx.io` en WebSocket sécurisé. Aucune donnée n'est stockée durablement : seuls le code du salon et l'état du tirage transitent le temps de la session. Le code du salon est aléatoire, mais un courtier public ne doit pas recevoir d'informations sensibles.

## Hébergement

Site statique hébergé sur GitHub Pages :
<https://emmanuel109-ctrl.github.io/tirage-expose/>

## Structure

- `index.html` : interface, logique de tirage et synchronisation MQTT.
- `mqtt.min.js` : client MQTT navigateur (bibliothèque locale, aucune dépendance CDN).
