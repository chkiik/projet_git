# projet_git
## C'est un projet pour tester GIT
diff --git a/README.md b/README.md
index b265f2b..fd191d2 100644
--- a/README.md
+++ b/README.md
@@ -1,6 +1,6 @@
 # devops-s1-cyrille-adou
 
-Dépôt de l'activité n°1 du cours DevOps : Git collaboratif.
+Dépôt de l'activité n°2 du cours DevOps : Git collaboratif.
 
 ## Prérequis
 - Git installé (`git --version`)
diff --git a/docs/charte-collaboration.md b/docs/charte-collaboration.md
new file mode 100644
index 0000000..a3b48eb
--- /dev/null
+++ b/docs/charte-collaboration.md
@@ -0,0 +1,35 @@
## Charte de collaboration
+
+## 1. Convention de nommage des branches
+- `main` : branche principale, toujours stable.
+- `feature/<sujet>` : nouvelle fonctionnalité ou nouveau document.
+- `fix/<sujet>` : correction.
+- `docs/<sujet>` : documentation seule.
+- Règle : minuscules, mots séparés par des tirets, pas d'espaces.
+
+## 2. Règles de commits
+- Un commit = un changement logique (commit atomique).
+- Message à l'impératif, clair, de moins de 72 caractères.
+- Pas de messages vagues comme « maj » ou « fichiers ».
+- Jamais de mot de passe, token ou secret dans un commit.
+
+## 3. Critères de revue
+- Une branche = un seul sujet.
+- Le contenu est lisible et sans faute évidente.
+- Les messages de commit sont explicites.
+- Aucun secret, fichier inutile ou information privée.
+- Le changement est relu par au moins une autre personne avant la fusion.
+
+## 4. Traitement des conflits
+- Récupérer régulièrement `main` : `git pull --rebase origin main`.
+- Ouvrir les fichiers en conflit et choisir ou combiner les contenus.
+- Échanger avec l'auteur de l'autre modification en cas de doute.
+- Après résolution : `git add`, continuer le rebase, vérifier, puis pousser.
+- Ne jamais forcer un push (`--force`) sur `main`.
+
+## 5. Definition of Done
+- Les fichiers demandés sont présents et complets.
+- La branche a été relue (diff examiné par un pair).
+- La fusion dans `main` est faite avec `--no-ff` et `main` est publiée.
+- Un clone propre du dépôt restitue les fichiers et l'historique.
+- Les preuves (captures) sont lisibles et sans information sensible.
