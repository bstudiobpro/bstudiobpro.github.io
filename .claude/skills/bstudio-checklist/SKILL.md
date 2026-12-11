---
name: bstudio-checklist
description: Checklist B Studio à passer sur un site vitrine avant sa mise en ligne (site client ou bstudioweb.fr). Use when a B Studio site is about to go live, when the user says "checklist", "avant mise en ligne", "vérifie le site", or after finishing a client site.
---

# Checklist B Studio avant mise en ligne

Passe chaque point sur le site demandé. Pour chaque point, réponds : ✅ fait, ❌ manque (avec la correction à faire), ou ➖ ne s'applique pas (et pourquoi). Termine par la liste des ❌, la plus importante en premier. Ne corrige rien sans l'accord de Bilel : propose d'abord.

## 1. Légal (obligatoire en France)
1. **Mentions légales** : nom de l'entreprise, statut, SIRET, adresse, contact, hébergeur (nom + adresse). Page ou section dédiée, lien dans le pied de page.
2. **Politique de confidentialité** : quelles données sont collectées (formulaire, stats), pourquoi, combien de temps, qui contacter.
3. **CGU / CGV** : seulement si le site vend en ligne ou prend des réservations payantes.
4. **Bandeau cookies** : seulement si le site pose des cookies non essentiels (stats Google Analytics, pubs, vidéos YouTube intégrées). Avec un outil de stats sans cookies, pas besoin de bandeau.

## 2. Sécurité
5. **Aucune clé API ni mot de passe dans le code** (HTML, JS, fichiers publics). Chercher `key`, `token`, `secret`, `apikey`.
6. **HTTPS forcé** : sur GitHub Pages, case « Enforce HTTPS » cochée dans Settings > Pages.
7. **Formulaires** : validation des champs (email valide, champs obligatoires) et **anti-spam** (champ piège caché ou captcha léger).

## 3. Google et réseaux sociaux
8. **Balise `<title>`** unique et précise : « Nom du commerce · métier à Ville » (50-60 caractères).
9. **Meta description** : 140-160 caractères, donne envie de cliquer.
10. **Aperçu réseaux sociaux** : balises `og:title`, `og:description`, `og:image` (image 1200×630), `og:url`. C'est ce qui s'affiche quand on partage le lien sur WhatsApp ou Insta.
11. **Favicon** : petite icône dans l'onglet (+ `apple-touch-icon` 180×180).
12. **sitemap.xml** et **robots.txt** à la racine, le robots.txt pointe vers le sitemap.
13. **Données structurées LocalBusiness** (JSON-LD) : nom, adresse, téléphone, horaires. Aide la fiche Google.

## 4. Images et vitesse
14. **Texte alternatif** (`alt`) sur chaque image utile ; `alt=""` sur les images décoratives.
15. **Images compressées** : WebP ou AVIF, largeur adaptée, `loading="lazy"` sous la ligne de flottaison, `width`/`height` renseignés.
16. **Vitesse** : tester sur PageSpeed Insights (mobile). Objectif 90+.

## 5. Affichage et confort
17. **Contraste des couleurs** suffisant (4,5:1 pour le texte normal), en mode clair et sombre.
18. **Responsive** : tester à 360 px, 768 px, 1280 px. Rien ne déborde, boutons faciles à toucher (44 px min).
19. **Page 404 personnalisée** (`404.html` à la racine pour GitHub Pages), avec un lien vers l'accueil.
20. **Liens cassés** : chaque lien, `tel:` et `mailto:` testé.

## 6. Suivi et conversion
21. **Outil de stats** : de préférence sans cookies (GoatCounter, Plausible, Umami) pour éviter le bandeau.
22. **Un seul bouton d'action principal** clair et répété (appeler, réserver, itinéraire).

## Spécifique commerces B Studio
- Bandeau « Maquette privée » **retiré** avant la mise en ligne réelle (et présent sur les maquettes).
- Fiche Google Maps créée/optimisée et liée au site.
- Horaires et téléphone identiques sur le site, la fiche Google et Insta.

Après la checklist, propose de lancer l'audit SEO complet avec le plugin claude-seo (`/seo audit <url>`) si l'URL est accessible.
