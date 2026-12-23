# Agnes-ai-modular-bulk-picture-factory — copie de Mahamat

## À quoi correspond ce code
Deux fichiers HTML autonomes **Forge Engine** (v1 « moteur modulaire + packs » et v4 « packs = applications générateurs déclaratifs à options ») plus un `README.md` qui décrit l'architecture : un moteur de génération d'images en masse qui, par lui-même, ne sait rien faire. Toutes les capacités — styles artistiques, recettes de génération, actions par image, bibliothèques de couches (lieux, ambiances) — sont déclarées dans des **packs JSON installables** ; le moteur lit les packs et construit son interface autour d'eux, sans jamais changer de code. Un pack peut donc devenir une application complète (photographes, storyboard, visuels de monétisation, identité de galerie, usage sectoriel). Fonctions décrites : installer/désinstaller/exporter/importer des packs, **générer un pack par IA** en décrivant le pack voulu en langage naturel (le modèle texte construit le JSON, un validateur strict le contrôle, réparation tolérante du JSON avec jusqu'à 3 tentatives), recettes déclaratives définissant entrées requises (image et/ou texte, ou brief texte pur), source et pipeline de prompt en étapes, actions par image avec dérivation en branche, persistance en localStorage (clés, configuration, packs), pack de démonstration au premier lancement.

On s'en sert ainsi : 1) ouvrir le HTML (v4 de préférence) dans le navigateur ; 2) ajouter ses clés API et l'endpoint dans « Clés & API » ; 3) installer un pack ou cliquer « Créer un pack avec l'IA » et décrire le pack voulu ; 4) choisir un pack et une recette, fournir image ou brief, exécuter ; 5) appliquer les actions du pack sur les images générées.

Clés API : endpoints au format OpenAI configurables depuis l'interface (`POST /v1/chat/completions` et `POST /v1/images/generations`, modèle texte et modèle image réglables), donc Agnes comme Mistral selon l'endpoint saisi. Pool de clés intégré : rotation automatique, pause de 65 s sur erreur 429, quarantaine des clés mortes — exactement le fonctionnement « toutes les clés en parallèle » voulu par Mahamat. Limites visibles : tout repose sur la qualité des packs (un pack mal décrit donne des images génériques), persistance locale au navigateur seulement, et le README annonce une licence MIT alors qu'aucun fichier LICENSE séparé n'est présent.

Utilité pour Mahamat : **prioritaire, c'est une des briques les plus réutilisables du lot**. Le principe « un moteur + des packs déclaratifs » correspond directement à l'outil autonome : un pack par métier de commerce pour Vitrine IA (boulangerie, coiffeur, garage…), un pack contenu manettes, sans réécrire l'application à chaque fois ; et la génération de pack par IA permet de créer une nouvelle application générateur en la décrivant. À reprendre comme architecture, pas seulement comme gadget d'images.

## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
HTML autonome : ouvrir le fichier .html principal dans le navigateur (téléphone ou PC), coller tes clés Agnes/Mistral dans les réglages de l'outil, jamais dans le code.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : laurentvoanhofficiel-jpg/Agnes-ai-modular-bulk-picture-factory
- Lien source : https://github.com/laurentvoanhofficiel-jpg/Agnes-ai-modular-bulk-picture-factory
- Copie prévue : https://github.com/mahamattahir37200-spec/Agnes-ai-modular-bulk-picture-factory
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Vidéos et visuels pour vitrine ia commerces de tours et contenu manettes sans visage.
