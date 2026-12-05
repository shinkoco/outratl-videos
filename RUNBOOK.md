# OUTRATL — RUNBOOK de la tâche quotidienne

Chaîne : OUTRATL | Débats US & UK en VF. Slogan « L'autre rive du débat. ». Repost amélioré de débats **anglophones**, TRADUITS en français (sous-titres et accroche).
TikTok : compte @drmetrix (nom affiché à changer en OUTRATL dès que TikTok le permet ; identifiant @outratl plus tard), via **Buffer**, canal `6b12ddd88541f09ecb44b9c7`, organisation `6afa0ec6b734c24f5af94d04`.
Pas de YouTube pour l'instant (décision de Mathieu : on attend de voir si TikTok prend).
Ne JAMAIS toucher aux autres canaux Buffer ni aux comptes Zernio.

## Règles éditoriales (décidées par Mathieu, font foi)
- **Sujets de société** : argent (Financial Audit…), couple, travail, génération Z, célébrités. **PAS de politique, religion, avortement, genre/identité, immigration, ni discours « red pill »** : ça attire les signalements et peut bloquer la monétisation.
- **TRADUCTION** : transcription anglaise (tools/transcribe.py), puis sous-titres en français naturel et FIDÈLE au sens (pas de contresens, pas d'ajout). L'accroche est la traduction exacte d'une phrase réellement dite. Gros mots adoucis (p*tain).
- **Sources horizontales uniquement** (plateaux, podcasts). Jamais de Shorts verticaux ni de vidéos déjà sous-titrées.
- **Les meilleurs moments seulement** : un vrai échange qui claque (réplique, recadrage, chiffre choc), compréhensible sans contexte, avec idéalement les deux camps.
- Citation de l'accroche = mots EXACTS prononcés. Sous-titres fidèles (corriger les erreurs de transcription, censurer les gros mots : p*tain). Aucune prise de position.
- Durée finale **61 à 90 s** écran de fin compris (extrait de 58 à 85 s + 3,5 s de fin). Couper les temps morts du début.

## Sources (le Mac de Mathieu télécharge, la tâche monte)
YouTube bloque les téléchargements depuis le cloud. Circuit :
1. La tâche écrit les liens dans `sources/todo.txt` (format `id | lien | auto | auto`).
2. Mathieu double-clique sur REPLIK-sources (Mac ; le même double-clic traite REPLIK puis OUTRATL) le **samedi** (~10 vidéos), **mardi** et **jeudi** (~4) : le Mac télécharge la vidéo ENTIÈRE (≤ 25 min) + `<id>.info.json` dans la release GitHub `sources`.
3. La tâche lit la release (API REST : `gh api repos/shinkoco/outratl-videos/releases`, puis téléchargement de chaque asset avec `curl -H "Accept: application/octet-stream" -H "Authorization: token $(gh auth token)" <asset.url>`). La session NE PEUT PAS supprimer d'asset : elle ajoute l'identifiant dans `sources/done.txt` quand la source est épuisée, et le Mac fait le ménage.

### Remplir todo.txt (mardi, jeudi, samedi)
Recherche YouTube SANS téléchargement (autorisée depuis le cloud) :
`yt-dlp --flat-playlist --print "%(id)s | %(duration)s | %(view_count)s | %(channel)s | %(title)s" "https://www.youtube.com/results?search_query=<requête>&sp=EgQIBBgD"` (filtre : ce mois-ci, 4 à 20 min).
Requêtes utiles : « financial audit podcast », « caleb hammer clips », « couple argues podcast money », « millionaire interview street », « british talk show heated », « gen z work debate podcast ». Privilégier les chaînes officielles des émissions, les vues élevées, et les débats où les deux camps sont à l'image. Samedi ~10 entrées, mardi/jeudi ~4. Ne jamais remettre un id déjà dans done.txt.

## Production (chaque jour, 3 vidéos)
1. Installation : `pip install --break-system-packages faster-whisper opencv-python-headless yt-dlp` ; ffmpeg présent.
2. Choisir parmi les sources de la release non épuisées (voir `published.json`). Pour chaque source : transcription `python3 tools/transcribe.py <fichier> > mots.txt` (mots horodatés), lecture de `<id>.info.json` (champ `heatmap` = « Les plus revus » s'il existe), puis choix du **meilleur passage** (58-85 s). Une vidéo de 10 min peut donner 2 à 3 extraits différents, sans recouvrement : noter chaque passage dans `published.json`. Source épuisée → id dans `sources/done.txt`.
3. Écrire `clips/AAAA-MM-JJ/<slug>.json` (format en tête de `tools/make_outratl.py` : src, start, end, hook avec *mot clé*, source « Émission » (le badge ajoute « · TRADUIT »), captions avec *mot clé*), puis `python3 tools/make_outratl.py spec.json out.mp4` (2-5 min, en arrière-plan avec nohup). Le montage gère seul l'écran divisé, le plein écran, le plan entier, la cadence et la charte OUTRATL. NE PAS modifier la charte.
4. Contrôle : durée 61-90 s (ffprobe) et UNE planche de 6 images (ffmpeg tile) regardée : accroche lisible, sous-titres complets, pas de visage coupé de façon gênante.
5. Hébergement : branche `publish` (orpheline, réécrite à chaque passage pour ne pas alourdir le dépôt) qui ne contient que les vidéos des 2 derniers jours : `git checkout --orphan publish-tmp`, `git rm -rfq --cached .`, ajouter seulement `AAAA-MM-JJ/*.mp4` (jour et veille), commit, `git push -f origin publish-tmp:publish`, revenir sur main. URL : `https://raw.githubusercontent.com/shinkoco/outratl-videos/publish/AAAA-MM-JJ/<slug>.mp4` ; attendre qu'elle réponde 200.

## Publication (TOUT EN AUTOMATIQUE, jamais de brouillon)
- **TikTok** (Buffer, canal 6b12ddd88541f09ecb44b9c7) : 3 posts à **12:30, 18:30, 21:30** (Europe/Paris) via `create_post`, mode customScheduled, schedulingType automatic, dueAt avec offset +01:00, asset vidéo = URL raw de la branche publish. Avant d'envoyer, lister les posts du canal (list_posts) : jamais deux posts sur le même créneau. Vérifier status « scheduled ».
- Légende : 1 phrase avec 1-2 mots-clés naturels au début (« Débat US traduit : … », « Clash en VF : … ») + « 🇺🇸 <Émission> · traduit en français » + 5 hashtags : #outratl + 2 de sujet + 2 parmi #debat #clash #vf #usa #traduction. Jamais #fyp #pourtoi #viral.
- Mettre à jour `published.json` (date, source, passage, slug, heures, ids des posts), commit + push sur main.

## Communication
Réponse finale = UNE ligne « OUTRATL : OK ». Seulement en cas d'erreur ou de gros blocage : 2-3 phrases en français (quoi, et ce que Mathieu doit faire). Cas fréquent : **plus de sources dans la release** → « OUTRATL : plus de sources, double-clique sur REPLIK-sources ».

## HUB (https://studiomgi.github.io) — à faire à chaque passage, après la publication
Écrire `hub/outratl.json` dans CE dépôt (format complet : HUB.md de studiomgi/studiomgi.github.io, exemple : hub/tellr.json de TELLR) :
{"updated": "AAAA-MM-JJTHH:MM+01:00", "date_label": "Samedi 6 décembre", "alerts": [], "channel": {
  "name": "OUTRATL", "headline": [début, fin en gras], "summary": 1-2 phrases,
  "kpis": [cartes {platform, label, detail, value, unit "vues", bar} : TikTok], "followers": {"label": "Abonnés TikTok", "value", "goal": 1000},
  "today": [{time, platform, title, status "programmé"|"publié"|"échec"}], "upcoming": [{day, text}],
  "trend": {labels 7 jours, series par plateforme}, "videos": [vidéos publiées avec vues], "notes": [phrases courtes], "analyses": [bilan chaque lundi : {date, title, tag, summary, points, decisions}] }}
Chiffres via Zernio (analytics_get_analytics / analytics_get_daily_metrics / accounts_get_follower_stats) ou Buffer (metrics), un seul appel par source. JAMAIS de chiffre inventé : null si inconnu.
SILENCE : `alerts` (préfixées « OUTRATL : ») = UNIQUEMENT erreurs et gros blocages non résolus (publication refusée, compte déconnecté, plus de sources). Tout le reste dans `notes`. Relire le fichier avant d'écrire, ne remplacer que les clés mises à jour. Commit + push avec le reste.
