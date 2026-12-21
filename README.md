# Pokémon Deal Hunter — prototype Android/PWA

Cette version est une interface installable en application web progressive (PWA), pensée pour Android.
Elle comprend les filtres langue/état/plateforme/réduction/prix, le tri et une demande d'autorisation de notifications.

IMPORTANT : les cartes et prix sont des données fictives de démonstration. Aucun service eBay, Vinted ou Leboncoin n'est connecté. Les alertes réelles nécessitent un serveur et des intégrations autorisées.

## Tester
Ouvrir `index.html` dans un navigateur pour voir la démo.
Pour l'installation PWA sur Android, héberger le dossier sur un site HTTPS, ouvrir l'adresse dans Chrome puis choisir « Installer l'application » ou « Ajouter à l'écran d'accueil ».

## Prochaine étape technique
Créer un backend sécurisé pour connecter les sources autorisées, normaliser les annonces, identifier précisément la carte (extension, numéro, langue, variante), comparer l'état et les frais avec une source de prix de référence, puis envoyer des notifications push.
Ne pas intégrer de mots de passe marketplace ni contourner les protections des sites.
